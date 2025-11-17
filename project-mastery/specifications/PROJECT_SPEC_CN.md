# DentWise 项目规格说明书（中文版）

> **文档版本:** v1.0
> **生成日期:** 2025-11-16
> **项目名称:** DentWise - 现代化牙科诊所管理平台
> **适用人群:** 非专业开发者、技术爱好者、二次开发者

---

## 📚 目录

1. [项目概述](#1-项目概述)
2. [技术架构](#2-技术架构)
3. [数据库设计](#3-数据库设计)
4. [核心业务流程](#4-核心业务流程)
5. [前后端交互](#5-前后端交互)
6. [API接口文档](#6-api接口文档)
7. [环境配置指南](#7-环境配置指南)
8. [二次开发指南](#8-二次开发指南)
9. [部署指南](#9-部署指南)
10. [附录](#10-附录)

---

## 1. 项目概述

### 1.1 项目简介

DentWise 是一个**现代化的牙科诊所管理平台**，就像一个"智能诊所助手"，帮助牙科诊所：
- 📅 **管理预约** - 像酒店前台系统一样管理患者预约
- 👥 **管理用户** - 分别管理患者和医生信息
- 🤖 **AI助手** - 让患者通过语音咨询牙齿问题（类似Siri/小爱同学）
- 💳 **订阅系统** - 提供免费版和付费版（像Netflix的订阅模式）
- 📧 **自动通知** - 预约成功后自动发送邮件提醒

**通俗解释：**
想象一个"美团外卖"，但是：
- 外卖平台 → 牙科诊所平台
- 顾客 → 患者
- 商家 → 医生
- 下单 → 预约
- 骑手通知 → 邮件通知

### 1.2 主要功能列表

| 功能模块 | 功能说明 | 用户类型 |
|---------|---------|---------|
| 👤 **用户注册登录** | 支持邮箱密码、Google、GitHub登录 | 所有用户 |
| 📅 **预约系统** | 选择医生、选择时间、确认预约 | 患者 |
| 📊 **用户仪表板** | 查看预约历史、下一次预约、健康统计 | 患者 |
| 🏥 **医生管理** | 管理医生信息、专业领域、可用时间 | 管理员 |
| 🤖 **AI语音助手** | 语音咨询牙齿问题（需Pro订阅） | Pro用户 |
| 💳 **订阅管理** | 免费版、基础AI版、Pro版 | 所有用户 |
| 📧 **邮件通知** | 预约确认邮件、提醒邮件 | 患者 |
| 🎛️ **管理员面板** | 查看所有预约、用户、医生数据 | 管理员 |

### 1.3 技术亮点

- ✅ **最新技术栈** - Next.js 15 + React 19 + TypeScript
- ✅ **Server Actions优先** - 无需编写传统REST API
- ✅ **类型安全** - 全程TypeScript + Prisma ORM
- ✅ **企业级认证** - Clerk提供开箱即用的认证系统
- ✅ **现代UI** - Shadcn/ui + Tailwind CSS
- ✅ **AI集成** - Vapi AI语音助手
- ✅ **极速构建** - Turbopack打包工具（比Webpack快10倍）

### 1.4 适用场景

1. **小型牙科诊所** - 需要数字化管理预约
2. **私人诊所** - 1-5位医生的小型团队
3. **学习项目** - 学习现代全栈开发的完整示例
4. **二次开发基础** - 可扩展为其他类型诊所（美容、体检等）

---

## 2. 技术架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                         用户浏览器                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ 登陆页   │  │ 仪表板   │  │ 预约页   │  │ 管理员   │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       │             │             │             │           │
│       └─────────────┴─────────────┴─────────────┘           │
│                         │                                    │
└─────────────────────────┼────────────────────────────────────┘
                          │ HTTPS
┌─────────────────────────▼────────────────────────────────────┐
│                   Next.js 15 应用层                          │
│  ┌────────────────────────────────────────────────────────┐ │
│  │          App Router (基于文件系统的路由)                 │ │
│  │  /         /dashboard    /appointments    /admin        │ │
│  └───────────────────┬────────────────────────────────────┘ │
│                      │                                       │
│  ┌──────────────────┴───────────────────────────────┐      │
│  │           Middleware (认证拦截)                   │      │
│  │           Clerk认证检查 → 路由保护                │      │
│  └──────────────────┬───────────────────────────────┘      │
│                     │                                       │
│  ┌─────────────────┴────────────┬──────────────────────┐   │
│  │                              │                       │   │
│  │  Server Actions              │  API Routes          │   │
│  │  (服务器端函数)               │  (REST端点)          │   │
│  │  ├─ users.ts                 │  └─ send-email/      │   │
│  │  ├─ doctors.ts               │      route.ts        │   │
│  │  └─ appointments.ts          │                       │   │
│  │                              │                       │   │
│  └─────────┬────────────────────┴───────────────────────┘   │
│            │                                                 │
└────────────┼─────────────────────────────────────────────────┘
             │
    ┌────────┴─────────┐
    │                  │
┌───▼────┐      ┌─────▼──────┐
│ Prisma │      │  外部服务   │
│  ORM   │      │ ┌─────────┐│
└───┬────┘      │ │ Clerk   ││  认证
    │           │ │ Resend  ││  邮件
┌───▼────────┐  │ │ Vapi AI ││  语音
│ PostgreSQL │  │ └─────────┘│
│   数据库    │  └────────────┘
└────────────┘
```

**通俗解释（餐厅类比）：**

| 技术组件 | 餐厅类比 | 说明 |
|---------|---------|------|
| 前端页面 | 餐厅大堂 | 顾客看到的菜单和座位 |
| Server Actions | 服务员 | 接收订单并传给厨房 |
| Prisma ORM | 厨房管理系统 | 标准化的厨房操作流程 |
| PostgreSQL | 食材仓库 | 存储所有原材料（数据） |
| Clerk | 门卫 | 检查顾客会员卡（登录验证） |
| Resend | 短信通知 | 告诉顾客"菜好了" |
| Vapi AI | 智能点餐机 | 语音交互的点餐助手 |

### 2.2 技术栈说明

#### 前端技术栈

```
┌─ React 19 ───────────────────────────┐
│  现代前端UI库                         │
│  作用：构建用户界面组件                │
│  像乐高积木一样搭建页面                │
└──────────────────────────────────────┘
         │
┌─ Next.js 15 ────────────────────────┐
│  全栈React框架                        │
│  作用：提供路由、Server Actions、SEO  │
│  像房屋框架一样支撑整个应用            │
└──────────────────────────────────────┘
         │
┌─ TypeScript ────────────────────────┐
│  类型安全的JavaScript                 │
│  作用：提前发现代码错误                │
│  像拼写检查一样检查代码                │
└──────────────────────────────────────┘
         │
┌─ Tailwind CSS ──────────────────────┐
│  原子化CSS框架                        │
│  作用：快速设计美观界面                │
│  像搭积木一样组合样式                  │
└──────────────────────────────────────┘
         │
┌─ Shadcn/ui ─────────────────────────┐
│  精美UI组件库                         │
│  作用：提供按钮、表单、对话框等组件     │
│  像宜家家具一样的即用组件              │
└──────────────────────────────────────┘
```

#### 后端技术栈

```
┌─ Server Actions ────────────────────┐
│  Next.js服务器端函数                  │
│  作用：处理数据库操作和业务逻辑        │
│  优势：自动类型安全、CSRF保护          │
│  代替传统REST API                     │
└──────────────────────────────────────┘
         │
┌─ Prisma ORM ────────────────────────┐
│  现代数据库工具                       │
│  作用：类型安全的数据库操作            │
│  像翻译官一样把代码翻译成SQL          │
└──────────────────────────────────────┘
         │
┌─ PostgreSQL ────────────────────────┐
│  强大的关系型数据库                   │
│  作用：存储所有用户、医生、预约数据    │
│  像Excel表格的超级增强版              │
└──────────────────────────────────────┘
```

#### 外部服务集成

```
┌─ Clerk ─────────────────────────────┐
│  企业级认证服务                       │
│  作用：用户注册、登录、权限管理        │
│  支持：邮箱密码、Google、GitHub       │
│  优势：无需自己写认证代码              │
└──────────────────────────────────────┘

┌─ Resend ────────────────────────────┐
│  现代邮件发送服务                     │
│  作用：发送预约确认邮件                │
│  优势：简单API、高送达率               │
└──────────────────────────────────────┘

┌─ Vapi AI ───────────────────────────┐
│  语音AI助手平台                       │
│  作用：让用户通过语音咨询牙齿问题      │
│  像Siri一样的语音交互                 │
└──────────────────────────────────────┘
```

### 2.3 前后端交互图

```
┌───────────────────────────────────────────────────────────────┐
│                        用户操作流程                            │
└───────────────────────────────────────────────────────────────┘

用户在浏览器点击"预约医生"按钮
         │
         ▼
┌────────────────────────┐
│  1. 前端表单验证        │  使用 Zod Schema
│     检查输入是否有效    │  例如：日期不能是过去
└──────────┬─────────────┘
           │
           ▼ (验证通过)
┌────────────────────────┐
│  2. 调用 Server Action │  例如：createAppointment()
│     "use server"       │  直接在组件中调用
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  3. 服务器端处理        │
│     ├─ 验证用户权限    │  通过 Clerk 获取当前用户
│     ├─ 数据库操作      │  通过 Prisma 插入数据
│     └─ 返回结果        │  成功/失败信息
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  4. 调用外部服务        │
│     └─ 发送邮件通知    │  通过 Resend API
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  5. 更新UI              │
│     ├─ 显示成功消息    │  "预约成功！"
│     ├─ 刷新数据列表    │  自动重新获取预约列表
│     └─ 跳转到仪表板    │  redirect('/dashboard')
└────────────────────────┘
```

**代码示例：**

```typescript
// 前端组件 - src/app/appointments/page.tsx
"use client"

import { createAppointment } from "@/lib/actions/appointments"

function BookingForm() {
  const handleSubmit = async (data: FormData) => {
    // 步骤1：前端收集数据
    const appointmentData = {
      doctorId: data.get('doctorId'),
      date: data.get('date'),
      time: data.get('time')
    }

    // 步骤2：调用Server Action
    const result = await createAppointment(appointmentData)

    // 步骤5：更新UI
    if (result.success) {
      alert("预约成功！")
      router.push('/dashboard')
    }
  }

  return <form onSubmit={handleSubmit}>...</form>
}

// 后端Server Action - src/lib/actions/appointments.ts
"use server"

import { auth } from "@clerk/nextjs"
import { prisma } from "@/lib/prisma"

export async function createAppointment(data: AppointmentData) {
  // 步骤3：服务器端处理
  const { userId } = await auth() // 验证用户

  // 步骤3：数据库操作
  const appointment = await prisma.appointment.create({
    data: {
      userId: userId,
      doctorId: data.doctorId,
      date: data.date,
      time: data.time,
      status: "PENDING"
    }
  })

  // 步骤4：发送邮件
  await fetch('/api/send-appointment-email', {
    method: 'POST',
    body: JSON.stringify({ appointmentId: appointment.id })
  })

  return { success: true, appointment }
}
```

### 2.4 数据流图

```
┌─────────────────────────────────────────────────────────────┐
│              完整数据流：用户查看预约列表                      │
└─────────────────────────────────────────────────────────────┘

1️⃣ 用户访问 /dashboard
         │
         ▼
2️⃣ Next.js 渲染页面（服务器端）
         │
         ├─ 调用 currentUser() ──→ Clerk API ──→ 获取用户信息
         │
         ├─ 调用 getUserAppointments() ──→ Server Action
         │                                    │
         │                                    ▼
         │                            Prisma查询数据库
         │                                    │
         │                                    ▼
         │                            SELECT * FROM appointments
         │                            WHERE userId = '...'
         │                            ORDER BY date ASC
         │                                    │
         │                                    ▼
         │                            返回预约数组
         │                                    │
         ◀────────────────────────────────────┘
         │
         ▼
3️⃣ 渲染HTML并发送给浏览器
         │
         ▼
4️⃣ 用户看到预约列表
```

---

## 3. 数据库设计

### 3.1 数据模型关系图

```
┌──────────────────┐
│      User        │  用户表（患者）
│──────────────────│
│ id (主键)        │
│ clerkId (唯一)   │  ◄─── 关联Clerk认证系统
│ email (唯一)     │
│ firstName        │
│ lastName         │
│ phone            │
│ createdAt        │
│ updatedAt        │
└────────┬─────────┘
         │
         │ 1:N (一个用户有多个预约)
         │
         ▼
┌──────────────────┐
│   Appointment    │  预约表
│──────────────────│
│ id (主键)        │
│ userId (外键) ───┼──→ 指向 User.id
│ doctorId (外键)──┼──→ 指向 Doctor.id
│ date             │
│ time             │
│ status           │  PENDING/CONFIRMED/COMPLETED/CANCELLED
│ notes            │
│ createdAt        │
│ updatedAt        │
└────────┬─────────┘
         │
         │ N:1 (多个预约属于一个医生)
         │
         ▼
┌──────────────────┐
│     Doctor       │  医生表
│──────────────────│
│ id (主键)        │
│ name             │
│ specialty        │  专业领域（牙齿矫正、种植等）
│ availability     │  可用时间段（JSON格式）
│ createdAt        │
│ updatedAt        │
└──────────────────┘
```

**通俗解释（图书馆类比）：**

- **User表** = 图书馆会员卡数据库（记录每个会员信息）
- **Doctor表** = 图书管理员名单（记录每位管理员的专长）
- **Appointment表** = 借书记录（记录谁在什么时候向哪位管理员借了什么书）

### 3.2 User（用户表）详细说明

**表名：** `users`

**作用：** 存储所有注册患者的信息

**字段说明：**

| 字段名 | 类型 | 必填 | 默认值 | 说明 | 实际例子 |
|--------|------|------|--------|------|----------|
| `id` | String | ✅ | cuid() | 唯一标识符 | `clxyz123abc...` |
| `clerkId` | String | ✅ | - | Clerk系统的用户ID | `user_2abc3def...` |
| `email` | String | ✅ | - | 用户邮箱（登录用） | `zhang@example.com` |
| `firstName` | String | ❌ | null | 名字 | `张` |
| `lastName` | String | ❌ | null | 姓氏 | `三` |
| `phone` | String | ❌ | null | 手机号 | `13812345678` |
| `createdAt` | DateTime | ✅ | now() | 注册时间 | `2025-01-15 10:30:00` |
| `updatedAt` | DateTime | ✅ | auto | 更新时间 | `2025-03-20 14:20:00` |

**代码定义：**

```prisma
// 位置：prisma/schema.prisma:17-31

model User {
  id           String        @id @default(cuid())
  clerkId      String        @unique
  email        String        @unique
  firstName    String?
  lastName     String?
  phone        String?
  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt
  appointments Appointment[]

  @@map("users")
}
```

**使用示例：**

```typescript
// 创建新用户
const newUser = await prisma.user.create({
  data: {
    clerkId: "user_2abc3def",
    email: "zhang@example.com",
    firstName: "三",
    lastName: "张"
  }
})

// 查询用户
const user = await prisma.user.findUnique({
  where: { clerkId: "user_2abc3def" }
})

// 查询用户及其所有预约
const userWithAppointments = await prisma.user.findUnique({
  where: { id: "clxyz123" },
  include: { appointments: true }
})
```

### 3.3 Doctor（医生表）详细说明

**表名：** `doctors`

**作用：** 存储所有医生的信息和可用时间

**字段说明：**

| 字段名 | 类型 | 必填 | 默认值 | 说明 | 实际例子 |
|--------|------|------|--------|------|----------|
| `id` | String | ✅ | cuid() | 唯一标识符 | `doctor_abc123...` |
| `name` | String | ✅ | - | 医生姓名 | `李明` |
| `specialty` | String | ✅ | - | 专业领域 | `牙齿矫正` |
| `availability` | String | ✅ | - | 可用时间（JSON） | `{"monday": ["09:00", "14:00"]}` |
| `createdAt` | DateTime | ✅ | now() | 创建时间 | `2025-01-01 00:00:00` |
| `updatedAt` | DateTime | ✅ | auto | 更新时间 | `2025-02-15 10:00:00` |

**代码定义：**

```prisma
// 位置：prisma/schema.prisma:33-42

model Doctor {
  id           String        @id @default(cuid())
  name         String
  specialty    String
  availability String        // JSON字符串存储时间段
  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt
  appointments Appointment[]

  @@map("doctors")
}
```

**availability字段解释：**

```json
{
  "monday": ["09:00-12:00", "14:00-17:00"],
  "tuesday": ["09:00-12:00", "14:00-17:00"],
  "wednesday": ["09:00-12:00"],
  "thursday": ["14:00-17:00"],
  "friday": ["09:00-12:00", "14:00-17:00"],
  "saturday": [],
  "sunday": []
}
```

**使用示例：**

```typescript
// 创建医生
const doctor = await prisma.doctor.create({
  data: {
    name: "李明医生",
    specialty: "牙齿矫正",
    availability: JSON.stringify({
      monday: ["09:00-12:00", "14:00-17:00"],
      friday: ["09:00-12:00"]
    })
  }
})

// 获取所有专科医生
const orthodontists = await prisma.doctor.findMany({
  where: { specialty: "牙齿矫正" }
})
```

### 3.4 Appointment（预约表）详细说明

**表名：** `appointments`

**作用：** 存储所有预约记录，关联用户和医生

**字段说明：**

| 字段名 | 类型 | 必填 | 默认值 | 说明 | 实际例子 |
|--------|------|------|--------|------|----------|
| `id` | String | ✅ | cuid() | 唯一标识符 | `appt_xyz789...` |
| `userId` | String | ✅ | - | 患者ID（外键） | 指向User.id |
| `doctorId` | String | ✅ | - | 医生ID（外键） | 指向Doctor.id |
| `date` | String | ✅ | - | 预约日期 | `2025-03-20` |
| `time` | String | ✅ | - | 预约时间 | `14:00` |
| `status` | Enum | ✅ | PENDING | 预约状态 | `CONFIRMED` |
| `notes` | String | ❌ | null | 备注信息 | `牙疼两周了` |
| `createdAt` | DateTime | ✅ | now() | 创建时间 | `2025-03-01 10:00:00` |
| `updatedAt` | DateTime | ✅ | auto | 更新时间 | `2025-03-02 09:00:00` |

**状态枚举值：**

```typescript
enum AppointmentStatus {
  PENDING    // 待确认（用户刚预约）
  CONFIRMED  // 已确认（管理员确认了）
  COMPLETED  // 已完成（看诊结束）
  CANCELLED  // 已取消（用户或管理员取消）
}
```

**代码定义：**

```prisma
// 位置：prisma/schema.prisma:44-60

model Appointment {
  id        String            @id @default(cuid())
  userId    String
  doctorId  String
  date      String
  time      String
  status    AppointmentStatus @default(PENDING)
  notes     String?
  createdAt DateTime          @default(now())
  updatedAt DateTime          @updatedAt

  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  doctor Doctor @relation(fields: [doctorId], references: [id], onDelete: Cascade)

  @@map("appointments")
}

enum AppointmentStatus {
  PENDING
  CONFIRMED
  COMPLETED
  CANCELLED
}
```

**关系说明：**

```
Appointment.userId ──→ User.id (级联删除)
  - 如果删除用户，该用户的所有预约也会被删除

Appointment.doctorId ──→ Doctor.id (级联删除)
  - 如果删除医生，该医生的所有预约也会被删除
```

**使用示例：**

```typescript
// 创建预约
const appointment = await prisma.appointment.create({
  data: {
    userId: "user_123",
    doctorId: "doctor_456",
    date: "2025-03-20",
    time: "14:00",
    notes: "牙疼两周",
    status: "PENDING"
  }
})

// 查询预约（包含用户和医生信息）
const appointmentDetails = await prisma.appointment.findUnique({
  where: { id: "appt_789" },
  include: {
    user: true,   // 包含完整用户信息
    doctor: true  // 包含完整医生信息
  }
})

// 更新预约状态
await prisma.appointment.update({
  where: { id: "appt_789" },
  data: { status: "CONFIRMED" }
})

// 查询用户的所有未来预约
const futureAppointments = await prisma.appointment.findMany({
  where: {
    userId: "user_123",
    status: "CONFIRMED",
    date: { gte: new Date().toISOString().split('T')[0] }
  },
  orderBy: [
    { date: 'asc' },
    { time: 'asc' }
  ]
})
```

---

## 4. 核心业务流程

### 4.1 用户注册/登录流程

```
┌─────────────────────────────────────────────────────────────┐
│                    用户注册/登录流程                          │
└─────────────────────────────────────────────────────────────┘

1️⃣ 用户访问 DentWise 网站 (/)
         │
         ▼
2️⃣ 点击"登录"或"注册"按钮
         │
         ▼
┌────────────────────────┐
│   Clerk登录弹窗        │
│  ┌──────────────────┐ │
│  │ 📧 邮箱 + 密码    │ │
│  │ 🔵 Google登录     │ │
│  │ 🐙 GitHub登录     │ │
│  └──────────────────┘ │
└───────────┬────────────┘
            │
            ▼
3️⃣ Clerk验证身份
            │
        ┌───┴───┐
        │       │
      成功     失败
        │       │
        │       └──→ 显示错误消息（邮箱已存在/密码错误等）
        │
        ▼
4️⃣ Clerk创建Session（会话）
    生成JWT Token
        │
        ▼
5️⃣ 重定向到首页 (/)
        │
        ▼
6️⃣ 执行 syncUser() Server Action
        │
        ▼
7️⃣ 查询本地数据库
    prisma.user.findUnique({ where: { clerkId } })
        │
    ┌───┴───┐
    │       │
  找到     没找到
    │       │
    │       └──→ 创建新用户记录
    │            prisma.user.create({
    │              clerkId, email, firstName, lastName
    │            })
    │
    └──→ 返回用户信息
         │
         ▼
8️⃣ 自动重定向到 /dashboard
         │
         ▼
9️⃣ 用户看到个人仪表板
```

**涉及的代码文件：**

- `src/app/page.tsx:8-16` - 登录重定向逻辑
- `src/lib/actions/users.ts:14-22` - syncUser函数
- `src/middleware.ts:1-13` - Clerk认证中间件

**示例代码：**

```typescript
// src/app/page.tsx
import { currentUser } from "@clerk/nextjs/server"
import { syncUser } from "@/lib/actions/users"
import { redirect } from "next/navigation"

export default async function HomePage() {
  const user = await currentUser() // 获取Clerk用户

  if (user) {
    await syncUser() // 同步到本地数据库
    redirect("/dashboard") // 重定向到仪表板
  }

  return <LandingPage /> // 显示登陆页
}

// src/lib/actions/users.ts
"use server"
import { auth, currentUser } from "@clerk/nextjs/server"
import { prisma } from "@/lib/prisma"

export async function syncUser() {
  const { userId: clerkId } = await auth()
  const user = await currentUser()

  if (!user || !clerkId) return null

  // 检查用户是否存在
  const existingUser = await prisma.user.findUnique({
    where: { clerkId }
  })

  if (existingUser) return existingUser

  // 创建新用户
  const newUser = await prisma.user.create({
    data: {
      clerkId: clerkId,
      email: user.emailAddresses[0].emailAddress,
      firstName: user.firstName || "",
      lastName: user.lastName || "",
    }
  })

  return newUser
}
```

### 4.2 预约医生流程

```
┌─────────────────────────────────────────────────────────────┐
│                      预约医生完整流程                          │
└─────────────────────────────────────────────────────────────┘

1️⃣ 用户登录后访问 /appointments
         │
         ▼
2️⃣ 【步骤1：选择医生】
    ┌─────────────────────────┐
    │ 显示所有可用医生         │
    │ ┌─────┐  ┌─────┐  ┌────┐│
    │ │李医生│ │王医生│ │张医生││
    │ │矫正 │  │种植 │  │美白 ││
    │ └─────┘  └─────┘  └────┘│
    └────────────┬────────────┘
                 │
                 ▼ (用户选择"李医生")
3️⃣ 调用 getDoctors() Server Action
    返回所有医生列表
         │
         ▼
4️⃣ 【步骤2：选择日期和时间】
    ┌─────────────────────────┐
    │ 日期选择器：             │
    │ 📅 2025-03-20           │
    │                         │
    │ 可用时间段：             │
    │ ⭕ 09:00  ⭕ 10:00     │
    │ ⭕ 14:00  ❌ 15:00 已占用│
    │ ⭕ 16:00               │
    └────────────┬────────────┘
                 │
                 ▼ (用户选择"2025-03-20 14:00")
5️⃣ 前端验证
    ├─ 日期不能是过去
    ├─ 时间在医生可用范围内
    └─ 时间未被其他患者预约
         │
         ▼ (验证通过)
6️⃣ 【步骤3：确认预约】
    ┌─────────────────────────┐
    │ 预约摘要：               │
    │ 医生：李明医生           │
    │ 日期：2025-03-20        │
    │ 时间：14:00             │
    │ 备注：[可选输入]         │
    │                         │
    │ [确认预约] [返回修改]    │
    └────────────┬────────────┘
                 │
                 ▼ (用户点击"确认预约")
7️⃣ 调用 createAppointment() Server Action
    ├─ 获取当前用户ID (通过Clerk)
    ├─ 插入数据库记录
    │   status: "PENDING"
    └─ 返回新预约ID
         │
         ▼
8️⃣ 调用邮件API
    POST /api/send-appointment-email
    ├─ 发送给患者：确认邮件
    └─ 可选：发送给医生/管理员
         │
         ▼
9️⃣ 显示成功消息
    "预约成功！我们已发送确认邮件到您的邮箱。"
         │
         ▼
🔟 重定向到 /dashboard
    用户可以在仪表板看到新预约
```

**涉及的代码文件：**

- `src/app/appointments/page.tsx:1-191` - 预约页面主逻辑
- `src/lib/actions/doctors.ts` - 医生相关操作
- `src/lib/actions/appointments.ts` - 预约相关操作
- `src/app/api/send-appointment-email/route.ts` - 邮件发送API

**关键代码片段：**

```typescript
// 步骤1：获取医生列表
const doctors = await getDoctors()

// 步骤2：前端验证（Zod Schema）
const appointmentSchema = z.object({
  doctorId: z.string(),
  date: z.string().refine(val => new Date(val) >= new Date(), {
    message: "日期不能是过去"
  }),
  time: z.string(),
  notes: z.string().optional()
})

// 步骤3：创建预约
const appointment = await createAppointment({
  doctorId: selectedDoctor.id,
  date: "2025-03-20",
  time: "14:00",
  notes: userNotes
})

// 步骤4：发送邮件
await fetch('/api/send-appointment-email', {
  method: 'POST',
  body: JSON.stringify({
    appointmentId: appointment.id,
    patientEmail: user.email,
    doctorName: selectedDoctor.name
  })
})
```

### 4.3 管理员确认预约流程

```
1️⃣ 管理员登录（邮箱必须是 ADMIN_EMAIL）
         │
         ▼
2️⃣ 访问 /admin 页面
    ├─ Middleware检查用户邮箱
    │   if (user.email !== ADMIN_EMAIL) → 拒绝访问
    └─ 允许进入
         │
         ▼
3️⃣ 显示管理员仪表板
    ┌─────────────────────────────┐
    │ 📊 统计数据                  │
    │ - 总预约数：125             │
    │ - 待确认：8                 │
    │ - 今日预约：12              │
    └─────────────────────────────┘
         │
         ▼
4️⃣ 查看待确认预约列表
    调用 getAllAppointments({ status: "PENDING" })
    ┌─────────────────────────────┐
    │ ID   患者   医生   日期      状态│
    │ #123 张三   李明  03-20    🟡待确认│
    │ #124 李四   王华  03-21    🟡待确认│
    └─────────────┬───────────────┘
                  │
                  ▼ (管理员点击"确认"按钮)
5️⃣ 调用 updateAppointmentStatus()
    参数：{
      appointmentId: "123",
      status: "CONFIRMED"
    }
         │
         ▼
6️⃣ 数据库更新
    prisma.appointment.update({
      where: { id: "123" },
      data: { status: "CONFIRMED" }
    })
         │
         ▼
7️⃣ 发送确认邮件给患者
    "您的预约已确认！"
         │
         ▼
8️⃣ 刷新管理员页面
    待确认数量：8 → 7
```

**涉及的代码文件：**

- `src/app/admin/page.tsx` - 管理员页面
- `src/lib/actions/appointments.ts` - updateAppointmentStatus函数
- `src/middleware.ts` - 管理员权限检查

### 4.4 AI语音助手使用流程

```
1️⃣ 用户登录并订阅Pro计划
         │
         ▼
2️⃣ 访问 /voice 页面
    ├─ Middleware检查订阅状态
    │   if (!user.has({ plan: "ai_basic" | "ai_pro" }))
    │   → 重定向到 /pro 升级页面
    └─ 允许进入
         │
         ▼
3️⃣ 初始化Vapi AI客户端
    useVapi({
      publicKey: VAPI_PUBLIC_KEY,
      assistant: VAPI_ASSISTANT_ID
    })
         │
         ▼
4️⃣ 用户点击"开始对话"按钮
         │
         ▼
5️⃣ 浏览器请求麦克风权限
    navigator.mediaDevices.getUserMedia()
         │
         ▼ (用户允许)
6️⃣ 建立WebSocket连接到Vapi服务器
    wss://api.vapi.ai/...
         │
         ▼
7️⃣ 用户说话："我的牙齿疼怎么办？"
         │
         ├─→ 语音识别（Speech-to-Text）
         │   "我的牙齿疼怎么办？"
         │
         ├─→ AI处理（根据预设提示词）
         │   Vapi AI分析 + 生成回答
         │
         └─→ 语音合成（Text-to-Speech）
             播放AI回答："牙齿疼痛可能由多种原因引起..."
         │
         ▼
8️⃣ 对话继续
    用户可以追问或结束对话
         │
         ▼
9️⃣ 点击"结束对话"
    断开WebSocket连接
```

**涉及的代码文件：**

- `src/app/voice/page.tsx` - 语音助手页面
- `src/lib/vapi.ts` - Vapi客户端配置
- `src/lib/vapi-prompt.ts` - AI助手提示词模板

**AI提示词示例：**

```typescript
// src/lib/vapi-prompt.ts
export const vapiPrompt = `
你是一个专业的牙科咨询助手。你的任务是：
1. 回答常见的牙齿健康问题
2. 提供基本的护理建议
3. 建议何时需要就医
4. 不能诊断疾病或开处方

用户问题示例：
- "我的牙齿很敏感，怎么办？"
- "如何预防蛀牙？"
- "洗牙后需要注意什么？"

回答要求：
- 简洁明了（30秒内）
- 友好专业的语气
- 必要时建议预约医生
`
```

---

## 5. 前后端交互

### 5.1 Server Actions vs API Routes

**DentWise主要使用Server Actions**，仅1个API Route用于邮件发送。

#### 为什么选择Server Actions？

| 对比维度 | Server Actions | 传统API Routes |
|---------|----------------|----------------|
| **类型安全** | ✅ 自动类型推断 | ❌ 需手动定义类型 |
| **代码量** | ✅ 更少（无需写路由） | ❌ 更多（需定义端点） |
| **CSRF保护** | ✅ 自动内置 | ❌ 需手动添加 |
| **调用方式** | ✅ 像函数一样调用 | ❌ 需fetch + JSON |
| **错误处理** | ✅ try/catch即可 | ❌ 需检查HTTP状态码 |

**通俗解释：**

- **Server Actions** = 直接喊服务员点菜
- **API Routes** = 拿起电话拨号点外卖

### 5.2 Server Actions调用方式

#### 方式1：直接在组件中调用

```typescript
// src/app/dashboard/page.tsx
import { getUserAppointments } from "@/lib/actions/appointments"

export default async function DashboardPage() {
  // 直接调用，像普通函数一样
  const appointments = await getUserAppointments()

  return (
    <div>
      {appointments.map(apt => (
        <div key={apt.id}>{apt.date} {apt.time}</div>
      ))}
    </div>
  )
}
```

#### 方式2：在表单提交中使用

```typescript
// src/app/appointments/page.tsx
"use client"
import { createAppointment } from "@/lib/actions/appointments"

function BookingForm() {
  const handleSubmit = async (formData: FormData) => {
    const result = await createAppointment({
      doctorId: formData.get('doctorId') as string,
      date: formData.get('date') as string,
      time: formData.get('time') as string
    })

    if (result.success) {
      alert("预约成功！")
    }
  }

  return (
    <form action={handleSubmit}>
      {/* 表单字段 */}
    </form>
  )
}
```

#### 方式3：使用TanStack Query（React Query）

```typescript
// src/components/AppointmentList.tsx
"use client"
import { useQuery } from "@tanstack/react-query"
import { getUserAppointments } from "@/lib/actions/appointments"

function AppointmentList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['appointments'],
    queryFn: getUserAppointments
  })

  if (isLoading) return <div>加载中...</div>
  if (error) return <div>加载失败</div>

  return (
    <div>
      {data?.map(apt => (
        <AppointmentCard key={apt.id} appointment={apt} />
      ))}
    </div>
  )
}
```

### 5.3 数据获取模式

#### 模式1：服务器端渲染（SSR）

```typescript
// 服务器组件（默认）
export default async function DashboardPage() {
  // 在服务器端获取数据
  const user = await currentUser()
  const stats = await getUserAppointmentStats()

  // 直接渲染，无需useEffect
  return (
    <div>
      <h1>欢迎，{user.firstName}!</h1>
      <p>总预约数：{stats.totalAppointments}</p>
    </div>
  )
}
```

**优势：**
- ✅ SEO友好（搜索引擎可以看到内容）
- ✅ 首屏加载快（服务器直接返回完整HTML）
- ✅ 无需loading状态

#### 模式2：客户端获取（CSR）

```typescript
// 客户端组件
"use client"
import { useState, useEffect } from "react"
import { getDoctors } from "@/lib/actions/doctors"

export default function DoctorSelector() {
  const [doctors, setDoctors] = useState([])

  useEffect(() => {
    getDoctors().then(setDoctors)
  }, [])

  return (
    <select>
      {doctors.map(doc => (
        <option key={doc.id}>{doc.name}</option>
      ))}
    </select>
  )
}
```

**使用场景：**
- 需要用户交互后才加载
- 数据频繁更新
- 不需要SEO

#### 模式3：混合模式（推荐）

```typescript
// 服务器组件加载初始数据
export default async function AppointmentsPage() {
  const initialAppointments = await getUserAppointments()

  // 传递给客户端组件
  return <AppointmentList initialData={initialAppointments} />
}

// 客户端组件处理交互
"use client"
function AppointmentList({ initialData }) {
  const { data } = useQuery({
    queryKey: ['appointments'],
    queryFn: getUserAppointments,
    initialData: initialData  // 使用SSR数据
  })

  // 用户可以刷新、筛选等
  return <div>{/* 渲染列表 */}</div>
}
```

### 5.4 表单验证流程

```
┌─────────────────────────────────────────────────────────────┐
│                      表单验证双重保护                          │
└─────────────────────────────────────────────────────────────┘

1️⃣ 用户填写表单
    ┌─────────────────┐
    │ 日期：2025-01-01│  ← 输入过去的日期
    │ 时间：99:99     │  ← 输入无效时间
    └────────┬────────┘
             │
             ▼
2️⃣ 【前端验证】使用 Zod Schema
    const schema = z.object({
      date: z.string().refine(val => new Date(val) >= new Date()),
      time: z.string().regex(/^([0-1]?[0-9]|2[0-3]):[0-5][0-9]$/)
    })
             │
        ┌────┴────┐
        │         │
      通过       失败
        │         │
        │         └──→ 显示错误提示（实时）
        │              "日期不能是过去"
        │              "时间格式无效"
        │
        ▼
3️⃣ 提交到Server Action
    await createAppointment(data)
             │
             ▼
4️⃣ 【后端验证】再次检查
    ├─ 验证用户是否登录
    ├─ 验证数据格式
    ├─ 验证业务规则（时间冲突检查）
    └─ 验证权限
             │
        ┌────┴────┐
        │         │
      通过       失败
        │         │
        │         └──→ 返回错误消息
        │              { success: false, error: "该时间已被预约" }
        │
        ▼
5️⃣ 写入数据库
```

**代码示例：**

```typescript
// 前端验证Schema
import { z } from "zod"

const appointmentSchema = z.object({
  doctorId: z.string().min(1, "请选择医生"),
  date: z.string().refine(val => {
    return new Date(val) >= new Date()
  }, "日期不能是过去"),
  time: z.string().regex(
    /^([0-1]?[0-9]|2[0-3]):[0-5][0-9]$/,
    "时间格式无效"
  ),
  notes: z.string().max(500, "备注最多500字").optional()
})

// 使用React Hook Form
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"

function BookingForm() {
  const form = useForm({
    resolver: zodResolver(appointmentSchema)
  })

  const onSubmit = async (data) => {
    // 前端验证已通过，调用Server Action
    const result = await createAppointment(data)

    if (!result.success) {
      // 处理后端验证错误
      form.setError("root", { message: result.error })
    }
  }

  return <form onSubmit={form.handleSubmit(onSubmit)}>...</form>
}

// Server Action后端验证
"use server"
export async function createAppointment(data: AppointmentData) {
  // 1. 验证用户登录
  const { userId } = await auth()
  if (!userId) {
    return { success: false, error: "请先登录" }
  }

  // 2. 再次验证数据格式
  const validated = appointmentSchema.safeParse(data)
  if (!validated.success) {
    return { success: false, error: "数据格式无效" }
  }

  // 3. 业务规则验证：检查时间冲突
  const existing = await prisma.appointment.findFirst({
    where: {
      doctorId: data.doctorId,
      date: data.date,
      time: data.time,
      status: { not: "CANCELLED" }
    }
  })

  if (existing) {
    return { success: false, error: "该时间已被预约" }
  }

  // 4. 写入数据库
  const appointment = await prisma.appointment.create({
    data: { ...validated.data, userId }
  })

  return { success: true, appointment }
}
```

---

## 6. API接口文档

### 6.1 Server Actions接口

#### 用户操作 (users.ts)

##### `syncUser()`

**功能：** 同步Clerk用户到本地数据库

**文件位置：** `src/lib/actions/users.ts:14-22`

**调用方式：**
```typescript
import { syncUser } from "@/lib/actions/users"

const user = await syncUser()
```

**返回值：**
```typescript
{
  id: string
  clerkId: string
  email: string
  firstName: string | null
  lastName: string | null
  phone: string | null
  createdAt: Date
  updatedAt: Date
} | null
```

**业务逻辑：**
1. 获取当前登录用户的Clerk ID
2. 查询本地数据库是否存在该用户
3. 如果不存在，创建新用户记录
4. 返回用户信息

---

#### 医生操作 (doctors.ts)

##### `getDoctors()`

**功能：** 获取所有医生列表

**文件位置：** `src/lib/actions/doctors.ts`

**调用方式：**
```typescript
import { getDoctors } from "@/lib/actions/doctors"

const doctors = await getDoctors()
```

**返回值：**
```typescript
[
  {
    id: string
    name: string
    specialty: string
    availability: string  // JSON格式
    createdAt: Date
    updatedAt: Date
  },
  ...
]
```

##### `getDoctorById(id: string)`

**功能：** 根据ID获取单个医生信息

**参数：**
```typescript
{
  id: string  // 医生ID
}
```

**返回值：**
```typescript
{
  id: string
  name: string
  specialty: string
  availability: string
  appointments: Appointment[]  // 包含所有预约
} | null
```

##### `createDoctor(data)`

**功能：** 创建新医生（仅管理员）

**参数：**
```typescript
{
  name: string
  specialty: string
  availability: {
    monday: string[]
    tuesday: string[]
    // ... 其他星期
  }
}
```

**返回值：**
```typescript
{
  success: boolean
  doctor?: Doctor
  error?: string
}
```

##### `updateDoctor(id, data)`

**功能：** 更新医生信息（仅管理员）

**参数：**
```typescript
{
  id: string
  data: {
    name?: string
    specialty?: string
    availability?: object
  }
}
```

---

#### 预约操作 (appointments.ts)

##### `getUserAppointments()`

**功能：** 获取当前用户的所有预约

**调用方式：**
```typescript
import { getUserAppointments } from "@/lib/actions/appointments"

const appointments = await getUserAppointments()
```

**返回值：**
```typescript
[
  {
    id: string
    date: string
    time: string
    status: "PENDING" | "CONFIRMED" | "COMPLETED" | "CANCELLED"
    notes: string | null
    doctor: {
      id: string
      name: string
      specialty: string
    }
    createdAt: Date
  },
  ...
]
```

##### `getUserAppointmentStats()`

**功能：** 获取用户预约统计数据

**返回值：**
```typescript
{
  totalAppointments: number      // 总预约数
  completedAppointments: number  // 已完成数量
}
```

**示例：**
```typescript
const stats = await getUserAppointmentStats()
// { totalAppointments: 15, completedAppointments: 12 }
```

##### `createAppointment(data)`

**功能：** 创建新预约

**参数：**
```typescript
{
  doctorId: string
  date: string       // 格式："YYYY-MM-DD"
  time: string       // 格式："HH:MM"
  notes?: string     // 可选备注
}
```

**示例调用：**
```typescript
const result = await createAppointment({
  doctorId: "doctor_abc123",
  date: "2025-03-20",
  time: "14:00",
  notes: "牙疼两周"
})
```

**返回值：**
```typescript
{
  success: boolean
  appointment?: Appointment
  error?: string
}
```

**可能的错误：**
- "请先登录"
- "该时间已被预约"
- "日期不能是过去"
- "医生不存在"

##### `updateAppointmentStatus(id, status)`

**功能：** 更新预约状态（管理员）

**参数：**
```typescript
{
  appointmentId: string
  status: "PENDING" | "CONFIRMED" | "COMPLETED" | "CANCELLED"
}
```

**示例：**
```typescript
await updateAppointmentStatus("appt_123", "CONFIRMED")
```

##### `cancelAppointment(id)`

**功能：** 取消预约（用户或管理员）

**参数：**
```typescript
{
  appointmentId: string
}
```

**返回值：**
```typescript
{
  success: boolean
  error?: string
}
```

##### `getAllAppointments(filters?)`

**功能：** 获取所有预约（管理员专用）

**参数：**
```typescript
{
  status?: AppointmentStatus
  doctorId?: string
  date?: string
}
```

**示例：**
```typescript
// 获取所有待确认预约
const pending = await getAllAppointments({ status: "PENDING" })

// 获取某医生的所有预约
const doctorAppts = await getAllAppointments({ doctorId: "doctor_123" })

// 获取某日期的所有预约
const todayAppts = await getAllAppointments({ date: "2025-03-20" })
```

---

### 6.2 API Routes接口

#### POST /api/send-appointment-email

**功能：** 发送预约确认邮件

**文件位置：** `src/app/api/send-appointment-email/route.ts`

**请求方法：** POST

**请求头：**
```
Content-Type: application/json
```

**请求体：**
```json
{
  "appointmentId": "appt_abc123"
}
```

**成功响应（200）：**
```json
{
  "success": true,
  "message": "邮件发送成功"
}
```

**错误响应（400/500）：**
```json
{
  "success": false,
  "error": "预约不存在"
}
```

**使用示例：**
```typescript
const response = await fetch('/api/send-appointment-email', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    appointmentId: "appt_abc123"
  })
})

const result = await response.json()

if (result.success) {
  console.log("邮件已发送")
}
```

**邮件内容示例：**

```
主题：DentWise预约确认

尊敬的张三，

您的预约已确认！

预约详情：
- 医生：李明医生
- 专业：牙齿矫正
- 日期：2025年3月20日
- 时间：下午2:00

诊所地址：XXX市XXX路XXX号

如需取消或修改，请登录您的账户。

祝您健康！
DentWise团队
```

---

## 7. 环境配置指南

### 7.1 所有环境变量清单

创建 `.env.local` 文件（位于项目根目录）：

```bash
# 数据库连接（必填）
DATABASE_URL="postgresql://username:password@host:5432/database"

# Clerk认证（必填）
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_..."
CLERK_SECRET_KEY="sk_test_..."
NEXT_PUBLIC_CLERK_SIGN_IN_URL="/sign-in"
NEXT_PUBLIC_CLERK_SIGN_UP_URL="/sign-up"

# Resend邮件服务（必填）
RESEND_API_KEY="re_..."

# Vapi AI语音助手（可选，Pro功能）
NEXT_PUBLIC_VAPI_PUBLIC_KEY="..."
NEXT_PUBLIC_VAPI_ASSISTANT_ID="..."

# 管理员邮箱（必填）
ADMIN_EMAIL="admin@example.com"
```

### 7.2 环境变量详细说明

#### DATABASE_URL

**作用：** PostgreSQL数据库连接字符串

**格式：**
```
postgresql://[用户名]:[密码]@[主机]:[端口]/[数据库名]
```

**获取步骤：**

1. **选择数据库提供商（推荐免费方案）：**
   - [Neon](https://neon.tech) - 免费500MB
   - [Supabase](https://supabase.com) - 免费500MB
   - [Railway](https://railway.app) - 免费500MB

2. **以Neon为例：**
   - 访问 https://neon.tech
   - 点击"Sign Up"注册账户
   - 创建新项目："New Project"
   - 项目名称：`dentwise-db`
   - 区域：选择离你最近的
   - 点击"Create Project"
   - 复制连接字符串（已包含用户名密码）

   示例：
   ```
   postgresql://john:abc123xyz@ep-cool-breeze-123456.us-east-2.aws.neon.tech/dentwise?sslmode=require
   ```

3. **粘贴到 `.env.local`：**
   ```bash
   DATABASE_URL="postgresql://john:abc123xyz@ep-cool-breeze-123456.us-east-2.aws.neon.tech/dentwise?sslmode=require"
   ```

---

#### Clerk认证变量

**作用：** 用户注册登录系统

**获取步骤：**

1. **注册Clerk账户：**
   - 访问 https://clerk.com
   - 点击"Start Building for Free"
   - 使用GitHub或邮箱注册

2. **创建应用：**
   - 点击"+ Create Application"
   - 应用名称：`DentWise`
   - 选择认证方式：
     - ✅ Email + Password
     - ✅ Google OAuth
     - ✅ GitHub OAuth
   - 点击"Create Application"

3. **获取API密钥：**
   - 进入应用后，点击左侧"API Keys"
   - 复制两个密钥：
     - `Publishable key` (公开密钥，前端用)
     - `Secret key` (私密密钥，后端用)

4. **配置环境变量：**
   ```bash
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_c29tZS1yYW5kb20tc3RyaW5nLTEyMzQ1Njc4OTA"
   CLERK_SECRET_KEY="sk_test_YW5vdGhlci1yYW5kb20tc3RyaW5nLTk4NzY1NDMyMTA"
   NEXT_PUBLIC_CLERK_SIGN_IN_URL="/sign-in"
   NEXT_PUBLIC_CLERK_SIGN_UP_URL="/sign-up"
   ```

**注意：**
- `NEXT_PUBLIC_` 前缀的变量会暴露给浏览器（公开的）
- `CLERK_SECRET_KEY` 不要泄露（私密的）

---

#### RESEND_API_KEY

**作用：** 发送邮件通知

**获取步骤：**

1. **注册Resend账户：**
   - 访问 https://resend.com
   - 点击"Get Started"
   - 使用邮箱注册

2. **验证域名（可选，生产环境）：**
   - 如果有自己的域名（如 dentwise.com）
   - 添加DNS记录验证域名所有权
   - 从该域名发送邮件（如 noreply@dentwise.com）

3. **使用测试域名（开发环境）：**
   - Resend提供测试域名：`onboarding@resend.dev`
   - 只能发送到你自己的邮箱
   - 免费额度：每月100封

4. **获取API密钥：**
   - 点击左侧"API Keys"
   - 点击"Create API Key"
   - 名称：`dentwise-dev`
   - 权限：`Sending access`
   - 点击"Create"
   - 复制密钥（只显示一次！）

5. **配置环境变量：**
   ```bash
   RESEND_API_KEY="re_AbCdEfGh_1234567890aBcDeFgHiJkLmNoPqRsTuVwXyZ"
   ```

**测试邮件发送：**
```typescript
import { resend } from '@/lib/resend'

await resend.emails.send({
  from: 'DentWise <onboarding@resend.dev>',
  to: 'your@email.com',  // 你的邮箱
  subject: '测试邮件',
  html: '<p>这是一封测试邮件</p>'
})
```

---

#### Vapi AI变量（可选）

**作用：** AI语音助手功能

**获取步骤：**

1. **注册Vapi账户：**
   - 访问 https://vapi.ai
   - 点击"Get Started"
   - 注册账户

2. **创建助手：**
   - 进入Dashboard
   - 点击"Create Assistant"
   - 配置助手：
     - 名称：`DentWise牙科咨询助手`
     - 语言：Chinese (Mandarin)
     - 声音：选择自然的中文声音
     - 提示词：粘贴 `src/lib/vapi-prompt.ts` 中的内容

3. **获取密钥：**
   - 点击"Settings" → "API Keys"
   - 复制：
     - Public Key（公开密钥）
     - Assistant ID（助手ID）

4. **配置环境变量：**
   ```bash
   NEXT_PUBLIC_VAPI_PUBLIC_KEY="pk_vapi_abc123..."
   NEXT_PUBLIC_VAPI_ASSISTANT_ID="asst_xyz789..."
   ```

**注意：**
- Vapi有免费试用额度
- 正式使用需付费
- 如不需要AI功能，可以不配置

---

#### ADMIN_EMAIL

**作用：** 指定管理员账户

**配置方式：**
```bash
ADMIN_EMAIL="admin@yourdomain.com"
```

**说明：**
- 只有这个邮箱登录的用户才能访问 `/admin` 页面
- 可以设置多个管理员（需修改代码）
- 建议使用你自己的邮箱

---

### 7.3 本地开发环境配置

**完整步骤：**

```bash
# 1. 克隆项目（如果是新项目）
git clone <repository-url>
cd dentwise

# 2. 安装依赖
npm install

# 3. 创建 .env.local 文件
touch .env.local

# 4. 编辑 .env.local（参考上面的说明填写）
nano .env.local
# 或使用 VS Code: code .env.local

# 5. 生成Prisma客户端
npx prisma generate

# 6. 同步数据库结构
npx prisma db push

# 7. （可选）填充测试数据
npx prisma db seed  # 如果有seed脚本

# 8. 启动开发服务器
npm run dev

# 9. 打开浏览器
# 访问 http://localhost:3000
```

**验证配置是否正确：**

1. **数据库连接：**
   ```bash
   npx prisma studio
   # 应该能打开数据库管理界面（http://localhost:5555）
   ```

2. **Clerk认证：**
   - 访问 http://localhost:3000
   - 点击"登录"按钮
   - 应该显示Clerk登录弹窗

3. **邮件服务：**
   - 创建一个测试预约
   - 检查邮箱是否收到确认邮件

### 7.4 生产环境配置

**部署到Vercel/Sevalla时的环境变量配置：**

1. **在平台添加环境变量：**
   - Vercel: Settings → Environment Variables
   - Sevalla: 项目设置 → Environment

2. **添加所有变量（与 `.env.local` 相同）：**
   ```
   DATABASE_URL
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
   CLERK_SECRET_KEY
   RESEND_API_KEY
   ADMIN_EMAIL
   ...
   ```

3. **重要设置：**
   - `DATABASE_URL`: 使用生产数据库（不要用本地数据库！）
   - `RESEND_API_KEY`: 使用验证过的域名
   - 确保所有 `NEXT_PUBLIC_*` 变量也添加了

4. **数据库迁移：**
   ```bash
   # 生产环境第一次部署时执行
   npx prisma db push
   ```

---

### 7.5 常见配置问题排查

#### 问题1：数据库连接失败

**错误信息：**
```
Error: P1001: Can't reach database server at `localhost:5432`
```

**解决方案：**
1. 检查 `DATABASE_URL` 是否正确
2. 确认数据库服务是否运行
3. 检查网络连接
4. 如果用Neon/Supabase，确认项目未暂停

#### 问题2：Clerk认证无法工作

**错误信息：**
```
Clerk: Invalid publishable key
```

**解决方案：**
1. 检查 `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` 是否正确
2. 确认密钥前缀是 `pk_test_` 或 `pk_live_`
3. 重新从Clerk Dashboard复制密钥
4. 重启开发服务器（`npm run dev`）

#### 问题3：邮件发送失败

**错误信息：**
```
Error: Invalid API key
```

**解决方案：**
1. 检查 `RESEND_API_KEY` 是否正确
2. 确认密钥前缀是 `re_`
3. 检查Resend账户是否激活
4. 确认邮件发送额度未用完

#### 问题4：环境变量不生效

**症状：** 代码中读取到 `undefined`

**解决方案：**
1. 确认变量名前缀：
   - 前端用：必须是 `NEXT_PUBLIC_*`
   - 后端用：不需要前缀
2. 重启开发服务器（修改 `.env.local` 后必须重启）
3. 清除缓存：
   ```bash
   rm -rf .next
   npm run dev
   ```

---

## 8. 二次开发指南

### 8.1 开发环境搭建

#### 必备工具

```bash
# 1. Node.js（必须 v20 或更高）
node -v  # 应该显示 v20.x.x 或更高

# 如果版本过低，安装最新版：
# macOS/Linux: 使用 nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20

# Windows: 下载安装包
# https://nodejs.org/

# 2. Git
git --version

# 3. 代码编辑器（推荐VS Code）
# 下载：https://code.visualstudio.com/

# 4. 推荐的VS Code扩展
code --install-extension bradlc.vscode-tailwindcss
code --install-extension Prisma.prisma
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
```

#### 克隆并启动项目

```bash
# 1. 克隆仓库
git clone <your-repo-url>
cd dentwise

# 2. 安装依赖
npm install

# 3. 配置环境变量（参考7.3节）
cp .env.example .env.local
# 编辑 .env.local 填写真实值

# 4. 初始化数据库
npx prisma generate
npx prisma db push

# 5. 启动开发服务器
npm run dev

# 6. 打开浏览器
# http://localhost:3000
```

---

### 8.2 项目结构说明

```
dentwise/
│
├── prisma/
│   └── schema.prisma          # 数据库模型定义（修改表结构从这里开始）
│
├── src/
│   ├── app/                   # 页面和路由（App Router）
│   │   ├── page.tsx           # 首页 (/)
│   │   ├── dashboard/         # 仪表板页面
│   │   │   └── page.tsx       # /dashboard
│   │   ├── appointments/      # 预约页面
│   │   │   └── page.tsx       # /appointments
│   │   ├── admin/             # 管理员页面
│   │   │   └── page.tsx       # /admin
│   │   ├── api/               # API路由
│   │   │   └── send-appointment-email/
│   │   │       └── route.ts   # POST /api/send-appointment-email
│   │   ├── layout.tsx         # 根布局（Clerk Provider在这里）
│   │   └── globals.css        # 全局样式
│   │
│   ├── components/            # 可复用组件
│   │   ├── ui/                # Shadcn UI组件
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   └── ...
│   │   ├── Navbar.tsx         # 导航栏
│   │   ├── Footer.tsx         # 页脚
│   │   └── ...
│   │
│   └── lib/                   # 核心库文件
│       ├── actions/           # Server Actions（主要业务逻辑）
│       │   ├── users.ts       # 用户操作
│       │   ├── doctors.ts     # 医生操作
│       │   └── appointments.ts # 预约操作
│       ├── prisma.ts          # Prisma客户端单例
│       ├── resend.ts          # Resend邮件客户端
│       ├── vapi.ts            # Vapi AI客户端
│       ├── utils.ts           # 工具函数
│       └── vapi-prompt.ts     # AI提示词
│
├── public/                    # 静态资源（图片、字体等）
│   ├── logo.svg
│   └── ...
│
├── .env.local                 # 环境变量（不要提交到Git！）
├── .gitignore                 # Git忽略规则
├── next.config.ts             # Next.js配置
├── package.json               # 依赖管理
├── tsconfig.json              # TypeScript配置
├── tailwind.config.ts         # Tailwind CSS配置
└── README.md                  # 项目说明
```

**文件修改频率指南：**

| 文件/文件夹 | 修改频率 | 说明 |
|-----------|---------|------|
| `src/app/*` | 🔴 高频 | 添加新页面、修改UI |
| `src/components/*` | 🔴 高频 | 创建和修改组件 |
| `src/lib/actions/*` | 🟡 中频 | 添加新业务逻辑 |
| `prisma/schema.prisma` | 🟡 中频 | 添加新数据模型 |
| `src/lib/utils.ts` | 🟢 低频 | 添加工具函数 |
| `next.config.ts` | 🟢 低频 | 调整Next.js配置 |
| `tailwind.config.ts` | 🟢 低频 | 自定义主题颜色 |

---

### 8.3 常见开发任务示例

#### 任务1：添加新数据模型

**场景：** 添加"评论"功能，让用户可以给医生留评论

**步骤：**

1. **修改数据库Schema:**

```prisma
// prisma/schema.prisma

// 添加新模型
model Review {
  id        String   @id @default(cuid())
  rating    Int      // 评分 1-5
  comment   String   // 评论内容
  userId    String   // 评论者
  doctorId  String   // 被评论的医生
  createdAt DateTime @default(now())

  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  doctor Doctor @relation(fields: [doctorId], references: [id], onDelete: Cascade)

  @@map("reviews")
}

// 修改User模型（添加关系）
model User {
  // ... 现有字段
  reviews Review[]  // 新增：一个用户可以写多个评论
}

// 修改Doctor模型（添加关系）
model Doctor {
  // ... 现有字段
  reviews Review[]  // 新增：一个医生可以收到多个评论
}
```

2. **同步数据库：**

```bash
npx prisma generate  # 生成新类型
npx prisma db push   # 推送到数据库
```

3. **创建Server Actions:**

```typescript
// src/lib/actions/reviews.ts
"use server"

import { auth } from "@clerk/nextjs/server"
import { prisma } from "@/lib/prisma"

// 创建评论
export async function createReview(data: {
  doctorId: string
  rating: number
  comment: string
}) {
  const { userId } = await auth()

  if (!userId) {
    return { success: false, error: "请先登录" }
  }

  // 验证评分范围
  if (data.rating < 1 || data.rating > 5) {
    return { success: false, error: "评分必须在1-5之间" }
  }

  const review = await prisma.review.create({
    data: {
      ...data,
      userId: userId
    }
  })

  return { success: true, review }
}

// 获取医生的所有评论
export async function getDoctorReviews(doctorId: string) {
  const reviews = await prisma.review.findMany({
    where: { doctorId },
    include: {
      user: {
        select: {
          firstName: true,
          lastName: true
        }
      }
    },
    orderBy: { createdAt: 'desc' }
  })

  return reviews
}
```

4. **创建评论组件：**

```typescript
// src/components/ReviewForm.tsx
"use client"

import { useState } from "react"
import { createReview } from "@/lib/actions/reviews"
import { Button } from "@/components/ui/button"

export function ReviewForm({ doctorId }: { doctorId: string }) {
  const [rating, setRating] = useState(5)
  const [comment, setComment] = useState("")

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()

    const result = await createReview({
      doctorId,
      rating,
      comment
    })

    if (result.success) {
      alert("评论提交成功！")
      setComment("")
    } else {
      alert(result.error)
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>评分：</label>
        <select value={rating} onChange={e => setRating(Number(e.target.value))}>
          <option value={5}>⭐⭐⭐⭐⭐</option>
          <option value={4}>⭐⭐⭐⭐</option>
          <option value={3}>⭐⭐⭐</option>
          <option value={2}>⭐⭐</option>
          <option value={1}>⭐</option>
        </select>
      </div>

      <div>
        <label>评论：</label>
        <textarea
          value={comment}
          onChange={e => setComment(e.target.value)}
          placeholder="分享您的就诊体验..."
          required
        />
      </div>

      <Button type="submit">提交评论</Button>
    </form>
  )
}
```

5. **在医生页面显示评论：**

```typescript
// src/app/doctors/[id]/page.tsx
import { getDoctorReviews } from "@/lib/actions/reviews"
import { ReviewForm } from "@/components/ReviewForm"

export default async function DoctorDetailPage({
  params
}: {
  params: { id: string }
}) {
  const reviews = await getDoctorReviews(params.id)

  return (
    <div>
      <h1>医生详情</h1>

      {/* 评论列表 */}
      <div>
        <h2>患者评价</h2>
        {reviews.map(review => (
          <div key={review.id}>
            <p>{"⭐".repeat(review.rating)}</p>
            <p>{review.comment}</p>
            <small>
              {review.user.firstName} {review.user.lastName}
            </small>
          </div>
        ))}
      </div>

      {/* 评论表单 */}
      <ReviewForm doctorId={params.id} />
    </div>
  )
}
```

---

#### 任务2：创建新API端点

**场景：** 创建一个API端点来获取统计数据（供外部系统调用）

**步骤：**

1. **创建API路由文件：**

```typescript
// src/app/api/stats/route.ts
import { NextRequest, NextResponse } from "next/server"
import { auth } from "@clerk/nextjs/server"
import { prisma } from "@/lib/prisma"

export async function GET(request: NextRequest) {
  try {
    // 1. 验证用户权限（可选）
    const { userId } = await auth()
    if (!userId) {
      return NextResponse.json(
        { error: "未授权" },
        { status: 401 }
      )
    }

    // 2. 获取统计数据
    const [totalUsers, totalDoctors, totalAppointments] = await Promise.all([
      prisma.user.count(),
      prisma.doctor.count(),
      prisma.appointment.count()
    ])

    const stats = {
      users: totalUsers,
      doctors: totalDoctors,
      appointments: totalAppointments,
      timestamp: new Date().toISOString()
    }

    // 3. 返回JSON响应
    return NextResponse.json(stats)

  } catch (error) {
    console.error("统计数据获取失败:", error)
    return NextResponse.json(
      { error: "服务器错误" },
      { status: 500 }
    )
  }
}
```

2. **测试API:**

```bash
# 方式1：浏览器访问
# http://localhost:3000/api/stats

# 方式2：curl命令
curl http://localhost:3000/api/stats

# 方式3：JavaScript fetch
fetch('/api/stats')
  .then(res => res.json())
  .then(data => console.log(data))
```

**响应示例：**
```json
{
  "users": 150,
  "doctors": 8,
  "appointments": 342,
  "timestamp": "2025-03-20T10:30:00.000Z"
}
```

---

#### 任务3：添加新页面

**场景：** 添加一个"帮助中心"页面

**步骤：**

1. **创建页面文件：**

```typescript
// src/app/help/page.tsx
import { Navbar } from "@/components/Navbar"
import { Footer } from "@/components/Footer"

export default function HelpPage() {
  return (
    <div>
      <Navbar />

      <main className="container mx-auto px-4 py-8">
        <h1 className="text-3xl font-bold mb-6">帮助中心</h1>

        <div className="space-y-8">
          <section>
            <h2 className="text-2xl font-semibold mb-4">如何预约？</h2>
            <ol className="list-decimal list-inside space-y-2">
              <li>登录您的账户</li>
              <li>点击"预约医生"</li>
              <li>选择医生和时间</li>
              <li>确认预约</li>
            </ol>
          </section>

          <section>
            <h2 className="text-2xl font-semibold mb-4">如何取消预约？</h2>
            <p>
              进入"我的仪表板" → 找到预约 → 点击"取消"按钮
            </p>
          </section>

          <section>
            <h2 className="text-2xl font-semibold mb-4">常见问题</h2>
            <div className="space-y-4">
              <details className="border p-4 rounded">
                <summary className="cursor-pointer font-medium">
                  预约后多久会收到确认邮件？
                </summary>
                <p className="mt-2 text-gray-600">
                  通常在预约成功后的1分钟内会收到邮件。如果未收到，请检查垃圾邮件文件夹。
                </p>
              </details>

              <details className="border p-4 rounded">
                <summary className="cursor-pointer font-medium">
                  可以修改预约时间吗？
                </summary>
                <p className="mt-2 text-gray-600">
                  可以。先取消现有预约，然后重新选择时间。
                </p>
              </details>
            </div>
          </section>
        </div>
      </main>

      <Footer />
    </div>
  )
}
```

2. **添加元数据（SEO优化）：**

```typescript
// src/app/help/page.tsx
import { Metadata } from "next"

export const metadata: Metadata = {
  title: "帮助中心 | DentWise",
  description: "DentWise使用指南和常见问题解答"
}

export default function HelpPage() {
  // ... 页面内容
}
```

3. **添加导航链接：**

```typescript
// src/components/Navbar.tsx
<nav>
  <Link href="/">首页</Link>
  <Link href="/dashboard">仪表板</Link>
  <Link href="/help">帮助中心</Link>  {/* 新增 */}
</nav>
```

4. **访问页面：**
```
http://localhost:3000/help
```

---

#### 任务4：修改组件样式

**场景：** 修改按钮的主题颜色

**步骤：**

1. **修改Tailwind配置（全局主题）：**

```typescript
// tailwind.config.ts
import type { Config } from "tailwindcss"

const config: Config = {
  theme: {
    extend: {
      colors: {
        // 修改主色调（原来是蓝色，改成绿色）
        primary: {
          50: '#f0fdf4',
          100: '#dcfce7',
          200: '#bbf7d0',
          300: '#86efac',
          400: '#4ade80',
          500: '#22c55e',  // 主色
          600: '#16a34a',
          700: '#15803d',
          800: '#166534',
          900: '#14532d',
        }
      }
    }
  }
}

export default config
```

2. **修改单个组件样式：**

```typescript
// src/components/ui/button.tsx

// 原来的代码
<button className="bg-blue-500 hover:bg-blue-600 text-white">
  点击我
</button>

// 修改后（使用新的主题色）
<button className="bg-primary-500 hover:bg-primary-600 text-white">
  点击我
</button>
```

3. **使用CSS变量（更灵活）：**

```css
/* src/app/globals.css */
@layer base {
  :root {
    --primary: 142 71% 45%;  /* HSL颜色值 */
    --primary-foreground: 0 0% 100%;
  }
}
```

```typescript
// 使用CSS变量的组件
<button className="bg-primary text-primary-foreground">
  点击我
</button>
```

---

### 8.4 调试技巧

#### 技巧1：使用Console.log

```typescript
// Server Action中调试
"use server"

export async function createAppointment(data: AppointmentData) {
  console.log("📌 收到的数据:", data)

  const { userId } = await auth()
  console.log("👤 当前用户ID:", userId)

  const appointment = await prisma.appointment.create({ data })
  console.log("✅ 创建的预约:", appointment)

  return { success: true, appointment }
}

// 查看输出：终端（不是浏览器控制台！）
```

#### 技巧2：使用Prisma Studio查看数据库

```bash
npx prisma studio

# 打开 http://localhost:5555
# 可以可视化查看/编辑所有数据
```

#### 技巧3：使用React DevTools

1. 安装浏览器扩展：
   - Chrome: [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)

2. 使用方法：
   - F12打开开发者工具
   - 切换到"Components"标签
   - 查看组件树和props/state

#### 技巧4：使用Next.js错误页面

```typescript
// src/app/error.tsx（全局错误处理）
"use client"

export default function Error({
  error,
  reset
}: {
  error: Error
  reset: () => void
}) {
  return (
    <div>
      <h2>出错了！</h2>
      <p>{error.message}</p>
      <button onClick={reset}>重试</button>
    </div>
  )
}
```

#### 技巧5：使用TypeScript类型检查

```bash
# 运行类型检查
npx tsc --noEmit

# 查看所有类型错误
# 修复后再运行代码
```

---

### 8.5 性能优化建议

#### 1. 图片优化

```typescript
// ❌ 不推荐：使用普通<img>
<img src="/large-image.jpg" alt="医生照片" />

// ✅ 推荐：使用Next.js Image组件
import Image from "next/image"

<Image
  src="/large-image.jpg"
  alt="医生照片"
  width={400}
  height={300}
  loading="lazy"  // 延迟加载
  quality={85}    // 压缩质量
/>
```

#### 2. 数据库查询优化

```typescript
// ❌ N+1查询问题
const appointments = await prisma.appointment.findMany()
for (const apt of appointments) {
  const doctor = await prisma.doctor.findUnique({
    where: { id: apt.doctorId }
  })
  // 每个预约都查询一次，慢！
}

// ✅ 使用include一次性获取
const appointments = await prisma.appointment.findMany({
  include: {
    doctor: true,  // 自动JOIN查询
    user: true
  }
})
// 只查询一次，快！
```

#### 3. 并行查询

```typescript
// ❌ 串行查询（慢）
const users = await prisma.user.count()
const doctors = await prisma.doctor.count()
const appointments = await prisma.appointment.count()
// 总时间 = 时间1 + 时间2 + 时间3

// ✅ 并行查询（快）
const [users, doctors, appointments] = await Promise.all([
  prisma.user.count(),
  prisma.doctor.count(),
  prisma.appointment.count()
])
// 总时间 = max(时间1, 时间2, 时间3)
```

#### 4. 使用React.memo避免重复渲染

```typescript
// ❌ 每次父组件更新都会重新渲染
function DoctorCard({ doctor }) {
  console.log("渲染DoctorCard")
  return <div>{doctor.name}</div>
}

// ✅ 只有props变化时才重新渲染
import { memo } from "react"

const DoctorCard = memo(function DoctorCard({ doctor }) {
  console.log("渲染DoctorCard")
  return <div>{doctor.name}</div>
})
```

---

## 9. 部署指南

### 9.1 部署平台选择

| 平台 | 免费额度 | 优势 | 适用场景 |
|------|---------|------|---------|
| **Vercel** | 免费版足够小项目 | Next.js官方，零配置 | 个人项目、快速原型 |
| **Sevalla** | 有免费层 | 支持多种框架 | 预算有限的项目 |
| **Railway** | $5免费额度 | 简单易用 | 小型应用 |
| **自有服务器** | 自己承担成本 | 完全控制 | 企业级应用 |

### 9.2 部署到Vercel（推荐）

**为什么选择Vercel？**
- Next.js官方平台，兼容性最好
- 自动CI/CD（Git推送自动部署）
- 全球CDN加速
- 免费SSL证书

**步骤：**

1. **准备工作：**
   ```bash
   # 确保代码已提交到Git
   git add .
   git commit -m "准备部署"
   git push origin main
   ```

2. **注册Vercel账户：**
   - 访问 https://vercel.com
   - 使用GitHub账户登录（推荐）

3. **导入项目：**
   - 点击"Add New" → "Project"
   - 选择你的GitHub仓库（dentwise）
   - 点击"Import"

4. **配置环境变量：**
   - 在"Environment Variables"部分添加：
   ```
   DATABASE_URL
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
   CLERK_SECRET_KEY
   RESEND_API_KEY
   ADMIN_EMAIL
   NEXT_PUBLIC_VAPI_PUBLIC_KEY
   NEXT_PUBLIC_VAPI_ASSISTANT_ID
   ```
   - 注意：使用生产环境的值（不要用本地测试值！）

5. **部署设置：**
   - Framework Preset: Next.js（自动检测）
   - Build Command: `npm run build`（默认）
   - Output Directory: `.next`（默认）
   - Install Command: `npm install`（默认）

6. **开始部署：**
   - 点击"Deploy"
   - 等待3-5分钟
   - 部署成功后会生成域名：`https://your-app.vercel.app`

7. **初始化生产数据库：**
   ```bash
   # 在本地连接生产数据库并推送schema
   DATABASE_URL="你的生产数据库URL" npx prisma db push
   ```

8. **验证部署：**
   - 访问生成的域名
   - 测试登录功能
   - 创建一个测试预约
   - 检查邮件是否发送

**自动重新部署：**
```bash
# 以后每次代码更新
git add .
git commit -m "更新功能"
git push origin main

# Vercel自动检测并重新部署
```

---

### 9.3 自定义域名

**步骤：**

1. **购买域名：**
   - 推荐平台：Namecheap、GoDaddy、阿里云
   - 例如：`dentwise.com`

2. **在Vercel添加域名：**
   - 进入项目 → Settings → Domains
   - 输入域名：`dentwise.com`
   - 点击"Add"

3. **配置DNS记录：**
   - 在域名提供商的DNS设置中添加：
   ```
   类型：A
   名称：@
   值：76.76.21.21（Vercel的IP）

   类型：CNAME
   名称：www
   值：cname.vercel-dns.com
   ```

4. **等待DNS传播：**
   - 通常需要10分钟到24小时
   - 可以使用 https://dnschecker.org 检查

5. **自动HTTPS：**
   - Vercel自动配置SSL证书
   - 你的网站会自动使用 `https://dentwise.com`

---

### 9.4 常见部署问题排查

#### 问题1：构建失败

**错误信息：**
```
Error: Build failed with exit code 1
```

**排查步骤：**
1. 检查构建日志中的具体错误
2. 常见原因：
   - TypeScript类型错误
   - 缺少环境变量
   - 依赖版本冲突

3. 本地测试生产构建：
   ```bash
   npm run build
   # 如果本地构建失败，修复错误后再部署
   ```

#### 问题2：数据库连接失败

**错误信息：**
```
PrismaClientInitializationError: Can't reach database
```

**解决方案：**
1. 检查 `DATABASE_URL` 是否正确
2. 确认生产数据库允许Vercel的IP访问
3. 检查数据库是否已初始化：
   ```bash
   npx prisma db push
   ```

#### 问题3：环境变量不生效

**症状：** 某些功能正常工作（如登录失败）

**解决方案：**
1. 检查环境变量名是否正确（区分大小写）
2. 确认 `NEXT_PUBLIC_*` 前缀对于客户端变量
3. 重新部署：
   - Vercel Dashboard → Deployments
   - 点击最新部署旁的三个点 → "Redeploy"

#### 问题4：邮件发送失败

**解决方案：**
1. 确认使用了验证过的域名（生产环境）
2. 检查Resend API密钥是否正确
3. 查看Vercel日志：
   - Dashboard → Functions
   - 点击失败的请求查看详细错误

---

## 10. 附录

### 10.1 技术术语表

| 术语 | 简单解释 | 类比 |
|------|---------|------|
| **Next.js** | React的全栈框架 | 像房屋的框架，提供结构和支撑 |
| **React** | 前端UI库 | 像乐高积木，组件化搭建界面 |
| **TypeScript** | 带类型的JavaScript | 像拼写检查，提前发现错误 |
| **Prisma** | 数据库ORM工具 | 像翻译官，把代码翻译成SQL |
| **PostgreSQL** | 关系型数据库 | 像Excel的超级增强版 |
| **Clerk** | 认证服务 | 像门卫，管理谁能进入 |
| **Server Actions** | 服务器端函数 | 像餐厅服务员，处理用户请求 |
| **API Route** | REST API端点 | 像电话号码，每个号码提供不同服务 |
| **Tailwind CSS** | 原子化CSS框架 | 像搭积木一样组合样式 |
| **Shadcn/ui** | UI组件库 | 像宜家家具，拿来即用 |
| **CRUD** | 增删改查 | 数据操作的四种基本方式 |
| **SSR** | 服务器端渲染 | 服务器生成HTML再发给浏览器 |
| **CSR** | 客户端渲染 | 浏览器运行JavaScript生成页面 |
| **JWT** | 身份验证令牌 | 像门票，证明你是谁 |
| **ORM** | 对象关系映射 | 用代码操作数据库，无需写SQL |
| **Middleware** | 中间件 | 像安检，请求到达前先检查 |

### 10.2 常用命令速查

#### 开发命令

```bash
# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 启动生产服务器
npm run start

# 代码检查
npm run lint

# 代码格式化
npm run format
```

#### 数据库命令

```bash
# 生成Prisma客户端（修改schema后必须执行）
npx prisma generate

# 推送schema到数据库（开发环境）
npx prisma db push

# 创建迁移文件（生产环境）
npx prisma migrate dev --name 迁移名称

# 打开Prisma Studio（可视化数据库管理）
npx prisma studio

# 重置数据库（删除所有数据！）
npx prisma migrate reset
```

#### Git命令

```bash
# 查看状态
git status

# 添加所有改动
git add .

# 提交
git commit -m "提交信息"

# 推送到远程
git push origin main

# 拉取最新代码
git pull origin main

# 创建新分支
git checkout -b feature/新功能名称

# 切换分支
git checkout main

# 合并分支
git merge feature/新功能名称
```

#### 依赖管理

```bash
# 安装依赖
npm install

# 安装特定包
npm install package-name

# 安装开发依赖
npm install -D package-name

# 卸载包
npm uninstall package-name

# 更新所有依赖
npm update

# 清除缓存
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### 10.3 学习资源推荐

#### 官方文档

- **Next.js**: https://nextjs.org/docs
- **React**: https://react.dev
- **TypeScript**: https://www.typescriptlang.org/docs
- **Prisma**: https://www.prisma.io/docs
- **Tailwind CSS**: https://tailwindcss.com/docs
- **Clerk**: https://clerk.com/docs

#### 中文教程

- **Next.js中文文档**: https://www.nextjs.cn/
- **React中文文档**: https://zh-hans.react.dev/
- **Prisma中文教程**: https://prisma.yoga/
- **TypeScript中文手册**: https://www.tslang.cn/docs/home.html

#### 视频教程

- **B站搜索**:
  - "Next.js 14 教程"
  - "React 2024 完整教程"
  - "Prisma ORM 入门"
  - "Tailwind CSS 快速上手"

#### 社区资源

- **掘金**: https://juejin.cn （中文技术社区）
- **SegmentFault**: https://segmentfault.com
- **Stack Overflow**: https://stackoverflow.com（英文，但最全面）
- **GitHub Discussions**: 各个技术的官方讨论区

### 10.4 常见问题FAQ

#### Q1: 如何重置忘记的密码？

**A:** DentWise使用Clerk管理认证，密码重置由Clerk自动处理：
1. 点击登录页的"忘记密码"
2. 输入邮箱
3. 点击邮件中的重置链接
4. 设置新密码

#### Q2: 如何添加新的管理员？

**A:** 修改 `.env.local` 中的 `ADMIN_EMAIL`：
```bash
# 单个管理员
ADMIN_EMAIL="admin@example.com"

# 多个管理员（需修改代码）
# src/middleware.ts 或权限检查逻辑
const ADMIN_EMAILS = [
  "admin1@example.com",
  "admin2@example.com"
]
```

#### Q3: 如何修改邮件模板？

**A:** 编辑邮件发送代码：
```typescript
// src/app/api/send-appointment-email/route.ts

await resend.emails.send({
  from: 'DentWise <noreply@dentwise.com>',
  to: patientEmail,
  subject: '预约确认',  // 修改标题
  html: `
    <h1>您的预约已确认</h1>  <!-- 自定义HTML -->
    <p>医生：${doctorName}</p>
    <p>时间：${date} ${time}</p>
  `
})
```

#### Q4: 如何导出所有预约数据？

**A:**
1. 使用Prisma Studio:
   ```bash
   npx prisma studio
   ```
   - 打开Appointments表
   - 右上角点击"导出"按钮

2. 使用代码导出CSV:
   ```typescript
   // 创建一个Server Action
   export async function exportAppointments() {
     const appointments = await prisma.appointment.findMany({
       include: { user: true, doctor: true }
     })

     // 转换为CSV格式
     const csv = appointments.map(apt =>
       `${apt.id},${apt.user.email},${apt.doctor.name},${apt.date}`
     ).join('\n')

     return csv
   }
   ```

#### Q5: 如何备份数据库？

**A:**
1. **使用数据库平台的备份功能**（推荐）：
   - Neon: 自动备份，可在Dashboard恢复
   - Supabase: Settings → Database → Backups

2. **手动导出**：
   ```bash
   # PostgreSQL命令行工具
   pg_dump -h [host] -U [username] -d [database] > backup.sql
   ```

3. **使用Prisma**：
   ```bash
   # 导出schema
   npx prisma db pull
   ```

#### Q6: 如何限制预约时间（如只允许工作日）？

**A:** 修改前端验证和后端逻辑：

```typescript
// 前端验证
const appointmentSchema = z.object({
  date: z.string().refine(val => {
    const date = new Date(val)
    const day = date.getDay()
    return day >= 1 && day <= 5  // 1=周一, 5=周五
  }, "只能预约工作日（周一至周五）")
})

// 后端验证
export async function createAppointment(data) {
  const date = new Date(data.date)
  const day = date.getDay()

  if (day === 0 || day === 6) {
    return { success: false, error: "周末不接受预约" }
  }

  // ... 其他逻辑
}
```

#### Q7: 如何添加短信通知？

**A:** 集成短信服务（如Twilio）：

1. 安装Twilio SDK:
   ```bash
   npm install twilio
   ```

2. 配置环境变量:
   ```bash
   TWILIO_ACCOUNT_SID="..."
   TWILIO_AUTH_TOKEN="..."
   TWILIO_PHONE_NUMBER="+1234567890"
   ```

3. 创建短信发送函数:
   ```typescript
   import twilio from 'twilio'

   const client = twilio(
     process.env.TWILIO_ACCOUNT_SID,
     process.env.TWILIO_AUTH_TOKEN
   )

   export async function sendSMS(to: string, message: string) {
     await client.messages.create({
       body: message,
       from: process.env.TWILIO_PHONE_NUMBER,
       to: to
     })
   }
   ```

4. 在预约创建后调用:
   ```typescript
   await sendSMS(
     user.phone,
     `您的预约已确认！医生：${doctor.name}，时间：${date} ${time}`
   )
   ```

---

## 📝 文档结束

**生成信息：**
- 文档版本：v1.0
- 生成日期：2025-11-16
- 基于项目：DentWise v1.0
- 总字数：约 25,000 字
- 预计阅读时间：3-4 小时

**下一步：**
1. 阅读英文版规格文档：`PROJECT_SPEC_EN.md`
2. 学习教学指南：`../teaching-guide/00-learning-overview.md`
3. 查看重建提示词：`../analysis/prompts-generated/`

**反馈与支持：**
- 如发现文档错误或需要补充，请提交Issue
- 欢迎贡献改进建议

**祝您学习愉快！** 🚀
