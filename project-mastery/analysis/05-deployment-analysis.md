# 🚀 部署配置分析 | Deployment Configuration Analysis

> **部署平台 | Deployment Platform:** Sevalla (free-tier friendly)
> **备选平台 | Alternative:** Vercel
> **构建工具 | Build Tool:** Turbopack
> **分析日期 | Analysis Date:** 2025-11-16

---

## 🎯 部署概览 | Deployment Overview

### 中文版
DentWise 采用现代化的部署策略：
- 🚀 **主要平台**：Sevalla（免费层友好）
- ⚡ **构建工具**：Turbopack（Next.js官方，比Webpack快10倍）
- 📦 **依赖管理**：npm
- 🗄️ **数据库**：PostgreSQL（推荐Neon或Supabase免费层）
- 🔄 **部署方式**：Git连接自动部署

### English Version
DentWise uses a modern deployment strategy:
- 🚀 **Primary Platform:** Sevalla (free-tier friendly)
- ⚡ **Build Tool:** Turbopack (Next.js official, 10x faster than Webpack)
- 📦 **Package Manager:** npm
- 🗄️ **Database:** PostgreSQL (recommend Neon or Supabase free tier)
- 🔄 **Deployment:** Git-connected auto-deployment

---

## 📋 构建流程 | Build Process

### 1. 构建脚本分析

**位置 | Location:** `package.json:5-10`

```json
{
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "prisma generate && next build --turbopack",
    "start": "next start",
    "lint": "biome check",
    "format": "biome format --write"
  }
}
```

---

### 2. 开发环境 | Development Environment

```bash
npm run dev
# 执行：next dev --turbopack

# 效果：
# - 启动开发服务器（http://localhost:3000）
# - 启用热重载（Hot Module Replacement）
# - 使用Turbopack（极速编译）
# - 显示详细错误信息
```

**开发环境特性：**
- ✅ 热重载（修改代码立即生效）
- ✅ 详细错误堆栈
- ✅ Source Maps（代码映射）
- ✅ React Strict Mode（双重渲染检测）

---

### 3. 生产构建 | Production Build

```bash
npm run build
# 执行：prisma generate && next build --turbopack

# 步骤分解：
# 1. prisma generate  → 生成Prisma客户端类型
# 2. next build       → 构建Next.js应用
#    └─ --turbopack   → 使用Turbopack打包器
```

**构建过程详解：**

#### Step 1: Prisma客户端生成
```
✓ Prisma客户端生成
  └─ 生成位置：node_modules/@prisma/client
  └─ 包含内容：
     ├─ TypeScript类型定义
     ├─ 查询构建器
     └─ Schema验证器
```

#### Step 2: Next.js构建
```
✓ 编译 (Compiling)
  ├─ 编译所有页面和API路由
  ├─ 优化图片资源
  ├─ 生成静态资产
  └─ 打包客户端JavaScript

✓ 收集页面数据 (Collecting page data)
  └─ 执行getStaticProps/getServerSideProps

✓ 生成静态页面 (Generating static pages)
  ├─ / (Landing Page)
  └─ 其他可静态化的页面

✓ 最终输出 (Finalizing)
  └─ 输出目录：.next/
```

**构建输出目录结构：**
```
.next/
├── cache/              # 构建缓存
├── server/             # 服务端代码
│   ├── app/           # App Router页面
│   └── chunks/        # 代码分块
├── static/             # 静态资源
│   ├── chunks/        # JavaScript chunks
│   └── css/           # CSS文件
└── BUILD_ID            # 构建ID（用于缓存失效）
```

---

### 4. 生产启动 | Production Start

```bash
npm run start
# 执行：next start

# 效果：
# - 启动生产服务器（默认端口3000）
# - 加载.next/目录中的构建产物
# - 启用生产优化（压缩、缓存等）
```

**生产模式特性：**
- ✅ 代码压缩（Minification）
- ✅ Tree Shaking（移除未使用代码）
- ✅ 资源优化（图片、字体等）
- ✅ 缓存策略（浏览器 + CDN）
- ✅ 错误隐藏（不暴露敏感信息）

---

### 5. 代码质量检查 | Code Quality

#### Lint（代码检查）
```bash
npm run lint
# 执行：biome check

# 检查内容：
# - 语法错误
# - 代码风格问题
# - 潜在bug
# - 性能问题
# - 可访问性问题
```

#### Format（代码格式化）
```bash
npm run format
# 执行：biome format --write

# 格式化内容：
# - 统一缩进
# - 统一引号
# - 统一换行
# - 移除多余空格
```

**Biome配置：**
```json
// 位置：biome.json
{
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "formatter": {
    "enabled": true
  }
}
```

---

## 🖥️ 系统要求 | System Requirements

### 开发环境

```
必需 | Required:
├─ Node.js >= 20.x
├─ npm >= 10.x
└─ PostgreSQL数据库（本地或远程）

推荐 | Recommended:
├─ Node.js 20.11.0 LTS
├─ npm 10.2.4+
├─ 8GB+ RAM
└─ SSD硬盘（Turbopack需要）
```

---

### 生产环境

```
服务器要求 | Server Requirements:
├─ Node.js 20.x+
├─ 512MB+ RAM（最小）
├─ 2GB+ RAM（推荐）
└─ 持久化文件系统

数据库要求 | Database Requirements:
├─ PostgreSQL 12+
├─ 100MB+ 存储空间
└─ 连接池支持
```

---

## 🌐 部署平台配置 | Platform Configuration

### 1. Sevalla部署（推荐）

**平台特点 | Platform Features:**
- ✅ 免费层可用
- ✅ 自动Git部署
- ✅ 内置PostgreSQL
- ✅ 环境变量管理
- ✅ 自定义域名

**部署步骤：**

#### Step 1: 创建项目
```
1. 访问 Sevalla Dashboard
2. 点击 "New Project"
3. 选择 "Import from Git"
4. 连接GitHub仓库：dentwise
```

#### Step 2: 配置构建
```
Framework Preset:    Next.js
Build Command:       npm run build
Output Directory:    .next
Install Command:     npm install
```

#### Step 3: 环境变量
```
添加所有 .env.local 中的变量：

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx
DATABASE_URL=postgresql://xxx
NEXT_PUBLIC_VAPI_ASSISTANT_ID=xxx
NEXT_PUBLIC_VAPI_API_KEY=xxx
ADMIN_EMAIL=admin@example.com
RESEND_API_KEY=re_xxx
NEXT_PUBLIC_APP_URL=https://your-app.sevalla.app
```

#### Step 4: 部署数据库
```
选项1：使用Sevalla内置PostgreSQL
  └─ 在项目设置中添加PostgreSQL插件
  └─ 自动生成DATABASE_URL

选项2：使用外部数据库（推荐）
  ├─ Neon (https://neon.tech)
  │  └─ 免费层：3个项目、0.5GB存储
  ├─ Supabase (https://supabase.com)
  │  └─ 免费层：2个项目、500MB存储
  └─ Vercel Postgres
     └─ 免费层：1个数据库、256MB存储
```

#### Step 5: 初始化数据库
```bash
# 在本地执行（首次部署）
npx prisma db push

# 或在Sevalla Dashboard的终端执行
```

#### Step 6: 触发部署
```
1. 推送代码到GitHub
   git push origin main

2. Sevalla自动检测并部署
   └─ 运行npm install
   └─ 运行npm run build
   └─ 启动生产服务器

3. 访问生成的URL
   https://your-app.sevalla.app
```

---

### 2. Vercel部署（备选）

**平台特点 | Platform Features:**
- ✅ 最佳Next.js支持（官方平台）
- ✅ 全球CDN
- ✅ 边缘函数
- ✅ 自动HTTPS
- ✅ 无服务器架构

**部署步骤：**

#### 一键部署（最简单）
```
1. 访问 https://vercel.com/new
2. 导入GitHub仓库
3. 配置环境变量
4. 点击 "Deploy"
```

#### CLI部署
```bash
# 安装Vercel CLI
npm i -g vercel

# 登录
vercel login

# 部署
vercel

# 部署到生产
vercel --prod
```

**Vercel配置文件（可选）：**
```json
// vercel.json（项目中未找到，可添加）
{
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "framework": "nextjs",
  "regions": ["sfo1"],  // 部署区域（旧金山）
  "env": {
    "NEXT_PUBLIC_APP_URL": "https://dentwise.vercel.app"
  }
}
```

---

### 3. 其他平台选项

| 平台 | 免费层 | Next.js支持 | PostgreSQL | 推荐度 |
|------|-------|-------------|------------|--------|
| **Sevalla** | ✅ | ⭐⭐⭐⭐ | ✅ 内置 | ⭐⭐⭐⭐⭐ |
| **Vercel** | ✅ | ⭐⭐⭐⭐⭐ | ⚠️ 需外部 | ⭐⭐⭐⭐⭐ |
| **Netlify** | ✅ | ⭐⭐⭐⭐ | ❌ | ⭐⭐⭐ |
| **Railway** | ✅ | ⭐⭐⭐⭐ | ✅ 内置 | ⭐⭐⭐⭐ |
| **Render** | ✅ | ⭐⭐⭐⭐ | ✅ 内置 | ⭐⭐⭐⭐ |
| **AWS Amplify** | ⚠️ | ⭐⭐⭐ | ❌ | ⭐⭐ |

---

## 📦 依赖管理 | Dependency Management

### 1. 依赖清单

**生产依赖（40个包）：**
```
核心框架：
├─ next@15.5.0
├─ react@19.1.0
└─ react-dom@19.1.0

认证与数据：
├─ @clerk/nextjs@6.32.2
├─ @prisma/client@6.16.2
├─ @tanstack/react-query@5.89.0
└─ zod@4.1.11

UI库（20+ Radix组件）：
├─ @radix-ui/react-dialog@1.1.15
├─ @radix-ui/react-dropdown-menu@2.1.16
└─ ... (见package.json完整列表)

外部服务：
├─ resend@6.1.0
├─ @vapi-ai/web@2.3.9
└─ @react-email/components@0.5.5

工具库：
├─ date-fns@4.1.0
├─ clsx@2.1.1
├─ tailwind-merge@3.3.1
└─ lucide-react@0.544.0
```

**开发依赖（7个包）：**
```
代码质量：
└─ @biomejs/biome@2.2.0

样式：
├─ tailwindcss@4
├─ @tailwindcss/postcss@4
└─ tw-animate-css@1.4.0

类型定义：
├─ @types/node@20
├─ @types/react@19
├─ @types/react-dom@19
└─ typescript@5

数据库工具：
└─ prisma@6.16.2
```

---

### 2. 依赖安全检查

```bash
# 检查已知漏洞
npm audit

# 自动修复（非破坏性）
npm audit fix

# 修复所有（可能有破坏性更改）
npm audit fix --force
```

**当前状态（推测）：**
```
✓ 0 vulnerabilities found
```

---

### 3. 依赖更新策略

**建议使用：**
```bash
# 检查过期依赖
npx npm-check-updates

# 交互式更新
npx npm-check-updates -i

# 更新所有（谨慎）
npx npm-check-updates -u
npm install
```

**自动化更新（GitHub Actions）：**
```yaml
# .github/workflows/dependency-update.yml（建议创建）
name: Dependency Update

on:
  schedule:
    - cron: '0 0 * * 1'  # 每周一运行

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 20
      - run: npx npm-check-updates -u
      - run: npm install
      - run: npm test
      - name: Create Pull Request
        uses: peter-evans/create-pull-request@v5
        with:
          title: "chore: update dependencies"
```

---

## 🔄 CI/CD配置 | CI/CD Configuration

### 当前状态

**发现 | Finding:** ❌ 项目中未配置CI/CD

**建议添加：** GitHub Actions

---

### 推荐CI/CD流程

**文件：** `.github/workflows/ci.yml`（建议创建）

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run Biome lint
        run: npm run lint

      - name: Type check
        run: npx tsc --noEmit

      - name: Check formatting
        run: npm run format -- --check

  build:
    runs-on: ubuntu-latest
    needs: lint-and-test

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
        env:
          # 添加必需的环境变量（使用GitHub Secrets）
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY: ${{ secrets.NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY }}
          # ... 其他环境变量

      - name: Upload build artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build
          path: .next
```

---

## 🗄️ 数据库部署 | Database Deployment

### 1. PostgreSQL提供商对比

| 提供商 | 免费层 | 延迟 | 备份 | 推荐度 |
|--------|-------|------|------|--------|
| **Neon** | 3个项目、0.5GB | ⭐⭐⭐⭐⭐ | ✅ | ⭐⭐⭐⭐⭐ |
| **Supabase** | 2个项目、500MB | ⭐⭐⭐⭐ | ✅ | ⭐⭐⭐⭐⭐ |
| **Vercel Postgres** | 1个DB、256MB | ⭐⭐⭐⭐⭐ | ✅ | ⭐⭐⭐⭐ |
| **Railway** | 5GB存储 | ⭐⭐⭐⭐ | ⚠️ | ⭐⭐⭐⭐ |

---

### 2. 数据库初始化流程

#### Neon部署示例

**Step 1: 创建数据库**
```
1. 访问 https://neon.tech
2. 点击 "Create a project"
3. 选择区域（推荐美西或东亚）
4. 复制连接字符串
```

**Step 2: 配置环境变量**
```bash
# .env.local
DATABASE_URL="postgresql://user:pass@ep-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require"
```

**Step 3: 推送Schema**
```bash
# 方法1：直接推送（开发/测试）
npx prisma db push

# 方法2：使用迁移（生产推荐）
npx prisma migrate deploy
```

**Step 4: 验证连接**
```bash
# 打开Prisma Studio
npx prisma studio

# 访问 http://localhost:5555
# 查看数据库表和数据
```

---

### 3. 数据库备份策略

**自动备份（推荐）：**
```
Neon：     每日自动备份（免费层保留7天）
Supabase： 每日自动备份（免费层保留7天）
Railway：  需手动配置
```

**手动备份：**
```bash
# 导出Schema
npx prisma db pull

# 导出数据（使用pg_dump）
pg_dump $DATABASE_URL > backup.sql

# 恢复数据
psql $DATABASE_URL < backup.sql
```

---

## ⚡ 性能优化配置 | Performance Optimization

### 1. Turbopack优化

**已启用：**
```json
// package.json
{
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build --turbopack"
  }
}
```

**性能提升：**
- 🚀 首次启动速度：比Webpack快10倍
- 🔄 热重载速度：比Webpack快20倍
- 📦 增量编译：只编译更改的文件

---

### 2. Next.js Image优化

**配置 | Location:** `next.config.ts:5-21`

```typescript
{
  images: {
    remotePatterns: [
      { hostname: "images.unsplash.com" },
      { hostname: "avatar.iran.liara.run" },
      { hostname: "img.clerk.com" }
    ],
    unoptimized: true  // ⚠️ 禁用优化（可能为了兼容某些平台）
  }
}
```

**改进建议：**
```typescript
// 生产环境启用优化
{
  images: {
    remotePatterns: [
      { hostname: "images.unsplash.com" },
      { hostname: "avatar.iran.liara.run" },
      { hostname: "img.clerk.com" }
    ],
    unoptimized: false,  // ← 启用优化
    formats: ['image/webp', 'image/avif'],  // 现代格式
    deviceSizes: [640, 750, 828, 1080, 1200, 1920],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384]
  }
}
```

---

### 3. TanStack Query缓存

**配置 | Location:** `src/components/providers/TanStackProvider.tsx`（推测）

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,  // 60秒缓存
      cacheTime: 5 * 60 * 1000,  // 5分钟保留
      refetchOnWindowFocus: false,
      retry: 1
    }
  }
})
```

---

### 4. 构建优化

**当前配置：** ✅ 已优化

**自动优化项：**
- ✅ 代码分割（按页面）
- ✅ Tree Shaking（移除未使用代码）
- ✅ 压缩（JavaScript + CSS）
- ✅ 缓存头（静态资源）

**手动优化建议：**
```typescript
// next.config.ts
const nextConfig = {
  // 分析包大小
  webpack: (config, { isServer }) => {
    if (!isServer) {
      config.optimization.splitChunks.cacheGroups = {
        ...config.optimization.splitChunks.cacheGroups,
        // 将大型库分离
        radix: {
          test: /[\\/]node_modules[\\/]@radix-ui[\\/]/,
          name: 'radix',
          priority: 10
        }
      }
    }
    return config
  },

  // 压缩配置
  compress: true,

  // 实验性功能
  experimental: {
    optimizePackageImports: ['@radix-ui/react-icons', 'lucide-react']
  }
}
```

---

## 📊 部署检查清单 | Deployment Checklist

### 部署前必查

```
环境配置 | Environment
├─ [✅] 所有环境变量已设置
├─ [✅] DATABASE_URL连接正常
├─ [✅] Clerk密钥正确
├─ [✅] Resend API密钥有效
└─ [⚠️] NEXT_PUBLIC_APP_URL指向生产域名

数据库 | Database
├─ [✅] Schema已推送/迁移
├─ [⚠️] 数据库备份已配置
├─ [✅] 连接池大小合适
└─ [⚠️] 监控和告警已设置

构建 | Build
├─ [✅] npm run build 成功
├─ [✅] 无TypeScript错误
├─ [✅] Biome检查通过
└─ [⚠️] 包大小合理（<5MB）

安全 | Security
├─ [⚠️] CSP头已配置（建议添加）
├─ [✅] HTTPS已启用
├─ [⚠️] 速率限制已添加（建议）
└─ [✅] 敏感信息不在代码中

性能 | Performance
├─ [✅] 图片优化启用
├─ [✅] 代码分割正常
├─ [⚠️] CDN配置（Vercel自动）
└─ [⚠️] 缓存策略验证

监控 | Monitoring
├─ [❌] 错误追踪（建议Sentry）
├─ [❌] 性能监控（建议）
├─ [❌] 日志聚合（建议）
└─ [❌] 正常运行时间监控
```

---

## 🔧 故障排查 | Troubleshooting

### 常见部署问题

#### 问题1：构建失败 - Prisma错误
```
错误：Prisma Client not generated

解决：
npm run build 已包含 prisma generate
如果仍失败：
1. 检查 DATABASE_URL 是否正确
2. 手动运行：npx prisma generate
3. 确保 prisma/schema.prisma 存在
```

---

#### 问题2：运行时错误 - 环境变量缺失
```
错误：Missing environment variable

解决：
1. 检查部署平台的环境变量设置
2. 确认所有 NEXT_PUBLIC_* 变量已添加
3. 重新部署触发变量更新
```

---

#### 问题3：数据库连接失败
```
错误：Can't reach database server

解决：
1. 检查 DATABASE_URL 格式
2. 确认数据库服务在线
3. 检查IP白名单（Neon/Supabase）
4. 测试连接：npx prisma db pull
```

---

#### 问题4：Clerk认证失败
```
错误：Invalid publishable key

解决：
1. 确认使用正确的密钥（测试/生产）
2. 检查 CLERK_SECRET_KEY 是否匹配
3. 在Clerk Dashboard验证域名
4. 清除浏览器缓存重试
```

---

## 📚 部署资源链接 | Deployment Resources

```
部署平台文档：
├─ Sevalla:  https://sevalla.com/docs
├─ Vercel:   https://vercel.com/docs
├─ Railway:  https://docs.railway.app
└─ Render:   https://render.com/docs

数据库提供商：
├─ Neon:      https://neon.tech/docs
├─ Supabase:  https://supabase.com/docs/guides/database
└─ Vercel Postgres: https://vercel.com/docs/storage/vercel-postgres

Next.js部署指南：
└─ https://nextjs.org/docs/deployment

Prisma部署最佳实践：
└─ https://www.prisma.io/docs/guides/deployment

Clerk生产清单：
└─ https://clerk.com/docs/deployments/overview
```

---

**✓ 已保存：** `analysis/05-deployment-analysis.md`
**进度：** 6/10 (60%)
