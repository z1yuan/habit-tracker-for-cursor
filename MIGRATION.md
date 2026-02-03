# 从 Claude Code 迁移到 Cursor

本文档说明此项目已从 Claude Code Workshop 模板迁移到 Cursor 工作流模板。

## 主要变化

### 目录结构变化

| 旧路径（Claude Code） | 新路径（Cursor） | 说明 |
|---------------------|-----------------|------|
| `.claude/commands/` | `.cursor/rules/` | 命令转换为规则 |
| `.claude/reference/` | `.cursor/reference/` | 参考文档移动 |
| `CLAUDE.md` | `CURSOR.md` | 项目配置文件重命名 |
| `.agents/plans/` | `.cursor-plans/` | 实现计划目录 |
| `.agents/code-reviews/` | `.cursor-reviews/` | 代码审查目录 |
| 无 | `.cursor-rca/` | RCA 文档目录 |

### 使用方式变化

#### Claude Code（旧）
```
用户: "/prime"                    # 使用斜杠命令
用户: "/core_piv_loop:plan-feature 添加用户认证"
用户: "/core_piv_loop:execute .agents/plans/xxx.md"
```

#### Cursor（新）
```
用户: "请帮我加载项目上下文"      # 使用自然语言
用户: "请帮我规划用户认证功能的实现"
用户: "请按照计划执行实现"
```

## 核心理念保持不变

### PIV Loop 工作流

工作流的核心理念保持不变：

1. **Prime（准备）** - 加载项目上下文
2. **Implement（实现）** - 规划和执行
3. **Validate（验证）** - 测试和审查

### 规则映射

| Claude Code 命令 | Cursor 规则文件 | 触发方式 |
|-----------------|----------------|---------|
| `/core_piv_loop:prime` | `.cursor/rules/prime.md` | "加载项目上下文" |
| `/core_piv_loop:plan-feature` | `.cursor/rules/plan-feature.md` | "规划功能实现" |
| `/core_piv_loop:execute` | `.cursor/rules/execute.md` | "执行实现计划" |
| `/validation:validate` | `.cursor/rules/validate.md` | "验证实现" |
| `/validation:code-review` | `.cursor/rules/code-review.md` | "代码审查" |
| `/commit` | `.cursor/rules/commit.md` | "创建提交" |
| `/create-prd` | `.cursor/rules/create-prd.md` | "创建 PRD" |
| `/github_bug_fix:rca` | `.cursor/rules/bug-fix-rca.md` | "创建 RCA" |
| `/github_bug_fix:implement-fix` | `.cursor/rules/implement-fix.md` | "实施修复" |

## 优势

### Cursor 版本的优势

1. **自然语言交互** - 无需记忆斜杠命令
2. **更灵活** - AI 可以根据上下文自动选择规则
3. **更直观** - 像与人对话一样使用
4. **保持结构** - 仍然有清晰的工作流结构
5. **易于扩展** - 添加新规则只需创建 markdown 文件

### 保留的优势

1. **结构化工作流** - PIV Loop 理念保持
2. **最佳实践** - 所有参考文档保留
3. **系统化方法** - 规划-执行-验证流程
4. **文档驱动** - 所有内容都有文档支持

## 迁移步骤

如果你有基于旧模板的项目，迁移步骤：

### 1. 备份原项目
```bash
cp -r .claude .claude.backup
```

### 2. 创建新目录结构
```bash
mkdir -p .cursor/rules .cursor/reference
mkdir -p .cursor-plans .cursor-reviews .cursor-rca
```

### 3. 移动文件
```bash
# 移动参考文档
cp -r .claude/reference/* .cursor/reference/

# 移动计划文件（如果有）
if [ -d ".agents/plans" ]; then
  cp -r .agents/plans/* .cursor-plans/
fi

# 移动审查文件（如果有）
if [ -d ".agents/code-reviews" ]; then
  cp -r .agents/code-reviews/* .cursor-reviews/
fi
```

### 4. 重命名配置文件
```bash
mv CLAUDE.md CURSOR.md
```

### 5. 复制规则文件

从本模板复制所有 `.cursor/rules/*.md` 文件到你的项目。

### 6. 更新 .gitignore

添加：
```
# Cursor 工作目录
.cursor-plans/
.cursor-reviews/
.cursor-rca/
```

### 7. 测试工作流

与 AI 测试新的工作流：
```
"请帮我加载项目上下文"
```

## 保留旧文件？

你可以选择：

### 选项 1: 删除旧文件（推荐）
```bash
rm -rf .claude
rm -rf .agents
```

### 选项 2: 保留作为参考
```bash
# 重命名为隐藏备份
mv .claude .claude.backup
mv .agents .agents.backup

# 添加到 .gitignore
echo ".claude.backup/" >> .gitignore
echo ".agents.backup/" >> .gitignore
```

## 常见问题

### Q: 我能继续使用旧的 Claude Code 版本吗？

A: 可以，但 Cursor 版本提供了更自然的交互方式。如果你更喜欢斜杠命令，可以继续使用旧版本。

### Q: 所有功能都保留了吗？

A: 是的，所有核心功能都已转换并增强。工作流规则甚至更详细。

### Q: 我需要重新学习吗？

A: 不需要。如果你理解 PIV Loop，你就理解 Cursor 版本。只是交互方式更自然了。

### Q: 我的旧计划文件还能用吗？

A: 可以。旧的计划文件可以直接移动到 `.cursor-plans/`，格式是兼容的。

### Q: 规则文件可以自定义吗？

A: 当然！`.cursor/rules/` 中的所有文件都可以根据你的需求修改或扩展。

## 获取帮助

如果迁移过程中遇到问题：

1. 查看 `README.md` 了解完整使用指南
2. 查看 `.cursor/rules/` 中的规则文件
3. 直接问 AI："如何使用 [功能]？"

## 反馈

如果你有改进建议或发现问题，欢迎创建 issue。

---

**迁移愉快！** 🎉
