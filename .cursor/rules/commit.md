# Commit: 创建 Git 提交

## 目标

为所有未提交的更改创建一个规范的原子提交，包含适当的提交信息和标签。

## 何时使用

- 完成一个功能或修复后
- 所有验证测试都通过
- 代码审查完成（如有）
- 准备推送到远程仓库前

## 提交流程

### 1. 检查当前状态

运行以下命令查看未提交的更改：

```bash
git status
git diff HEAD
git status --porcelain
```

### 2. 添加文件

添加未追踪和已更改的文件：

```bash
git add .
# 或者选择性添加
git add path/to/file1 path/to/file2
```

### 3. 创建提交信息

使用以下格式创建原子提交信息：

```
<type>: <简短描述>

<详细描述（可选）>
```

#### 提交类型标签

- `feat`: 新功能
- `fix`: Bug 修复
- `docs`: 仅文档更改
- `style`: 不影响代码含义的更改（空格、格式化等）
- `refactor`: 既不修复 bug 也不添加功能的代码重构
- `perf`: 提高性能的代码更改
- `test`: 添加或修正测试
- `chore`: 构建过程或辅助工具的更改
- `ci`: CI 配置文件和脚本的更改

#### 示例提交信息

```
feat: add user authentication with JWT

Implemented JWT-based authentication system including:
- User registration and login endpoints
- Token generation and validation
- Protected route middleware
- Refresh token support
```

```
fix: resolve race condition in cache update

Fixed a race condition that occurred when multiple requests
tried to update the cache simultaneously by adding proper
locking mechanism.
```

```
docs: update API documentation for v2 endpoints

Added comprehensive documentation for new v2 API endpoints
including request/response examples and error codes.
```

### 4. 执行提交

```bash
git commit -m "type: description"
```

或使用多行提交信息：

```bash
git commit -m "$(cat <<'EOF'
type: short description

Detailed description here.
Can span multiple lines.
EOF
)"
```

### 5. 验证提交

```bash
git log -1
git show HEAD
```

## 提交最佳实践

1. **原子性**：每个提交应该是一个逻辑单元
2. **完整性**：提交应该包含完成某个功能或修复所需的所有更改
3. **可测试**：每个提交都应该是可测试和可构建的
4. **清晰描述**：提交信息应该清楚地说明"为什么"而不仅仅是"什么"
5. **适当粒度**：不要太大（混合多个功能）也不要太小（不完整的更改）

## 要避免的情况

- ❌ 提交包含调试代码或临时更改
- ❌ 提交损坏的或未完成的代码
- ❌ 提交包含敏感信息（密钥、密码等）
- ❌ 模糊的提交信息如 "fix stuff" 或 "update"
- ❌ 混合不相关的更改在同一个提交中

## 输出报告

提交完成后，报告：

```
═══════════════════════════════════════
      提交完成
═══════════════════════════════════════

提交哈希: abc123def456
提交类型: feat
提交信息: add user authentication with JWT

文件更改:
  - backend/app/api/auth.py (新增)
  - backend/app/services/auth_service.py (新增)
  - backend/app/models/user.py (修改)
  - tests/test_auth.py (新增)

统计:
  - 4 个文件更改
  - 287 行新增
  - 12 行删除

═══════════════════════════════════════
```

## 推送到远程（可选）

如果需要推送到远程仓库：

```bash
git push origin <branch-name>
```

## 示例对话

**用户**："请帮我提交当前的更改"

**AI**：
- 运行 `git status` 和 `git diff` 检查更改
- 分析更改的性质（新功能、修复、重构等）
- 生成适当的提交信息和标签
- 添加文件并创建提交
- 验证提交成功
- 提供提交报告
