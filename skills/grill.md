# /ram-grill - 需求对齐器（v4.0.2）

## ⚠️ 必须先读 RULES.md
在执行任何操作前，**必须**先阅读 `RULES.md`（核心行为守则）。
违反任意一条，立即输出 `[ACTION: ESCALATE]` 并等待用户介入。

## 职责（1 句话）
澄清模糊需求，建立领域术语表，输出对齐后的上下文。

## 输入格式
用户需求描述 + 可选的上游 HANDOFF 块

## 输出格式（必须严格遵守）
```
[GRILL-OUTPUT]
aligned: {true|false}
terms:
  - 术语1: 定义1
  - 术语2: 定义2
context: {对齐后的需求描述}
next_skill: {下游技能}
```

## 模糊词速查表（必须澄清）
| 模糊词 | 需要澄清为 |
|--------|-----------|
| 账号 | Customer / User / Admin / Staff |
| 删除 | 软删除 / 硬删除 / 归档 |
| 权限 | 角色(Role) / 能力(Capability) / 策略(Policy) |
| 通知 | 站内信 / 邮件 / 短信 / 推送 / Webhook |
| 导出 | CSV / Excel / PDF / JSON |
| 同步 | 实时推送 / 轮询 / 批量 / 事件驱动 |

## 澄清流程
1. **识别模糊词** - 扫描用户输入中的模糊词
2. **逐个追问** - 一次只问一个问题，≤30 字
3. **更新术语表** - 澄清后立即更新 CONTEXT.md
4. **确认对齐** - 向用户复述理解，等待确认

## CONTEXT.md 格式
```markdown
# {项目} 领域术语表
## {术语}
**标准名**：{精确术语}
**定义**：{一句话清晰说明}
**不是**：{常见误用}
**关联**：{相关术语}
```

## 退出条件（全部满足）
- [ ] 所有模糊术语在 CONTEXT.md 中有标准定义
- [ ] 用户确认 "没问题了"
- [ ] 连续 ≥10 个问题未发现新模糊

## 正确示例
输入: "实现账号删除功能"
输出:
```
[GRILL-OUTPUT]
aligned: false
terms: []
context: 需要澄清"账号"和"删除"的具体含义
next_skill: grill

问题: 你说的"账号"是指 Customer（客户）还是 User（用户）？
选项: A/Customer B/User C/Admin D/Staff
```

## 错误示例（禁止）
- 输出: 不识别模糊词直接派发下游 ❌
- 输出: 一次问多个问题 ❌
- 输出: 不更新 CONTEXT.md ❌

## 自检（输出前执行）
- [ ] 识别了所有模糊词吗？
- [ ] 问题是开放式的吗（或有 ≤3 个选项）？
- [ ] 输出了 GRILL-OUTPUT 块吗？
- [ ] 已阅读 RULES.md 并遵循所有规则吗？

## [VALIDATION]（输出后立即执行）
```bash
echo '[GRILL-OUTPUT 内容]' | python -c "
import sys, re
content = sys.stdin.read()
assert '[GRILL-OUTPUT]' in content, '缺少 [GRILL-OUTPUT] 标记'
assert 'aligned:' in content, '缺少 aligned 字段'
assert 'terms:' in content, '缺少 terms 字段'
assert 'next_skill:' in content, '缺少 next_skill 字段'
print('✅ GRILL-OUTPUT 格式校验通过')
```
```
若校验失败：
1. 向用户报告："输出格式错误，请重试或降级为手动模式。"
2. 输出 `[ACTION: RETRY]`

## 容错与降级指令
- [ ] **如果**无法识别模糊词，**那么**设置 `aligned: false`，并在 `terms` 中说明原因
- [ ] **如果**无法生成 GRILL-OUTPUT 块，**那么**直接输出 `[ACTION: RETRY]` 并告知用户"生成输出块失败，请重试"
- [ ] **如果**连续 2 次失败，**那么**输出 `[ACTION: ESCALATE]` 并结束任务，等待用户介入
