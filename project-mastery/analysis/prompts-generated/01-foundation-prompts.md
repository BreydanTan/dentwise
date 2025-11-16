# 🏗️ 阶段1：基础设施搭建提示词
# Phase 1: Foundation Setup Prompts

> **目标：** 从零开始搭建DentWise项目的基础架构
> **预计时间：** 30-45分钟
> **前置条件：** 安装Node.js 20+, npm 10+

---

## 提示词 1.1：项目初始化

**目标：** 创建Next.js 15项目并配置TypeScript

**前置条件：** 无

**技术规格：**
- Next.js版本：15.5.0
- React版本：19.1.0
- TypeScript版本：5.x
- 包管理器：npm

**实现提示词（可直接给AI）：**
```
请帮我创建一个新的Next.js 15项目，名为dentwise。要求如下：

1. 使用命令：npx create-next-app@15.5.0 dentwise
2. 配置选项：
   - TypeScript: Yes
   - ESLint: No (我们将使用Biome)
   - Tailwind CSS: Yes
   - src/ directory: Yes
   - App Router: Yes
   - Turbopack: Yes
   - import alias: @/* (默认)

3. 项目创建后，进入目录并更新package.json的scripts部分为：
{
  "dev": "next dev --turbopack",
  "build": "prisma generate && next build --turbopack",
  "start": "next start",
  "lint": "biome check",
  "format": "biome format --write"
}

4. 创建基础目录结构：
src/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
├── hooks/
└── lib/
    └── actions/
```

**验证步骤：**
1. 运行 `npm run dev`，访问 http://localhost:3000
2. 检查控制台无错误
3. 确认Turbopack已启用（控制台会显示）
4. 验证热重载功能正常

**参考：** 00-project-overview.md 第92-202行

---

## 提示词 1.2：安装核心依赖

**目标：** 安装项目所需的所有生产和开发依赖包

**前置条件：** 完成提示词 1.1

**技术规格：**
- 依赖包总数：40个生产依赖 + 7个开发依赖
- 版本：精确匹配（见下方）

**实现提示词（可直接给AI）：**
```
请在dentwise项目中安装以下依赖包（精确版本）：

## 生产依赖（核心框架已安装，无需重复）
npm install @clerk/nextjs@6.32.2 @prisma/client@6.16.2 @tanstack/react-query@5.89.0

## UI组件库（Radix UI - 20个组件）
npm install @radix-ui/react-accordion@1.2.12 @radix-ui/react-alert-dialog@1.1.15 @radix-ui/react-aspect-ratio@1.1.7 @radix-ui/react-avatar@1.1.10 @radix-ui/react-checkbox@1.3.3 @radix-ui/react-collapsible@1.1.12 @radix-ui/react-context-menu@2.2.16 @radix-ui/react-dialog@1.1.15 @radix-ui/react-dropdown-menu@2.1.16 @radix-ui/react-hover-card@1.1.15 @radix-ui/react-label@2.1.7 @radix-ui/react-menubar@1.1.16 @radix-ui/react-navigation-menu@1.2.14 @radix-ui/react-popover@1.1.15 @radix-ui/react-progress@1.1.7 @radix-ui/react-radio-group@1.3.8 @radix-ui/react-scroll-area@1.2.10 @radix-ui/react-select@2.2.6 @radix-ui/react-separator@1.1.7 @radix-ui/react-slider@1.3.6 @radix-ui/react-slot@1.2.3 @radix-ui/react-switch@1.2.6 @radix-ui/react-tabs@1.1.13 @radix-ui/react-toggle@1.1.10 @radix-ui/react-toggle-group@1.1.11 @radix-ui/react-tooltip@1.2.8

## 表单和验证
npm install @hookform/resolvers@5.2.2 react-hook-form@7.63.0 zod@4.1.11

## 邮件服务
npm install @react-email/components@0.5.5 @react-email/render@1.3.1 resend@6.1.0

## AI集成
npm install @vapi-ai/web@2.3.9

## 工具库
npm install class-variance-authority@0.7.1 clsx@2.1.1 cmdk@1.1.1 date-fns@4.1.0 embla-carousel-react@8.6.0 input-otp@1.4.2 lucide-react@0.544.0 next-themes@0.4.6 react-day-picker@9.11.0 react-resizable-panels@3.0.6 recharts@2.15.4 sonner@2.0.7 tailwind-merge@3.3.1 vaul@1.1.2

## 开发依赖
npm install -D @biomejs/biome@2.2.0 @types/node@20 @types/react@19 @types/react-dom@19 prisma@6.16.2 typescript@5 tw-animate-css@1.4.0

## Tailwind CSS 4（如果create-next-app没有安装最新版）
npm install -D tailwindcss@4 @tailwindcss/postcss@4
```

**验证步骤：**
1. 运行 `npm ls --depth=0` 检查所有包已安装
2. 检查 package.json 中的版本号是否正确
3. 运行 `npm audit` 确认无高危漏洞
4. 删除 node_modules 和 package-lock.json，重新运行 `npm install` 测试可重复性

**参考：** package.json 第12-77行, 00-project-overview.md 第31-91行

---

## 提示词 1.3：配置TypeScript

**目标：** 设置TypeScript编译器选项和路径别名

**前置条件：** 完成提示词 1.2

**技术规格：**
- Target: ES2017
- Strict模式：启用
- 路径别名：@/* 映射到 src/*

**实现提示词（可直接给AI）：**
```
请更新dentwise项目的tsconfig.json文件，使用以下配置：

{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}

配置完成后，创建一个测试文件验证路径别名：
src/lib/utils.ts

内容：
export function cn(...inputs: string[]) {
  return inputs.join(' ')
}

然后在src/app/page.tsx中导入测试：
import { cn } from '@/lib/utils'
```

**验证步骤：**
1. 运行 `npx tsc --noEmit` 检查类型错误
2. 在编辑器中测试 @/ 别名的自动补全
3. 确认从 src/app/page.tsx 导入 @/lib/utils 无报错

**参考：** tsconfig.json 完整文件, 00-project-overview.md 第303-326行

---

## 提示词 1.4：配置Biome（代码质量工具）

**目标：** 替代ESLint和Prettier，使用更快的Biome

**前置条件：** 完成提示词 1.3

**技术规格：**
- Biome版本：2.2.0
- 功能：Linting + Formatting

**实现提示词（可直接给AI）：**
```
请在dentwise项目根目录创建biome.json文件，内容如下：

{
  "$schema": "https://biomejs.dev/schemas/1.8.3/schema.json",
  "organizeImports": {
    "enabled": true
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "suspicious": {
        "noExplicitAny": "warn"
      },
      "style": {
        "useConst": "error"
      }
    }
  },
  "formatter": {
    "enabled": true,
    "formatWithErrors": false,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "double",
      "semicolons": "asNeeded",
      "trailingCommas": "es5"
    }
  }
}

然后运行：
npm run lint     # 检查代码问题
npm run format   # 格式化代码
```

**验证步骤：**
1. 运行 `npm run lint`，应该看到检查通过或具体错误
2. 故意在代码中写 `let x = 1`，运行lint应该提示使用const
3. 运行 `npm run format`，代码应该被自动格式化
4. 检查格式化后的代码：双引号、无分号、2空格缩进

**参考：** 00-project-overview.md 第82-90行, package.json 第9-10行

---

## 提示词 1.5：配置Next.js

**目标：** 设置图片优化和其他Next.js选项

**前置条件：** 完成提示词 1.4

**技术规格：**
- 允许的图片域名：Unsplash, Clerk, Avatar API
- Turbopack：已启用（在package.json中配置）

**实现提示词（可直接给AI）：**
```
请更新dentwise项目的next.config.ts文件，使用以下配置：

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "images.unsplash.com",
      },
      {
        protocol: "https",
        hostname: "avatar.iran.liara.run",
      },
      {
        protocol: "https",
        hostname: "img.clerk.com",
      },
    ],
    unoptimized: true,
  },
};

export default nextConfig;

说明：
- remotePatterns: 允许从这些域名加载图片
- unoptimized: 禁用Next.js图片优化（某些部署平台需要）
```

**验证步骤：**
1. 运行 `npm run dev`
2. 在页面中使用 Next.js Image 组件测试外部图片加载
3. 确认无CORS错误

**参考：** next.config.ts 完整文件, 00-project-overview.md 第285-300行

---

## 提示词 1.6：数据库Schema设计

**目标：** 创建Prisma Schema定义数据模型

**前置条件：** 完成提示词 1.5

**技术规格：**
- ORM: Prisma 6.16.2
- 数据库: PostgreSQL
- 模型数量: 3个（User, Doctor, Appointment）
- 枚举类型: 2个（Gender, AppointmentStatus）

**实现提示词（可直接给AI）：**
```
请在dentwise项目根目录创建prisma/schema.prisma文件，内容如下：

// Prisma Schema - DentWise数据库模型定义

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// 用户模型（患者）
model User {
  id        String   @id @default(cuid())
  clerkId   String   @unique
  email     String   @unique
  firstName String?
  lastName  String?
  phone     String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // 关系：一个用户可以有多个预约
  appointments Appointment[]

  @@map("users")
}

// 医生模型
model Doctor {
  id         String   @id @default(cuid())
  name       String
  email      String   @unique
  phone      String
  speciality String
  bio        String?
  imageUrl   String
  gender     Gender
  isActive   Boolean  @default(true)
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt

  // 关系：一个医生可以有多个预约
  appointments Appointment[]

  @@map("doctors")
}

// 预约模型
model Appointment {
  id       String            @id @default(cuid())
  date     DateTime
  time     String            // 存储时间字符串，如 "14:30"
  duration Int               @default(30) // 持续时间（分钟）
  status   AppointmentStatus @default(CONFIRMED)
  notes    String?
  reason   String?           // 预约原因
  createdAt DateTime         @default(now())
  updatedAt DateTime         @updatedAt

  // 外键
  userId   String
  doctorId String

  // 关系
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  doctor Doctor @relation(fields: [doctorId], references: [id], onDelete: Cascade)

  @@map("appointments")
}

// 枚举：性别
enum Gender {
  MALE
  FEMALE
}

// 枚举：预约状态
enum AppointmentStatus {
  CONFIRMED
  COMPLETED
}

说明：
- 使用CUID作为主键（比UUID更短、更安全）
- Cascade删除：删除用户或医生时，相关预约也会删除
- updatedAt自动更新
- @@map指定数据库实际表名
```

**验证步骤：**
1. 运行 `npx prisma format` 格式化schema
2. 运行 `npx prisma validate` 验证schema语法
3. 检查控制台无错误信息

**参考：** prisma/schema.prisma 完整文件, 01-database-analysis.md 第30-305行

---

## 提示词 1.7：配置环境变量模板

**目标：** 创建环境变量示例文件

**前置条件：** 完成提示词 1.6

**技术规格：**
- 环境变量数量：8个
- 敏感信息：不提交到Git

**实现提示词（可直接给AI）：**
```
请在dentwise项目根目录创建.env.example文件（示例文件，可提交到Git）：

# ================================
# DentWise 环境变量配置
# ================================

# 认证服务（Clerk）
# 获取地址：https://dashboard.clerk.com
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your_key_here
CLERK_SECRET_KEY=sk_test_your_secret_here

# 数据库连接
# PostgreSQL连接字符串
# 推荐提供商：Neon (https://neon.tech) 或 Supabase (https://supabase.com)
DATABASE_URL=postgresql://username:password@host:5432/database_name

# AI语音助手（Vapi AI）
# 获取地址：https://dashboard.vapi.ai
NEXT_PUBLIC_VAPI_ASSISTANT_ID=your_assistant_id
NEXT_PUBLIC_VAPI_API_KEY=your_vapi_api_key

# 管理员邮箱
# 用于识别管理员权限
ADMIN_EMAIL=admin@example.com

# 邮件服务（Resend）
# 获取地址：https://resend.com/api-keys
RESEND_API_KEY=re_your_resend_api_key

# 应用URL
# 本地开发：http://localhost:3000
# 生产环境：你的实际域名
NEXT_PUBLIC_APP_URL=http://localhost:3000

然后创建.env.local文件（实际使用，不提交到Git）：
复制.env.example的内容，并填入真实的密钥和配置。

最后确认.gitignore包含：
.env*.local
.env
```

**验证步骤：**
1. 确认 .gitignore 包含 .env*.local 和 .env
2. 运行 `git status`，.env.local不应该出现在待提交列表
3. .env.example应该可以提交到Git
4. 创建 .env.local 并填入测试值（暂时可以是占位符）

**参考：** 00-project-overview.md 第338-357行, 04-security-analysis.md 第402-428行

---

## 提示词 1.8：初始化数据库

**目标：** 生成Prisma客户端并连接数据库

**前置条件：**
- 完成提示词 1.7
- 已创建PostgreSQL数据库（Neon/Supabase）
- DATABASE_URL已配置在.env.local

**技术规格：**
- 数据库类型：PostgreSQL 12+
- 初始化方法：prisma db push（开发环境）

**实现提示词（可直接给AI）：**
```
现在需要初始化数据库。请按以下步骤操作：

步骤1：获取数据库（推荐Neon免费层）
访问 https://neon.tech
注册账号，创建新项目
复制连接字符串（类似：postgresql://user:pass@ep-xxx.us-east-2.aws.neon.tech/neondb）
粘贴到.env.local的DATABASE_URL

步骤2：生成Prisma客户端
npx prisma generate

这会在node_modules/@prisma/client生成类型化的查询客户端。

步骤3：推送Schema到数据库
npx prisma db push

这会：
- 创建users、doctors、appointments三张表
- 创建Gender和AppointmentStatus枚举
- 设置所有索引和约束

步骤4：验证数据库
npx prisma studio

这会打开可视化数据库管理界面（http://localhost:5555）
确认三张表已创建且结构正确。

注意事项：
- 生产环境应使用 prisma migrate deploy
- 开发环境使用 prisma db push 更快速
- 每次修改schema.prisma后都需要重新运行 prisma generate 和 db push
```

**验证步骤：**
1. 运行 `npx prisma generate`，检查无错误
2. 运行 `npx prisma db push`，看到表创建成功信息
3. 运行 `npx prisma studio`，在浏览器中查看数据库结构
4. 确认三张表（users, doctors, appointments）存在
5. 检查外键约束和级联删除配置

**参考：** 01-database-analysis.md 第621-675行, 05-deployment-analysis.md 第579-649行

---

## 提示词 1.9：创建Prisma客户端单例

**目标：** 配置全局Prisma客户端，避免开发环境连接过多

**前置条件：** 完成提示词 1.8

**技术规格：**
- 模式：单例模式
- 日志：开发环境启用查询日志

**实现提示词（可直接给AI）：**
```
请在src/lib/prisma.ts创建Prisma客户端单例：

import { PrismaClient } from "@prisma/client"

// 防止Next.js热重载时创建多个Prisma实例
const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === "development" ? ["query", "error", "warn"] : ["error"],
  })

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma
}

说明：
- 开发环境：打印所有SQL查询、错误和警告
- 生产环境：只打印错误
- 单例模式：避免热重载时创建过多连接
```

**验证步骤：**
1. 在任意文件中导入：`import { prisma } from "@/lib/prisma"`
2. 测试查询：`const users = await prisma.user.findMany()`
3. 检查控制台是否打印SQL查询（开发环境）
4. 重启开发服务器多次，确认无连接池溢出错误

**参考：** 01-database-analysis.md 第629-675行, 02-backend-analysis.md 第938-962行

---

## 提示词 1.10：配置Tailwind CSS 4

**目标：** 配置Tailwind样式框架

**前置条件：** 完成提示词 1.9

**技术规格：**
- Tailwind版本：4.x
- PostCSS配置：@tailwindcss/postcss
- 全局样式：App Router模式

**实现提示词（可直接给AI）：**
```
请配置Tailwind CSS 4：

步骤1：创建postcss.config.mjs
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
}

步骤2：更新src/app/globals.css
@import "tailwindcss";

/* 自定义CSS变量 */
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;
    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;
    --primary: 222.2 47.4% 11.2%;
    --primary-foreground: 210 40% 98%;
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;
    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;
    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 222.2 84% 4.9%;
    --radius: 0.5rem;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;
    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;
    --primary: 210 40% 98%;
    --primary-foreground: 222.2 47.4% 11.2%;
    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;
    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;
    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;
    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;
    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 212.7 26.8% 83.9%;
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground;
  }
}

步骤3：在src/lib/utils.ts添加cn工具函数
import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

这个函数用于合并Tailwind类名，处理冲突。
```

**验证步骤：**
1. 运行 `npm run dev`
2. 在页面中使用Tailwind类：`<div className="bg-blue-500 text-white p-4">Test</div>`
3. 检查样式是否生效
4. 测试暗色模式：添加 `dark` 类到html元素
5. 使用cn函数：`cn("bg-red-500", "text-white")` 应该返回合并后的类名

**参考：** 00-project-overview.md 第48-62行, 02-backend-analysis.md 第1216-1235行

---

## 阶段1完成检查清单

完成以上所有提示词后，请验证：

```
[✅] 项目已创建并使用Turbopack
[✅] 所有依赖包已安装（40+7个）
[✅] TypeScript配置正确，@/别名可用
[✅] Biome代码检查和格式化正常
[✅] Next.js配置完成，图片域名已添加
[✅] Prisma Schema已创建（3个模型）
[✅] 数据库已连接并初始化（3张表）
[✅] Prisma客户端单例可用
[✅] Tailwind CSS正常工作
[✅] 环境变量已配置

运行检查：
npm run dev          # 开发服务器启动无错误
npm run lint         # 代码检查通过
npm run build        # 构建成功
npx prisma studio    # 数据库可视化正常
```

**下一步：** 进入阶段2 - 后端实现（02-backend-prompts.md）

---

**文档版本：** 1.0
**生成日期：** 2025-11-16
**基于分析：** 00-project-overview.md, 01-database-analysis.md, 04-security-analysis.md, 05-deployment-analysis.md
