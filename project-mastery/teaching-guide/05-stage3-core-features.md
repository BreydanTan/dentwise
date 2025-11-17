# 🗄️ 阶段3：数据库连接与CRUD操作 | Stage 3: Database & CRUD Operations

> **阶段目标 | Stage Goal:** 理解数据如何存储和获取，学会使用Prisma进行数据库操作
> **预计时间 | Estimated Time:** 4-6天 (每天2-3小时)
> **难度等级 | Difficulty:** ⭐⭐⭐ 中级

---

## 📖 目录 | Table of Contents

1. [阶段概述](#1-阶段概述)
2. [学习目标](#2-学习目标)
3. [数据库基础](#3-数据库基础)
4. [Prisma使用指南](#4-prisma使用指南)
5. [任务清单](#5-任务清单)
6. [CRUD操作详解](#6-crud操作详解)
7. [实战练习](#7-实战练习)
8. [验证清单](#8-验证清单)
9. [常见问题](#9-常见问题)
10. [AI协作提示词](#10-ai协作提示词)
11. [下一步](#11-下一步)

---

## 1. 阶段概述

### 1.1 这个阶段要做什么？

**中文：**
想象你开了一家商店：
- 阶段1：装修商店（✅ 已完成）
- 阶段2：了解货架布局（✅ 已完成）
- **阶段3：学会管理库存**
  - 查看有哪些商品（Read）
  - 进新货（Create）
  - 修改商品信息（Update）
  - 下架商品（Delete）

这个阶段就是"学会数据管理"，目标是：
- ✅ 理解数据库的作用
- ✅ 学会使用Prisma Studio查看数据
- ✅ 学会读取数据库数据
- ✅ 学会创建、修改、删除数据

**English:**
Imagine you opened a store:
- Stage 1: Renovate store (✅ Completed)
- Stage 2: Learn shelf layout (✅ Completed)
- **Stage 3: Learn inventory management**
  - Check products (Read)
  - Restock (Create)
  - Update product info (Update)
  - Remove products (Delete)

This stage is "learning data management", aiming to:
- ✅ Understand database purpose
- ✅ Learn to view data with Prisma Studio
- ✅ Learn to read database data
- ✅ Learn to create, update, delete data

### 1.2 CRUD是什么？

CRUD = Create（创建）、Read（读取）、Update（更新）、Delete（删除）

**日常生活类比：**

| CRUD操作 | 数据库 | 日常生活类比 |
|---------|--------|-------------|
| **Create** | 插入新记录 | 在通讯录添加新联系人 |
| **Read** | 查询数据 | 查看通讯录里的电话号码 |
| **Update** | 修改记录 | 修改联系人的地址 |
| **Delete** | 删除记录 | 删除一个联系人 |

---

## 2. 学习目标

### 2.1 知识目标

完成本阶段后，你将理解：
- 💡 什么是数据库和数据表
- 💡 什么是Prisma ORM
- 💡 什么是数据模型（Model）
- 💡 什么是主键和外键
- 💡 数据关系（一对多、多对多）

### 2.2 技能目标

完成本阶段后，你将能够：
- 🎯 使用Prisma Studio可视化管理数据
- 🎯 读取用户、医生、预约数据
- 🎯 创建新的医生和预约
- 🎯 修改现有数据
- 🎯 删除数据
- 🎯 理解数据关联查询

### 2.3 实战目标

- 🚀 能够查看数据库中的所有数据
- 🚀 能够在页面上显示医生列表
- 🚀 能够创建一个新预约
- 🚀 能够修改预约状态

---

## 3. 数据库基础

### 3.1 什么是数据库？

**通俗解释：**

数据库 = **智能化的Excel表格**

```
传统Excel：
- 手动输入数据
- 容易出错
- 查找速度慢
- 多人协作困难

数据库：
- 程序自动写入
- 数据验证，不易出错
- 查找速度极快
- 支持多人同时操作
```

### 3.2 DentWise的数据库结构

DentWise使用3个主要数据表：

#### 表1：User（用户表）

```
存储内容：患者信息
作用：记录谁注册了账户
类比：商店的会员卡档案
```

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| id | String | 唯一标识 | "user_abc123" |
| email | String | 邮箱（登录用） | "patient@example.com" |
| firstName | String | 名字 | "张" |
| lastName | String | 姓氏 | "三" |
| phone | String | 电话 | "+86 138-0000-0000" |
| createdAt | DateTime | 注册时间 | 2025-01-15 10:30:00 |

#### 表2：Doctor（医生表）

```
存储内容：医生信息
作用：记录有哪些医生
类比：商店的员工档案
```

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| id | String | 唯一标识 | "doc_xyz789" |
| name | String | 医生姓名 | "李医生" |
| email | String | 邮箱 | "dr.li@dentwise.com" |
| phone | String | 电话 | "+86 139-1111-1111" |
| speciality | String | 专科 | "口腔正畸" |
| bio | String | 简介 | "10年经验的正畸专家" |
| imageUrl | String | 头像URL | "/doctors/dr-li.jpg" |
| gender | Enum | 性别 | "MALE" 或 "FEMALE" |
| isActive | Boolean | 是否在职 | true |

#### 表3：Appointment（预约表）

```
存储内容：预约记录
作用：记录谁预约了哪个医生
类比：商店的订单记录
```

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| id | String | 唯一标识 | "appt_def456" |
| userId | String | 患者ID（外键） | "user_abc123" |
| doctorId | String | 医生ID（外键） | "doc_xyz789" |
| date | DateTime | 预约日期时间 | 2025-12-01 14:00:00 |
| reason | String | 就诊原因 | "牙齿矫正咨询" |
| status | Enum | 状态 | "confirmed" / "pending" / "cancelled" |

### 3.3 数据关系

**一对多关系（One-to-Many）：**

```
一个用户 → 多个预约
User (1) ──────< (N) Appointment

例子：
张三 → 预约1（2025-12-01）
     → 预约2（2025-12-15）
     → 预约3（2025-12-30）

一个医生 → 多个预约
Doctor (1) ──────< (N) Appointment

例子：
李医生 → 预约1（张三，12-01）
       → 预约2（王五，12-02）
       → 预约3（赵六，12-03）
```

**关系图：**

```
┌─────────┐         ┌──────────────┐         ┌─────────┐
│  User   │         │ Appointment  │         │ Doctor  │
├─────────┤         ├──────────────┤         ├─────────┤
│ id      │<───┐    │ id           │    ┌───>│ id      │
│ email   │    │    │ userId   ────┘    │    │ name    │
│ name    │    └────│ doctorId ─────────┘    │ email   │
└─────────┘         │ date         │         └─────────┘
                    │ status       │
                    └──────────────┘
```

---

## 4. Prisma使用指南

### 4.1 什么是Prisma？

**Prisma = 数据库的"翻译器" + "遥控器"**

```
你说人话（JavaScript/TypeScript）
  ↓
Prisma翻译成SQL
  ↓
数据库理解并执行
  ↓
返回结果给你
```

**优势：**
- ✅ 不用写SQL语句
- ✅ 类型安全（TypeScript自动提示）
- ✅ 自动生成迁移文件
- ✅ 可视化工具（Prisma Studio）

### 4.2 Prisma Schema文件

**文件位置：** `prisma/schema.prisma`

这个文件定义了数据库的"蓝图"：

```prisma
// prisma/schema.prisma

// 1. 数据库连接配置
datasource db {
  provider = "postgresql"  // 使用PostgreSQL
  url      = env("DATABASE_URL")  // 从环境变量读取连接字符串
}

// 2. Prisma客户端生成器
generator client {
  provider = "prisma-client-js"
}

// 3. 数据模型定义
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  firstName String?
  lastName  String?
  phone     String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // 关系：一个用户有多个预约
  appointments Appointment[]

  @@map("users")  // 数据库表名
}

model Doctor {
  id          String   @id @default(cuid())
  name        String
  email       String   @unique
  phone       String
  speciality  String
  bio         String?
  imageUrl    String
  gender      Gender
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  // 关系：一个医生有多个预约
  appointments Appointment[]

  @@map("doctors")
}

model Appointment {
  id        String   @id @default(cuid())
  userId    String
  doctorId  String
  date      DateTime
  reason    String?
  status    AppointmentStatus @default(PENDING)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // 关系：预约属于一个用户和一个医生
  user      User     @relation(fields: [userId], references: [id])
  doctor    Doctor   @relation(fields: [doctorId], references: [id])

  @@map("appointments")
}

// 枚举类型
enum Gender {
  MALE
  FEMALE
}

enum AppointmentStatus {
  PENDING
  CONFIRMED
  CANCELLED
}
```

**关键概念解释：**

| 符号 | 含义 | 示例 |
|------|------|------|
| `@id` | 主键 | 唯一标识一条记录 |
| `@unique` | 唯一 | 不能重复（如email） |
| `@default` | 默认值 | 自动填充 |
| `?` | 可选字段 | 可以为空 |
| `[]` | 一对多关系 | 一个用户有多个预约 |
| `@relation` | 关联定义 | 外键关系 |
| `@@map` | 表名映射 | 数据库实际表名 |

### 4.3 Prisma Studio（可视化工具）

**Prisma Studio = 数据库的"图形化界面"**

就像Windows的文件资源管理器，比命令行更直观。

#### 启动Prisma Studio

```bash
# 在项目根目录运行
npx prisma studio
```

**会发生什么：**
```
✔ Prisma Studio started successfully
  Open your browser at: http://localhost:5555
```

**打开浏览器访问：** http://localhost:5555

**你会看到：**
- 📊 左侧：所有数据表（User, Doctor, Appointment）
- 📝 右侧：选中表的所有记录
- ➕ 顶部：添加新记录按钮
- ✏️ 每行：编辑、删除按钮

#### 使用Prisma Studio

**任务1：查看所有医生**
1. 点击左侧"Doctor"
2. 查看所有医生记录
3. 可以看到姓名、专科、是否在职等信息

**任务2：添加一个新医生**
1. 点击"Add record"按钮
2. 填写字段：
   - name: "王医生"
   - email: "dr.wang@dentwise.com"
   - phone: "+86 139-2222-2222"
   - speciality: "种植牙"
   - gender: "MALE"
   - imageUrl: "/doctors/dr-wang.jpg"
3. 点击"Save 1 change"

**任务3：修改医生信息**
1. 点击某个医生记录
2. 修改字段（如修改phone）
3. 点击"Save 1 change"

**任务4：删除医生**
1. 点击医生记录前的复选框
2. 点击"Delete 1 record"
3. 确认删除

---

## 5. 任务清单

### 第6天任务：环境准备

- [ ] **任务3.1** 配置数据库连接（`.env.local`）
- [ ] **任务3.2** 运行数据库迁移
- [ ] **任务3.3** 启动Prisma Studio
- [ ] **任务3.4** 查看所有数据表
- [ ] **任务3.5** 使用Prisma Studio添加一个医生

### 第7-8天任务：读取数据（Read）

- [ ] **任务3.6** 理解Prisma Client的使用
- [ ] **任务3.7** 查询所有医生（findMany）
- [ ] **任务3.8** 查询单个医生（findUnique）
- [ ] **任务3.9** 在页面上显示医生列表
- [ ] **任务3.10** 查询用户的所有预约（包含关联数据）

### 第9天任务：创建数据（Create）

- [ ] **任务3.11** 创建新医生
- [ ] **任务3.12** 创建新预约
- [ ] **任务3.13** 理解数据验证
- [ ] **任务3.14** 处理创建错误

### 第10天任务：更新和删除（Update & Delete）

- [ ] **任务3.15** 更新医生信息
- [ ] **任务3.16** 更新预约状态
- [ ] **任务3.17** 删除预约
- [ ] **任务3.18** 理解级联删除
- [ ] **任务3.19** 完成综合练习

---

## 6. CRUD操作详解

### 6.1 配置数据库连接

#### 步骤1：获取数据库URL

DentWise推荐使用Neon（免费PostgreSQL托管）

1. 访问 https://neon.tech/
2. 注册并创建项目
3. 复制连接字符串（类似：`postgresql://user:password@host/database`）

#### 步骤2：配置环境变量

编辑 `.env.local` 文件：

```bash
# .env.local
DATABASE_URL="postgresql://user:password@host/database?sslmode=require"
```

**注意：** 不要提交`.env.local`到Git！

#### 步骤3：运行数据库迁移

```bash
# 生成Prisma Client
npx prisma generate

# 应用数据库迁移（创建表）
npx prisma db push
```

**成功输出：**
```
✔ Generated Prisma Client
✔ Database synchronized with schema
```

### 6.2 Read（读取数据）

#### Prisma Client初始化

**文件位置：** `src/lib/prisma.ts`

```typescript
// src/lib/prisma.ts
import { PrismaClient } from '@prisma/client'

// 全局单例模式
const globalForPrisma = global as unknown as { prisma: PrismaClient }

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    log: ['query'], // 开发时显示SQL查询
  })

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

#### 读取所有记录（findMany）

**示例：查询所有医生**

```typescript
// src/lib/actions/doctors.ts
'use server'

import { prisma } from '@/lib/prisma'

export async function getDoctors() {
  try {
    const doctors = await prisma.doctor.findMany({
      where: {
        isActive: true  // 只查询在职医生
      },
      orderBy: {
        createdAt: 'desc'  // 按创建时间倒序
      }
    })
    return doctors
  } catch (error) {
    console.error('获取医生列表失败:', error)
    throw new Error('无法获取医生列表')
  }
}
```

**findMany选项：**

```typescript
prisma.doctor.findMany({
  where: { isActive: true },        // 过滤条件
  orderBy: { name: 'asc' },         // 排序
  take: 10,                         // 限制数量
  skip: 20,                         // 跳过前20条（分页）
  select: {                         // 选择字段
    id: true,
    name: true,
    speciality: true
  }
})
```

#### 读取单条记录（findUnique）

**示例：查询单个医生**

```typescript
export async function getDoctorById(id: string) {
  const doctor = await prisma.doctor.findUnique({
    where: { id },
    include: {
      appointments: true  // 包含医生的所有预约
    }
  })
  return doctor
}
```

#### 关联查询（include）

**示例：查询预约及其关联的用户和医生**

```typescript
export async function getAppointmentWithDetails(id: string) {
  const appointment = await prisma.appointment.findUnique({
    where: { id },
    include: {
      user: true,      // 包含患者信息
      doctor: true     // 包含医生信息
    }
  })

  // 返回的数据结构：
  // {
  //   id: "appt_123",
  //   date: "2025-12-01T14:00:00Z",
  //   user: { id: "user_abc", email: "patient@example.com", ... },
  //   doctor: { id: "doc_xyz", name: "李医生", ... }
  // }

  return appointment
}
```

#### 在页面中使用

```tsx
// src/app/doctors/page.tsx
import { getDoctors } from '@/lib/actions/doctors'

export default async function DoctorsPage() {
  const doctors = await getDoctors()

  return (
    <div>
      <h1>医生列表</h1>
      <div className="grid grid-cols-3 gap-4">
        {doctors.map(doctor => (
          <div key={doctor.id} className="border p-4 rounded">
            <img src={doctor.imageUrl} alt={doctor.name} />
            <h2>{doctor.name}</h2>
            <p>{doctor.speciality}</p>
          </div>
        ))}
      </div>
    </div>
  )
}
```

### 6.3 Create（创建数据）

#### 创建单条记录

```typescript
// src/lib/actions/doctors.ts
export async function createDoctor(data: {
  name: string
  email: string
  phone: string
  speciality: string
  gender: 'MALE' | 'FEMALE'
  imageUrl: string
}) {
  try {
    const doctor = await prisma.doctor.create({
      data: {
        name: data.name,
        email: data.email,
        phone: data.phone,
        speciality: data.speciality,
        gender: data.gender,
        imageUrl: data.imageUrl,
        isActive: true  // 默认在职
      }
    })
    return { success: true, doctor }
  } catch (error) {
    console.error('创建医生失败:', error)
    return { success: false, error: '创建失败' }
  }
}
```

#### 创建预约（包含关联）

```typescript
// src/lib/actions/appointments.ts
export async function createAppointment(data: {
  userId: string
  doctorId: string
  date: Date
  reason?: string
}) {
  const appointment = await prisma.appointment.create({
    data: {
      userId: data.userId,      // 外键：关联用户
      doctorId: data.doctorId,  // 外键：关联医生
      date: data.date,
      reason: data.reason,
      status: 'PENDING'         // 默认待确认
    },
    include: {
      user: true,               // 返回时包含用户信息
      doctor: true              // 返回时包含医生信息
    }
  })
  return appointment
}
```

#### 在表单中使用

```tsx
// src/app/appointments/new/page.tsx
'use client'

import { useState } from 'react'
import { createAppointment } from '@/lib/actions/appointments'
import { Button } from '@/components/ui/button'

export default function NewAppointmentPage() {
  const [loading, setLoading] = useState(false)

  async function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault()
    setLoading(true)

    const formData = new FormData(e.currentTarget)
    const data = {
      userId: formData.get('userId') as string,
      doctorId: formData.get('doctorId') as string,
      date: new Date(formData.get('date') as string),
      reason: formData.get('reason') as string
    }

    try {
      const appointment = await createAppointment(data)
      alert('预约成功！')
    } catch (error) {
      alert('预约失败')
    } finally {
      setLoading(false)
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="userId" type="hidden" value="user_abc123" />
      <select name="doctorId" required>
        <option value="">选择医生</option>
        {/* 医生选项... */}
      </select>
      <input name="date" type="datetime-local" required />
      <textarea name="reason" placeholder="就诊原因"></textarea>
      <Button type="submit" disabled={loading}>
        {loading ? '提交中...' : '创建预约'}
      </Button>
    </form>
  )
}
```

### 6.4 Update（更新数据）

#### 更新单条记录

```typescript
// src/lib/actions/doctors.ts
export async function updateDoctor(id: string, data: {
  name?: string
  phone?: string
  bio?: string
  isActive?: boolean
}) {
  const doctor = await prisma.doctor.update({
    where: { id },
    data: data  // 只更新提供的字段
  })
  return doctor
}
```

#### 更新预约状态

```typescript
// src/lib/actions/appointments.ts
export async function confirmAppointment(id: string) {
  const appointment = await prisma.appointment.update({
    where: { id },
    data: {
      status: 'CONFIRMED'
    }
  })
  return appointment
}

export async function cancelAppointment(id: string) {
  const appointment = await prisma.appointment.update({
    where: { id },
    data: {
      status: 'CANCELLED'
    }
  })
  return appointment
}
```

### 6.5 Delete（删除数据）

#### 删除单条记录

```typescript
// src/lib/actions/appointments.ts
export async function deleteAppointment(id: string) {
  try {
    await prisma.appointment.delete({
      where: { id }
    })
    return { success: true }
  } catch (error) {
    console.error('删除预约失败:', error)
    return { success: false, error: '删除失败' }
  }
}
```

#### 批量删除

```typescript
export async function deleteOldAppointments() {
  // 删除30天前的预约
  const thirtyDaysAgo = new Date()
  thirtyDaysAgo.setDate(thirtyDaysAgo.getDate() - 30)

  const result = await prisma.appointment.deleteMany({
    where: {
      date: {
        lt: thirtyDaysAgo  // less than (小于)
      },
      status: 'CANCELLED'
    }
  })

  return { deletedCount: result.count }
}
```

---

## 7. 实战练习

### 练习1：创建医生管理页面

**需求：**
- 显示所有医生列表
- 每个医生显示头像、姓名、专科
- 显示是否在职

**步骤：**

1. 创建Server Action（如果还没有）

```typescript
// src/lib/actions/doctors.ts
'use server'

import { prisma } from '@/lib/prisma'

export async function getDoctors() {
  return await prisma.doctor.findMany({
    orderBy: { name: 'asc' }
  })
}
```

2. 创建页面

```tsx
// src/app/doctors/page.tsx
import { getDoctors } from '@/lib/actions/doctors'
import { Card } from '@/components/ui/card'

export default async function DoctorsPage() {
  const doctors = await getDoctors()

  return (
    <div className="container mx-auto p-8">
      <h1 className="text-3xl font-bold mb-8">医生团队</h1>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
        {doctors.map(doctor => (
          <Card key={doctor.id} className="p-6">
            <img
              src={doctor.imageUrl}
              alt={doctor.name}
              className="w-24 h-24 rounded-full mx-auto mb-4"
            />
            <h2 className="text-xl font-bold text-center">{doctor.name}</h2>
            <p className="text-center text-gray-600">{doctor.speciality}</p>
            <p className="text-center mt-2">
              {doctor.isActive ? (
                <span className="text-green-600">● 在职</span>
              ) : (
                <span className="text-gray-400">● 离职</span>
              )}
            </p>
          </Card>
        ))}
      </div>
    </div>
  )
}
```

### 练习2：创建预约表单

**需求：**
- 用户可以选择医生
- 用户可以选择日期和时间
- 用户可以填写就诊原因
- 提交后创建预约

**完整代码参考：** `prompts-library/extension-prompts.md`

### 练习3：预约状态管理

**需求：**
- 显示所有预约
- 每个预约可以确认或取消
- 更新后自动刷新列表

---

## 8. 验证清单

### 8.1 知识验证

- [ ] 能解释CRUD的含义
- [ ] 能说出DentWise的3个数据模型
- [ ] 能解释主键和外键的区别
- [ ] 能解释一对多关系
- [ ] 理解Prisma的作用

### 8.2 技能验证

- [ ] 能使用Prisma Studio查看数据
- [ ] 能使用Prisma Studio添加医生
- [ ] 能在代码中查询所有医生
- [ ] 能创建新预约
- [ ] 能更新预约状态
- [ ] 能删除预约

### 8.3 实战验证

- [ ] 成功创建医生列表页面
- [ ] 成功创建预约表单
- [ ] 能处理表单提交
- [ ] 能显示成功/失败消息

---

## 9. 常见问题

### Q1: Prisma Studio无法启动

**错误：** `Error: Cannot find module '@prisma/client'`

**解决：**
```bash
npx prisma generate
npx prisma studio
```

### Q2: 查询数据返回空数组

**检查：**
1. 数据库中是否有数据？（用Prisma Studio查看）
2. 查询条件是否正确？
3. 是否运行了数据库迁移？

### Q3: 创建数据时报错"Unique constraint failed"

**原因：** email等unique字段重复了

**解决：** 确保email不重复

### Q4: 外键错误

**错误：** `Foreign key constraint failed`

**原因：** userId或doctorId不存在

**解决：** 确保关联的用户/医生存在

---

## 10. AI协作提示词

### 数据库查询

```
我想在DentWise项目中查询[数据类型]：

需求：
- 查询条件：[描述]
- 需要包含的关联数据：[如: 用户的所有预约]
- 排序方式：[如: 按日期倒序]

请提供Prisma查询代码。
```

### CRUD操作

```
我想在DentWise中实现[操作类型]功能：

操作类型：Create / Read / Update / Delete
数据模型：User / Doctor / Appointment
具体需求：[详细描述]

请提供：
1. Server Action代码
2. 错误处理
3. 使用示例
```

---

## 11. 下一步

### 11.1 恭喜完成阶段3！🎉

你已经：
- ✅ 理解了数据库的作用
- ✅ 掌握了Prisma的使用
- ✅ 学会了CRUD操作
- ✅ 能够管理数据

### 11.2 进入阶段4

👉 **[06-stage4-full-replication.md](./06-stage4-full-replication.md)** - 核心功能复制

**阶段4预告：**
- 🔐 理解Clerk认证流程
- 📧 实现邮件通知
- 🎯 复制完整预约功能
- 👨‍💼 实现管理员功能

---

**文档信息 | Document Info:**
- 版本 | Version: v1.0
- 最后更新 | Last Updated: 2025-11-17

**继续加油！| Keep Going!** 🚀
