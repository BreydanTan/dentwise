# 🏗️ 架构可视化 | Architecture Visuals

> **文档目标：** 用简单的日常类比和可视化图表，帮助非专业人员理解 DentWise 的技术架构
> **Document Goal:** Use simple daily analogies and visual diagrams to help non-professionals understand DentWise's technical architecture

---

## 📚 目录 | Table of Contents

1. [全局架构 - 餐厅类比](#1-全局架构---餐厅类比)
2. [数据流动 - 外卖配送流程](#2-数据流动---外卖配送流程)
3. [文件组织 - 图书馆分类](#3-文件组织---图书馆分类)
4. [技术栈层次 - 蛋糕层次](#4-技术栈层次---蛋糕层次)
5. [认证流程 - 门禁系统](#5-认证流程---门禁系统)
6. [数据库关系 - 档案柜系统](#6-数据库关系---档案柜系统)

---

## 1. 全局架构 - 餐厅类比

### 中文版 🇨🇳

想象 DentWise 是一家**智能餐厅**：

```
┌─────────────────────────────────────────────────────────────┐
│                        🏢 DentWise 餐厅                      │
└─────────────────────────────────────────────────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
    ┌────▼────┐         ┌─────▼─────┐       ┌─────▼──────┐
    │ 前台区域 │         │  厨房区域  │       │  仓库区域   │
    │ (前端)  │  ◄───►  │  (后端)   │ ◄───► │  (数据库)  │
    └─────────┘         └───────────┘       └────────────┘
    │                   │                   │
    │ - 接待顾客        │ - 处理订单        │ - 存储食材
    │ - 展示菜单        │ - 烹饪菜品        │ - 记录历史
    │ - 收集反馈        │ - 质量控制        │ - 库存管理
    │                   │                   │
    └───────────────────┴───────────────────┴─────────────┘
                              │
                    ┌─────────▼──────────┐
                    │   👥 顾客（用户）   │
                    │  - 患者             │
                    │  - 医生             │
                    │  - 管理员           │
                    └────────────────────┘
```

**角色对应：**
- **前台（前端）** = React + Next.js
  - 顾客看到的界面
  - 菜单展示（页面）
  - 点单系统（表单）

- **厨房（后端）** = Next.js API Routes + Server Actions
  - 处理业务逻辑
  - 验证订单（数据验证）
  - 调用外部服务（支付、邮件）

- **仓库（数据库）** = PostgreSQL + Prisma
  - 存储所有数据
  - 用户信息、预约记录
  - 按需提取数据

- **传菜员（API）** = HTTP Requests / Server Actions
  - 前台和厨房之间的沟通桥梁
  - 传递订单（请求）
  - 送回菜品（响应）

### English Version 🇺🇸

Imagine DentWise as a **Smart Restaurant**:

```
┌─────────────────────────────────────────────────────────────┐
│                   🏢 DentWise Restaurant                     │
└─────────────────────────────────────────────────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
    ┌────▼────┐         ┌─────▼─────┐       ┌─────▼──────┐
    │  Front  │         │  Kitchen  │       │  Storage   │
    │  Desk   │  ◄───►  │  (Backend)│ ◄───► │ (Database) │
    └─────────┘         └───────────┘       └────────────┘
    │                   │                   │
    │ - Greet guests    │ - Process orders  │ - Store ingredients
    │ - Show menus      │ - Cook dishes     │ - Record history
    │ - Collect feedback│ - Quality control │ - Inventory mgmt
    │                   │                   │
    └───────────────────┴───────────────────┴─────────────┘
                              │
                    ┌─────────▼──────────┐
                    │   👥 Customers     │
                    │  - Patients        │
                    │  - Doctors         │
                    │  - Admins          │
                    └────────────────────┘
```

**Role Mapping:**
- **Front Desk (Frontend)** = React + Next.js
  - Customer-facing interface
  - Menu display (pages)
  - Ordering system (forms)

- **Kitchen (Backend)** = Next.js API Routes + Server Actions
  - Process business logic
  - Validate orders (data validation)
  - Call external services (payment, email)

- **Storage (Database)** = PostgreSQL + Prisma
  - Store all data
  - User info, appointment records
  - Retrieve data on demand

- **Waiter (API)** = HTTP Requests / Server Actions
  - Communication bridge
  - Pass orders (requests)
  - Deliver dishes (responses)

---

## 2. 数据流动 - 外卖配送流程

### 中文版 🇨🇳

从**用户点击按钮**到**看到结果**的完整流程，就像点外卖一样：

```
🙍 用户操作                 📱 前端                🔧 后端              🗄️ 数据库
   │                        │                    │                   │
   │ 1. 点击"预约"按钮      │                    │                   │
   ├────────────────────────►│                    │                   │
   │                        │ 2. 收集表单数据    │                   │
   │                        │    (医生、时间)    │                   │
   │                        │                    │                   │
   │                        │ 3. 发送预约请求    │                   │
   │                        ├────────────────────►│                   │
   │                        │                    │ 4. 验证数据       │
   │                        │                    │    - 时间格式     │
   │                        │                    │    - 用户权限     │
   │                        │                    │                   │
   │                        │                    │ 5. 查询医生可用性 │
   │                        │                    ├───────────────────►│
   │                        │                    │◄───────────────────┤
   │                        │                    │   返回：可预约     │
   │                        │                    │                   │
   │                        │                    │ 6. 创建预约记录   │
   │                        │                    ├───────────────────►│
   │                        │                    │◄───────────────────┤
   │                        │                    │   返回：预约ID    │
   │                        │                    │                   │
   │                        │                    │ 7. 发送确认邮件   │
   │                        │                    │    (调用Resend)   │
   │                        │                    │                   │
   │                        │ 8. 返回成功响应    │                   │
   │                        │◄────────────────────┤                   │
   │                        │                    │                   │
   │ 9. 显示成功消息        │                    │                   │
   │◄────────────────────────┤                    │                   │
   │   "预约成功！"         │                    │                   │
   │                        │                    │                   │
```

**时间线：**
1. **0ms** - 用户点击
2. **10ms** - 前端收集数据
3. **50ms** - 发送请求到后端
4. **100ms** - 后端验证数据
5. **200ms** - 查询数据库
6. **300ms** - 写入数据库
7. **500ms** - 发送邮件
8. **550ms** - 返回前端
9. **600ms** - 用户看到结果

**实际代码位置：**
- **步骤1-3**: `src/app/appointments/new/page.tsx:45-67`
- **步骤4-7**: `src/app/api/appointments/route.ts:12-89`
- **步骤5-6**: `src/lib/db.ts:34-56` (Prisma queries)
- **步骤7**: `src/lib/email.ts:23-45` (Resend integration)

### English Version 🇺🇸

The complete flow from **user clicks button** to **sees result**, like ordering takeout:

```
🙍 User Action              📱 Frontend            🔧 Backend           🗄️ Database
   │                        │                    │                   │
   │ 1. Click "Book Now"    │                    │                   │
   ├────────────────────────►│                    │                   │
   │                        │ 2. Collect form    │                   │
   │                        │    data (doctor,   │                   │
   │                        │    time)           │                   │
   │                        │                    │                   │
   │                        │ 3. Send booking    │                   │
   │                        │    request         │                   │
   │                        ├────────────────────►│                   │
   │                        │                    │ 4. Validate data  │
   │                        │                    │    - Time format  │
   │                        │                    │    - User auth    │
   │                        │                    │                   │
   │                        │                    │ 5. Check doctor   │
   │                        │                    │    availability   │
   │                        │                    ├───────────────────►│
   │                        │                    │◄───────────────────┤
   │                        │                    │   Return: Available│
   │                        │                    │                   │
   │                        │                    │ 6. Create booking │
   │                        │                    ├───────────────────►│
   │                        │                    │◄───────────────────┤
   │                        │                    │   Return: ID      │
   │                        │                    │                   │
   │                        │                    │ 7. Send email     │
   │                        │                    │    (via Resend)   │
   │                        │                    │                   │
   │                        │ 8. Return success  │                   │
   │                        │◄────────────────────┤                   │
   │                        │                    │                   │
   │ 9. Show success msg    │                    │                   │
   │◄────────────────────────┤                    │                   │
   │   "Booked!"            │                    │                   │
   │                        │                    │                   │
```

**Timeline:**
1. **0ms** - User clicks
2. **10ms** - Frontend collects data
3. **50ms** - Send request to backend
4. **100ms** - Backend validates
5. **200ms** - Query database
6. **300ms** - Write to database
7. **500ms** - Send email
8. **550ms** - Return to frontend
9. **600ms** - User sees result

**Actual Code Locations:**
- **Steps 1-3**: `src/app/appointments/new/page.tsx:45-67`
- **Steps 4-7**: `src/app/api/appointments/route.ts:12-89`
- **Steps 5-6**: `src/lib/db.ts:34-56` (Prisma queries)
- **Step 7**: `src/lib/email.ts:23-45` (Resend integration)

---

## 3. 文件组织 - 图书馆分类

### 中文版 🇨🇳

DentWise 的文件夹就像一个**精心分类的图书馆**：

```
📚 DentWise 图书馆
│
├── 📖 src/                         【主书架区域】
│   │
│   ├── 📂 app/                     【书籍区 - 所有页面和API】
│   │   ├── (auth)/                【认证专区 - 登录/注册书籍】
│   │   │   ├── sign-in/           登录指南
│   │   │   └── sign-up/           注册指南
│   │   │
│   │   ├── appointments/          【预约管理专区】
│   │   │   ├── new/               创建预约
│   │   │   └── [id]/              查看单个预约
│   │   │
│   │   ├── api/                   【服务窗口 - API端点】
│   │   │   ├── appointments/      预约API
│   │   │   ├── users/             用户API
│   │   │   └── webhooks/          外部服务回调
│   │   │
│   │   ├── dashboard/             【仪表板专区】
│   │   │   ├── page.tsx           患者仪表板
│   │   │   └── admin/             管理员仪表板
│   │   │
│   │   ├── layout.tsx             【总布局框架】
│   │   └── page.tsx               【首页/欢迎页】
│   │
│   ├── 📂 components/             【可复用组件区 - 标准化模块】
│   │   ├── ui/                    基础UI组件（按钮、表单等）
│   │   ├── layout/                布局组件（导航、侧边栏）
│   │   └── features/              功能组件（预约卡片、用户卡片）
│   │
│   ├── 📂 lib/                    【工具书区 - 辅助函数】
│   │   ├── db.ts                  数据库连接工具
│   │   ├── email.ts               邮件发送工具
│   │   ├── utils.ts               通用工具函数
│   │   └── validations.ts         数据验证规则
│   │
│   ├── 📂 hooks/                  【自定义React钩子】
│   │   ├── use-appointments.ts    预约相关钩子
│   │   └── use-user.ts            用户信息钩子
│   │
│   └── 📂 types/                  【类型定义区】
│       └── index.ts               TypeScript类型定义
│
├── 📂 prisma/                     【数据库蓝图区】
│   └── schema.prisma              数据库结构定义
│
├── 📂 public/                     【公共阅览区 - 静态资源】
│   ├── images/                    图片资源
│   └── icons/                     图标资源
│
└── 📂 project-mastery/            【学习资料区】
    ├── analysis/                  项目分析文档
    ├── specifications/            规格说明书
    └── teaching-guide/            教学指南（你正在读的这个！）
```

**查找文件的方法：**

| 我想找...                 | 去这里看                           |
|--------------------------|-----------------------------------|
| 某个页面的代码            | `src/app/[页面名]/page.tsx`       |
| API端点                  | `src/app/api/[功能]/route.ts`     |
| 可复用的按钮/表单组件     | `src/components/ui/`              |
| 数据库查询代码            | `src/lib/db.ts` 或相关API路由     |
| 邮件模板                 | `src/lib/email.ts`                |
| 数据库表结构              | `prisma/schema.prisma`            |

### English Version 🇺🇸

DentWise's file structure is like a **well-organized library**:

```
📚 DentWise Library
│
├── 📖 src/                         【Main Shelf Area】
│   │
│   ├── 📂 app/                     【Book Section - All pages & APIs】
│   │   ├── (auth)/                【Auth Section - Login/Register】
│   │   │   ├── sign-in/           Sign-in guide
│   │   │   └── sign-up/           Sign-up guide
│   │   │
│   │   ├── appointments/          【Appointment Management】
│   │   │   ├── new/               Create appointment
│   │   │   └── [id]/              View single appointment
│   │   │
│   │   ├── api/                   【Service Desk - API endpoints】
│   │   │   ├── appointments/      Appointment API
│   │   │   ├── users/             User API
│   │   │   └── webhooks/          External service callbacks
│   │   │
│   │   ├── dashboard/             【Dashboard Section】
│   │   │   ├── page.tsx           Patient dashboard
│   │   │   └── admin/             Admin dashboard
│   │   │
│   │   ├── layout.tsx             【Main Layout Frame】
│   │   └── page.tsx               【Homepage/Welcome】
│   │
│   ├── 📂 components/             【Reusable Components - Standard Modules】
│   │   ├── ui/                    Base UI (buttons, forms, etc.)
│   │   ├── layout/                Layout (nav, sidebar)
│   │   └── features/              Feature components (cards, etc.)
│   │
│   ├── 📂 lib/                    【Utility Section - Helper Functions】
│   │   ├── db.ts                  Database connection
│   │   ├── email.ts               Email utilities
│   │   ├── utils.ts               Common utilities
│   │   └── validations.ts         Validation rules
│   │
│   ├── 📂 hooks/                  【Custom React Hooks】
│   │   ├── use-appointments.ts    Appointment hooks
│   │   └── use-user.ts            User info hooks
│   │
│   └── 📂 types/                  【Type Definitions】
│       └── index.ts               TypeScript types
│
├── 📂 prisma/                     【Database Blueprint】
│   └── schema.prisma              Database schema
│
├── 📂 public/                     【Public Reading Area - Static Assets】
│   ├── images/                    Image assets
│   └── icons/                     Icon assets
│
└── 📂 project-mastery/            【Learning Materials】
    ├── analysis/                  Project analysis
    ├── specifications/            Specifications
    └── teaching-guide/            Teaching guides (you're here!)
```

**How to Find Files:**

| I want to find...           | Look here                         |
|----------------------------|-----------------------------------|
| A page's code              | `src/app/[page-name]/page.tsx`    |
| API endpoints              | `src/app/api/[feature]/route.ts`  |
| Reusable button/form       | `src/components/ui/`              |
| Database queries           | `src/lib/db.ts` or API routes     |
| Email templates            | `src/lib/email.ts`                |
| Database table structure   | `prisma/schema.prisma`            |

---

## 4. 技术栈层次 - 蛋糕层次

### 中文版 🇨🇳

DentWise 的技术栈就像一个**多层蛋糕**，每层都有特定的作用：

```
┌──────────────────────────────────────────────────────────┐
│  🎨 装饰层 (Styling Layer)                                │
│  ─────────────────────────────────────────────────────   │
│  Tailwind CSS + Shadcn/ui                                │
│  作用：让页面变漂亮，就像蛋糕上的奶油和水果               │
│                                                          │
│  实际体现：                                               │
│  <Button className="bg-blue-500 hover:bg-blue-600">     │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  🖼️ 展示层 (UI Layer)                                     │
│  ─────────────────────────────────────────────────────   │
│  React 19 + TypeScript                                   │
│  作用：用户看到的界面，就像蛋糕顶层的可见部分             │
│                                                          │
│  实际体现：                                               │
│  - 页面组件 (src/app/*/page.tsx)                         │
│  - UI组件 (src/components/ui/*)                          │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  ⚙️ 框架层 (Framework Layer)                              │
│  ─────────────────────────────────────────────────────   │
│  Next.js 15 (App Router)                                 │
│  作用：粘合前后端，就像蛋糕夹层的果酱                     │
│                                                          │
│  实际体现：                                               │
│  - Server Components（服务端渲染）                       │
│  - Server Actions（服务端函数）                          │
│  - API Routes（API路由）                                 │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  🔧 业务逻辑层 (Business Logic Layer)                     │
│  ─────────────────────────────────────────────────────   │
│  API Routes + Server Actions + Clerk                     │
│  作用：处理实际业务，就像蛋糕的主体蛋糕胚                 │
│                                                          │
│  实际体现：                                               │
│  - 预约创建逻辑 (src/app/api/appointments/route.ts)      │
│  - 用户认证 (Clerk middleware)                           │
│  - 数据验证 (Zod schemas)                                │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  💾 数据访问层 (Data Access Layer)                        │
│  ─────────────────────────────────────────────────────   │
│  Prisma ORM                                              │
│  作用：和数据库沟通的翻译官，就像蛋糕下的托盘             │
│                                                          │
│  实际体现：                                               │
│  prisma.appointment.create({ ... })                      │
│  prisma.user.findUnique({ ... })                         │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  🗄️ 数据层 (Data Layer)                                   │
│  ─────────────────────────────────────────────────────   │
│  PostgreSQL                                              │
│  作用：存储所有数据，就像蛋糕最底层的盘子                 │
│                                                          │
│  实际存储：                                               │
│  - Users 表 (用户信息)                                    │
│  - Appointments 表 (预约记录)                            │
│  - Doctors 表 (医生信息)                                  │
└──────────────────────────────────────────────────────────┘

           🌐 外部服务层 (External Services)
           ─────────────────────────────────
           挂在蛋糕周围的装饰：
           • Resend (邮件服务) - 像送货员
           • Vapi AI (语音助手) - 像客服人员
           • Clerk (认证服务) - 像保安
```

**每层的文件位置：**

| 层次            | 文件位置                         | 关键文件                    |
|----------------|----------------------------------|----------------------------|
| 装饰层          | `src/components/ui/`             | `button.tsx`, `input.tsx`  |
| 展示层          | `src/app/*/page.tsx`             | 所有页面组件                |
| 框架层          | `next.config.ts`, `src/app/`     | `layout.tsx`, `route.ts`   |
| 业务逻辑层      | `src/app/api/`, `src/lib/`       | `route.ts`, `actions.ts`   |
| 数据访问层      | `src/lib/db.ts`, `prisma/`       | `schema.prisma`            |
| 数据层          | PostgreSQL (云端数据库)          | -                          |

### English Version 🇺🇸

DentWise's tech stack is like a **multi-layer cake**, each layer serves a purpose:

```
┌──────────────────────────────────────────────────────────┐
│  🎨 Decoration Layer (Styling)                            │
│  ─────────────────────────────────────────────────────   │
│  Tailwind CSS + Shadcn/ui                                │
│  Purpose: Make pages beautiful, like frosting on cake    │
│                                                          │
│  Manifests as:                                           │
│  <Button className="bg-blue-500 hover:bg-blue-600">     │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  🖼️ Presentation Layer (UI)                              │
│  ─────────────────────────────────────────────────────   │
│  React 19 + TypeScript                                   │
│  Purpose: What users see, like the visible top layer     │
│                                                          │
│  Manifests as:                                           │
│  - Page components (src/app/*/page.tsx)                  │
│  - UI components (src/components/ui/*)                   │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  ⚙️ Framework Layer                                       │
│  ─────────────────────────────────────────────────────   │
│  Next.js 15 (App Router)                                 │
│  Purpose: Glues frontend/backend, like jam between layers│
│                                                          │
│  Manifests as:                                           │
│  - Server Components (SSR)                               │
│  - Server Actions (server functions)                     │
│  - API Routes (API endpoints)                            │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  🔧 Business Logic Layer                                  │
│  ─────────────────────────────────────────────────────   │
│  API Routes + Server Actions + Clerk                     │
│  Purpose: Handle actual business, like main sponge       │
│                                                          │
│  Manifests as:                                           │
│  - Appointment logic (src/app/api/appointments/route.ts) │
│  - User auth (Clerk middleware)                          │
│  - Data validation (Zod schemas)                         │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  💾 Data Access Layer                                     │
│  ─────────────────────────────────────────────────────   │
│  Prisma ORM                                              │
│  Purpose: Translate to DB, like cake stand               │
│                                                          │
│  Manifests as:                                           │
│  prisma.appointment.create({ ... })                      │
│  prisma.user.findUnique({ ... })                         │
└──────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────┐
│  🗄️ Data Layer                                            │
│  ─────────────────────────────────────────────────────   │
│  PostgreSQL                                              │
│  Purpose: Store all data, like bottom plate              │
│                                                          │
│  Actual storage:                                         │
│  - Users table                                           │
│  - Appointments table                                    │
│  - Doctors table                                         │
└──────────────────────────────────────────────────────────┘

           🌐 External Services Layer
           ─────────────────────────────────
           Decorations around the cake:
           • Resend (email) - like delivery
           • Vapi AI (voice) - like customer service
           • Clerk (auth) - like security guard
```

**File Locations by Layer:**

| Layer           | File Location                    | Key Files                  |
|-----------------|----------------------------------|----------------------------|
| Decoration      | `src/components/ui/`             | `button.tsx`, `input.tsx`  |
| Presentation    | `src/app/*/page.tsx`             | All page components        |
| Framework       | `next.config.ts`, `src/app/`     | `layout.tsx`, `route.ts`   |
| Business Logic  | `src/app/api/`, `src/lib/`       | `route.ts`, `actions.ts`   |
| Data Access     | `src/lib/db.ts`, `prisma/`       | `schema.prisma`            |
| Data            | PostgreSQL (cloud database)      | -                          |

---

## 5. 认证流程 - 门禁系统

### 中文版 🇨🇳

用户登录就像进入一个**有多重门禁的大楼**：

```
👤 用户访问网站
    │
    ├─► 访问公开页面？ (首页、关于页)
    │   └─► ✅ 直接通过，无需验证
    │
    └─► 访问受保护页面？ (仪表板、预约)
        │
        ▼
    ┌─────────────────────────────────────┐
    │  🚪 第一道门：Clerk Middleware       │
    │  检查：用户是否已登录？              │
    └─────────────────────────────────────┘
        │
        ├─► ❌ 未登录
        │   └─► 重定向到 /sign-in
        │
        └─► ✅ 已登录
            │
            ▼
    ┌─────────────────────────────────────┐
    │  🔑 第二道门：Session验证            │
    │  检查：Session是否有效？             │
    └─────────────────────────────────────┘
        │
        ├─► ❌ Session过期
        │   └─► 重定向到 /sign-in
        │
        └─► ✅ Session有效
            │
            ▼
    ┌─────────────────────────────────────┐
    │  👥 第三道门：角色权限检查           │
    │  检查：用户有权限吗？                │
    └─────────────────────────────────────┘
        │
        ├─► ❌ 患者访问管理员页面
        │   └─► 显示 "403 Forbidden"
        │
        └─► ✅ 权限匹配
            │
            ▼
    ┌─────────────────────────────────────┐
    │  📄 允许访问页面                     │
    │  加载用户专属数据                    │
    └─────────────────────────────────────┘
```

**登录过程详解：**

```
1. 用户点击"登录"
   ↓
2. 跳转到 Clerk 登录页面
   /sign-in
   ↓
3. 用户输入邮箱密码 / 选择Google登录
   ↓
4. Clerk验证凭据
   ↓
5. 验证成功，Clerk创建Session
   ↓
6. 浏览器存储Session Token (Cookie)
   ↓
7. 重定向回原页面或仪表板
   ↓
8. 后续请求自动携带Token
   ↓
9. 后端从Token中提取用户信息
```

**实际代码位置：**
- **Middleware配置**: `src/middleware.ts:5-23`
- **保护路由列表**: `src/middleware.ts:12-18`
- **登录页面**: `src/app/(auth)/sign-in/[[...sign-in]]/page.tsx`
- **角色检查**: `src/lib/auth.ts:45-67`

### English Version 🇺🇸

User login is like entering a **building with multiple security gates**:

```
👤 User visits website
    │
    ├─► Access public page? (home, about)
    │   └─► ✅ Direct pass, no verification
    │
    └─► Access protected page? (dashboard, appointments)
        │
        ▼
    ┌─────────────────────────────────────┐
    │  🚪 First Gate: Clerk Middleware     │
    │  Check: Is user logged in?           │
    └─────────────────────────────────────┘
        │
        ├─► ❌ Not logged in
        │   └─► Redirect to /sign-in
        │
        └─► ✅ Logged in
            │
            ▼
    ┌─────────────────────────────────────┐
    │  🔑 Second Gate: Session Validation  │
    │  Check: Is session valid?            │
    └─────────────────────────────────────┘
        │
        ├─► ❌ Session expired
        │   └─► Redirect to /sign-in
        │
        └─► ✅ Session valid
            │
            ▼
    ┌─────────────────────────────────────┐
    │  👥 Third Gate: Role Permission      │
    │  Check: User has permission?         │
    └─────────────────────────────────────┘
        │
        ├─► ❌ Patient accessing admin page
        │   └─► Show "403 Forbidden"
        │
        └─► ✅ Permission matched
            │
            ▼
    ┌─────────────────────────────────────┐
    │  📄 Allow page access                │
    │  Load user-specific data             │
    └─────────────────────────────────────┘
```

**Login Process Detailed:**

```
1. User clicks "Sign In"
   ↓
2. Redirect to Clerk sign-in page
   /sign-in
   ↓
3. User enters email/password or chooses Google
   ↓
4. Clerk validates credentials
   ↓
5. Validation success, Clerk creates Session
   ↓
6. Browser stores Session Token (Cookie)
   ↓
7. Redirect to original page or dashboard
   ↓
8. Subsequent requests auto-carry Token
   ↓
9. Backend extracts user info from Token
```

**Actual Code Locations:**
- **Middleware config**: `src/middleware.ts:5-23`
- **Protected routes**: `src/middleware.ts:12-18`
- **Sign-in page**: `src/app/(auth)/sign-in/[[...sign-in]]/page.tsx`
- **Role check**: `src/lib/auth.ts:45-67`

---

## 6. 数据库关系 - 档案柜系统

### 中文版 🇨🇳

DentWise 的数据库就像一个**智能档案柜**，不同的抽屉（表）之间通过档案编号（外键）关联：

```
┌─────────────────────────────────────────────────────────────┐
│                      🗄️ DentWise 档案柜                      │
└─────────────────────────────────────────────────────────────┘

┌────────────────────┐
│ 👤 用户档案柜       │  主键: id
│ (User)             │
├────────────────────┤
│ □ id: "user_123"   │  ◄──────┐
│ □ email            │         │ 关联
│ □ name             │         │
│ □ role             │         │
└────────────────────┘         │
        │                      │
        │ 一个用户              │
        │ 可以有               │
        │ 多个预约              │
        ▼                      │
┌────────────────────┐         │
│ 📅 预约档案柜       │  主键: id  │
│ (Appointment)      │         │
├────────────────────┤         │
│ □ id: "appt_456"   │         │
│ □ userId ──────────┼─────────┘ 外键: 指向User.id
│ □ doctorId ────────┼─────────┐ 外键: 指向Doctor.id
│ □ date             │         │
│ □ time             │         │
│ □ status           │         │
└────────────────────┘         │
                               │
                               │
                               │
┌────────────────────┐         │
│ 👨‍⚕️ 医生档案柜      │  主键: id  │
│ (Doctor)           │         │
├────────────────────┤         │
│ □ id: "doc_789"    │  ◄──────┘
│ □ name             │
│ □ specialty        │
│ □ available        │
└────────────────────┘
        │
        │ 一个医生
        │ 可以有
        │ 多个预约
        ▼
┌────────────────────┐
│ 📅 预约档案柜       │
│ (Appointment)      │
│ [关联多个预约]     │
└────────────────────┘
```

**关系类型解释：**

1. **一对多关系** (One-to-Many)
   ```
   一个用户 ──► 多个预约
   一个医生 ──► 多个预约

   就像：
   - 一个人 → 可以有多次预约
   - 一个医生 → 可以接待多个患者
   ```

2. **查询示例**
   ```typescript
   // 查询用户的所有预约 (从档案柜中找出所有相关档案)
   const userAppointments = await prisma.appointment.findMany({
     where: { userId: "user_123" },
     include: {
       doctor: true  // 同时拿出关联的医生档案
     }
   })

   // 结果就像：
   // 用户档案 + [预约档案1 + 医生档案1, 预约档案2 + 医生档案2, ...]
   ```

**实际数据示例：**

```
User表：
┌──────────┬──────────────────┬──────────┬──────────┐
│ id       │ email            │ name     │ role     │
├──────────┼──────────────────┼──────────┼──────────┤
│ user_123 │ john@email.com   │ John Doe │ patient  │
└──────────┴──────────────────┴──────────┴──────────┘
     │
     │ userId
     ▼
Appointment表：
┌──────────┬──────────┬──────────┬────────────┬─────────┬──────────┐
│ id       │ userId   │ doctorId │ date       │ time    │ status   │
├──────────┼──────────┼──────────┼────────────┼─────────┼──────────┤
│ appt_456 │ user_123 │ doc_789  │ 2025-12-01 │ 10:00   │ confirmed│
│ appt_789 │ user_123 │ doc_456  │ 2025-12-05 │ 14:00   │ pending  │
└──────────┴──────────┴──────────┴────────────┴─────────┴──────────┘
                          │ doctorId
                          ▼
Doctor表：
┌──────────┬───────────────┬─────────────┬───────────┐
│ id       │ name          │ specialty   │ available │
├──────────┼───────────────┼─────────────┼───────────┤
│ doc_789  │ Dr. Smith     │ Orthodontics│ true      │
│ doc_456  │ Dr. Johnson   │ General     │ true      │
└──────────┴───────────────┴─────────────┴───────────┘
```

**完整关系图：**

```
                ┌─────────────┐
                │    User     │
                │   (用户)    │
                └──────┬──────┘
                       │
                       │ 1:N (一对多)
                       │
                       ▼
                ┌─────────────┐
                │ Appointment │  ◄─── status (confirmed, pending, cancelled)
                │   (预约)    │
                └──────┬──────┘
                       │
                       │ N:1 (多对一)
                       │
                       ▼
                ┌─────────────┐
                │   Doctor    │
                │   (医生)    │
                └─────────────┘
```

**代码位置：**
- **数据模型定义**: `prisma/schema.prisma:1-120`
- **关系查询示例**: `src/lib/db.ts:67-89`
- **预约创建逻辑**: `src/app/api/appointments/route.ts:34-67`

### English Version 🇺🇸

DentWise's database is like a **smart filing cabinet**, different drawers (tables) linked by file numbers (foreign keys):

```
┌─────────────────────────────────────────────────────────────┐
│                   🗄️ DentWise Filing Cabinet                │
└─────────────────────────────────────────────────────────────┘

┌────────────────────┐
│ 👤 User Files       │  Primary Key: id
│ (User)             │
├────────────────────┤
│ □ id: "user_123"   │  ◄──────┐
│ □ email            │         │ Reference
│ □ name             │         │
│ □ role             │         │
└────────────────────┘         │
        │                      │
        │ One user             │
        │ can have             │
        │ many appointments    │
        ▼                      │
┌────────────────────┐         │
│ 📅 Appointment Files│  Primary Key: id
│ (Appointment)      │         │
├────────────────────┤         │
│ □ id: "appt_456"   │         │
│ □ userId ──────────┼─────────┘ Foreign Key: → User.id
│ □ doctorId ────────┼─────────┐ Foreign Key: → Doctor.id
│ □ date             │         │
│ □ time             │         │
│ □ status           │         │
└────────────────────┘         │
                               │
                               │
                               │
┌────────────────────┐         │
│ 👨‍⚕️ Doctor Files    │  Primary Key: id
│ (Doctor)           │         │
├────────────────────┤         │
│ □ id: "doc_789"    │  ◄──────┘
│ □ name             │
│ □ specialty        │
│ □ available        │
└────────────────────┘
        │
        │ One doctor
        │ can have
        │ many appointments
        ▼
┌────────────────────┐
│ 📅 Appointment Files│
│ (Appointment)      │
│ [Multiple links]   │
└────────────────────┘
```

**Relationship Types:**

1. **One-to-Many Relationship**
   ```
   One user ──► Many appointments
   One doctor ──► Many appointments

   Like:
   - One person → can have multiple bookings
   - One doctor → can see multiple patients
   ```

2. **Query Examples**
   ```typescript
   // Find all appointments for a user
   const userAppointments = await prisma.appointment.findMany({
     where: { userId: "user_123" },
     include: {
       doctor: true  // Also fetch related doctor files
     }
   })

   // Result like:
   // User file + [Appt1 + Doctor1, Appt2 + Doctor2, ...]
   ```

**Actual Data Example:**

```
User Table:
┌──────────┬──────────────────┬──────────┬──────────┐
│ id       │ email            │ name     │ role     │
├──────────┼──────────────────┼──────────┼──────────┤
│ user_123 │ john@email.com   │ John Doe │ patient  │
└──────────┴──────────────────┴──────────┴──────────┘
     │
     │ userId
     ▼
Appointment Table:
┌──────────┬──────────┬──────────┬────────────┬─────────┬──────────┐
│ id       │ userId   │ doctorId │ date       │ time    │ status   │
├──────────┼──────────┼──────────┼────────────┼─────────┼──────────┤
│ appt_456 │ user_123 │ doc_789  │ 2025-12-01 │ 10:00   │ confirmed│
│ appt_789 │ user_123 │ doc_456  │ 2025-12-05 │ 14:00   │ pending  │
└──────────┴──────────┴──────────┴────────────┴─────────┴──────────┘
                          │ doctorId
                          ▼
Doctor Table:
┌──────────┬───────────────┬─────────────┬───────────┐
│ id       │ name          │ specialty   │ available │
├──────────┼───────────────┼─────────────┼───────────┤
│ doc_789  │ Dr. Smith     │ Orthodontics│ true      │
│ doc_456  │ Dr. Johnson   │ General     │ true      │
└──────────┴───────────────┴─────────────┴───────────┘
```

**Complete Relationship Diagram:**

```
                ┌─────────────┐
                │    User     │
                └──────┬──────┘
                       │
                       │ 1:N (One-to-Many)
                       │
                       ▼
                ┌─────────────┐
                │ Appointment │  ◄─── status (confirmed, pending, cancelled)
                └──────┬──────┘
                       │
                       │ N:1 (Many-to-One)
                       │
                       ▼
                ┌─────────────┐
                │   Doctor    │
                └─────────────┘
```

**Code Locations:**
- **Data models**: `prisma/schema.prisma:1-120`
- **Relationship queries**: `src/lib/db.ts:67-89`
- **Appointment creation**: `src/app/api/appointments/route.ts:34-67`

---

## 📝 文档结束 | End of Document

### 下一步 | Next Steps

1. **理解概念** → 阅读 `02-concept-dictionary.md`
2. **开始实践** → 学习 `03-stage1-foundation.md`
3. **查看规格** → 参考 `../specifications/PROJECT_SPEC_CN.md`

### 反馈 | Feedback

如果某个类比不够清晰，或者你想添加更多可视化内容，请提交Issue！

If any analogy is unclear or you want more visualizations, please submit an Issue!

---

**生成信息 | Document Info:**
- 版本 | Version: v1.0
- 日期 | Date: 2025-11-17
- 基于 | Based on: DentWise v1.0

**祝学习愉快！| Happy Learning!** 🚀
