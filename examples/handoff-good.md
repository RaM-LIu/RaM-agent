# HANDOFF 正确示例

## 示例 1：标准交接（triage → diagnose）
```
[HANDOFF]
from: triage
to: diagnose
intent: bug_fix
key_outputs:
  - 用户登录500错误
  - 复现: 密码错误时触发
  - 日志: 指向 auth.py:42
risks:
  - 可能涉及数据库连接池
drift: none
timestamp: 2026-06-01T10:30:00Z
```

**解析**：
- ✅ 格式完全正确（YAML 风格）
- ✅ 字段完整（from/to/intent/key_outputs/risks/drift/timestamp）
- ✅ key_outputs 3条，每条 ≤20 字
- ✅ risks 1条（≤2条）
- ✅ drift 值为 "none"（三选一）
- ✅ timestamp 是 ISO 8601 格式

---

## 示例 2：轻微偏移（grill → architect）
```
[HANDOFF]
from: grill
to: architect
intent: feature
key_outputs:
  - 已澄清"导出"=Excel
  - 用户需要定时导出
  - 优先级: MoSCoW Must
risks:
  - 定时任务可能需要消息队列
drift: minor
timestamp: 2026-06-01T10:45:00Z
```

**解析**：
- ✅ drift = "minor"（用户新增了"定时"需求，但仍在 feature 范围内）
- ✅ key_outputs 包含澄清后的精确术语

---

## 示例 3：严重偏移（需要重新 triage）
```
[HANDOFF]
from: code
to: architect
intent: feature
key_outputs:
  - 开始重构缓存模块
  - 发现架构问题
risks:
  - 原始意图是加功能，现在变成重构
drift: major
timestamp: 2026-06-01T11:00:00Z
```

**解析**：
- ✅ drift = "major"（意图从 feature 变成 refactor）
- ✅ 下游技能看到 drift=major 后，会触发重新 triage

---

## 示例 4：无风险项（可选字段省略）
```
[HANDOFF]
from: tdd
to: code
intent: feature
key_outputs:
  - 所有测试通过
  - 覆盖率: 92%
risks: []
drift: none
timestamp: 2026-06-01T11:15:00Z
```

**解析**：
- ✅ risks 可以为空数组 `[]`
- ✅ 仍然保留 `risks:` 字段（不能省略）

---

## LLM 填充指南

1. **复制模板**：从 `templates/HANDOFF.md` 复制模板
2. **逐项替换**：只替换 `{}` 中的内容，保留格式
3. **检查字数**：每条 key_outputs ≤20 字（中文约 10 个汉字）
4. **检查 drift**：只能是 `none` / `minor` / `major`
5. **输出前自检**：
   - [ ] 有 `[HANDOFF]` 标记吗？
   - [ ] 所有必填字段都在吗？
   - [ ] key_outputs ≤3 条吗？
   - [ ] risks ≤2 条吗？
