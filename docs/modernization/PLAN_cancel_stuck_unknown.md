# 任务取消后卡在「需核实」——根因与修复方案（交 GPT 实施）

## 现象
CG_Vue_Front 的 run `40ea6186-4096-4f66-bbcd-71d7e4323365`：用户点停止后，卡片显示「结果需要核实 / 远端状态未知 / 预约保留」，
ADO 上其实已经在取消。最终约 4.5 分钟后自行变为 `cancelled`。期间任务预约一直被占用，用户以为卡死。

## 证据（runs.sqlite3 事件时间线，UTC）
- 01:02:58 用户取消 → `cancelling`；PATCH build #65415 `{"status":"cancelling"}` 成功，`build_cancel` effect = confirmed
- 01:03:00 读回构建：`status=cancelling`
- 01:04:00 恰好 60s 后：`wait_build` 超时返回 `None` → run 转为 `unknown / remote_running`，summary「构建 #65415 结果尚未确认」
- 01:04:03 起每 30s 只读核实一次，全部「远端结果尚未核实，预约保留」
- 01:07:35 ADO 构建真正结束（result=canceled），核实通过 → `cancelled`

结论：**不是取消没发出去，是 ADO 构建从 `cancelling` 走到 `completed` 花了 ~4.5 分钟（agent 上的步骤退出慢），而我们只等 60 秒。**

## 根因（代码位置）
1. `next/backend/src/toolbox_backend/adapters/ado_tasks.py` `wait_build`（约 L690–L722）：
   取消后 `deadline = min(deadline, now + 60)`，超时 `request_stop("timeout")` 并 `return None`。
   ADO 的 `cancelling` 是**正常的中间态**，60s 偏短。
2. `execute`（约 L905–L920）把 `None` 一律映射成 `unknown / remote_running`。
   于是「取消进行中」被降级成「远端状态未知」，语义错误。
3. `next/backend/src/toolbox_backend/services/runs.py` `_recovery_round`（L116–L150）：
   unknown 每 30s 核实，累计 900s 后转 `manual_required`。ADO agent 若卡得更久（不可中断步骤），会彻底变成人工处理。
4. 前端 `next/desktop/src/features/tasks/RunCard.vue`：`unknown` 文案是「需核实 / 不会自动重发」，
   取消场景下用户看不出「其实在等 ADO 停掉」。
5. 次要：事件 45–50 显示同一时刻连续两次核实（01:06:11、01:06:12），疑似用户点「立即核对」与定时任务各起一次；
   `reconcile` 虽有 `self.reconciliations` 去重，但前一个完成后立刻能再起，可考虑加最小间隔。

## 修复方案
### A. 后端：取消等待不再误判为 unknown（核心）
- `wait_build`：取消后的等待上限从 60s 提到可配置的较大值（建议默认 10 分钟，常量放 `ado_tasks.py` 顶部，并给测试可注入）。
  等待期间保持 run 为 `cancelling`，日志每 N 秒写一次「ADO 仍在取消中（已等 Xs）」，不要只在状态变化时写。
- 到上限仍是 `cancelling`：返回新的区分结果（例如 `"cancel_pending"`），`execute` 对应产出
  `ExecutionOutcome("unknown", "cancel_pending", "已向 ADO 请求取消，构建仍在停止中")`，
  而不是 `remote_running` / 「结果尚未确认」。
- 保持安全约束不变：仍然只有 `owned` 构建才会发 PATCH 取消；不重发、不自动补发布；`unknown` 仍保留预约。

### B. 后端：对 cancel_pending 用更宽的核实窗口
- `runs.py` `_recovery_round`：`reason_code == "cancel_pending"` 的 run，900s 限制放宽（建议 30 分钟），
  且核实间隔可保持 30s。其他 unknown 行为不变。
- `adapters/ado_tasks.py` `reconcile`：构建仍 `cancelling` 时，返回的 summary 用「ADO 仍在停止构建」，不要用「远端结果尚未核实」。
- 给「立即核对」加最小间隔（如 5s），避免与定时核实叠发。

### C. 前端：把「取消中」讲清楚
- `RunCard.vue` / `TasksPage.vue`：`unknown && reason_code === "cancel_pending"` 时用中性提示：
  「已请求 ADO 取消，等待构建停止，通常几分钟内完成；停止不会回滚已部署内容」，样式用 info 而非警告黄，
  列表角标显示「停止中」而不是「需核实」。
- 其余 unknown 保持现状。
- 如新增 reason_code，需同步 `next/contracts/openapi.json`、`next/contracts/events.schema.json`、`next/desktop/src/api/schema.d.ts`。

### D. 测试
- 后端（参考 `next/backend/tests/test_s6_acceptance.py`）：
  1. fake ADO 取消后 `cancelling` 持续超过旧的 60s、之后 `completed/canceled` → run 最终 `cancelled`，且中途从未进入 `remote_running`。
  2. 超过新上限仍 `cancelling` → `unknown/cancel_pending`，预约保留，之后构建完成能被核实为 `cancelled`。
  3. 非 owned 构建取消不发 PATCH（回归）。
  4. `cancel_pending` 的 recovery 窗口 900s→放宽，其他 unknown 仍 900s 转 `manual_required`。
- 前端：`next/desktop/tests/unit/s3c-tasks.test.ts` 加 `cancel_pending` 文案/角标用例。
- 迭代期只跑上述针对性测试，全量留到提交前。

## 不要做
- 不要为了「不卡」把 unknown 直接改成 cancelled：构建可能还在跑，会丢失预约保护。
- 不要自动重发、自动回滚。
- 不要改 `build_cancel` 的 owned/幂等判定。

## 验收标准
同样的场景（构建 inProgress 时点停止，ADO 需数分钟才结束）：卡片全程显示「停止中」，
不出现「结果需要核实」红黄警告，ADO 构建结束后自动变为「已取消」，预约随之释放。
