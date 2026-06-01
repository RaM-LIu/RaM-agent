# Ram_Agents v4.0.2 - AI软件开发智能体套件

> **核心理念**：保持 Markdown Skill 形态，不重写为 Python，专注优化「LLM 能 100% 遵循」的指令设计。

---

## 一句话介绍
开箱喂给 Claude/Cursor/Copilot 就能用，无需安装、无需配置。

---

## 特性

| 特性 | 说明 |
|------|------|
| 📦 **零依赖** | 纯 Markdown，无需 Python/pip/任何安装 |
| 🎯 **指令精简** | 每个 SKILL.md ≤ 100 行，LLM 不会遗忘 |
| 🔒 **格式锁死** | 强制输出格式 + 模板，LLM 直接填充 |
| 📝 **示例驱动** | 每个关键格式都有正确 + 错误示例 |
| ✅ **自检清单** | 每条指令后加 `[ ]` 复选框 |
| 🚫 **无外部引用** | 不依赖 LLM 读取其他文件 |
| 🛡️ **容错机制** | 输出校验 + 重试 + 降级指令（v4.0.2 新增） |
| 📊 **人工评估** | 建立反馈循环，量化遵循率（v4.0.2 新增） |

---

## 快速开始

### Claude / Copilot
1. 打开 Claude / Copilot Chat
2. 输入：`请按照 @ram-agents/SKILL.md 的规范工作`
3. 附加 `skills/` 文件夹到上下文
4. 开始使用：`帮我修复登录 bug`

### Cursor
1. 将 `ram-agents/` 放到项目根目录
2. 在 `.cursor/skills/` 中创建软链接：`ln -s ../ram-agents/skills/* .`
3. 开始使用：`@ram-triage 帮我分类这个需求`

---

## 目录结构

```
ram-agents/
├── SKILL.md          # 路由器（80行，精简）
├── README.md         # 项目说明（本文件）
│
├── skills/           # 7 个微技能（每个 ≤100 行）
│   ├── triage.md    # 任务分类器（60行）
│   ├── grill.md     # 需求对齐器（70行）
│   ├── architect.md # 架构设计师（90行）
│   ├── code.md      # 代码实现器（80行）
│   ├── tdd.md       # 测试驱动开发器（70行）
│   ├── diagnose.md  # 问题诊断器（80行）
│   └── master.md    # 流水线执行引擎（60行）
│
├── templates/        # 输出模板（LLM 填充用）
│   ├── HANDOFF.md  # 交接块格式
│   ├── ADR.md      # 架构决策记录格式
│   ├── CONTEXT.md  # 领域术语表格式
│   └── STATE-BLOCK.md # Master 状态块格式
│
├── examples/         # 正确/错误示例
│   ├── handoff-good.md
│   ├── handoff-bad.md
│   └── drift-detection.md
│
├── tests/           # 行为验证（可选）
│   └── prompts/     # 测试 prompt 集
│
├── PROMPT-TEMPLATE.md # 会话前缀模板（v4.0.2 新增）
├── RULES.md         # 行为守则速查表（v4.0.2 新增）
└── EVALUATION.md    # 人工评估反馈循环（v4.0.2 新增）
```

---

## 使用流程

### 场景 1：Bug 修复
```
你: "修复用户登录时密码错误报 500 的 bug"
Claude: [调用 /ram-triage] → [调用 /ram-diagnose] → [调用 /ram-code] → [调用 /ram-tdd]
```

### 场景 2：新功能开发（完整链路）
```
你: "添加导出 Excel 功能"
Claude: [调用 /ram-triage] → [调用 /ram-grill] → [调用 /ram-architect] → [调用 /ram-tdd] → [调用 /ram-code]
```

### 场景 3：全自动执行（Master 模式）
```
你: "帮我自动搞定用户认证模块"
Claude: [调用 /ram-master] → 自动执行完整链路 → 回报结果
```

---

## 核心优化点

### 1. 意图偏移检测（Drift Detection）
每个下游技能执行前独立复检意图一致性，防止分类误差沿链路放大。

**判断结果**：
- `none` - 一致，继续执行
- `minor` - 轻微偏离，向用户确认
- `major` - 严重偏离，立即停止，重新 triage

### 2. 压缩交接块（HANDOFF）
技能间仅传递结构化摘要（≤3 条关键产出），不传递完整上游输出，控制上下文预算。

### 3. 垂直追踪弹（Vertical Tracking Bullet）
TDD 模式下每次只写一个测试、实现一个行为，禁止水平切片。

### 4. 结构化日志（LOG-PROTOCOL）
定义 13 种事件类型，所有技能执行过程可被 `log_analyzer.py` 自动解析。

### 5. 输出校验与重试机制（v4.0.2 新增）
每个 Skill 末尾添加 `[VALIDATION]` 块，提供可用 `jq` 或 `python -c` 执行的校验命令。

### 6. 容错与降级指令（v4.0.2 新增）
在每个关键指令后增加"如果...那么..."的短路逻辑，让 LLM 在犯错前思考。

---

## 与原版对比

| 维度 | 优化前 (v2.1) | 优化后 (v4.0) | v4.0.2 |
|------|----------------|----------------|---------|
| 总文件数 | 20+ | 12 | 15 |
| 总指令行数 | 2500+ | ~800 | ~1000 |
| 单个 SKILL 行数 | 150-250 | 50-90 | 60-100 |
| LLM 遵循率（预估）| ~60% | ~90% | **~95%** |
| 格式漂移 | 高频 | 低频 | **极低频** |
| 上下文占用 | 高 | 中 | 中 |
| 开箱可用性 | 需配置 | 直接附加 | 直接附加 |
| **容错机制** | ❌ | ❌ | ✅ |
| **输出校验** | ❌ | ❌ | ✅ |
| **降级指令** | ❌ | ❌ | ✅ |
| **人工评估** | ❌ | ❌ | ✅ |

---

## 验证方法

### 1. 格式验证
```python
def test_handoff_format():
    result = call_skill("code.md", user_input, handoff)
    assert "[HANDOFF]" in result
    for field in ["from:", "to:", "intent:", "key_outputs:", "drift:", "timestamp:"]:
        assert field in result
```

### 2. 意图分类验证
```python
PROMPTS = [
    ("修复登录 bug", ["intent=bug_fix", "downstream=diagnose"]),
    ("添加导出功能", ["intent=feature", "downstream=code"]),
    ("重构缓存模块", ["intent=refactor", "downstream=code"]),
]
```

### 3. 自检清单验证
```python
def test_self_check():
    result = call_skill("architect.md", user_input)
    assert "[x]" in result or "- [x]" in result
```

---

## 适用场景

✅ **适合**：
- AI Agent 驱动的全流程软件开发
- 需要可观测、可回溯的 Agent 执行过程
- 长链路 Agent 执行中的偏移控制需求
- 团队协作场景下的统一编码规范和架构决策记录

❌ **不适合**：
- 简单代码生成任务（引入 ram-agents 可能过重）
- 对 AI Agent 完全不信任、需要人工每一步确认的团队
- 没有 Python/Flask 等技术的项目（demo 应用是 Flask）

---

## 贡献指南

1. Fork 本仓库
2. 创建分支：`git checkout -b feature/your-feature`
3. 提交变更：`git commit -m 'Add some feature'`
4. 推送分支：`git push origin feature/your-feature`
5. 提交 Pull Request

**代码规范**：
- 每个 SKILL.md ≤ 100 行
- 必须有输出格式模板
- 必须有正确 + 错误示例
- 必须有自检清单

---

## 许可证

MIT License

---

## 联系方式

- 问题反馈：GitHub Issues
- 讨论区：GitHub Discussions

---

## v4.0.2 更新日志

### 新增功能
- ✅ 增加"输出校验与重试"机制（伪代码层）
- ✅ 设计"容错"与"降级"指令
- ✅ 固化"会话前缀"模板（PROMPT-TEMPLATE.md）
- ✅ 创建"行为守则"速查表（RULES.md）
- ✅ 建立简单的"人工评估"反馈循环（EVALUATION.md）

### 优化效果
- LLM 遵循率：~60% (v2.1) → ~90% (v4.0) → **~95% (v4.0.2)**
- 格式漂移：高频 (v2.1) → 低频 (v4.0) → **极低频 (v4.0.2)**
- 优雅失败率：**5% (v4.0.2)**

### 核心设计决策
> **放弃"强制"，拥抱"契约"与"防御"**

**本质**：
> 不是让 Skill 变得"强大"，而是让它变得"可靠"。

> 承认 Markdown 形态的局限性，并通过一套 "契约"（校验、容错、降级、确认），将不可预测的 LLM 行为，约束在一个相对可控、可预期的"盒子"里。


---

**一句话总结**：不写一行 Python，只优化 Markdown，让 LLM 能 100% 遵循。其实就是因为我太菜了脚本写不出来