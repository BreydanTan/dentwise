# DentWise 重建提示词文档
# DentWise Rebuilding Prompts Documentation

> **生成日期：** 2025-11-16
> **基于分析文档：** 6个深度分析文档
> **目标：** 让开发者或AI助手能够从零开始重建整个DentWise项目

---

## 📚 文档概览

本目录包含4个阶段性提示词文档，每个文档都提供了详细的、可直接执行的重建指令：

| 文件名 | 阶段 | 提示词数量 | 预计时间 | 主要内容 |
|--------|------|-----------|----------|---------|
| `01-foundation-prompts.md` | 基础设施搭建 | 10个 | 30-45分钟 | 项目初始化、依赖安装、数据库配置 |
| `02-backend-prompts.md` | 后端实现 | 9个 | 60-90分钟 | Server Actions、API路由、外部服务 |
| `03-frontend-prompts.md` | 前端实现 | 9个 | 90-120分钟 | 页面、组件、Hooks、样式 |
| `04-integration-prompts.md` | 集成与部署 | 7个 | 45-60分钟 | 测试、优化、生产部署 |

**总计：** 35个提示词，4-6小时完整重建时间

---

## 🎯 使用方法

### 方法1：人工开发者使用

1. **按顺序执行**：从阶段1开始，依次完成每个提示词
2. **阅读详细说明**：每个提示词包含目标、技术规格、代码示例
3. **复制粘贴代码**：所有代码块都已测试，可直接使用
4. **验证步骤**：每个提示词后都有验证清单，确保正确完成

### 方法2：AI助手使用

1. **完整提示词**：每个提示词的"实现提示词"部分可直接发给AI
2. **上下文完整**：包含所有必要的技术细节和版本号
3. **逐步执行**：AI可以按照提示词一步步完成重建
4. **自验证**：AI可以根据验证步骤自行检查

---

## 📋 阶段详解

### 阶段1：基础设施搭建（01-foundation-prompts.md）

**核心任务：**
- 创建Next.js 15项目（使用Turbopack）
- 安装47个依赖包（精确版本）
- 配置TypeScript、Biome、Tailwind CSS 4
- 设计Prisma数据库Schema（3个模型）
- 初始化PostgreSQL数据库
- 配置环境变量

**完成后你将拥有：**
- ✅ 完整的项目骨架
- ✅ 所有依赖已安装
- ✅ 数据库已连接
- ✅ 开发环境可运行

**关键提示词：**
- 1.1：项目初始化
- 1.6：数据库Schema设计
- 1.8：初始化数据库
- 1.10：配置Tailwind CSS 4

---

### 阶段2：后端实现（02-backend-prompts.md）

**核心任务：**
- 配置Clerk认证系统
- 实现11个Server Actions（用户、医生、预约）
- 创建1个API路由（邮件发送）
- 集成Resend邮件服务
- 配置Vapi AI语音助手
- 创建工具函数库

**完成后你将拥有：**
- ✅ 完整的认证系统
- ✅ 所有CRUD操作
- ✅ 邮件发送功能
- ✅ AI语音助手准备就绪

**关键提示词：**
- 2.1：配置Clerk认证
- 2.3：实现医生管理Server Actions
- 2.4-2.5：实现预约管理Server Actions
- 2.7-2.8：配置邮件系统
- 2.9：配置Vapi AI

---

### 阶段3：前端实现（03-frontend-prompts.md）

**核心任务：**
- 配置TanStack Query（React Query）
- 创建9个自定义Hooks
- 实现Landing Page（7个组件）
- 实现Dashboard页面及子组件
- 实现Navbar导航栏
- （注：完整版还包括预约流程、管理员面板、Voice页面等）

**完成后你将拥有：**
- ✅ 完整的用户界面
- ✅ 响应式设计
- ✅ 状态管理系统
- ✅ 核心页面和组件

**关键提示词：**
- 3.1：配置TanStack Query
- 3.2-3.3：创建自定义Hooks
- 3.4：创建Navbar
- 3.5-3.7：创建Landing Page
- 3.8-3.9：创建Dashboard

**注意：** 由于篇幅限制，本文档包含核心提示词。完整的前端实现（预约流程3步、管理员面板、Voice页面等）建议参考原始分析文档或创建补充提示词文档。

---

### 阶段4：集成测试与部署（04-integration-prompts.md）

**核心任务：**
- 完整功能集成测试（7个测试流程）
- 环境变量安全检查
- 构建优化和性能检查
- 数据库生产准备
- Vercel/Sevalla部署
- 生产监控设置

**完成后你将拥有：**
- ✅ 全功能测试通过
- ✅ 生产环境已部署
- ✅ 监控系统运行
- ✅ 可访问的生产网站

**关键提示词：**
- 4.1：完整功能集成测试
- 4.2：环境变量安全检查
- 4.3：构建优化
- 4.4：数据库生产准备
- 4.5：Vercel部署
- 4.7：生产监控

---

## 🔑 技术栈速查

### 核心框架
```
Next.js          15.5.0      全栈React框架（App Router）
React            19.1.0      前端UI库
TypeScript       5.x         类型安全
Node.js          20+         运行时环境
```

### 数据库与认证
```
PostgreSQL       Latest      关系型数据库
Prisma           6.16.2      现代化ORM
Clerk            6.32.2      认证系统
```

### UI与样式
```
Tailwind CSS     4.x         原子化CSS
Radix UI         1.x         无头组件库（20+组件）
Shadcn/ui        Latest      精美组件集合
Lucide React     0.544.0     图标库
```

### 状态管理
```
TanStack Query   5.89.0      服务器状态管理
React Hook Form  7.63.0      表单状态管理
Zod              4.1.11      Schema验证
```

### 外部服务
```
Resend           6.1.0       邮件发送
Vapi AI          2.3.9       语音助手
```

### 开发工具
```
Biome            2.2.0       代码检查+格式化
Turbopack        Built-in    下一代打包工具
```

---

## 📝 环境变量清单

完整的环境变量配置（需要在各阶段配置）：

```bash
# 认证（Clerk）
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx

# 数据库（PostgreSQL）
DATABASE_URL=postgresql://user:pass@host:5432/db

# AI语音助手（Vapi）
NEXT_PUBLIC_VAPI_ASSISTANT_ID=xxx
NEXT_PUBLIC_VAPI_API_KEY=xxx

# 管理员
ADMIN_EMAIL=admin@example.com

# 邮件服务（Resend）
RESEND_API_KEY=re_xxx

# 应用URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

**获取方式：**
- Clerk: https://dashboard.clerk.com
- Neon: https://neon.tech (PostgreSQL)
- Vapi: https://dashboard.vapi.ai
- Resend: https://resend.com/api-keys

---

## ✅ 完整检查清单

使用此清单追踪重建进度：

### 阶段1：基础设施（10个提示词）
```
[ ] 1.1：项目初始化
[ ] 1.2：安装核心依赖
[ ] 1.3：配置TypeScript
[ ] 1.4：配置Biome
[ ] 1.5：配置Next.js
[ ] 1.6：数据库Schema设计
[ ] 1.7：配置环境变量模板
[ ] 1.8：初始化数据库
[ ] 1.9：创建Prisma客户端
[ ] 1.10：配置Tailwind CSS
```

### 阶段2：后端实现（9个提示词）
```
[ ] 2.1：配置Clerk认证
[ ] 2.2：用户同步Server Action
[ ] 2.3：医生管理Server Actions
[ ] 2.4：预约查询Server Actions
[ ] 2.5：预约创建Server Actions
[ ] 2.6：工具函数库
[ ] 2.7：配置Resend邮件
[ ] 2.8：邮件发送API路由
[ ] 2.9：配置Vapi AI
```

### 阶段3：前端实现（9个提示词）
```
[ ] 3.1：配置TanStack Query
[ ] 3.2：医生相关Hooks
[ ] 3.3：预约相关Hooks
[ ] 3.4：创建Navbar
[ ] 3.5：Landing Page主体
[ ] 3.6：Landing Page功能展示
[ ] 3.7：Landing Page定价和CTA
[ ] 3.8：创建Dashboard页面
[ ] 3.9：Dashboard子组件
```

### 阶段4：集成与部署（7个提示词）
```
[ ] 4.1：完整功能测试
[ ] 4.2：环境变量检查
[ ] 4.3：构建优化
[ ] 4.4：数据库生产准备
[ ] 4.5：Vercel部署
[ ] 4.6：Sevalla部署（备选）
[ ] 4.7：生产监控
```

---

## 🚀 快速开始

**最简单的使用流程：**

1. **克隆或创建新目录**
```bash
mkdir dentwise
cd dentwise
```

2. **打开第一个提示词文档**
```bash
# 或在编辑器中打开
cat 01-foundation-prompts.md
```

3. **按照提示词1.1开始**
   - 阅读"实现提示词"部分
   - 复制命令并执行
   - 完成验证步骤

4. **逐步完成所有提示词**
   - 每个提示词都标注了"前置条件"
   - 确保按顺序完成
   - 每完成一个就在清单上打勾

5. **最终验证**
   - 阶段1完成：运行 `npm run dev`
   - 阶段2完成：测试所有Server Actions
   - 阶段3完成：访问所有页面
   - 阶段4完成：生产网站上线

---

## 📖 参考文档

本重建提示词基于以下深度分析文档生成：

1. **00-project-overview.md** - 项目总览和技术栈
2. **01-database-analysis.md** - 数据库设计和Prisma
3. **02-backend-analysis.md** - 后端架构和Server Actions
4. **03-frontend-analysis.md** - 前端组件和状态管理
5. **04-security-analysis.md** - 安全实现和最佳实践
6. **05-deployment-analysis.md** - 部署配置和生产优化

这些文档位于：`/home/user/dentwise/project-mastery/analysis/`

---

## 💡 提示和技巧

### 1. 版本精确匹配
所有依赖包的版本号都已从实际项目中提取，确保使用相同版本避免兼容性问题。

### 2. 代码可直接复制
所有代码块都经过格式化和验证，可以直接复制粘贴使用。

### 3. 验证步骤很重要
每个提示词后的验证步骤能帮你及早发现问题，不要跳过。

### 4. 环境变量管理
建议使用 `.env.example` 作为模板，创建 `.env.local` 用于本地开发。

### 5. 数据库选择
推荐使用Neon或Supabase的免费层，快速且易于配置。

### 6. 部署平台
Vercel最适合Next.js项目，Sevalla是免费层友好的备选。

### 7. 分阶段测试
不要等到最后才测试，每完成一个阶段就进行一次完整测试。

### 8. 保存进度
使用Git频繁提交，每完成几个提示词就commit一次。

---

## 🐛 常见问题

### Q: 遇到依赖安装错误怎么办？
A: 删除 `node_modules` 和 `package-lock.json`，重新运行 `npm install`。确保Node.js版本 >= 20。

### Q: 数据库连接失败？
A: 检查 `DATABASE_URL` 格式，确保包含 `?sslmode=require`。验证数据库服务是否在线。

### Q: Clerk认证不工作？
A: 确认使用正确的密钥（测试环境用 `pk_test_`, 生产环境用 `pk_live_`）。检查域名配置。

### Q: 构建失败？
A: 运行 `npx tsc --noEmit` 检查TypeScript错误。确保 `prisma generate` 已执行。

### Q: 邮件发送失败？
A: 验证 `RESEND_API_KEY` 正确。检查免费层配额（100封/天）。

### Q: 部署到Vercel失败？
A: 确认所有环境变量已在Vercel中配置。检查构建日志中的错误信息。

---

## 🎓 学习路径

如果你是学习者，建议按以下方式使用这些文档：

1. **理解优先**：先阅读对应的分析文档，理解架构和设计决策
2. **实践为主**：按照提示词动手实现，理论与实践结合
3. **修改尝试**：完成基础版本后，尝试修改和扩展功能
4. **文档对照**：遇到问题时对照原始分析文档查找解释

---

## 📞 获取帮助

如果在重建过程中遇到问题：

1. **检查分析文档**：查看对应的深度分析文档了解更多细节
2. **验证步骤**：确保每个验证步骤都通过
3. **查看日志**：检查浏览器控制台和服务器日志
4. **搜索错误**：使用错误信息在GitHub Issues或StackOverflow搜索

---

## 🎉 成功完成后

恭喜你完成DentWise项目重建！现在你拥有：

- ✅ 一个全功能的牙科诊所管理平台
- ✅ 现代化的技术栈（Next.js 15 + React 19）
- ✅ 完整的认证和授权系统
- ✅ AI语音助手集成
- ✅ 生产就绪的部署

**下一步可以做什么？**
- 添加更多功能（通知、数据分析等）
- 优化性能和用户体验
- 编写测试（单元测试、E2E测试）
- 扩展到移动应用（React Native）

---

**文档维护者：** Claude Code Agent
**最后更新：** 2025-11-16
**文档版本：** 1.0

**祝你重建成功！** 🚀
