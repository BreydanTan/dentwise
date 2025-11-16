# 📊 项目总览 | Project Overview

> **分析日期 | Analysis Date:** 2025-11-16
> **项目名称 | Project Name:** DentWise
> **项目类型 | Project Type:** 全栈Web应用 - 牙科诊所管理平台 | Full-Stack Web Application - Dental Clinic Management Platform

---

## 🎯 项目简介 | Project Introduction

### 中文版
DentWise 是一个现代化的牙科诊所管理平台，集成了预约系统、用户管理、AI语音助手等功能。该平台提供：
- 🏥 完整的预约管理系统
- 👥 多角色用户系统（患者、医生、管理员）
- 🤖 AI语音助手（使用Vapi AI，仅限Pro用户）
- 💳 订阅付费系统（免费版 + 2个付费计划）
- 📧 自动邮件通知系统
- 📊 管理员数据仪表板

### English Version
DentWise is a modern dental clinic management platform that integrates appointment systems, user management, and AI voice assistant features. The platform provides:
- 🏥 Complete appointment management system
- 👥 Multi-role user system (patients, doctors, administrators)
- 🤖 AI voice assistant (powered by Vapi AI, Pro users only)
- 💳 Subscription payment system (Free + 2 paid plans)
- 📧 Automatic email notification system
- 📊 Admin data dashboard

---

## 🛠️ 技术栈清单 | Technology Stack

### 核心框架 | Core Framework
```
Next.js                 v15.5.0       全栈React框架（App Router）
React                   v19.1.0       前端UI库
TypeScript              v5.x          类型安全的JavaScript超集
Node.js                 v20+          运行时环境（推荐）
```

### 前端技术 | Frontend Technologies
```
UI框架 | UI Framework:
├─ Radix UI             v1.x          无头UI组件库（20+组件）
├─ Shadcn/ui            Latest        基于Radix的精美组件集合
└─ Lucide React         v0.544.0      图标库

样式 | Styling:
├─ Tailwind CSS         v4.x          原子化CSS框架
├─ PostCSS              v4.x          CSS处理工具
└─ class-variance-authority v0.7.1    CSS变体管理

状态管理 | State Management:
├─ TanStack Query       v5.89.0       服务器状态管理（React Query）
└─ React Hook Form      v7.63.0       表单状态管理

工具库 | Utilities:
├─ Zod                  v4.1.11       Schema验证
├─ date-fns             v4.1.0        日期处理
├─ clsx                 v2.1.1        类名合并
└─ tailwind-merge       v3.3.1        Tailwind类名合并
```

### 后端技术 | Backend Technologies
```
数据库 | Database:
├─ PostgreSQL           Latest        关系型数据库
└─ Prisma               v6.16.2       现代化ORM

认证 | Authentication:
└─ Clerk                v6.32.2       完整认证解决方案
                                      支持：Google, GitHub, Email+密码

邮件服务 | Email Service:
├─ Resend               v6.1.0        邮件发送API
└─ React Email          v0.5.5        React组件式邮件模板

AI集成 | AI Integration:
└─ Vapi AI              v2.3.9        语音AI助手SDK
```

### 开发工具 | Development Tools
```
代码质量 | Code Quality:
└─ Biome                v2.2.0        快速代码检查器和格式化工具
                                      （替代ESLint + Prettier）

构建工具 | Build Tools:
└─ Turbopack            Built-in      Next.js的下一代打包工具
```

---

## 📁 项目目录结构 | Directory Structure

```
dentwise/
│
├── 📂 prisma/                       # 数据库配置 | Database Configuration
│   └── schema.prisma                # Prisma数据模型定义
│
├── 📂 public/                       # 静态资源 | Static Assets
│   ├── logo.png                     # 品牌Logo
│   ├── hero.png                     # 首页英雄图
│   ├── cta.png                      # CTA图片
│   ├── calendar.png                 # 日历图标
│   ├── email-sent.png               # 邮件发送图标
│   └── ...                          # 其他图片资源
│
├── 📂 src/                          # 源代码目录 | Source Code
│   │
│   ├── 📂 app/                      # Next.js App Router | 应用路由
│   │   ├── layout.tsx               # 根布局（全局）
│   │   ├── page.tsx                 # 首页（落地页）
│   │   ├── globals.css              # 全局样式
│   │   │
│   │   ├── 📂 dashboard/            # 用户仪表板 | User Dashboard
│   │   │   └── page.tsx             # /dashboard
│   │   │
│   │   ├── 📂 appointments/         # 预约管理 | Appointment Management
│   │   │   └── page.tsx             # /appointments
│   │   │
│   │   ├── 📂 admin/                # 管理员面板 | Admin Panel
│   │   │   ├── page.tsx             # /admin
│   │   │   └── AdminDashboardClient.tsx
│   │   │
│   │   ├── 📂 pro/                  # Pro订阅页面 | Pro Subscription
│   │   │   └── page.tsx             # /pro
│   │   │
│   │   ├── 📂 voice/                # AI语音助手 | AI Voice Assistant
│   │   │   └── page.tsx             # /voice
│   │   │
│   │   └── 📂 api/                  # API路由 | API Routes
│   │       └── send-appointment-email/
│   │           └── route.ts         # POST /api/send-appointment-email
│   │
│   ├── 📂 components/               # React组件 | React Components
│   │   │
│   │   ├── Navbar.tsx               # 全局导航栏
│   │   │
│   │   ├── 📂 landing/              # 落地页组件 | Landing Page Components
│   │   │   ├── Header.tsx           # 页头
│   │   │   ├── Hero.tsx             # 英雄区域
│   │   │   ├── HowItWorks.tsx       # 使用说明
│   │   │   ├── WhatToAsk.tsx        # AI提问建议
│   │   │   ├── PricingSection.tsx   # 价格方案
│   │   │   ├── CTA.tsx              # 行动号召
│   │   │   └── Footer.tsx           # 页脚
│   │   │
│   │   ├── 📂 dashboard/            # 仪表板组件 | Dashboard Components
│   │   │   ├── WelcomeSection.tsx   # 欢迎区域
│   │   │   ├── MainActions.tsx      # 主要操作按钮
│   │   │   ├── NextAppointment.tsx  # 下次预约卡片
│   │   │   ├── NoNextAppointments.tsx
│   │   │   ├── ActivityOverview.tsx # 活动概览
│   │   │   └── DentalHealthOverview.tsx
│   │   │
│   │   ├── 📂 providers/            # Context提供者 | Context Providers
│   │   │   └── TanStackProvider.tsx # React Query配置
│   │   │
│   │   └── 📂 ui/                   # Shadcn UI组件 | UI Components
│   │       ├── button.tsx           # 按钮
│   │       ├── input.tsx            # 输入框
│   │       ├── select.tsx           # 选择器
│   │       ├── table.tsx            # 表格
│   │       ├── dialog.tsx           # 对话框
│   │       ├── dropdown-menu.tsx    # 下拉菜单
│   │       ├── alert.tsx            # 警告提示
│   │       ├── progress.tsx         # 进度条
│   │       └── ...                  # 其他15+个UI组件
│   │
│   ├── 📂 hooks/                    # 自定义Hooks | Custom Hooks
│   │   ├── use-doctors.ts           # 医生数据查询
│   │   ├── use-appointment.ts       # 预约数据查询
│   │   └── use-mobile.ts            # 移动端检测
│   │
│   └── 📂 lib/                      # 工具库 | Utilities & Libraries
│       ├── prisma.ts                # Prisma客户端实例
│       ├── resend.ts                # Resend邮件客户端
│       ├── vapi.ts                  # Vapi AI配置
│       ├── vapi-prompt.ts           # AI提示词模板
│       ├── utils.ts                 # 通用工具函数
│       │
│       └── 📂 actions/              # Next.js Server Actions
│           ├── users.ts             # 用户CRUD操作
│           ├── doctors.ts           # 医生CRUD操作
│           └── appointments.ts      # 预约CRUD操作
│
├── 📄 配置文件 | Configuration Files
│   ├── package.json                 # 项目依赖清单
│   ├── tsconfig.json                # TypeScript配置
│   ├── next.config.ts               # Next.js配置
│   ├── tailwind.config.ts           # Tailwind配置
│   ├── postcss.config.mjs           # PostCSS配置
│   ├── biome.json                   # Biome配置
│   ├── components.json              # Shadcn配置
│   └── .env.local                   # 环境变量（需创建）
│
└── 📄 README.md                     # 项目说明文档

```

---

## 🏗️ 项目架构模式 | Architecture Pattern

### 中文版
```
架构类型：Server-First架构 + App Router模式

┌─────────────────────────────────────────────────────────┐
│                    客户端（浏览器）                        │
│  React 19 + Next.js 15 App Router + TanStack Query      │
└──────────────────┬──────────────────────────────────────┘
                   │ HTTP/HTTPS
                   ↓
┌─────────────────────────────────────────────────────────┐
│                   Next.js 服务器层                        │
│                                                          │
│  ┌──────────────────┐      ┌────────────────────────┐  │
│  │  Page Routes     │      │  API Routes            │  │
│  │  (SSR/RSC)       │      │  /api/send-*-email     │  │
│  └──────┬───────────┘      └───────┬────────────────┘  │
│         │                          │                    │
│         ├──────────────┬───────────┤                    │
│         ↓              ↓           ↓                    │
│  ┌────────────┐ ┌─────────────┐ ┌──────────────┐      │
│  │  Server    │ │   Clerk     │ │   External   │      │
│  │  Actions   │ │   Auth      │ │   Services   │      │
│  └─────┬──────┘ └──────┬──────┘ └──────┬───────┘      │
│        │               │                │               │
└────────┼───────────────┼────────────────┼───────────────┘
         │               │                │
         ↓               ↓                ↓
┌────────────────┐  ┌────────┐  ┌────────────────────┐
│   Prisma ORM   │  │ Clerk  │  │  Resend + Vapi AI  │
└───────┬────────┘  └────────┘  └────────────────────┘
        │
        ↓
┌────────────────────────────────────────────────────────┐
│              PostgreSQL 数据库                          │
│         (Users, Doctors, Appointments)                 │
└────────────────────────────────────────────────────────┘
```

**核心特点：**
1. **Server Actions优先：** 大部分数据操作使用Next.js Server Actions（不是传统REST API）
2. **React Server Components：** 默认服务端渲染，减少客户端JS
3. **边缘优化：** 支持部署到边缘网络
4. **类型安全：** TypeScript + Prisma全链路类型安全

### English Version
```
Architecture Type: Server-First Architecture + App Router Pattern

Key Characteristics:
1. **Server Actions First:** Most data operations use Next.js Server Actions (not traditional REST APIs)
2. **React Server Components:** Server-side rendering by default, reducing client-side JS
3. **Edge Optimization:** Supports deployment to edge networks
4. **Type Safety:** TypeScript + Prisma for end-to-end type safety
```

---

## 🔧 关键配置文件说明 | Key Configuration Files

### 1. `package.json` 依赖管理
**位置 | Location:** `/package.json`

**关键脚本 | Key Scripts:**
```json
{
  "dev": "next dev --turbopack",           // 开发模式（使用Turbopack）
  "build": "prisma generate && next build --turbopack", // 生产构建
  "start": "next start",                   // 启动生产服务器
  "lint": "biome check",                   // 代码检查
  "format": "biome format --write"         // 代码格式化
}
```

**精确版本号：** 详见上方技术栈清单

---

### 2. `next.config.ts` Next.js配置
**位置 | Location:** `/next.config.ts`

**关键配置：**
```typescript
{
  images: {
    remotePatterns: [
      { hostname: "images.unsplash.com" },      // Unsplash图片
      { hostname: "avatar.iran.liara.run" },    // 头像生成服务
      { hostname: "img.clerk.com" }             // Clerk用户头像
    ],
    unoptimized: true  // 禁用Next.js图片优化（可能用于某些部署平台）
  }
}
```

---

### 3. `tsconfig.json` TypeScript配置
**位置 | Location:** `/tsconfig.json`

**关键配置：**
```json
{
  "compilerOptions": {
    "target": "ES2017",
    "strict": true,              // 严格模式
    "paths": {
      "@/*": ["./src/*"]         // 路径别名：@/ 映射到 src/
    }
  }
}
```

**使用示例：**
```typescript
// 可以这样导入：
import { Button } from "@/components/ui/button"
// 而不是：
import { Button } from "../../components/ui/button"
```

---

### 4. `prisma/schema.prisma` 数据库Schema
**位置 | Location:** `/prisma/schema.prisma`

**数据库提供商：** PostgreSQL
**详细分析：** 见下一节 `01-database-analysis.md`

---

### 5. `.env.local` 环境变量（需手动创建）
**位置 | Location:** `/.env.local` (此文件不在版本控制中)

**必需环境变量清单：**

| 变量名 | 用途 | 如何获取 |
|--------|------|----------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk公钥 | clerk.com注册后获取 |
| `CLERK_SECRET_KEY` | Clerk私钥 | clerk.com后台 |
| `DATABASE_URL` | PostgreSQL连接串 | 数据库提供商（如Neon, Supabase） |
| `NEXT_PUBLIC_VAPI_ASSISTANT_ID` | Vapi助手ID | vapi.ai创建助手后获取 |
| `NEXT_PUBLIC_VAPI_API_KEY` | Vapi API密钥 | vapi.ai后台 |
| `ADMIN_EMAIL` | 管理员邮箱 | 用于识别管理员权限 |
| `RESEND_API_KEY` | Resend API密钥 | resend.com注册后获取 |
| `NEXT_PUBLIC_APP_URL` | 应用URL | 本地开发：http://localhost:3000 |

**注意：**
- `NEXT_PUBLIC_*` 前缀的变量会暴露到客户端
- 无前缀的变量只在服务端可用

---

## 🚀 快速启动指南 | Quick Start Guide

### 中文版

#### 1. 环境要求
```bash
Node.js >= 20.x
npm >= 10.x
PostgreSQL数据库（推荐使用Neon或Supabase的免费层）
```

#### 2. 安装步骤
```bash
# 克隆仓库
git clone <repository-url>
cd dentwise

# 安装依赖
npm install

# 创建环境变量文件
cp .env.example .env.local  # 如果有示例文件
# 或手动创建 .env.local 并填入上述环境变量

# 初始化数据库
npx prisma generate        # 生成Prisma客户端
npx prisma db push         # 推送Schema到数据库

# 启动开发服务器
npm run dev
```

#### 3. 访问应用
打开浏览器访问：http://localhost:3000

---

### English Version

#### 1. Requirements
```bash
Node.js >= 20.x
npm >= 10.x
PostgreSQL database (recommend Neon or Supabase free tier)
```

#### 2. Installation Steps
```bash
# Clone repository
git clone <repository-url>
cd dentwise

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local  # if example exists
# or manually create .env.local with variables above

# Initialize database
npx prisma generate        # Generate Prisma client
npx prisma db push         # Push schema to database

# Start development server
npm run dev
```

#### 3. Access Application
Open browser and visit: http://localhost:3000

---

## 📋 项目特点总结 | Project Highlights

### 技术亮点 | Technical Highlights
✅ 使用最新Next.js 15 App Router架构
✅ React 19全新并发特性
✅ 完整类型安全（TypeScript + Prisma + Zod）
✅ 现代化开发体验（Turbopack构建，Biome检查）
✅ 生产级UI组件（Radix + Shadcn）
✅ 智能数据缓存（TanStack Query）

### 业务亮点 | Business Highlights
✅ 完整的预约流程（3步预约）
✅ 多角色权限系统
✅ AI语音助手集成
✅ 订阅付费系统
✅ 自动化邮件通知
✅ 管理员数据面板

### 部署友好 | Deployment Friendly
✅ 支持Vercel一键部署
✅ 支持Sevalla免费层
✅ 边缘网络兼容
✅ 环境变量配置简单

---

## 📊 项目规模统计 | Project Statistics

```
总文件数（估算）：        ~127 个文件
源代码文件：              ~45 个 .ts/.tsx 文件
React组件：               ~30 个组件
API路由：                 1 个 REST endpoint
Server Actions文件：      3 个 actions 文件
数据库模型：              3 个模型（User, Doctor, Appointment）
UI组件库：                20+ Shadcn组件
依赖包：                  40+ 生产依赖 + 7 开发依赖
```

---

## 🔗 外部服务依赖 | External Service Dependencies

| 服务名称 | 用途 | 是否必需 | 免费层 |
|---------|------|---------|--------|
| **Clerk** | 用户认证 | ✅ 必需 | ✅ 有（10,000 MAU） |
| **PostgreSQL** | 数据库 | ✅ 必需 | ✅ 有（Neon/Supabase） |
| **Resend** | 邮件发送 | ✅ 必需 | ✅ 有（100封/天） |
| **Vapi AI** | 语音助手 | ❌ 可选 | ⚠️ 付费（Pro功能） |
| **Unsplash** | 图片CDN | ❌ 可选 | ✅ 免费 |

---

## 📁 下一步 | Next Steps

✅ **已完成：** 项目总览分析
⏭️ **下一阶段：** 数据库深度分析 → 参见 `01-database-analysis.md`

---

## 📝 文档元信息 | Document Metadata

```yaml
文档版本 | Version: 1.0
创建日期 | Created: 2025-11-16
分析工具 | Tool: Claude Code Agent
分析方法 | Method: 静态代码分析 + 文档审查
准确性 | Accuracy: ✅ 所有信息基于实际代码
```

---

**✓ 已保存：** `analysis/00-project-overview.md`
**进度：** 1/10 (10%)
