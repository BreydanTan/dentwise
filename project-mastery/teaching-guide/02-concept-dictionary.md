# 📖 概念词典 | Concept Dictionary

> **文档目标：** 用日常生活类比解释 DentWise 中的所有技术术语
> **Document Goal:** Explain all technical terms in DentWise using everyday analogies

---

## 📚 使用说明 | How to Use

每个概念包含：
- 🎯 简单解释 (日常类比)
- 💼 在项目中的作用
- 📍 代码位置
- 🔗 相关概念
- 📚 学习资源

Each concept includes:
- 🎯 Simple explanation (everyday analogy)
- 💼 Purpose in this project
- 📍 Code location
- 🔗 Related concepts
- 📚 Learning resources

---

## 目录 | Table of Contents

### A-C
- [API (Application Programming Interface)](#api-application-programming-interface)
- [API Route](#api-route)
- [Appointment (预约)](#appointment-预约)
- [Authentication (认证)](#authentication-认证)
- [Authorization (授权)](#authorization-授权)
- [Backend (后端)](#backend-后端)
- [Client Component (客户端组件)](#client-component-客户端组件)
- [Clerk](#clerk)
- [Component (组件)](#component-组件)

### D-H
- [Database (数据库)](#database-数据库)
- [ER Diagram (实体关系图)](#er-diagram-实体关系图)
- [Foreign Key (外键)](#foreign-key-外键)
- [Frontend (前端)](#frontend-前端)
- [Hook (钩子)](#hook-钩子)

### M-P
- [Middleware (中间件)](#middleware-中间件)
- [Next.js](#nextjs)
- [ORM (Object-Relational Mapping)](#orm-object-relational-mapping)
- [PostgreSQL](#postgresql)
- [Primary Key (主键)](#primary-key-主键)
- [Prisma](#prisma)
- [Props](#props)

### R-S
- [React](#react)
- [Resend](#resend)
- [Route (路由)](#route-路由)
- [Schema (模式)](#schema-模式)
- [Server Action](#server-action)
- [Server Component (服务端组件)](#server-component-服务端组件)
- [Session (会话)](#session-会话)
- [State (状态)](#state-状态)

### T-Z
- [Tailwind CSS](#tailwind-css)
- [TypeScript](#typescript)
- [Vapi AI](#vapi-ai)
- [Webhook](#webhook)
- [Zod](#zod)

---

## A-C

### API (Application Programming Interface)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**餐厅菜单**
- 菜单列出了所有你可以点的菜（功能）
- 你不需要知道厨房怎么做菜，只需要点单
- API就是"软件的菜单"，列出所有可用的功能

**English:** Like a **restaurant menu**
- Menu lists all dishes you can order (features)
- You don't need to know how kitchen cooks, just order
- API is "software menu" listing all available features

#### 💼 在本项目中的作用 | Purpose in This Project

DentWise 的 API 提供15个"菜单项"（端点），包括：
- `/api/appointments` - 预约管理
- `/api/users` - 用户管理
- `/api/doctors` - 医生信息

DentWise's API provides 15 "menu items" (endpoints):
- `/api/appointments` - Appointment management
- `/api/users` - User management
- `/api/doctors` - Doctor information

#### 📍 代码位置 | Code Location

- API定义: `src/app/api/*/route.ts`
- 使用示例: `src/app/dashboard/page.tsx:34-45`

#### 🔗 相关概念 | Related Concepts

- [API Route](#api-route)
- [Backend](#backend-后端)
- [Server Action](#server-action)

#### 📚 学习资源 | Learning Resources

- [MDN Web API Guide](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction)
- 中文: [API 是什么？](https://www.runoob.com/w3cnote/restful-architecture.html)

---

### API Route

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**服务窗口的编号**
- 银行有1号窗口（存款）、2号窗口（取款）
- 每个窗口处理不同的业务
- API Route 就是不同的"服务窗口"

**English:** Like **service counter numbers**
- Bank has Counter 1 (deposit), Counter 2 (withdraw)
- Each counter handles different tasks
- API Route is different "service counters"

#### 💼 在本项目中的作用 | Purpose in This Project

```
/api/appointments       → 预约服务窗口 | Appointment counter
/api/users             → 用户服务窗口 | User counter
/api/webhooks/clerk    → Clerk回调窗口 | Clerk webhook counter
```

#### 📍 代码位置 | Code Location

```
src/app/api/
├── appointments/
│   └── route.ts          ← GET, POST, PUT, DELETE预约
├── users/
│   └── route.ts          ← 用户相关操作
└── webhooks/
    └── clerk/
        └── route.ts      ← 处理Clerk事件
```

#### 🔗 相关概念 | Related Concepts

- [API](#api-application-programming-interface)
- [Server Action](#server-action)
- [HTTP Methods (GET, POST, PUT, DELETE)](#api-application-programming-interface)

#### 📚 学习资源 | Learning Resources

- [Next.js Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)

---

### Appointment (预约)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**餐厅订座**
- 选择日期和时间
- 选择医生（就像选择座位区域）
- 系统记录你的预约
- 到时候准时去就行

**English:** Like **restaurant reservation**
- Choose date and time
- Choose doctor (like choosing seating area)
- System records your booking
- Just show up on time

#### 💼 在本项目中的作用 | Purpose in This Project

核心业务对象，包含：
- 患者信息 (Patient info)
- 医生信息 (Doctor info)
- 预约时间 (Appointment time)
- 状态 (Status): confirmed, pending, cancelled

#### 📍 代码位置 | Code Location

- 数据模型: `prisma/schema.prisma:45-67`
- 创建预约: `src/app/api/appointments/route.ts:23-89`
- 显示预约: `src/app/dashboard/page.tsx:12-45`

#### 🔗 相关概念 | Related Concepts

- [Database](#database-数据库)
- [Prisma](#prisma)
- [Status (状态)](#state-状态)

---

### Authentication (认证)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**门禁刷卡**
- 验证你是不是你说的那个人
- 输入密码 = 刷门禁卡
- 通过验证才能进入

**English:** Like **ID card scanning**
- Verify you are who you claim to be
- Enter password = scan ID card
- Access granted after verification

#### 💼 在本项目中的作用 | Purpose in This Project

使用 Clerk 提供：
- 邮箱密码登录 (Email/password)
- Google 登录 (Google OAuth)
- GitHub 登录 (GitHub OAuth)

#### 📍 代码位置 | Code Location

- Clerk配置: `src/middleware.ts:1-25`
- 登录页面: `src/app/(auth)/sign-in/[[...sign-in]]/page.tsx`
- 注册页面: `src/app/(auth)/sign-up/[[...sign-up]]/page.tsx`

#### 🔗 相关概念 | Related Concepts

- [Authorization](#authorization-授权)
- [Clerk](#clerk)
- [Session](#session-会话)
- [Middleware](#middleware-中间件)

#### 📚 学习资源 | Learning Resources

- [认证 vs 授权的区别](https://www.okta.com/identity-101/authentication-vs-authorization/)

---

### Authorization (授权)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**不同级别的工牌**
- 员工工牌 → 只能进办公区
- 主管工牌 → 可以进会议室
- 老板工牌 → 哪里都能进
- 认证是"你是谁"，授权是"你能做什么"

**English:** Like **different access levels**
- Employee badge → office only
- Supervisor badge → meeting rooms too
- Boss badge → anywhere
- Authentication is "who you are", Authorization is "what you can do"

#### 💼 在本项目中的作用 | Purpose in This Project

三种角色 (Three roles):
1. **Patient (患者)** - 只能看自己的预约 | View own appointments only
2. **Doctor (医生)** - 看所有预约 | View all appointments
3. **Admin (管理员)** - 完全访问 | Full access

#### 📍 代码位置 | Code Location

- 角色检查: `src/middleware.ts:15-23`
- 权限验证: `src/lib/auth.ts:34-56`

#### 🔗 相关概念 | Related Concepts

- [Authentication](#authentication-认证)
- [Middleware](#middleware-中间件)
- [Role (角色)](#authorization-授权)

---

### Backend (后端)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**餐厅厨房**
- 顾客看不到（前台后面）
- 处理实际工作（做菜）
- 和仓库（数据库）交互拿食材

**English:** Like **restaurant kitchen**
- Customers don't see it (behind the scenes)
- Does actual work (cooking)
- Interacts with storage (database) for ingredients

#### 💼 在本项目中的作用 | Purpose in This Project

后端负责：
- 处理业务逻辑 (Business logic)
- 验证数据 (Data validation)
- 数据库操作 (Database operations)
- 调用外部服务 (Call external services)

#### 📍 代码位置 | Code Location

```
后端代码位置：
src/app/api/           ← API Routes
src/lib/               ← 工具函数 | Utility functions
prisma/                ← 数据库 | Database
```

#### 🔗 相关概念 | Related Concepts

- [Frontend](#frontend-前端)
- [API Route](#api-route)
- [Database](#database-数据库)

---

### Client Component (客户端组件)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**互动式展品**
- 博物馆里可以点击、触摸的展品
- 需要用户互动（点击、输入）
- 在用户浏览器中运行

**English:** Like **interactive exhibits**
- Museum exhibits you can click and touch
- Requires user interaction (clicks, input)
- Runs in user's browser

#### 💼 在本项目中的作用 | Purpose in This Project

需要交互的组件：
- 表单 (Forms)
- 按钮点击事件 (Button click events)
- 动画 (Animations)

标记方式: `'use client'` 在文件顶部

#### 📍 代码位置 | Code Location

示例：
- `src/components/ui/button.tsx` (按钮)
- `src/app/appointments/new/page.tsx` (预约表单)

#### 🔗 相关概念 | Related Concepts

- [Server Component](#server-component-服务端组件)
- [React](#react)
- [State](#state-状态)

#### 📚 学习资源 | Learning Resources

- [Next.js Client Components](https://nextjs.org/docs/app/building-your-application/rendering/client-components)

---

### Clerk

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**门卫公司**
- 你雇佣一个专业门卫公司管理大楼安保
- 不用自己培训保安
- Clerk 是专业的"用户认证门卫公司"

**English:** Like **security company**
- You hire a pro security company for building
- No need to train guards yourself
- Clerk is pro "user authentication security company"

#### 💼 在本项目中的作用 | Purpose in This Project

提供完整认证解决方案：
- 用户注册/登录 (Sign up/Sign in)
- 社交登录 (Google, GitHub)
- 会话管理 (Session management)
- 用户个人资料 (User profiles)

#### 📍 代码位置 | Code Location

- 配置: `src/middleware.ts:1-10`
- 登录页: `src/app/(auth)/sign-in/[[...sign-in]]/page.tsx`
- Webhook: `src/app/api/webhooks/clerk/route.ts`

#### 🔗 相关概念 | Related Concepts

- [Authentication](#authentication-认证)
- [Session](#session-会话)
- [Middleware](#middleware-中间件)

#### 📚 学习资源 | Learning Resources

- [Clerk Official Docs](https://clerk.com/docs)
- [Clerk + Next.js Guide](https://clerk.com/docs/quickstarts/nextjs)

---

### Component (组件)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**乐高积木**
- 每个积木是一个组件
- 可以单独使用
- 也可以组合成复杂作品
- 标准化、可复用

**English:** Like **LEGO bricks**
- Each brick is a component
- Can use individually
- Can combine into complex creations
- Standardized, reusable

#### 💼 在本项目中的作用 | Purpose in This Project

三种组件类型：
1. **UI组件** - 按钮、输入框 | Buttons, inputs
2. **布局组件** - 导航栏、侧边栏 | Nav, sidebar
3. **功能组件** - 预约卡片、用户卡片 | Cards, features

#### 📍 代码位置 | Code Location

```
src/components/
├── ui/                 ← 基础UI组件
│   ├── button.tsx
│   ├── input.tsx
│   └── card.tsx
├── layout/             ← 布局组件
│   ├── navbar.tsx
│   └── sidebar.tsx
└── features/           ← 功能组件
    ├── appointment-card.tsx
    └── user-profile.tsx
```

#### 🔗 相关概念 | Related Concepts

- [React](#react)
- [Props](#props)
- [Client Component](#client-component-客户端组件)
- [Server Component](#server-component-服务端组件)

#### 📚 学习资源 | Learning Resources

- [React Components Guide](https://react.dev/learn/your-first-component)

---

## D-H

### Database (数据库)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**智能仓库**
- 有序存放所有数据（用户、预约、医生）
- 按需快速查找
- 自动记录关系（谁预约了哪个医生）

**English:** Like **smart warehouse**
- Organized storage for all data (users, appointments, doctors)
- Quick search on demand
- Auto-records relationships (who booked which doctor)

#### 💼 在本项目中的作用 | Purpose in This Project

DentWise 使用 PostgreSQL 存储：
- 用户数据 (User data)
- 预约记录 (Appointment records)
- 医生信息 (Doctor information)
- 订阅计划 (Subscription plans)

#### 📍 代码位置 | Code Location

- Schema定义: `prisma/schema.prisma`
- 数据库连接: `src/lib/db.ts`
- 查询示例: `src/app/api/appointments/route.ts:45-67`

#### 🔗 相关概念 | Related Concepts

- [PostgreSQL](#postgresql)
- [Prisma](#prisma)
- [ORM](#orm-object-relational-mapping)
- [Schema](#schema-模式)

---

### ER Diagram (实体关系图)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**家谱图**
- 显示谁和谁有关系
- 用线条连接相关的人/事物
- ER图显示数据库表之间的关系

**English:** Like **family tree**
- Shows who's related to whom
- Lines connect related people/things
- ER diagram shows database table relationships

#### 💼 在本项目中的作用 | Purpose in This Project

```
User (用户) ──1:N──► Appointment (预约) ◄──N:1── Doctor (医生)
一个用户有多个预约，一个医生有多个预约
```

#### 📍 代码位置 | Code Location

- 关系定义: `prisma/schema.prisma:1-120`
- 图表参考: `project-mastery/analysis/01-database-analysis.md`

#### 🔗 相关概念 | Related Concepts

- [Database](#database-数据库)
- [Foreign Key](#foreign-key-外键)
- [Primary Key](#primary-key-主键)

---

### Foreign Key (外键)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**档案引用编号**
- 预约单上写着"患者编号: 123"
- 这个编号指向患者档案柜的123号
- 外键就是"指向另一个表的编号"

**English:** Like **file reference number**
- Appointment form says "Patient ID: 123"
- This number points to Patient file #123
- Foreign key is "number pointing to another table"

#### 💼 在本项目中的作用 | Purpose in This Project

Appointment 表使用外键：
- `userId` → 指向 User 表 | Points to User table
- `doctorId` → 指向 Doctor 表 | Points to Doctor table

#### 📍 代码位置 | Code Location

```prisma
// prisma/schema.prisma
model Appointment {
  id        String   @id
  userId    String   // 外键 | Foreign key
  doctorId  String   // 外键 | Foreign key

  user      User     @relation(fields: [userId], references: [id])
  doctor    Doctor   @relation(fields: [doctorId], references: [id])
}
```

#### 🔗 相关概念 | Related Concepts

- [Primary Key](#primary-key-主键)
- [Database](#database-数据库)
- [ER Diagram](#er-diagram-实体关系图)

---

### Frontend (前端)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**餐厅前台**
- 顾客能看到和接触的部分
- 展示菜单（页面）
- 接收订单（用户输入）
- 传递给厨房（后端）

**English:** Like **restaurant front desk**
- Part customers see and interact with
- Display menus (pages)
- Receive orders (user input)
- Pass to kitchen (backend)

#### 💼 在本项目中的作用 | Purpose in This Project

前端负责：
- 显示页面 (Display pages)
- 用户交互 (User interaction)
- 表单收集 (Form collection)
- 数据展示 (Data display)

#### 📍 代码位置 | Code Location

```
前端代码位置：
src/app/              ← 页面 | Pages
src/components/       ← 组件 | Components
```

#### 🔗 相关概念 | Related Concepts

- [Backend](#backend-后端)
- [Component](#component-组件)
- [React](#react)

---

### Hook (钩子)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**智能插座**
- 把电器（组件）插到插座（hook）
- 插座提供特定功能（电力/数据/状态）
- `useState` = 提供"记忆"功能的插座
- `useEffect` = 提供"定时"功能的插座

**English:** Like **smart outlet**
- Plug appliance (component) into outlet (hook)
- Outlet provides specific feature (power/data/state)
- `useState` = "memory" outlet
- `useEffect` = "timer" outlet

#### 💼 在本项目中的作用 | Purpose in This Project

常用Hooks：
- `useState` - 管理状态 | Manage state
- `useEffect` - 副作用 | Side effects
- `useUser` (自定义) - 获取用户信息 | Get user info
- `useAppointments` (自定义) - 管理预约 | Manage appointments

#### 📍 代码位置 | Code Location

- React内置Hooks: 使用在组件中
- 自定义Hooks: `src/hooks/use-user.ts`, `src/hooks/use-appointments.ts`

#### 🔗 相关概念 | Related Concepts

- [React](#react)
- [State](#state-状态)
- [Client Component](#client-component-客户端组件)

#### 📚 学习资源 | Learning Resources

- [React Hooks官方文档](https://react.dev/reference/react)

---

## M-P

### Middleware (中间件)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**机场安检**
- 你去登机前必须过安检
- 安检员检查你的身份和行李
- 通过才能继续，否则被拦下
- Middleware在请求到达页面前检查

**English:** Like **airport security**
- Must pass security before boarding
- Security checks ID and luggage
- Pass to continue, otherwise stopped
- Middleware checks before request reaches page

#### 💼 在本项目中的作用 | Purpose in This Project

DentWise middleware 检查：
- ✅ 用户是否登录 | User logged in?
- ✅ 访问权限 | Access permission?
- ✅ Session是否有效 | Valid session?

#### 📍 代码位置 | Code Location

- Middleware定义: `src/middleware.ts`
- 保护的路由: `matcher` in `src/middleware.ts:20-25`

```typescript
// src/middleware.ts
export default clerkMiddleware((auth, req) => {
  // 检查逻辑 | Check logic
  if (!auth().userId && isProtectedRoute(req)) {
    return redirectToSignIn()
  }
})
```

#### 🔗 相关概念 | Related Concepts

- [Authentication](#authentication-认证)
- [Authorization](#authorization-授权)
- [Clerk](#clerk)

---

### Next.js

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**全能工具箱**
- React只能盖房子（前端）
- Next.js = React + 厨房（后端）+ 地基（数据库连接）
- 一个工具箱搞定前后端

**English:** Like **all-in-one toolbox**
- React can only build house (frontend)
- Next.js = React + kitchen (backend) + foundation (DB)
- One toolbox for full-stack

#### 💼 在本项目中的作用 | Purpose in This Project

Next.js 提供：
- 🎨 前端 (React components)
- 🔧 后端 (API routes, Server Actions)
- 🚀 优化 (自动代码分割、图片优化)
- 📁 文件路由 (自动路由系统)

#### 📍 代码位置 | Code Location

- 配置: `next.config.ts`
- 项目核心: `src/app/` (使用App Router)

#### 🔗 相关概念 | Related Concepts

- [React](#react)
- [API Route](#api-route)
- [Server Component](#server-component-服务端组件)

#### 📚 学习资源 | Learning Resources

- [Next.js Official Docs](https://nextjs.org/docs)
- 中文: [Next.js 中文文档](https://www.nextjs.cn/)

---

### ORM (Object-Relational Mapping)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**自动翻译器**
- 数据库说"SQL语言"
- JavaScript说"对象语言"
- ORM自动翻译，你不用学SQL

**English:** Like **auto-translator**
- Database speaks "SQL language"
- JavaScript speaks "object language"
- ORM auto-translates, no need to learn SQL

#### 💼 在本项目中的作用 | Purpose in This Project

使用 Prisma ORM：

```typescript
// 不用写SQL | No SQL needed
const user = await prisma.user.findUnique({
  where: { id: "123" }
})

// Prisma自动翻译成SQL:
// SELECT * FROM User WHERE id = '123'
```

#### 📍 代码位置 | Code Location

- ORM定义: `prisma/schema.prisma`
- ORM使用: `src/lib/db.ts`, 所有API routes

#### 🔗 相关概念 | Related Concepts

- [Prisma](#prisma)
- [Database](#database-数据库)
- [PostgreSQL](#postgresql)

---

### PostgreSQL

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**高级档案柜**
- 比普通档案柜更智能
- 支持复杂查询（"找出所有上周预约的VIP用户"）
- 保证数据安全和完整性

**English:** Like **advanced filing cabinet**
- Smarter than regular cabinets
- Supports complex queries ("Find all VIP users booked last week")
- Ensures data safety and integrity

#### 💼 在本项目中的作用 | Purpose in This Project

DentWise 的主数据库：
- 存储用户、预约、医生数据
- 关系型数据库（支持复杂关系）
- 高性能、可靠

#### 📍 代码位置 | Code Location

- Schema: `prisma/schema.prisma`
- 连接配置: `.env` 中的 `DATABASE_URL`

#### 🔗 相关概念 | Related Concepts

- [Database](#database-数据库)
- [Prisma](#prisma)
- [ORM](#orm-object-relational-mapping)

#### 📚 学习资源 | Learning Resources

- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)

---

### Primary Key (主键)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**身份证号**
- 每个人有唯一的身份证号
- 不会重复
- 用来区分不同的人
- 主键是表中每一行的"身份证"

**English:** Like **ID card number**
- Each person has unique ID number
- Never duplicates
- Used to distinguish people
- Primary key is "ID card" for each row

#### 💼 在本项目中的作用 | Purpose in This Project

每个表都有主键：
- User 表: `id`
- Appointment 表: `id`
- Doctor 表: `id`

通常格式: `user_abc123`, `appt_xyz789`

#### 📍 代码位置 | Code Location

```prisma
// prisma/schema.prisma
model User {
  id    String @id @default(cuid())  // 主键
  email String @unique
  name  String
}
```

#### 🔗 相关概念 | Related Concepts

- [Foreign Key](#foreign-key-外键)
- [Database](#database-数据库)

---

### Prisma

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**数据库遥控器**
- 以前：你要走到电视前按按钮（写SQL）
- 现在：你用遥控器（Prisma）就能操作
- 更方便、更安全、有提示

**English:** Like **database remote control**
- Before: Walk to TV and press buttons (write SQL)
- Now: Use remote (Prisma) to operate
- More convenient, safer, with hints

#### 💼 在本项目中的作用 | Purpose in This Project

Prisma 提供：
- 📝 类型安全的数据库操作
- 🔍 智能代码提示
- 🔄 自动迁移管理
- 📊 可视化数据库工具

#### 📍 代码位置 | Code Location

- Schema: `prisma/schema.prisma`
- 客户端: `src/lib/db.ts`
- 使用示例: 所有 `src/app/api/*/route.ts` 文件

```typescript
// src/lib/db.ts
import { PrismaClient } from '@prisma/client'
export const prisma = new PrismaClient()
```

#### 🔗 相关概念 | Related Concepts

- [ORM](#orm-object-relational-mapping)
- [PostgreSQL](#postgresql)
- [Database](#database-数据库)

#### 📚 学习资源 | Learning Resources

- [Prisma Official Docs](https://www.prisma.io/docs)

---

### Props

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**函数的参数**
- 调用函数时传入参数: `calculate(5, 10)`
- 使用组件时传入Props: `<Button text="点击" color="blue" />`
- Props 是组件的"配置选项"

**English:** Like **function parameters**
- Call function with params: `calculate(5, 10)`
- Use component with Props: `<Button text="Click" color="blue" />`
- Props are component "configuration options"

#### 💼 在本项目中的作用 | Purpose in This Project

传递数据给组件：

```typescript
// 父组件 | Parent component
<AppointmentCard
  doctorName="Dr. Smith"
  date="2025-12-01"
  time="10:00"
/>

// 子组件接收 | Child component receives
function AppointmentCard({ doctorName, date, time }) {
  return <div>{doctorName} - {date} {time}</div>
}
```

#### 📍 代码位置 | Code Location

- 示例: `src/components/features/appointment-card.tsx`
- UI组件: `src/components/ui/*.tsx` (所有组件都使用Props)

#### 🔗 相关概念 | Related Concepts

- [Component](#component-组件)
- [React](#react)
- [TypeScript](#typescript)

---

## R-S

### React

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**乐高说明书**
- 乐高积木 = HTML元素
- 说明书 = React (教你怎么组装)
- 用代码搭建用户界面

**English:** Like **LEGO instruction manual**
- LEGO bricks = HTML elements
- Manual = React (teaches how to assemble)
- Build user interfaces with code

#### 💼 在本项目中的作用 | Purpose in This Project

React 负责：
- 🎨 构建UI组件
- 🔄 管理状态变化
- ⚡ 高效更新页面

DentWise 使用 React 19 (最新版本)

#### 📍 代码位置 | Code Location

- 所有组件: `src/components/`, `src/app/*/page.tsx`
- 配置: `package.json` (react@19.1.0)

#### 🔗 相关概念 | Related Concepts

- [Next.js](#nextjs)
- [Component](#component-组件)
- [Hook](#hook-钩子)

#### 📚 学习资源 | Learning Resources

- [React Official Docs](https://react.dev)
- 中文: [React 中文文档](https://zh-hans.react.dev/)

---

### Resend

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**快递公司**
- 你要给用户发邮件
- Resend = 邮件快递公司
- 你只需要写好内容，Resend负责送达

**English:** Like **courier service**
- You want to send emails to users
- Resend = email courier company
- You write content, Resend delivers

#### 💼 在本项目中的作用 | Purpose in This Project

发送邮件：
- ✅ 预约确认邮件
- ✅ 预约提醒邮件
- ✅ 密码重置邮件

#### 📍 代码位置 | Code Location

- 配置: `src/lib/email.ts`
- 邮件模板: `src/lib/email-templates/`
- 使用示例: `src/app/api/appointments/route.ts:78-89`

```typescript
// src/lib/email.ts
import { Resend } from 'resend'

const resend = new Resend(process.env.RESEND_API_KEY)

await resend.emails.send({
  from: 'DentWise <noreply@dentwise.com>',
  to: user.email,
  subject: '预约确认',
  html: `<p>您的预约已确认</p>`
})
```

#### 🔗 相关概念 | Related Concepts

- [Backend](#backend-后端)
- [API Route](#api-route)

#### 📚 学习资源 | Learning Resources

- [Resend Official Docs](https://resend.com/docs)

---

### Route (路由)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**建筑物的房间号**
- `/` = 大厅（首页）
- `/appointments` = 预约办公室
- `/dashboard` = 仪表板会议室
- URL 就是"房间地址"

**English:** Like **building room numbers**
- `/` = lobby (homepage)
- `/appointments` = appointment office
- `/dashboard` = dashboard conference room
- URL is "room address"

#### 💼 在本项目中的作用 | Purpose in This Project

DentWise 路由结构：

```
/                           ← 首页 | Homepage
/sign-in                    ← 登录 | Sign in
/sign-up                    ← 注册 | Sign up
/dashboard                  ← 仪表板 | Dashboard
/appointments               ← 预约列表 | Appointments list
/appointments/new           ← 创建预约 | New appointment
/appointments/[id]          ← 预约详情 | Appointment detail
/admin                      ← 管理员面板 | Admin panel
```

#### 📍 代码位置 | Code Location

文件路由系统（基于文件夹结构）：

```
src/app/
├── page.tsx                → /
├── (auth)/
│   ├── sign-in/
│   │   └── page.tsx        → /sign-in
│   └── sign-up/
│       └── page.tsx        → /sign-up
├── dashboard/
│   └── page.tsx            → /dashboard
└── appointments/
    ├── page.tsx            → /appointments
    ├── new/
    │   └── page.tsx        → /appointments/new
    └── [id]/
        └── page.tsx        → /appointments/123
```

#### 🔗 相关概念 | Related Concepts

- [Next.js](#nextjs)
- [API Route](#api-route)
- [Middleware](#middleware-中间件)

---

### Schema (模式)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**建筑蓝图**
- 盖房子前先画蓝图
- 蓝图定义房间布局、大小
- Schema 定义数据库结构

**English:** Like **architectural blueprint**
- Draw blueprint before building
- Blueprint defines room layout, size
- Schema defines database structure

#### 💼 在本项目中的作用 | Purpose in This Project

Prisma Schema 定义：
- 所有数据表 (All tables)
- 字段类型 (Field types)
- 关系 (Relationships)
- 约束 (Constraints)

#### 📍 代码位置 | Code Location

- Schema文件: `prisma/schema.prisma`

```prisma
// prisma/schema.prisma
model User {
  id    String @id @default(cuid())
  email String @unique
  name  String

  appointments Appointment[]  // 关系 | Relationship
}

model Appointment {
  id       String   @id @default(cuid())
  userId   String
  date     DateTime

  user     User @relation(fields: [userId], references: [id])
}
```

#### 🔗 相关概念 | Related Concepts

- [Prisma](#prisma)
- [Database](#database-数据库)
- [ER Diagram](#er-diagram-实体关系图)

---

### Server Action

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**服务员直通电话**
- 传统方式：前台→接线员→厨房（API Route）
- Server Action：前台直接打给厨房
- 更快、更简单

**English:** Like **direct hotline to kitchen**
- Traditional: Front desk → operator → kitchen (API Route)
- Server Action: Front desk directly calls kitchen
- Faster, simpler

#### 💼 在本项目中的作用 | Purpose in This Project

简化数据操作：

```typescript
// Server Action (更简单)
'use server'
export async function createAppointment(formData) {
  const appointment = await prisma.appointment.create({
    data: { ...formData }
  })
  return appointment
}

// 组件中直接调用
const result = await createAppointment({ ... })
```

vs

```typescript
// API Route (传统方式)
// 需要写API → 调用API → 处理响应
```

#### 📍 代码位置 | Code Location

- Server Actions: `src/app/actions/` (如果有独立actions文件)
- 或在页面组件中定义: `src/app/*/page.tsx`

#### 🔗 相关概念 | Related Concepts

- [API Route](#api-route)
- [Server Component](#server-component-服务端组件)
- [Next.js](#nextjs)

#### 📚 学习资源 | Learning Resources

- [Next.js Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)

---

### Server Component (服务端组件)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**预制菜**
- 餐厅在厨房做好菜
- 直接端给顾客（不用顾客自己做）
- Server Component在服务器渲染好
- 直接发给浏览器（不用浏览器计算）

**English:** Like **pre-made meals**
- Restaurant prepares in kitchen
- Serves directly to customer (no cooking needed)
- Server Component renders on server
- Sends directly to browser (no computation needed)

#### 💼 在本项目中的作用 | Purpose in This Project

默认所有组件都是 Server Component：
- ✅ 不需要交互的页面
- ✅ 数据获取
- ✅ SEO友好

#### 📍 代码位置 | Code Location

示例：
- `src/app/page.tsx` (首页)
- `src/app/dashboard/page.tsx` (仪表板数据获取)

```typescript
// Server Component (无需 'use client')
async function DashboardPage() {
  const appointments = await prisma.appointment.findMany()
  return <div>{/* 显示数据 */}</div>
}
```

#### 🔗 相关概念 | Related Concepts

- [Client Component](#client-component-客户端组件)
- [Next.js](#nextjs)
- [React](#react)

---

### Session (会话)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**健身房手环**
- 你办卡后戴上手环
- 每次进门刷手环，系统知道是你
- 不用每次都登记身份
- Session = "你已登录"的证明

**English:** Like **gym wristband**
- You get wristband after registration
- Scan wristband at entrance, system knows it's you
- No need to register identity every time
- Session = proof "you're logged in"

#### 💼 在本项目中的作用 | Purpose in This Project

Clerk 管理 Session：
- 登录后创建 Session
- 存储在 Cookie 中
- 每次请求自动验证
- 过期后需要重新登录

#### 📍 代码位置 | Code Location

- Clerk middleware: `src/middleware.ts`
- Session检查: 在所有受保护的路由

#### 🔗 相关概念 | Related Concepts

- [Authentication](#authentication-认证)
- [Clerk](#clerk)
- [Middleware](#middleware-中间件)

---

### State (状态)

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**开关灯的状态**
- 灯泡有两个状态：开、关
- 点击开关改变状态
- React中的State就是"组件的记忆"

**English:** Like **light switch state**
- Light bulb has two states: on, off
- Click switch to change state
- State in React is "component's memory"

#### 💼 在本项目中的作用 | Purpose in This Project

常见状态：
- 表单输入值 (Form input values)
- 加载状态 (Loading state)
- 错误消息 (Error messages)
- 用户数据 (User data)

```typescript
const [isLoading, setIsLoading] = useState(false)
const [error, setError] = useState(null)
```

#### 📍 代码位置 | Code Location

- 使用示例: `src/app/appointments/new/page.tsx:12-34`
- 所有客户端组件

#### 🔗 相关概念 | Related Concepts

- [Hook](#hook-钩子)
- [Client Component](#client-component-客户端组件)
- [React](#react)

---

## T-Z

### Tailwind CSS

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**乐高颜色贴纸**
- 传统CSS = 自己调颜料画画
- Tailwind = 现成的贴纸，贴上就行
- `bg-blue-500` = 蓝色背景贴纸
- `text-white` = 白色文字贴纸

**English:** Like **LEGO color stickers**
- Traditional CSS = mix paint yourself
- Tailwind = ready-made stickers, just apply
- `bg-blue-500` = blue background sticker
- `text-white` = white text sticker

#### 💼 在本项目中的作用 | Purpose in This Project

所有样式使用 Tailwind：

```tsx
<button className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded">
  点击我
</button>
```

#### 📍 代码位置 | Code Location

- 配置: `tailwind.config.ts`
- 使用: 所有 `.tsx` 文件中的 `className`

#### 🔗 相关概念 | Related Concepts

- [Component](#component-组件)
- [React](#react)

#### 📚 学习资源 | Learning Resources

- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- 中文: [Tailwind CSS 中文网](https://www.tailwindcss.cn/)

---

### TypeScript

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**带标签的收纳盒**
- JavaScript = 透明塑料盒（不知道里面装什么）
- TypeScript = 贴标签的盒子（写明"工具"、"玩具"）
- 防止放错东西

**English:** Like **labeled storage boxes**
- JavaScript = clear plastic box (don't know what's inside)
- TypeScript = labeled box (marked "tools", "toys")
- Prevents putting wrong items

#### 💼 在本项目中的作用 | Purpose in This Project

类型安全：

```typescript
// TypeScript 会检查类型
function createAppointment(data: {
  userId: string
  doctorId: string
  date: Date
}) {
  // 如果传错类型，编辑器会报错
}

// ✅ 正确
createAppointment({ userId: '123', doctorId: '456', date: new Date() })

// ❌ 错误 - TypeScript会提示
createAppointment({ userId: 123 }) // userId应该是string，不是number
```

#### 📍 代码位置 | Code Location

- 配置: `tsconfig.json`
- 类型定义: `src/types/index.ts`
- 所有 `.ts` 和 `.tsx` 文件

#### 🔗 相关概念 | Related Concepts

- [Next.js](#nextjs)
- [React](#react)
- [Props](#props)

#### 📚 学习资源 | Learning Resources

- [TypeScript Official Docs](https://www.typescriptlang.org/docs/)
- 中文: [TypeScript 中文手册](https://www.tslang.cn/docs/handbook/basic-types.html)

---

### Vapi AI

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**Siri/小爱同学**
- 语音助手服务
- 用户说话，AI回答
- DentWise 的Pro用户可以用语音咨询

**English:** Like **Siri/Alexa**
- Voice assistant service
- User speaks, AI responds
- DentWise Pro users can consult via voice

#### 💼 在本项目中的作用 | Purpose in This Project

AI语音助手功能（仅Pro用户）：
- 语音咨询牙齿问题
- AI实时回答
- 语音转文字记录

#### 📍 代码位置 | Code Location

- Vapi集成: `src/lib/vapi.ts`
- 使用页面: `src/app/dashboard/page.tsx` (Pro用户部分)

#### 🔗 相关概念 | Related Concepts

- [Backend](#backend-后端)
- 订阅系统 (Pro plan)

#### 📚 学习资源 | Learning Resources

- [Vapi Official Docs](https://docs.vapi.ai/)

---

### Webhook

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**快递送达通知**
- 你买东西后
- 快递到了，快递员打电话通知你
- Webhook = 外部服务的"自动通知电话"

**English:** Like **delivery notification**
- After you order something
- Delivery arrives, courier calls to notify you
- Webhook = "auto-notification call" from external service

#### 💼 在本项目中的作用 | Purpose in This Project

DentWise 接收 Webhook：
- Clerk 用户事件（注册、登录）
- Stripe 支付事件（成功、失败）

#### 📍 代码位置 | Code Location

- Clerk webhook: `src/app/api/webhooks/clerk/route.ts`
- Stripe webhook: `src/app/api/webhooks/stripe/route.ts` (如果有)

```typescript
// src/app/api/webhooks/clerk/route.ts
export async function POST(req: Request) {
  const event = await req.json()

  if (event.type === 'user.created') {
    // 用户注册了，做点什么
    await createUserInDatabase(event.data)
  }
}
```

#### 🔗 相关概念 | Related Concepts

- [API Route](#api-route)
- [Clerk](#clerk)
- [Backend](#backend-后端)

---

### Zod

#### 🎯 简单解释 | Simple Explanation

**中文：** 就像**海关检查**
- 入境时海关检查行李
- 不符合规定的物品不让过
- Zod 检查数据是否符合规定

**English:** Like **customs inspection**
- Customs checks luggage at entry
- Non-compliant items not allowed
- Zod checks if data meets rules

#### 💼 在本项目中的作用 | Purpose in This Project

数据验证：

```typescript
import { z } from 'zod'

// 定义规则
const appointmentSchema = z.object({
  userId: z.string().min(1, '用户ID不能为空'),
  doctorId: z.string().min(1, '医生ID不能为空'),
  date: z.date().min(new Date(), '日期不能是过去'),
})

// 验证数据
const result = appointmentSchema.safeParse(formData)

if (!result.success) {
  // 数据不符合规则，显示错误
  return { error: result.error.message }
}
```

#### 📍 代码位置 | Code Location

- Schema定义: `src/lib/validations.ts`
- 使用: 所有 API routes 和表单

#### 🔗 相关概念 | Related Concepts

- [TypeScript](#typescript)
- [Backend](#backend-后端)
- [API Route](#api-route)

#### 📚 学习资源 | Learning Resources

- [Zod Official Docs](https://zod.dev/)

---

## 📝 文档结束 | End of Document

### 使用建议 | Usage Tips

1. **遇到不懂的术语** → 来这里查询
   **Don't understand a term?** → Look it up here

2. **需要深入学习** → 点击"学习资源"链接
   **Need to learn more?** → Click "Learning Resources" links

3. **找不到的概念** → 查看相关概念部分
   **Can't find a concept?** → Check "Related Concepts"

### 下一步 | Next Steps

理解了基础概念后，开始实践：
After understanding concepts, start practicing:

→ **阶段1**: `03-stage1-foundation.md`
→ **查看项目结构**: `01-architecture-visuals.md`

---

**生成信息 | Document Info:**
- 版本 | Version: v1.0
- 日期 | Date: 2025-11-17
- 词条数量 | Entries: 35+

**祝学习愉快！| Happy Learning!** 🚀
