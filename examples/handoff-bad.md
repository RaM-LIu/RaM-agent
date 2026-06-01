# HANDOFF 错误示例（禁止）

## 错误 1：格式错误（使用自然语言）
```
❌ 错误输出：
triage 完成，派发到 diagnose。意图是 bug_fix，置信度 0.92。
```

**问题**：
- ❌ 没有 `[HANDOFF]` 标记
- ❌ 没有结构化格式
- ❌ 下游技能无法解析

**正确做法**：
```
✅ 正确输出：
[HANDOFF]
from: triage
to: diagnose
intent: bug_fix
key_outputs:
  - 用户登录500错误
risks: []
drift: none
timestamp: 2026-06-01T10:30:00Z
```

---

## 错误 2：字段缺失
```
[HANDOFF]
from: triage
to: diagnose
intent: bug_fix
```
❌ **问题**：缺少 `key_outputs`、`risks`、`drift`、`timestamp` 必填字段

---

## 错误 3：key_outputs 超过 3 条
```
[HANDOFF]
from: grill
to: architect
intent: feature
key_outputs:
  - 已澄清"账号"=User
  - 已澄清"删除"=软删除
  - 已澄清"权限"=Role
  - 已澄清"通知"=邮件
  - 已澄清"导出"=Excel
risks: []
drift: none
timestamp: 2026-06-01T10:30:00Z
```
❌ **问题**：`key_outputs` 有 5 条（最多 3 条）

---

## 错误 4：key_outputs 单条超过 20 字
```
[HANDOFF]
from: triage
to: diagnose
intent: bug_fix
key_outputs:
  - 用户登录时输入错误密码会导致服务器返回500错误，需要检查数据库连接池配置
risks: []
drift: none
timestamp: 2026-06-01T10:30:00Z
```
❌ **问题**：第1条 key_outputs 有 52 个字（最多 20 字）

---

## 错误 5：drift 值错误
```
[HANDOFF]
from: code
to: tdd
intent: feature
key_outputs:
  - 实现完成
risks: []
drift: 0.75
timestamp: 2026-06-01T10:30:00Z
```
❌ **问题**：`drift` 只能是 `none` / `minor` / `major`，不能是数值

---

## 错误 6：timestamp 格式错误
```
[HANDOFF]
from: tdd
to: code
intent: feature
key_outputs:
  - 测试通过
risks: []
drift: none
timestamp: 2026/06/01 10:30:00
```
❌ **问题**：`timestamp` 必须是 ISO 8601 格式（`YYYY-MM-DDTHH:MM:SSZ`）

---

## 错误 7：使用中文冒号
```
[HANDOFF]
from：triage  ❌ 用了中文冒号
to：diagnose
intent：bug_fix
```
❌ **问题**：必须使用英文冒号 `:`

---

## LLM 避免错误指南

1. **使用模板**：始终从 `templates/HANDOFF.md` 复制模板
2. **不要自由发挥**：不要试图"简化"格式或用自然语言描述
3. **字段检查**：输出前逐项检查必填字段
4. **字数检查**：key_outputs 每条 ≤20 字，总数 ≤3 条
5. **值检查**：drift 只能是 `none` / `minor` / `major`
