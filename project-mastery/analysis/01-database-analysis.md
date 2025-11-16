# 🗄️ 数据库深度分析 | Database Deep Analysis

> **分析文件 | Source File:** `/prisma/schema.prisma`
> **数据库类型 | Database Type:** PostgreSQL
> **ORM工具 | ORM Tool:** Prisma v6.16.2
> **分析日期 | Analysis Date:** 2025-11-16

---

## 📊 数据库概览 | Database Overview

### 中文版
DentWise 使用 **PostgreSQL** 作为主数据库，通过 **Prisma ORM** 进行数据操作。数据模型设计简洁清晰，包含3个核心模型：
- **User（用户）** - 存储患者信息
- **Doctor（医生）** - 存储医生信息
- **Appointment（预约）** - 存储预约记录，关联用户和医生

**数据库连接：** 通过环境变量 `DATABASE_URL` 配置

### English Version
DentWise uses **PostgreSQL** as the primary database, with **Prisma ORM** for data operations. The data model design is clean and includes 3 core models:
- **User** - Stores patient information
- **Doctor** - Stores doctor information
- **Appointment** - Stores appointment records, linking users and doctors

**Database Connection:** Configured via `DATABASE_URL` environment variable

---

## 🏗️ 完整数据模型 | Complete Data Models

### Model 1: User（用户表）

**文件位置 | Location:** `prisma/schema.prisma:17-31`

**中文说明：** 存储平台用户（患者）的基本信息，通过Clerk进行认证管理

**English Description:** Stores platform users (patients) basic information, managed through Clerk authentication

#### 字段列表 | Field List

| 字段名 | 类型 | 约束 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `id` | String | Primary Key, CUID | cuid() | 数据库主键 |
| `clerkId` | String | Unique, Not Null | - | Clerk用户ID（关联认证系统） |
| `email` | String | Unique, Not Null | - | 用户邮箱（唯一） |
| `firstName` | String | Nullable | null | 名字（可选） |
| `lastName` | String | Nullable | null | 姓氏（可选） |
| `phone` | String | Nullable | null | 电话号码（可选） |
| `createdAt` | DateTime | Not Null | now() | 注册时间 |
| `updatedAt` | DateTime | Auto | - | 更新时间（自动） |

#### 关系 | Relationships

```
User (1) ──────< (N) Appointment
 └─ 一个用户可以有多个预约
    One user can have multiple appointments
```

**关系定义：**
```prisma
appointments Appointment[]  // 一对多关系
```

#### 索引 | Indexes

```
主键索引：    id (CUID)
唯一索引：    clerkId, email
```

#### 表映射 | Table Mapping

```prisma
@@map("users")  // 数据库实际表名为 "users"
```

#### 代码示例 | Code Example

**创建用户：**
```typescript
// 文件位置：src/lib/actions/users.ts
const user = await prisma.user.create({
  data: {
    clerkId: "user_xxx",
    email: "patient@example.com",
    firstName: "张",
    lastName: "三",
    phone: "+86 138-0000-0000"
  }
})
```

**查询用户及其预约：**
```typescript
const userWithAppointments = await prisma.user.findUnique({
  where: { clerkId: "user_xxx" },
  include: { appointments: true }  // 包含关联的预约
})
```

---

### Model 2: Doctor（医生表）

**文件位置 | Location:** `prisma/schema.prisma:33-51`

**中文说明：** 存储医生的详细信息和专业资料

**English Description:** Stores doctors' detailed information and professional profiles

#### 字段列表 | Field List

| 字段名 | 类型 | 约束 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `id` | String | Primary Key, CUID | cuid() | 数据库主键 |
| `name` | String | Not Null | - | 医生姓名 |
| `email` | String | Unique, Not Null | - | 医生邮箱（唯一） |
| `phone` | String | Not Null | - | 联系电话 |
| `speciality` | String | Not Null | - | 专科（如：口腔正畸） |
| `bio` | String | Nullable | null | 个人简介（可选） |
| `imageUrl` | String | Not Null | - | 头像URL |
| `gender` | Gender | Enum | - | 性别（MALE/FEMALE） |
| `isActive` | Boolean | Not Null | true | 是否在职 |
| `createdAt` | DateTime | Not Null | now() | 创建时间 |
| `updatedAt` | DateTime | Auto | - | 更新时间 |

#### 关系 | Relationships

```
Doctor (1) ──────< (N) Appointment
 └─ 一个医生可以有多个预约
    One doctor can have multiple appointments
```

**关系定义：**
```prisma
appointments Appointment[]  // 一对多关系
```

#### 枚举类型 | Enum Type

**Gender（性别）：**
```prisma
enum Gender {
  MALE    // 男性
  FEMALE  // 女性
}
```

**位置 | Location:** `prisma/schema.prisma:76-79`

#### 索引 | Indexes

```
主键索引：    id (CUID)
唯一索引：    email
```

#### 表映射 | Table Mapping

```prisma
@@map("doctors")  // 数据库实际表名为 "doctors"
```

#### 代码示例 | Code Example

**创建医生：**
```typescript
// 文件位置：src/lib/actions/doctors.ts
const doctor = await prisma.doctor.create({
  data: {
    name: "李医生",
    email: "dr.li@dentwise.com",
    phone: "+86 139-0000-0000",
    speciality: "口腔正畸",
    bio: "10年临床经验，擅长隐形矫正",
    imageUrl: "https://avatar.iran.liara.run/public/42",
    gender: "MALE",
    isActive: true
  }
})
```

**查询在职医生：**
```typescript
const activeDoctors = await prisma.doctor.findMany({
  where: { isActive: true },
  orderBy: { name: 'asc' }
})
```

---

### Model 3: Appointment（预约表）

**文件位置 | Location:** `prisma/schema.prisma:53-73`

**中文说明：** 存储预约记录，关联用户和医生，是系统的核心业务数据

**English Description:** Stores appointment records, linking users and doctors - core business data

#### 字段列表 | Field List

| 字段名 | 类型 | 约束 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `id` | String | Primary Key, CUID | cuid() | 数据库主键 |
| `date` | DateTime | Not Null | - | 预约日期 |
| `time` | String | Not Null | - | 预约时间（格式："14:30"） |
| `duration` | Int | Not Null | 30 | 持续时长（分钟） |
| `status` | AppointmentStatus | Enum | CONFIRMED | 预约状态 |
| `notes` | String | Nullable | null | 备注信息（可选） |
| `reason` | String | Nullable | null | 就诊原因（可选） |
| `createdAt` | DateTime | Not Null | now() | 创建时间 |
| `updatedAt` | DateTime | Auto | - | 更新时间 |
| `userId` | String | Foreign Key | - | 用户ID（外键） |
| `doctorId` | String | Foreign Key | - | 医生ID（外键） |

#### 关系 | Relationships

```
       User                 Appointment              Doctor
        (1) ────────────────< (N)                     (1)
                                └────────────────────< (N)

一个用户有多个预约，一个医生有多个预约
One user has many appointments, one doctor has many appointments
```

**关系定义：**
```prisma
user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
doctor Doctor @relation(fields: [doctorId], references: [id], onDelete: Cascade)
```

**级联删除：** 当用户或医生被删除时，相关预约也会自动删除

#### 枚举类型 | Enum Type

**AppointmentStatus（预约状态）：**
```prisma
enum AppointmentStatus {
  CONFIRMED  // 已确认
  COMPLETED  // 已完成
}
```

**位置 | Location:** `prisma/schema.prisma:81-84`

#### 外键约束 | Foreign Keys

```
userId   → User.id    (级联删除 | Cascade Delete)
doctorId → Doctor.id  (级联删除 | Cascade Delete)
```

#### 表映射 | Table Mapping

```prisma
@@map("appointments")  // 数据库实际表名为 "appointments"
```

#### 代码示例 | Code Example

**创建预约：**
```typescript
// 文件位置：src/lib/actions/appointments.ts
const appointment = await prisma.appointment.create({
  data: {
    userId: "user_xxx",
    doctorId: "doctor_yyy",
    date: new Date("2025-11-20"),
    time: "14:30",
    duration: 30,
    status: "CONFIRMED",
    reason: "牙齿清洁",
    notes: "患者对麻醉过敏"
  }
})
```

**查询即将到来的预约（含用户和医生信息）：**
```typescript
const upcomingAppointments = await prisma.appointment.findMany({
  where: {
    date: { gte: new Date() },  // 大于等于今天
    status: "CONFIRMED"
  },
  include: {
    user: true,    // 包含用户信息
    doctor: true   // 包含医生信息
  },
  orderBy: { date: 'asc' }
})
```

**更新预约状态：**
```typescript
const completed = await prisma.appointment.update({
  where: { id: "appointment_zzz" },
  data: { status: "COMPLETED" }
})
```

---

## 🔗 实体关系图 | Entity Relationship Diagram

### ASCII ER图

```
┌─────────────────────────────────────────────────────────────────────┐
│                           数据库ER图                                 │
│                      Database ER Diagram                            │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────────────┐
│       User           │
│      (用户表)         │
├──────────────────────┤
│ PK id                │ String (CUID)
│ UK clerkId           │ String (Clerk认证ID)
│ UK email             │ String (唯一邮箱)
│    firstName         │ String?
│    lastName          │ String?
│    phone             │ String?
│    createdAt         │ DateTime
│    updatedAt         │ DateTime
└──────────┬───────────┘
           │
           │ 1
           │
           │ has many (一对多)
           │
           │ N
           ↓
┌──────────────────────────────┐
│      Appointment             │
│       (预约表)                │
├──────────────────────────────┤
│ PK id                        │ String (CUID)
│    date                      │ DateTime
│    time                      │ String ("14:30")
│    duration                  │ Int (default: 30)
│    status                    │ AppointmentStatus
│    notes                     │ String?
│    reason                    │ String?
│    createdAt                 │ DateTime
│    updatedAt                 │ DateTime
│ FK userId                    │ String → User.id
│ FK doctorId                  │ String → Doctor.id
└──────────┬───────────────────┘
           │
           │ N
           │
           │ belongs to (多对一)
           │
           │ 1
           ↓
┌──────────────────────┐
│      Doctor          │
│      (医生表)         │
├──────────────────────┤
│ PK id                │ String (CUID)
│    name              │ String
│ UK email             │ String (唯一邮箱)
│    phone             │ String
│    speciality        │ String (专科)
│    bio               │ String?
│    imageUrl          │ String
│    gender            │ Gender (MALE/FEMALE)
│    isActive          │ Boolean (default: true)
│    createdAt         │ DateTime
│    updatedAt         │ DateTime
└──────────────────────┘

┌─────────────────────────────────────────────────┐
│  图例 | Legend                                   │
├─────────────────────────────────────────────────┤
│  PK = Primary Key (主键)                        │
│  FK = Foreign Key (外键)                        │
│  UK = Unique Key (唯一键)                       │
│  ?  = Nullable (可为空)                         │
│  1  = One (一)                                  │
│  N  = Many (多)                                 │
└─────────────────────────────────────────────────┘
```

---

## 📈 数据流分析 | Data Flow Analysis

### 1️⃣ 用户注册流程 | User Registration Flow

```
1. 用户通过Clerk注册（Google/GitHub/Email）
   User registers via Clerk (Google/GitHub/Email)
   ↓
2. Clerk Webhook触发（未在代码中看到，可能需要配置）
   Clerk webhook triggers (not found in code, may need configuration)
   ↓
3. Server Action创建User记录
   Server Action creates User record
   ↓
4. 存储到PostgreSQL的users表
   Stored in PostgreSQL users table

代码位置 | Code Location: src/lib/actions/users.ts
```

**Prisma操作：**
```typescript
await prisma.user.create({
  data: {
    clerkId: webhookData.id,
    email: webhookData.email_addresses[0].email_address,
    firstName: webhookData.first_name,
    lastName: webhookData.last_name
  }
})
```

---

### 2️⃣ 预约创建流程 | Appointment Creation Flow

```
1. 用户在前端选择：医生 → 日期/时间 → 原因
   User selects on frontend: Doctor → Date/Time → Reason
   ↓
2. 提交表单，调用Server Action
   Submit form, call Server Action
   ↓
3. 创建Appointment记录（关联userId和doctorId）
   Create Appointment record (link userId and doctorId)
   ↓
4. 存储到PostgreSQL的appointments表
   Store in PostgreSQL appointments table
   ↓
5. 触发邮件发送（调用Resend API）
   Trigger email sending (call Resend API)
   ↓
6. 返回成功响应，前端显示确认页面
   Return success response, frontend shows confirmation page

代码位置 | Code Locations:
- Server Action: src/lib/actions/appointments.ts
- Email API: src/app/api/send-appointment-email/route.ts
- Frontend: src/app/appointments/page.tsx
```

**Prisma操作：**
```typescript
const appointment = await prisma.appointment.create({
  data: {
    userId: currentUserId,
    doctorId: selectedDoctorId,
    date: selectedDate,
    time: selectedTime,
    duration: 30,
    status: "CONFIRMED",
    reason: formData.reason
  },
  include: {
    user: true,
    doctor: true
  }
})

// 然后发送邮件通知
await sendAppointmentEmail(appointment)
```

---

### 3️⃣ 预约查询流程 | Appointment Query Flow

```
1. 用户访问Dashboard页面
   User visits Dashboard page
   ↓
2. TanStack Query发起查询请求
   TanStack Query initiates query
   ↓
3. Server Action查询Appointment（含关联数据）
   Server Action queries Appointment (with relations)
   ↓
4. Prisma从PostgreSQL获取数据
   Prisma fetches data from PostgreSQL
   ↓
5. 返回JSON数据到前端
   Return JSON data to frontend
   ↓
6. React组件渲染预约信息
   React component renders appointment info

代码位置 | Code Locations:
- Hook: src/hooks/use-appointment.ts
- Server Action: src/lib/actions/appointments.ts
- Component: src/components/dashboard/NextAppointment.tsx
```

**Prisma查询：**
```typescript
const nextAppointment = await prisma.appointment.findFirst({
  where: {
    userId: currentUserId,
    date: { gte: new Date() },
    status: "CONFIRMED"
  },
  include: {
    doctor: true
  },
  orderBy: { date: 'asc' }
})
```

---

### 4️⃣ 数据更新流程 | Data Update Flow

```
1. 管理员在Admin页面更新预约状态
   Admin updates appointment status on Admin page
   ↓
2. 提交表单，调用Server Action
   Submit form, call Server Action
   ↓
3. Prisma执行UPDATE操作
   Prisma executes UPDATE operation
   ↓
4. updatedAt自动更新为当前时间
   updatedAt automatically updates to current time
   ↓
5. 返回更新后的数据
   Return updated data
   ↓
6. 前端UI实时刷新（TanStack Query自动重新获取）
   Frontend UI refreshes in real-time (TanStack Query auto-refetches)

代码位置 | Code Location: src/app/admin/AdminDashboardClient.tsx
```

**Prisma操作：**
```typescript
await prisma.appointment.update({
  where: { id: appointmentId },
  data: { status: "COMPLETED" }
})
```

---

### 5️⃣ 数据删除流程 | Data Deletion Flow

```
⚠️ 级联删除机制 | Cascade Delete Mechanism

当删除User时：
When deleting a User:
  User.id (deleted)
    ↓ onDelete: Cascade
  Appointment.userId (所有相关预约自动删除)
                    (all related appointments auto-deleted)

当删除Doctor时：
When deleting a Doctor:
  Doctor.id (deleted)
    ↓ onDelete: Cascade
  Appointment.doctorId (所有相关预约自动删除)
                       (all related appointments auto-deleted)
```

**示例代码：**
```typescript
// 删除用户（会自动删除该用户的所有预约）
await prisma.user.delete({
  where: { id: userId }
})
// ↑ 由于 onDelete: Cascade，相关Appointment也会被删除

// 删除医生（会自动删除该医生的所有预约）
await prisma.doctor.delete({
  where: { id: doctorId }
})
```

---

## 🔍 数据验证规则 | Data Validation Rules

### Zod Schema验证（应用层）

虽然Prisma提供数据库层约束，但应用层还会使用Zod进行二次验证：

**位置 | Location:** 各组件和Server Actions中

**示例验证Schema：**
```typescript
import { z } from "zod"

// 预约表单验证
const appointmentSchema = z.object({
  doctorId: z.string().cuid("Invalid doctor ID"),
  date: z.date().min(new Date(), "Date must be in the future"),
  time: z.string().regex(/^([01]\d|2[0-3]):([0-5]\d)$/, "Invalid time format"),
  reason: z.string().min(5, "Reason must be at least 5 characters").optional(),
  notes: z.string().max(500, "Notes too long").optional()
})

// 医生创建验证
const doctorSchema = z.object({
  name: z.string().min(2, "Name too short"),
  email: z.string().email("Invalid email"),
  phone: z.string().regex(/^\+?[1-9]\d{1,14}$/, "Invalid phone number"),
  speciality: z.string().min(2, "Speciality required"),
  gender: z.enum(["MALE", "FEMALE"]),
  bio: z.string().max(1000).optional()
})
```

---

## 📦 Prisma客户端配置 | Prisma Client Configuration

### 客户端实例化

**文件位置 | Location:** `src/lib/prisma.ts`

**推荐的单例模式：**
```typescript
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const prisma = globalForPrisma.prisma ?? new PrismaClient({
  log: ['query', 'error', 'warn'],  // 开发环境日志
})

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma
}
```

**为什么使用单例：**
- 避免在开发环境中创建过多数据库连接
- Next.js热重载时重用连接

---

## 🗂️ 数据库迁移 | Database Migrations

### 迁移历史

**注意：** 项目中使用 `prisma db push` 而非 `prisma migrate`

**当前方式（代码中发现）：**
```bash
npx prisma generate  # 生成Prisma客户端
npx prisma db push   # 直接推送schema到数据库（无迁移文件）
```

**优点：** 快速原型开发，无需管理迁移文件
**缺点：** 无法回滚，不适合生产环境团队协作

**生产环境推荐：**
```bash
npx prisma migrate dev --name init  # 创建迁移
npx prisma migrate deploy           # 部署迁移到生产
```

---

## 📋 示例查询速查表 | Query Cheat Sheet

### 常用Prisma查询

```typescript
// ===== User查询 =====

// 1. 根据Clerk ID查找用户
const user = await prisma.user.findUnique({
  where: { clerkId: "user_xxx" }
})

// 2. 查找用户及其所有预约
const userWithAppointments = await prisma.user.findUnique({
  where: { email: "user@example.com" },
  include: { appointments: { include: { doctor: true } } }
})

// 3. 查找最近注册的10个用户
const recentUsers = await prisma.user.findMany({
  orderBy: { createdAt: 'desc' },
  take: 10
})

// ===== Doctor查询 =====

// 4. 查找所有在职医生
const activeDoctors = await prisma.doctor.findMany({
  where: { isActive: true },
  orderBy: { name: 'asc' }
})

// 5. 根据专科查找医生
const orthodontists = await prisma.doctor.findMany({
  where: {
    speciality: { contains: "正畸", mode: 'insensitive' }
  }
})

// 6. 查找医生及其预约数量
const doctorWithCount = await prisma.doctor.findMany({
  include: {
    _count: {
      select: { appointments: true }
    }
  }
})

// ===== Appointment查询 =====

// 7. 查找用户的下一个预约
const nextAppointment = await prisma.appointment.findFirst({
  where: {
    userId: "user_xxx",
    date: { gte: new Date() },
    status: "CONFIRMED"
  },
  include: { doctor: true },
  orderBy: { date: 'asc' }
})

// 8. 查找某医生某日的所有预约
const doctorSchedule = await prisma.appointment.findMany({
  where: {
    doctorId: "doctor_yyy",
    date: {
      gte: new Date("2025-11-20T00:00:00Z"),
      lt: new Date("2025-11-21T00:00:00Z")
    }
  },
  include: { user: true },
  orderBy: { time: 'asc' }
})

// 9. 统计已完成的预约数量
const completedCount = await prisma.appointment.count({
  where: { status: "COMPLETED" }
})

// 10. 查找本月所有预约（管理员视图）
const monthlyAppointments = await prisma.appointment.findMany({
  where: {
    date: {
      gte: new Date("2025-11-01"),
      lt: new Date("2025-12-01")
    }
  },
  include: {
    user: true,
    doctor: true
  },
  orderBy: { date: 'desc' }
})

// ===== 复合查询 =====

// 11. 查找特定医生的活跃患者数量
const activePatients = await prisma.user.findMany({
  where: {
    appointments: {
      some: {
        doctorId: "doctor_yyy",
        date: { gte: new Date(Date.now() - 90 * 24 * 60 * 60 * 1000) } // 过去90天
      }
    }
  },
  distinct: ['id']
})

// 12. 查找没有预约的用户
const usersWithoutAppointments = await prisma.user.findMany({
  where: {
    appointments: { none: {} }
  }
})
```

---

## ⚠️ 数据完整性注意事项 | Data Integrity Notes

### 1. CUID主键
- 使用CUID而非自增ID，更安全（不易猜测）
- 适合分布式系统

### 2. 级联删除风险
```typescript
// ⚠️ 删除用户会删除所有相关预约，无法恢复！
await prisma.user.delete({ where: { id: userId } })

// ✅ 建议：先检查是否有未完成的预约
const pendingAppointments = await prisma.appointment.count({
  where: {
    userId: userId,
    status: "CONFIRMED",
    date: { gte: new Date() }
  }
})

if (pendingAppointments > 0) {
  throw new Error("Cannot delete user with pending appointments")
}
```

### 3. 时间存储
- `date` 字段存储完整DateTime（含时区）
- `time` 字段存储字符串（如"14:30"），需手动解析

**建议改进：**
```typescript
// 当前方式（分开存储）
date: DateTime  // 2025-11-20T00:00:00Z
time: String    // "14:30"

// 建议方式（合并存储）
appointmentDateTime: DateTime  // 2025-11-20T14:30:00Z
```

### 4. 唯一性约束
- `User.email` 和 `User.clerkId` 都是唯一的
- `Doctor.email` 是唯一的
- 插入重复值会抛出 `P2002` 错误

---

## 📊 数据库性能优化建议 | Performance Optimization

### 当前索引状态
```
✅ 已有索引：
- User.id (主键)
- User.clerkId (唯一)
- User.email (唯一)
- Doctor.id (主键)
- Doctor.email (唯一)
- Appointment.id (主键)
```

### 推荐添加的索引
```prisma
model Appointment {
  // ... 现有字段

  @@index([userId, date])      // 查询用户的预约时常用
  @@index([doctorId, date])    // 查询医生的日程时常用
  @@index([status])            // 按状态过滤时使用
  @@index([date, status])      // 复合查询优化
}
```

### 查询优化技巧

```typescript
// ❌ 慢查询（N+1问题）
const appointments = await prisma.appointment.findMany()
for (const appt of appointments) {
  const user = await prisma.user.findUnique({ where: { id: appt.userId } })
  const doctor = await prisma.doctor.findUnique({ where: { id: appt.doctorId } })
}

// ✅ 快查询（一次查询获取所有数据）
const appointments = await prisma.appointment.findMany({
  include: {
    user: true,
    doctor: true
  }
})
```

---

## 🔐 数据安全建议 | Data Security

### 1. 敏感字段保护
```typescript
// ❌ 不要暴露完整用户信息到前端
const users = await prisma.user.findMany()
return users  // 包含email, phone等敏感信息

// ✅ 只返回必要字段
const users = await prisma.user.findMany({
  select: {
    id: true,
    firstName: true,
    lastName: true
    // 不包括 email, phone
  }
})
```

### 2. 权限检查
```typescript
// ✅ 确保用户只能查看自己的预约
async function getUserAppointments(userId: string, clerkId: string) {
  // 先验证用户身份
  const user = await prisma.user.findUnique({
    where: { clerkId: clerkId }
  })

  if (user.id !== userId) {
    throw new Error("Unauthorized")
  }

  return await prisma.appointment.findMany({
    where: { userId: userId }
  })
}
```

---

## 📚 相关文件引用 | Related File References

```
数据库Schema：
└─ prisma/schema.prisma

Prisma客户端：
└─ src/lib/prisma.ts

User操作：
└─ src/lib/actions/users.ts

Doctor操作：
└─ src/lib/actions/doctors.ts

Appointment操作：
└─ src/lib/actions/appointments.ts

自定义Hooks：
├─ src/hooks/use-doctors.ts       (查询医生列表)
└─ src/hooks/use-appointment.ts   (查询预约数据)
```

---

## ✅ 数据库分析总结 | Database Analysis Summary

### 核心发现 | Key Findings

✅ **设计简洁：** 3个模型，关系清晰，易于理解
✅ **类型安全：** Prisma提供完整类型推导
✅ **关系完整：** 外键约束和级联删除设置正确
✅ **可扩展性：** 使用CUID主键，支持分布式扩展

### 改进建议 | Improvement Suggestions

⚠️ **添加索引：** 在高频查询字段上添加索引（见上方"性能优化"部分）
⚠️ **时间存储：** 考虑将date和time合并为单一DateTime字段
⚠️ **软删除：** 对于User和Doctor，考虑使用软删除而非真删除
⚠️ **迁移管理：** 生产环境应使用 `prisma migrate` 而非 `db push`

---

**✓ 已保存：** `analysis/01-database-analysis.md`
**进度：** 2/10 (20%)
