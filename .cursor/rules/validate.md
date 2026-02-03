# Validate: 运行项目验证

## 目标

对项目运行全面的验证检查，包括 linting、类型检查、测试和构建。

## 何时使用

- 完成功能实现后
- 准备提交代码前
- 想确保代码质量时
- CI/CD 管道之前的本地验证

## 验证流程

按顺序执行以下命令并报告结果：

### 1. Linting（代码检查）

```bash
# Python (ruff):
cd backend && uv run ruff check .

# JavaScript/TypeScript (eslint):
cd frontend && npm run lint
```

**期望**：无 linting 错误

### 2. 类型检查（如适用）

```bash
# Python (mypy):
cd backend && uv run mypy app/

# TypeScript:
cd frontend && npm run typecheck
```

**期望**：无类型错误

### 3. 单元测试

```bash
# Python (pytest):
cd backend && uv run pytest -v

# JavaScript (vitest/jest):
cd frontend && npm test
```

**期望**：所有测试通过

### 4. 测试覆盖率

```bash
# Python:
cd backend && uv run pytest --cov=app --cov-report=term-missing

# JavaScript:
cd frontend && npm run test:coverage
```

**期望**：覆盖率达到项目阈值

### 5. 构建

```bash
cd frontend && npm run build
```

**期望**：构建成功完成

## 摘要报告

所有验证完成后，提供包含以下内容的摘要报告：

- Linting 状态
- 类型检查状态（如适用）
- 测试通过/失败数
- 覆盖率百分比
- 构建状态
- 遇到的任何错误或警告
- 整体健康评估（通过/失败）

**使用章节和状态指示器清晰地格式化报告**

## 报告格式示例

```
═══════════════════════════════════════
      项目验证报告
═══════════════════════════════════════

✅ Linting: 通过
   - Backend: 0 errors, 0 warnings
   - Frontend: 0 errors, 0 warnings

✅ 类型检查: 通过
   - Backend: 无类型错误
   - Frontend: 无类型错误

✅ 单元测试: 通过
   - Backend: 45/45 tests passed
   - Frontend: 32/32 tests passed

✅ 测试覆盖率: 通过
   - Backend: 87% (目标: 80%)
   - Frontend: 91% (目标: 80%)

✅ 构建: 通过
   - Frontend build: 成功

═══════════════════════════════════════
   整体状态: ✅ 通过
═══════════════════════════════════════
```

## 自定义验证命令

根据你的项目需求，在 `CURSOR.md` 文件中自定义验证命令。

## 示例对话

**用户**："请帮我验证当前的实现"

**AI**：
- 运行 linting 检查
- 运行类型检查
- 运行单元测试
- 检查测试覆盖率
- 尝试构建项目
- 提供格式化的验证报告
