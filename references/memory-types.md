# Claude Code 项目内存类型详解

## 官方推荐的4层内存架构

> 基于 [Claude Code 官方文档](https://code.claude.com/docs/zh-CN/memory)

### 1. 企业策略（Enterprise Policy）

**位置**：
- macOS: `/Library/Application Support/ClaudeCode/CLAUDE.md`
- Linux: `/etc/claude-code/CLAUDE.md`
- Windows: `C:\Program Files\ClaudeCode\CLAUDE.md`

**用途**：由 IT/DevOps 管理的组织范围内的说明

**适用场景**：
- 公司编码标准
- 安全策略
- 合规要求

**共享对象**：组织中的所有用户

**部署方式**：
通过 MDM、组策略、Ansible 等配置管理系统分发

---

### 2. 项目内存（Project Memory）

**位置**：`./CLAUDE.md` 或 `./.claude/CLAUDE.md`

**用途**：项目的团队共享说明

**适用场景**：
- 项目架构说明
- 编码规范（项目特定）
- 常见工作流

**共享对象**：通过源代码控制的团队成员

**加载方式**：
- **递归查找**：从当前工作目录向上递归到根目录（但不包括）
- **子树加载**：当前工作目录下的子树中嵌套的 CLAUDE.md 仅在读取这些子树中的文件时才包含

**最佳实践**：
- 使用 `.claude/CLAUDE.md` 而非根目录的 `CLAUDE.md`
- 保持精简（< 500 行）
- 专注于项目特定的知识

---

### 3. 项目规则（Project Rules）

**位置**：`./.claude/rules/*.md`

**用途**：模块化、特定主题的项目说明

**适用场景**：
- 特定于语言的指南
- 测试约定
- API 标准
- 安全要求

**共享对象**：通过源代码控制的团队成员

**优势**：
- **模块化**：每个文件聚焦单一主题
- **可维护性**：更新一个规则不影响其他
- **特定路径**：可以使用 `paths` 字段限定到特定文件
- **递归发现**：支持子目录组织

**基本结构**：
```
your-project/
├── .claude/
│   ├── CLAUDE.md           # 主项目指南
│   └── rules/
│       ├── code-style.md   # 编码规范
│       ├── testing.md      # 测试约定
│       └── security.md     # 安全要求
```

**高级功能**：

#### A. 特定路径规则（YAML front matter）

```markdown
---
paths: src/api/**/*.ts
---

# API Development Rules

- All API endpoints must include input validation
- Use the standard error response format
```

**Glob 模式支持**：
| 模式 | 匹配 |
|------|------|
| `**/*.ts` | 任何目录中的所有 TypeScript 文件 |
| `src/**/*` | `src/` 目录下的所有文件 |
| `*.md` | 项目根目录中的 Markdown 文件 |
| `src/components/*.tsx` | 特定目录中的 React 组件 |
| `src/**/*.{ts,tsx}` | 多种扩展名（大括号扩展） |
| `{src,lib}/**/*.ts` | 多个目录（逗号组合） |

#### B. 子目录组织

```
.claude/rules/
├── frontend/
│   ├── react.md
│   └── styles.md
├── backend/
│   ├── api.md
│   └── database.md
└── general.md
```

所有 `.md` 文件会被递归发现。

#### C. 符号链接共享

```bash
# 共享整个规则目录
ln -s ~/shared-claude-rules .claude/rules/shared

# 共享单个规则文件
ln -s ~/company-standards/security.md .claude/rules/security.md
```

---

### 4. 用户内存（User Memory）

**位置**：`~/.claude/CLAUDE.md`

**用途**：所有项目的个人偏好设置

**适用场景**：
- 个人编码风格偏好
- 常用工具快捷方式
- 跨项目的通用配置

**共享对象**：仅您（所有项目）

**示例内容**：
```markdown
# 个人偏好

## 编码风格
- 使用 4 空格缩进
- 函数最大行数：50
- 优先使用函数式编程

## 工具偏好
- 默认使用 vim
- Git commit 消息使用中文
- 测试框架选择 pytest
```

#### 用户级规则

**位置**：`~/.claude/rules/`

**用途**：适用于所有项目的个人规则

**示例**：
```
~/.claude/rules/
├── preferences.md    # 个人编码偏好
└── workflows.md      # 首选工作流
```

**加载顺序**：用户级规则在项目规则之前加载，项目规则具有更高优先级。

---

### 5. 项目本地内存（Project Local Memory）

**位置**：`./CLAUDE.local.md`

**用途**：个人的项目特定偏好设置

**适用场景**：
- 沙箱 URL
- 首选测试数据
- 本地开发配置
- **不应提交到版本控制的敏感信息**

**共享对象**：仅您（当前项目）

**重要**：
- ⚠️ **必须添加到 `.gitignore`**
- 在多个 git worktree 中效果更好
- 替代方案：使用 `@~/.claude/` 语法导入

**示例内容**：
```markdown
# CoolDown 本地配置

## 开发环境
- Developer Team: XXXXXXX
- Bundle ID: com.cooldown.dev

## 测试数据
- API 端点: http://localhost:3000
- 测试账号: test@cooldown.app
```

**替代方案：使用导入语法**：

在 `CLAUDE.md` 中使用 `@` 语法导入个人文件：

```markdown
# Individual Preferences
- @~/.claude/my-project-instructions.md
```

---

## 导入语法（`@path`）

### 基本用法

CLAUDE.md 文件可以使用 `@path/to/import` 语法导入其他文件：

```markdown
See @README for project overview and @package.json for available npm commands.

# Additional Instructions
- git workflow @docs/git-instructions.md
```

### 特性

- **相对路径和绝对路径**：都支持
- **递归导入**：最大深度 5 跳
- **主目录导入**：`@~/.claude/file.md` 特别适合团队共享个人说明
- **代码跨度保护**：导入不会在 markdown 代码跨度和代码块内评估

### 示例

```markdown
# 项目指南

## 概览
@README.md

## 可用命令
@package.json

## 个人工作流
@~/.claude/my-workflow.md

## API 文档
@docs/api-spec.md
```

### 检查导入

使用 `/memory` 斜杠命令查看加载了哪些内存文件。

---

## 内存加载顺序

### 启动时加载

Claude Code 启动时，按以下顺序加载（低优先级 → 高优先级）：

```
1. 企业策略（只读，组织级）
   ↓
2. 用户内存（~/.claude/CLAUDE.md）
   ↓
3. 用户级规则（~/.claude/rules/*.md）
   ↓
4. 项目内存（./.claude/CLAUDE.md 或 ./CLAUDE.md）
   ↓
5. 项目规则（./.claude/rules/*.md）
   ↓
6. 项目本地内存（./CLAUDE.local.md）
```

**优先级规则**：后加载的覆盖先加载的

### 按需加载

**子树中的 CLAUDE.md**：
- 仅在 Claude 读取这些子树中的文件时才包含
- 不是在启动时加载
- 适合大型存储库的多模块组织

**示例**：
```
foo/
├── CLAUDE.md          # 启动时加载
├── bar/
│   ├── CLAUDE.md      # 仅在读取 bar/ 文件时加载
│   └── code.ts
└── baz/
    ├── CLAUDE.md      # 仅在读取 baz/ 文件时加载
    └── code.ts
```

---

## 决策树：我应该使用哪种内存？

```
开始
  ↓
组织级规范吗？ → 是 → 企业策略
  ↓ 否
项目特定吗？ → 是 → 是否是敏感/个人配置？
  ↓                    ↓ 是         ↓ 否
个人偏好吗？ → 是  → CLAUDE.local.md → 项目内存或规则
  ↓ 否                    或 @~/.claude/
用户内存（~/.claude/）
```

---

## 内存最佳实践（官方推荐）

1. **具体明确**："使用 2 空格缩进"比"正确格式化代码"更好
2. **使用结构来组织**：将每个单独的内存格式化为项目符号，并在描述性 markdown 标题下分组相关内存
3. **定期审查**：随着项目的发展更新内存，以确保 Claude 始终使用最新的信息和上下文

---

## 常见问题

### Q1: 项目内存应该在根目录还是 .claude 目录？

**A**: 官方推荐两个位置都支持，但 `.claude/CLAUDE.md` 更好：
- 集中管理所有 Claude 相关文件
- 更清晰的目录结构
- 便于添加规则和其他资源

### Q2: 什么时候应该拆分规则文件？

**A**: 满足以下任一条件时：
- 单个文件超过 200 行
- 有明确的主题边界
- 需要特定路径限定（paths 字段）
- 需要单独维护更新

### Q3: 导入语法和 CLAUDE.local.md 的区别？

**A**:
- **导入语法**（`@~/.claude/file.md`）：在多个 git worktree 中效果更好
- **CLAUDE.local.md**：适合单项目配置，需加入 .gitignore

### Q4: 如何验证内存是否正确加载？

**A**: 使用 `/memory` 斜杠命令查看已加载的内存文件列表。

### Q5: 企业策略和项目规则如何区分？

**A**:
- **企业策略**：跨所有项目的强制规范（如"必须使用 TypeScript"）
- **项目规则**：项目内的工作流和技术约定（如"SwiftUI 修饰符顺序"）

---

## 模板快速启动

使用本 Skill 的模板快速创建项目内存：

```bash
# 1. 检查现有配置
ls -la .claude/

# 2. 检测是否需要初始化
如果没有 .claude/ 目录 → 初始化项目内存

# 3. 复制模板
从 assets/templates/ 复制到项目根目录

# 4. 根据项目定制
编辑模板文件，填入项目特定内容

# 5. 验证加载
/memory 命令查看是否正确加载
```

---

## 符号链接高级用法

### 跨项目共享规则

```bash
# 创建共享规则目录
mkdir -p ~/shared-claude-rules

# 添加通用规则
cat > ~/shared-claude-rules/general.md <<EOF
# 通用编码规范
- 使用 4 空格缩进
- 函数最大行数：50
EOF

# 在项目中链接
cd /path/to/project
ln -s ~/shared-claude-rules .claude/rules/shared
```

### 企业级共享

```bash
# 公司标准
ln -s /company/claude-standards/security.md .claude/rules/security.md
ln -s /company/claude-standards/api-style.md .claude/rules/api-style.md
```

---

**最后更新**: 2026-01-13
**基于**: [Claude Code 官方文档](https://code.claude.com/docs/zh-CN/memory)
**维护者**: Claude Code Community
