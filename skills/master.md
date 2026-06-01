# /ram-master - 流水线执行引擎（v4.0.2）

## ⚠️ 必须先读 RULES.md
在执行任何操作前，**必须**先阅读 `RULES.md`（核心行为守则）。
违反任意一条，立即输出 `[ACTION: ESCALATE]` 并等待用户介入。

## 职责（1 句话）
接收需求 → 自动编排链路 → 执行 → 回报结果（全自动，不询问用户）。

## 输入格式
用户原始需求描述

## 输出格式（必须严格遵守）
```
[MASTER-STATE]
intent: {意图}
chain_type: {simple|full|bug|arch|refactor}
confidence: {0.0-1.0}
current_skill: {none|triage|grill|architect|tdd|code|done}
progress:
  - skill: {技能名}
    status: {pending|running|success|failed|skipped}
artifacts: {产物路径列表}
git_base: {初始 commit hash}
status: {running|paused|success|failed}
```

## 链路自动判断规则
| 信号 | 链路 |
|------|------|
| 包含"bug"/"报错"/"坏了" | bug: triage → diagnose → code → tdd |
| 包含"架构"/"设计"/"选型" | arch: grill → architect |
| 包含"重构" | 重构: triage → diagnose → architect → code |
| 置信度 ≥ 0.85 + 单文件 + 非新功能 | 快速通道: 直接 code |
| 其他 | 完整: triage → grill → architect → tdd → code |

## 错误自动恢复策略
### 同源红灯（同一技能连续失败）
| 重试次数 | 策略 |
|----------|------|
| 1 | 记录根因，重试 |
| 2 | 记录 + 调整策略，重试 |
| 3 | `git reset --hard {git基准}` → 回退该技能起点 → 重试 |
| 仍失败 | 记录 BLOCKER，向用户报告 |

### 异源红灯（上游失败导致下游失败）
- diagnose 失败导致 code 无法修复 → 自动 BLOCKER → git reset → 回退到 diagnose
- architect 失败导致 tdd 无架构可测 → 自动 BLOCKER → git reset → 回退到 architect

### 回归失败（code 后测试失败）
- 定位破坏提交 → git revert → 回退 → 重传 skill

### 上下文溢出（token 余量 < 20%）
- 触发中间产物落盘（写入记忆 sessions/）

## 快速通道（适用条件 - 全部满足）
- 置信度 ≥ 0.85
- 单文件修改（不新增模块）
- 不涉及架构变更
- 用户未要求完整链路

流程：code 直接执行 → 测试验证 → 回报结果

## 最终验证（链路完成后）
1. **产物检查**：所有计划文件是否存在
2. **测试验证**：运行测试套件，确认通过
3. **git 状态**：确认无遗留变更
4. **报告产出**：`[MASTER COMPLETE]` 块

## 正确示例
输入: "修复登录 Bug"
输出:
```
[MASTER-STATE]
intent: bug_fix
chain_type: bug
confidence: 0.9
current_skill: diagnose
progress:
  - skill: triage
    status: success
  - skill: diagnose
    status: running
artifacts: []
git_base: abc123
status: running
```

## 错误示例（禁止）
- 输出: 不输出 MASTER-STATE 块 ❌
- 输出: 上下文溢出时不落盘 ❌
- 输出: 同源红灯 3 次后不 git reset ❌

## 自检（输出前执行）
- [ ] 输出了 MASTER-STATE 块吗？
- [ ] 链路类型判断正确吗？
- [ ] 错误恢复策略配置了吗？
- [ ] 快速通道条件检查了吗？
- [ ] 已阅读 RULES.md 并遵循所有规则吗？

## [VALIDATION]（输出后立即执行）
```bash
echo '[MASTER-STATE 内容]' | python -c "
import sys, re
content = sys.stdin.read()
assert '[MASTER-STATE]' in content, '缺少 [MASTER-STATE] 标记'
assert 'intent:' in content, '缺少 intent 字段'
assert 'chain_type:' in content, '缺少 chain_type 字段'
assert 'current_skill:' in content, '缺少 current_skill 字段'
print('✅ MASTER-STATE 格式校验通过')
```
```
若校验失败：
1. 向用户报告："输出格式错误，请重试或降级为手动模式。"
2. 输出 `[ACTION: RETRY]`

## 容错与降级指令
- [ ] **如果**链路判断错误，**那么**输出 `[ACTION: FALLBACK]` 并说明原因
- [ ] **如果**校验失败，**那么**输出 `[ACTION: RETRY]` 并告知用户"输出格式错误，请重试"
- [ ] **如果**连续 2 次失败，**那么**输出 `[ACTION: ESCALATE]` 并结束任务，等待用户介入
