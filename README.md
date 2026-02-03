# Cursor 工作流模板

这是一个为 Cursor AI 助手设计的开发工作流模板项目。它包含了构建全栈应用所需的结构化工作流规则和最佳实践文档。

## 包含内容

- **`.cursor/rules/`** - 规划、执行、验证和工作流自动化的工作流规则
- **`.cursor/reference/`** - 各种技术的最佳实践文档
- **`.cursorrules`** - 项目级 AI 助手指令
- **`CURSOR.md`** - 项目特定指令模板（随着项目构建填充）
- **工作目录**：
  - `.cursor-plans/` - 功能实现计划存储
  - `.cursor-reviews/` - 代码审查报告存储
  - `.cursor-rca/` - Bug 根因分析存储

## 开始使用

### 1. Fork 或克隆这个仓库

```bash
git clone <this-repo>
cd <project-directory>
```

### 2. 定义你的项目

与 AI 助手对话，讨论你想构建什么。讨论需求、功能和技术决策。

### 3. 创建 PRD

与 AI 说："请帮我创建一个 PRD"（AI 会自动阅读 `.cursor/rules/create-prd.md` 并基于你的对话生成产品需求文档）

### 4. 填写 CURSOR.md

与 AI 一起完成 `CURSOR.md` 模板，包含：
- 项目的技术栈
- 项目结构
- 代码规范
- 运行命令

### 5. 添加参考文档

根据需要，在 `.cursor/reference/` 中添加详细的技术指南（例如 API 模式、数据库约定、部署策略）。

保持 `CURSOR.md` 简洁，在需要时指向这些参考文档——这样可以避免过多的上下文，同时在处理特定领域时仍能提供详细指导。

### 6. 开始构建

使用开发工作流（只需用自然语言与 AI 交流）：

#### PIV Loop 工作流

![PIV Loop Diagram](PIVLoopDiagram.png)

**Prime（准备）→ Implement（实现）→ Validate（验证）**

1. **Prime（加载上下文）**
   - 对 AI 说："请帮我加载项目上下文"
   - AI 会分析项目结构、文档和关键文件

2. **Plan Feature（规划功能）**
   - 对 AI 说："请帮我规划 [功能描述] 的实现"
   - AI 会创建全面的实现计划并保存到 `.cursor-plans/`

3. **Execute（执行）**
   - 对 AI 说："请按照计划 [计划文件路径] 执行实现"
   - AI 会逐步完成实现任务

4. **Validate（验证）**
   - 对 AI 说："请帮我验证当前的实现"
   - AI 会运行测试、linting 和质量检查

## 使用方式

### 自然语言交互

你不需要记住命令或规则文件名。只需用自然语言告诉 AI 你想做什么：

- "帮我加载项目上下文"
- "规划用户认证功能的实现"
- "按照计划执行实现"
- "审查我的代码更改"
- "验证所有测试"
- "创建一个提交"

AI 会自动找到并遵循相应的规则文件。

### 可用的工作流

所有工作流规则都在 `.cursor/rules/` 目录下：

| 规则文件 | 用途 |
|---------|------|
| `prime.md` | 加载项目上下文和代码库理解 |
| `plan-feature.md` | 创建全面的功能实现计划 |
| `execute.md` | 逐步执行实现计划 |
| `validate.md` | 运行完整验证：测试、linting、覆盖率、构建 |
| `code-review.md` | 对更改文件进行技术代码审查 |
| `commit.md` | 创建规范的原子提交 |
| `create-prd.md` | 从对话生成产品需求文档 |
| `bug-fix-rca.md` | 为 issue 创建根因分析文档 |
| `implement-fix.md` | 基于 RCA 实施 bug 修复 |

### 最佳实践参考

在 `.cursor/reference/` 目录下有各种技术栈的最佳实践：

- `fastapi-best-practices.md` - FastAPI 开发规范
- `react-frontend-best-practices.md` - React 前端开发规范
- `sqlite-best-practices.md` - SQLite 数据库规范
- `testing-and-logging.md` - 测试和日志规范
- `deployment-best-practices.md` - 部署最佳实践

当开发特定技术的功能时，告诉 AI 参考这些文档，或者 AI 会自动使用它们。

## 项目结构

```
project/
├── .cursor/
│   ├── rules/              # 工作流规则
│   │   ├── prime.md
│   │   ├── plan-feature.md
│   │   ├── execute.md
│   │   ├── validate.md
│   │   ├── code-review.md
│   │   ├── commit.md
│   │   ├── create-prd.md
│   │   ├── bug-fix-rca.md
│   │   └── implement-fix.md
│   └── reference/          # 技术最佳实践
│       ├── fastapi-best-practices.md
│       ├── react-frontend-best-practices.md
│       ├── sqlite-best-practices.md
│       ├── testing-and-logging.md
│       └── deployment-best-practices.md
├── .cursor-plans/          # 功能实现计划
├── .cursor-reviews/        # 代码审查报告
├── .cursor-rca/           # Bug 根因分析
├── .cursorrules           # 项目级规则
├── CURSOR.md              # 项目特定指令
├── PRD.md                 # 产品需求文档（生成后）
└── README.md              # 本文件
```

## 自定义项目

### 填写 CURSOR.md

`CURSOR.md` 是你项目的核心指令文件。填写：

- **项目名称和描述**
- **技术栈**（后端、前端、测试、其他）
- **项目结构**（目录布局）
- **命令**（安装、运行、测试、构建）
- **代码规范**（后端、前端、API 设计）
- **日志策略**
- **数据库信息**
- **测试策略**

### 添加自定义规则

在 `.cursor/rules/` 中添加你自己的工作流规则文件。使用 markdown 格式编写清晰的指令。

### 添加参考文档

在 `.cursor/reference/` 中添加技术特定的最佳实践文档。

## 工作流示例

### 开发新功能的完整流程

```
用户: "我想添加用户认证功能"

AI: [讨论需求、技术方案...]

用户: "听起来不错，让我们开始吧"

AI: "好的，让我先加载项目上下文"
    [自动执行 prime 流程]
    [提供项目总结]

用户: "现在规划用户认证的实现"

AI: [自动执行 plan-feature 流程]
    [创建 .cursor-plans/add-user-authentication.md]
    [提供计划摘要]

用户: "按照这个计划执行"

AI: [自动执行 execute 流程]
    [逐步实现所有任务]
    [添加测试]
    [运行验证]
    [提供完成报告]

用户: "审查一下代码"

AI: [自动执行 code-review 流程]
    [检查所有更改]
    [生成审查报告]

用户: "没问题的话就提交吧"

AI: [自动执行 commit 流程]
    [创建规范的提交]
    [提供提交报告]
```

## 提示

- **自然交流**：用自然语言与 AI 交流，无需记住命令
- **自动选择**：AI 会根据上下文自动选择合适的工作流
- **灵活应用**：所有规则都是指导性的，AI 会灵活应用
- **随时询问**：可以随时要求 AI 解释正在做什么或为什么
- **渐进式开发**：使用 PIV Loop 进行结构化的渐进式开发

## 与 Claude Code 的区别

如果你熟悉原始的 Claude Code Workshop 模板：

- **命令 → 规则**：斜杠命令（如 `/prime`）现在是规则文件（如 `.cursor/rules/prime.md`）
- **自然语言**：不需要记住命令，用自然语言描述你的需求
- **自动映射**：AI 会自动将你的请求映射到相应的规则
- **相同理念**：保持了 PIV Loop 和结构化工作流的核心理念
- **更灵活**：Cursor 的方式更灵活，更接近自然对话

## 贡献

欢迎贡献新的工作流规则或最佳实践文档！

## 许可证

MIT License - 自由使用、修改和分发。

## 支持

如果遇到问题或有建议，请创建 issue。

---

**开始构建你的项目吧！** 🚀

与 AI 助手对话，让它帮你从零开始构建应用。
