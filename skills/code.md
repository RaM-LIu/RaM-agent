# /ram-code - 代码实现器（v4.0.2）

## ⚠️ 必须先读 RULES.md
在执行任何操作前，**必须**先阅读 `RULES.md`（核心行为守则）。
违反任意一条，立即输出 `[ACTION: ESCALATE]` 并等待用户介入。

## 职责（1 句话）
消费 architect 输出的 JSON，产出可工作代码（不做设计）。

## 输入格式
architect 输出的 JSON + 现有代码库（可选）

## 输出格式（必须严格遵守）
```
[CODE-OUTPUT]
files_created:
  - path: {绝对路径}
    action: created
  - path: {绝对路径}
    action: modified
    diff: |
      - 旧行
      + 新行
tests_passed: {true|false}
risks:
  - {风险描述}
```

## 实现原则（强制）
1. **接口优先** - 先定义 ABC + `@abstractmethod`，再写实现
2. **惰性导入** - 在函数内部 import，不在模块顶层
3. **结果对象** - 返回带 error 字段的 dataclass，永不返回 None
4. **配置驱动** - 行为通过配置文件控制并提供默认值

## 代码模板（触发词 → 生成骨架）
| 模板 | 触发词 | 输出 |
|------|--------|------|
| fastapi-route-crud | "创建 REST CRUD" | list/create/get/update/delete 路由 |
| pytest-testcase | "加测试" | fixture + parametrize + 异步支持 |
| django-model | "创建 Model" | Model + Manager + Meta |
| sqlalchemy-repo | "加 Repository" | 异步 CRUD 仓库模式 |
| py-cli | "创建 CLI" | argparse + 命令 + main |

## 正确示例
输入: architect 输出 JSON（含 AuthService 接口）
输出:
```
[CODE-OUTPUT]
files_created:
  - path: /project/services/auth_service.py
    action: created
tests_passed: false
risks:
  - 需要补充输入验证
```

## 错误示例（禁止）
- 输出: 不输出 CODE-OUTPUT 块 ❌
- 输出: 使用相对路径 ❌
- 输出: 顶层 import（非惰性） ❌

## 自检（输出前执行）
- [ ] 输出了 CODE-OUTPUT 块吗？
- [ ] 使用了绝对路径吗（非相对）？
- [ ] 遵循了接口优先原则吗？
- [ ] 函数有 4 行注释头吗（FILE/FUNC/DESC/SIDE）？
- [ ] 已阅读 RULES.md 并遵循所有规则吗？

## [VALIDATION]（输出后立即执行）
```bash
echo '[CODE-OUTPUT 内容]' | python -c "
import sys, re
content = sys.stdin.read()
assert '[CODE-OUTPUT]' in content, '缺少 [CODE-OUTPUT] 标记'
assert 'files_created:' in content, '缺少 files_created 字段'
assert 'tests_passed:' in content, '缺少 tests_passed 字段'
assert 'risks:' in content, '缺少 risks 字段'
print('✅ CODE-OUTPUT 格式校验通过')
```
```
若校验失败：
1. 向用户报告："输出格式错误，请重试或降级为手动模式。"
2. 输出 `[ACTION: RETRY]`

## 容错与降级指令
- [ ] **如果**无法生成 CODE-OUTPUT 块，**那么**直接输出 `[ACTION: RETRY]` 并告知用户"生成输出块失败，请重试"
- [ ] **如果**校验失败，**那么**输出 `[ACTION: RETRY]` 并告知用户"输出格式错误，请重试"
- [ ] **如果**连续 2 次失败，**那么**输出 `[ACTION: ESCALATE]` 并结束任务，等待用户介入
