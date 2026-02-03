# .cursor 目录说明

这个目录包含了 Cursor AI 助手的工作流规则和参考文档。

## 目录结构

```
.cursor/
├── rules/              # 工作流规则文件
│   ├── prime.md       # 加载项目上下文
│   ├── plan-feature.md # 创建功能实现计划
│   ├── execute.md     # 执行实现计划
│   ├── validate.md    # 运行验证测试
│   ├── code-review.md # 代码审查
│   ├── commit.md      # 创建 Git 提交
│   ├── create-prd.md  # 创建产品需求文档
│   ├── bug-fix-rca.md # Bug 根因分析
│   └── implement-fix.md # 实施 Bug 修复
├── reference/          # 技术最佳实践文档
│   ├── fastapi-best-practices.md
│   ├── react-frontend-best-practices.md
│   ├── sqlite-best-practices.md
│   ├── testing-and-logging.md
│   └── deployment-best-practices.md
└── README.md          # 本文件
```

## 规则文件（rules/）

规则文件定义了 AI 助手的工作流程。每个规则文件包含：

- **目标**：规则的目的
- **何时使用**：什么情况下使用这个规则
- **执行流程**：详细的步骤说明
- **输出格式**：期望的输出
- **示例对话**：如何触发这个规则

### 使用方式

你不需要直接读取这些规则文件。只需用自然语言告诉 AI 你想做什么，AI 会自动找到并遵循相应的规则。

**示例：**

```
用户: "请帮我加载项目上下文"
→ AI 自动读取并遵循 rules/prime.md

用户: "规划用户认证功能的实现"
→ AI 自动读取并遵循 rules/plan-feature.md

用户: "审查我的代码"
→ AI 自动读取并遵循 rules/code-review.md
```

### 自定义规则

你可以：

1. **修改现有规则**：根据你的项目需求调整规则文件
2. **添加新规则**：创建新的 `.md` 文件定义自定义工作流
3. **移除规则**：删除不需要的规则文件

规则文件使用 Markdown 格式，结构清晰易读。

## 参考文档（reference/）

参考文档包含各种技术栈的最佳实践和开发规范。

### 现有参考文档

- **fastapi-best-practices.md** - FastAPI 后端开发规范
- **react-frontend-best-practices.md** - React 前端开发规范
- **sqlite-best-practices.md** - SQLite 数据库使用规范
- **testing-and-logging.md** - 测试和日志记录最佳实践
- **deployment-best-practices.md** - 部署和运维指南

### 使用方式

当你开发特定技术的功能时：

1. **自动引用**：AI 会在需要时自动参考这些文档
2. **显式引用**：你可以说"参考 FastAPI 最佳实践来实现这个功能"
3. **学习参考**：你也可以直接阅读这些文档学习最佳实践

### 添加参考文档

随着项目发展，你可以添加更多参考文档：

```bash
# 创建新的参考文档
touch .cursor/reference/your-topic-best-practices.md
```

**建议的参考文档主题：**

- API 设计模式
- 数据库架构约定
- 安全最佳实践
- 性能优化指南
- 错误处理模式
- 部署流程
- 监控和日志
- 代码审查清单

### 参考文档模板

```markdown
# [技术/主题] 最佳实践

## 概述

[简要说明这个技术/主题的作用和重要性]

## 核心原则

1. 原则 1
2. 原则 2
3. 原则 3

## 项目约定

### 约定 1
[详细说明]

### 约定 2
[详细说明]

## 代码示例

### 示例 1
```语言
// 好的示例
```

```语言
// 不好的示例
```

## 常见陷阱

1. 陷阱 1 - 如何避免
2. 陷阱 2 - 如何避免

## 相关资源

- [官方文档](url)
- [教程](url)
```

## 文件命名约定

### 规则文件
- 使用小写字母和连字符
- 动词短语形式
- 例如：`plan-feature.md`, `code-review.md`

### 参考文档
- 使用小写字母和连字符
- 技术名称 + "best-practices"
- 例如：`fastapi-best-practices.md`, `react-frontend-best-practices.md`

## 维护建议

### 定期更新
- 当项目约定变化时更新规则
- 当发现新的最佳实践时更新参考文档
- 当工作流需要改进时调整规则

### 保持简洁
- 规则文件：专注于"如何做"
- 参考文档：专注于"为什么"和"最佳实践"
- 避免重复：在 `CURSOR.md` 中指向这些文档

### 版本控制
- 所有规则和参考文档都应该提交到 Git
- 重大更改时在提交信息中说明
- 考虑为规则文件添加版本号或日期

## 与 CURSOR.md 的关系

```
CURSOR.md          - 项目特定的简洁配置（技术栈、结构、命令）
  ↓ 指向
.cursor/rules/     - 工作流规则（如何执行任务）
  ↓ 引用
.cursor/reference/ - 技术最佳实践（详细指南）
```

**原则**：
- `CURSOR.md` 保持简洁，只包含项目核心信息
- 详细的工作流放在 `rules/`
- 技术细节放在 `reference/`

这种分层结构避免了上下文过载，同时保持了完整的指导。

## 示例工作流

### 开发新功能的完整流程

```
1. 用户: "添加用户认证功能"
   → AI 使用 rules/plan-feature.md
   → AI 参考 reference/fastapi-best-practices.md（如果是后端）
   → AI 生成计划到 .cursor-plans/

2. 用户: "执行这个计划"
   → AI 使用 rules/execute.md
   → AI 按计划逐步实现

3. 用户: "验证实现"
   → AI 使用 rules/validate.md
   → AI 运行测试和检查

4. 用户: "审查代码"
   → AI 使用 rules/code-review.md
   → AI 生成报告到 .cursor-reviews/

5. 用户: "提交代码"
   → AI 使用 rules/commit.md
   → AI 创建规范的提交
```

## 获取帮助

如果你不确定如何使用这些规则和参考文档：

1. **阅读规则文件**：它们写得很清楚，易于理解
2. **查看示例对话**：每个规则文件都有示例
3. **直接问 AI**："这个规则是用来做什么的？"
4. **查看 README.md**：项目根目录的 README 有完整指南

## 贡献

如果你创建了有用的规则或参考文档，欢迎分享！

---

**享受结构化的开发工作流！** 🚀
