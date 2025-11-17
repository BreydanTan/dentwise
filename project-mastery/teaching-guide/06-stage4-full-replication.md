# 🔄 阶段4：核心功能复制 | Stage 4: Full Feature Replication

> **阶段目标 | Stage Goal:** 理解并重建主要功能，掌握认证、预约、管理员等核心业务流程
> **预计时间 | Estimated Time:** 10-14天 (每天2-3小时)
> **难度等级 | Difficulty:** ⭐⭐⭐⭐ 高级

---

## 📖 目录 | Table of Contents

1. [阶段概述](#1-阶段概述)
2. [学习目标](#2-学习目标)
3. [核心功能架构](#3-核心功能架构)
4. [用户认证系统](#4-用户认证系统)
5. [预约系统详解](#5-预约系统详解)
6. [邮件通知系统](#6-邮件通知系统)
7. [管理员功能](#7-管理员功能)
8. [AI语音助手集成](#8-ai语音助手集成)
9. [实战项目](#9-实战项目)
10. [验证清单](#10-验证清单)

---

## 1. 阶段概述

### 1.1 这个阶段要做什么？

**中文：**
想象你在学开车：
- 阶段1-3：学会基本操作（方向盘、油门、刹车）✅
- **阶段4：上路实战**
  - 完整的驾驶流程（启动→行驶→停车）
  - 复杂路况处理（红绿灯、转弯、倒车）
  - 安全意识（检查、观察、预判）

这个阶段就是"综合实战"，目标是：
- ✅ 理解完整的用户认证流程
- ✅ 复制整个预约功能
- ✅ 实现邮件通知
- ✅ 构建管理员面板
- ✅ 集成AI语音助手

**English:**
Imagine learning to drive:
- Stage 1-3: Learn basic operations (steering, gas, brake) ✅
- **Stage 4: Real driving**
  - Complete driving process (start→drive→park)
  - Complex scenarios (traffic lights, turns, reverse)
  - Safety awareness (check, observe, predict)

This stage is "comprehensive practice", aiming to:
- ✅ Understand complete authentication flow
- ✅ Replicate entire appointment system
- ✅ Implement email notifications
- ✅ Build admin panel
- ✅ Integrate AI voice assistant

### 1.2 核心功能清单

| 功能 | 复杂度 | 学习时间 | 涉及技术 |
|------|--------|---------|---------|
| **用户认证** | ⭐⭐⭐ | 2-3天 | Clerk, Middleware |
| **预约系统** | ⭐⭐⭐⭐ | 3-4天 | Prisma, Server Actions, Forms |
| **邮件通知** | ⭐⭐ | 1-2天 | Resend, React Email |
| **管理员面板** | ⭐⭐⭐ | 2-3天 | Authorization, Data Tables |
| **AI语音助手** | ⭐⭐⭐ | 2天 | Vapi AI SDK |

---

## 2. 学习目标

### 2.1 知识目标

完成本阶段后，你将理解：
- 💡 JWT和Session的区别
- 💡 用户认证和授权的流程
- 💡 如何设计多步骤表单
- 💡 如何处理异步操作
- 💡 如何集成第三方服务（Clerk, Resend, Vapi）
- 💡 什么是Webhook及其应用

### 2.2 技能目标

完成本阶段后，你将能够：
- 🎯 集成Clerk实现完整认证
- 🎯 创建包含验证的复杂表单
- 🎯 实现预约的完整CRUD流程
- 🎯 发送HTML邮件通知
- 🎯 实现基于角色的权限控制
- 🎯 集成AI语音对话功能

### 2.3 思维目标

- 🧠 理解业务流程设计
- 🧠 掌握错误处理最佳实践
- 🧠 学会安全意识（验证、授权、数据保护）
- 🧠 理解用户体验优化（加载状态、错误提示）

---

## 3. 核心功能架构

### 3.1 完整业务流程图

```
┌─────────────────────────────────────────────────────────────┐
│                     用户注册/登录流程                          │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
          ┌───────────────────────────┐
          │    访问 /sign-up 或        │
          │    /sign-in 页面          │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  Clerk 认证组件            │
          │  - 邮箱/密码               │
          │  - Google OAuth            │
          │  - GitHub OAuth            │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  认证成功                  │
          │  Clerk创建Session         │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  Webhook触发               │
          │  /api/webhooks/clerk      │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  在数据库创建User记录      │
          │  （userId, email, name）  │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  重定向到 /dashboard       │
          └───────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     预约创建流程                              │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
          ┌───────────────────────────┐
          │  访问 /appointments 页面   │
          │  （需要登录）              │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  选择医生                  │
          │  getDoctors()             │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  选择日期和时间            │
          │  （DateTimePicker组件）   │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  填写就诊原因              │
          │  （可选）                  │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  表单验证（Zod）           │
          │  - 医生不能为空            │
          │  - 日期必须是未来          │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  调用Server Action         │
          │  createAppointment()      │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  写入数据库                 │
          │  prisma.appointment.create│
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  发送确认邮件               │
          │  sendAppointmentEmail()   │
          └────────────┬──────────────┘
                       │
                       ▼
          ┌───────────────────────────┐
          │  显示成功消息               │
          │  重定向到 /dashboard       │
          └───────────────────────────┘
```

### 3.2 技术栈整合图

```
前端层 (Client)
│
├── React 19 Components
│   ├── Forms (React Hook Form)
│   ├── UI Components (Shadcn/ui)
│   └── Client State (useState, useQuery)
│
├── Next.js App Router
│   ├── Page Routes (page.tsx)
│   ├── Layouts (layout.tsx)
│   └── Client Components ('use client')
│
└── Authentication UI
    └── Clerk Components (<SignIn>, <SignUp>)

─────────────────────────────────────────────

中间件层 (Middleware)
│
├── Clerk Middleware
│   ├── 认证检查 (clerkMiddleware)
│   ├── Session管理
│   └── 路由保护
│
└── API Routes
    ├── Webhooks (/api/webhooks/clerk)
    └── Email API (/api/send-email)

─────────────────────────────────────────────

服务层 (Server)
│
├── Server Actions
│   ├── users.ts (User CRUD)
│   ├── doctors.ts (Doctor CRUD)
│   └── appointments.ts (Appointment CRUD)
│
├── External Services
│   ├── Clerk (Authentication)
│   ├── Resend (Email)
│   └── Vapi (AI Voice)
│
└── Database Layer
    ├── Prisma Client
    └── PostgreSQL (Neon)
```

---

## 4. 用户认证系统

### 4.1 Clerk认证配置

#### 步骤1：注册Clerk账户

1. 访问 https://clerk.com/
2. 注册并创建应用
3. 选择认证方式：
   - ✅ Email/Password
   - ✅ Google OAuth
   - ✅ GitHub OAuth

#### 步骤2：配置环境变量

```bash
# .env.local
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxxxx
CLERK_SECRET_KEY=sk_test_xxxxx

# Clerk重定向URLs（可选）
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard
```

#### 步骤3：安装Clerk依赖

```bash
npm install @clerk/nextjs
```

### 4.2 Middleware配置

**文件位置：** `src/middleware.ts`

```typescript
// src/middleware.ts
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server'

// 定义公开路由（不需要登录）
const isPublicRoute = createRouteMatcher([
  '/',
  '/sign-in(.*)',
  '/sign-up(.*)',
  '/api/webhooks(.*)'
])

export default clerkMiddleware((auth, req) => {
  // 如果不是公开路由，要求用户登录
  if (!isPublicRoute(req)) {
    auth().protect()
  }
})

export const config = {
  matcher: [
    // 匹配所有路由，除了静态文件和Next.js内部路由
    '/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)',
    // Always run for API routes
    '/(api|trpc)(.*)',
  ],
}
```

**解释：**
- `isPublicRoute`: 定义哪些路由不需要登录
- `auth().protect()`: 保护路由，未登录用户会被重定向到登录页
- `matcher`: 配置中间件应用的路由范围

### 4.3 登录/注册页面

#### 登录页面

**文件位置：** `src/app/(auth)/sign-in/[[...sign-in]]/page.tsx`

```tsx
import { SignIn } from '@clerk/nextjs'

export default function SignInPage() {
  return (
    <div className="flex min-h-screen items-center justify-center">
      <SignIn
        appearance={{
          elements: {
            formButtonPrimary: 'bg-blue-600 hover:bg-blue-700',
            card: 'shadow-xl',
          },
        }}
      />
    </div>
  )
}
```

#### 注册页面

**文件位置：** `src/app/(auth)/sign-up/[[...sign-up]]/page.tsx`

```tsx
import { SignUp } from '@clerk/nextjs'

export default function SignUpPage() {
  return (
    <div className="flex min-h-screen items-center justify-center">
      <SignUp
        appearance={{
          elements: {
            formButtonPrimary: 'bg-blue-600 hover:bg-blue-700',
            card: 'shadow-xl',
          },
        }}
      />
    </div>
  )
}
```

**目录结构说明：**
```
app/(auth)/
├── sign-in/
│   └── [[...sign-in]]/
│       └── page.tsx
└── sign-up/
    └── [[...sign-up]]/
        └── page.tsx
```

- `(auth)` - 路由组，不影响URL
- `[[...sign-in]]` - 可选的catch-all路由，Clerk需要

### 4.4 Webhook集成

**为什么需要Webhook？**
Clerk管理用户认证，但我们需要在自己的数据库中也保存用户信息。Webhook让Clerk在用户注册时通知我们的API。

#### 步骤1：创建Webhook端点

**文件位置：** `src/app/api/webhooks/clerk/route.ts`

```typescript
import { Webhook } from 'svix'
import { headers } from 'next/headers'
import { WebhookEvent } from '@clerk/nextjs/server'
import { prisma } from '@/lib/prisma'

export async function POST(req: Request) {
  // 获取Webhook签名
  const WEBHOOK_SECRET = process.env.CLERK_WEBHOOK_SECRET

  if (!WEBHOOK_SECRET) {
    throw new Error('Please add CLERK_WEBHOOK_SECRET to .env')
  }

  // 获取headers
  const headerPayload = headers()
  const svix_id = headerPayload.get('svix-id')
  const svix_timestamp = headerPayload.get('svix-timestamp')
  const svix_signature = headerPayload.get('svix-signature')

  // 验证签名
  if (!svix_id || !svix_timestamp || !svix_signature) {
    return new Response('Error: Missing svix headers', { status: 400 })
  }

  // 获取请求体
  const payload = await req.json()
  const body = JSON.stringify(payload)

  // 创建Svix实例并验证
  const wh = new Webhook(WEBHOOK_SECRET)

  let evt: WebhookEvent

  try {
    evt = wh.verify(body, {
      'svix-id': svix_id,
      'svix-timestamp': svix_timestamp,
      'svix-signature': svix_signature,
    }) as WebhookEvent
  } catch (err) {
    console.error('Error verifying webhook:', err)
    return new Response('Error: Verification error', { status: 400 })
  }

  // 处理事件
  const eventType = evt.type

  if (eventType === 'user.created') {
    const { id, email_addresses, first_name, last_name } = evt.data

    // 在数据库创建用户
    await prisma.user.create({
      data: {
        clerkId: id,
        email: email_addresses[0].email_address,
        firstName: first_name || null,
        lastName: last_name || null,
      },
    })

    console.log(`User created: ${id}`)
  }

  if (eventType === 'user.updated') {
    const { id, email_addresses, first_name, last_name } = evt.data

    // 更新用户信息
    await prisma.user.update({
      where: { clerkId: id },
      data: {
        email: email_addresses[0].email_address,
        firstName: first_name || null,
        lastName: last_name || null,
      },
    })

    console.log(`User updated: ${id}`)
  }

  if (eventType === 'user.deleted') {
    const { id } = evt.data

    // 删除用户（可选：软删除）
    await prisma.user.delete({
      where: { clerkId: id },
    })

    console.log(`User deleted: ${id}`)
  }

  return new Response('Success', { status: 200 })
}
```

#### 步骤2：配置Clerk Webhook

1. 登录Clerk Dashboard
2. 进入 Webhooks
3. 点击 "Add Endpoint"
4. URL填写: `https://你的域名/api/webhooks/clerk`
5. 选择事件: `user.created`, `user.updated`, `user.deleted`
6. 复制Signing Secret到`.env.local`:
   ```bash
   CLERK_WEBHOOK_SECRET=whsec_xxxxx
   ```

### 4.5 获取当前用户

#### 在Server Component中

```tsx
// src/app/dashboard/page.tsx
import { auth, currentUser } from '@clerk/nextjs/server'
import { prisma } from '@/lib/prisma'

export default async function DashboardPage() {
  // 方法1：只获取userId
  const { userId } = auth()

  // 方法2：获取完整用户信息
  const clerkUser = await currentUser()

  // 从数据库获取用户信息
  const user = await prisma.user.findUnique({
    where: { clerkId: userId! },
    include: {
      appointments: {
        include: {
          doctor: true,
        },
        orderBy: {
          date: 'desc',
        },
      },
    },
  })

  return (
    <div>
      <h1>欢迎, {user?.firstName}!</h1>
      <p>邮箱: {user?.email}</p>
      {/* 显示预约列表 */}
    </div>
  )
}
```

#### 在Client Component中

```tsx
'use client'

import { useUser } from '@clerk/nextjs'

export default function ProfileComponent() {
  const { isSignedIn, user, isLoaded } = useUser()

  if (!isLoaded) return <div>加载中...</div>

  if (!isSignedIn) return <div>请登录</div>

  return (
    <div>
      <h2>个人资料</h2>
      <p>姓名: {user.fullName}</p>
      <p>邮箱: {user.primaryEmailAddress?.emailAddress}</p>
      <img src={user.imageUrl} alt="头像" />
    </div>
  )
}
```

---

## 5. 预约系统详解

### 5.1 预约表单设计

**文件位置：** `src/app/appointments/page.tsx`

```tsx
'use client'

import { useState } from 'react'
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Select } from '@/components/ui/select'
import { Textarea } from '@/components/ui/textarea'
import { createAppointment } from '@/lib/actions/appointments'
import { getDoctors } from '@/lib/actions/doctors'
import { useQuery } from '@tanstack/react-query'

// 表单验证Schema
const appointmentSchema = z.object({
  doctorId: z.string().min(1, '请选择医生'),
  date: z.date().min(new Date(), '日期必须是未来时间'),
  reason: z.string().optional(),
})

type AppointmentFormData = z.infer<typeof appointmentSchema>

export default function AppointmentsPage() {
  const [isSubmitting, setIsSubmitting] = useState(false)

  // 获取医生列表
  const { data: doctors, isLoading } = useQuery({
    queryKey: ['doctors'],
    queryFn: getDoctors,
  })

  // 表单管理
  const {
    register,
    handleSubmit,
    formState: { errors },
    reset,
  } = useForm<AppointmentFormData>({
    resolver: zodResolver(appointmentSchema),
  })

  // 提交处理
  async function onSubmit(data: AppointmentFormData) {
    setIsSubmitting(true)

    try {
      const result = await createAppointment({
        doctorId: data.doctorId,
        date: data.date,
        reason: data.reason,
      })

      if (result.success) {
        alert('预约成功！')
        reset()
      } else {
        alert('预约失败: ' + result.error)
      }
    } catch (error) {
      alert('提交失败，请重试')
    } finally {
      setIsSubmitting(false)
    }
  }

  if (isLoading) return <div>加载中...</div>

  return (
    <div className="container max-w-2xl mx-auto p-8">
      <h1 className="text-3xl font-bold mb-8">创建预约</h1>

      <form onSubmit={handleSubmit(onSubmit)} className="space-y-6">
        {/* 选择医生 */}
        <div>
          <label className="block text-sm font-medium mb-2">选择医生</label>
          <select
            {...register('doctorId')}
            className="w-full border rounded-lg p-2"
          >
            <option value="">请选择医生</option>
            {doctors?.map(doctor => (
              <option key={doctor.id} value={doctor.id}>
                {doctor.name} - {doctor.speciality}
              </option>
            ))}
          </select>
          {errors.doctorId && (
            <p className="text-red-500 text-sm mt-1">{errors.doctorId.message}</p>
          )}
        </div>

        {/* 选择日期时间 */}
        <div>
          <label className="block text-sm font-medium mb-2">预约时间</label>
          <input
            type="datetime-local"
            {...register('date', { valueAsDate: true })}
            className="w-full border rounded-lg p-2"
            min={new Date().toISOString().slice(0, 16)}
          />
          {errors.date && (
            <p className="text-red-500 text-sm mt-1">{errors.date.message}</p>
          )}
        </div>

        {/* 就诊原因 */}
        <div>
          <label className="block text-sm font-medium mb-2">就诊原因（可选）</label>
          <textarea
            {...register('reason')}
            placeholder="请简要描述您的牙齿问题..."
            className="w-full border rounded-lg p-2"
            rows={4}
          />
        </div>

        {/* 提交按钮 */}
        <Button
          type="submit"
          disabled={isSubmitting}
          className="w-full"
        >
          {isSubmitting ? '提交中...' : '创建预约'}
        </Button>
      </form>
    </div>
  )
}
```

### 5.2 Server Action实现

**文件位置：** `src/lib/actions/appointments.ts`

```typescript
'use server'

import { auth } from '@clerk/nextjs/server'
import { prisma } from '@/lib/prisma'
import { revalidatePath } from 'next/cache'
import { sendAppointmentEmail } from '@/lib/email'

export async function createAppointment(data: {
  doctorId: string
  date: Date
  reason?: string
}) {
  try {
    // 获取当前用户
    const { userId: clerkId } = auth()
    if (!clerkId) {
      return { success: false, error: '请先登录' }
    }

    // 获取用户数据库ID
    const user = await prisma.user.findUnique({
      where: { clerkId },
    })

    if (!user) {
      return { success: false, error: '用户不存在' }
    }

    // 检查医生是否存在且在职
    const doctor = await prisma.doctor.findUnique({
      where: { id: data.doctorId },
    })

    if (!doctor || !doctor.isActive) {
      return { success: false, error: '医生不可用' }
    }

    // 检查时间冲突
    const conflicting = await prisma.appointment.findFirst({
      where: {
        doctorId: data.doctorId,
        date: data.date,
        status: { not: 'CANCELLED' },
      },
    })

    if (conflicting) {
      return { success: false, error: '该时间段已被预约' }
    }

    // 创建预约
    const appointment = await prisma.appointment.create({
      data: {
        userId: user.id,
        doctorId: data.doctorId,
        date: data.date,
        reason: data.reason,
        status: 'PENDING',
      },
      include: {
        doctor: true,
      },
    })

    // 发送确认邮件
    await sendAppointmentEmail({
      to: user.email,
      userName: `${user.firstName} ${user.lastName}`,
      doctorName: doctor.name,
      date: data.date,
      appointmentId: appointment.id,
    })

    // 重新验证缓存
    revalidatePath('/dashboard')
    revalidatePath('/appointments')

    return { success: true, appointment }
  } catch (error) {
    console.error('创建预约失败:', error)
    return { success: false, error: '创建失败，请重试' }
  }
}

// 其他操作...
export async function updateAppointment(id: string, status: 'CONFIRMED' | 'CANCELLED') {
  // ...
}

export async function deleteAppointment(id: string) {
  // ...
}
```

---

## 6. 邮件通知系统

### 6.1 Resend配置

#### 步骤1：注册Resend

1. 访问 https://resend.com/
2. 注册并获取API密钥

#### 步骤2：配置环境变量

```bash
# .env.local
RESEND_API_KEY=re_xxxxx
```

### 6.2 邮件模板

**文件位置：** `src/lib/email.ts`

```typescript
import { Resend } from 'resend'
import { format } from 'date-fns'
import { zhCN } from 'date-fns/locale'

const resend = new Resend(process.env.RESEND_API_KEY)

export async function sendAppointmentEmail({
  to,
  userName,
  doctorName,
  date,
  appointmentId,
}: {
  to: string
  userName: string
  doctorName: string
  date: Date
  appointmentId: string
}) {
  const formattedDate = format(date, 'PPP p', { locale: zhCN })

  try {
    await resend.emails.send({
      from: 'DentWise <noreply@dentwise.com>',
      to: to,
      subject: '预约确认 - DentWise',
      html: `
        <div style="font-family: sans-serif; max-width: 600px; margin: 0 auto;">
          <h1 style="color: #2563eb;">预约确认</h1>

          <p>尊敬的 <strong>${userName}</strong>，</p>

          <p>您的预约已成功创建，详情如下：</p>

          <div style="background: #f3f4f6; padding: 20px; border-radius: 8px; margin: 20px 0;">
            <p><strong>医生：</strong>${doctorName}</p>
            <p><strong>时间：</strong>${formattedDate}</p>
            <p><strong>预约编号：</strong>${appointmentId}</p>
          </div>

          <p>请提前10分钟到达诊所，携带身份证件。</p>

          <hr style="border: 1px solid #e5e7eb; margin: 30px 0;" />

          <p style="color: #6b7280; font-size: 14px;">
            如需取消或修改预约，请登录您的账户。
          </p>

          <p style="color: #6b7280; font-size: 14px;">
            此邮件由系统自动发送，请勿回复。
          </p>
        </div>
      `,
    })

    return { success: true }
  } catch (error) {
    console.error('发送邮件失败:', error)
    return { success: false, error }
  }
}
```

---

## 7. 管理员功能

### 7.1 角色权限控制

**实现管理员检查：**

```typescript
// src/lib/auth.ts
import { auth } from '@clerk/nextjs/server'
import { prisma } from '@/lib/prisma'

export async function isAdmin() {
  const { userId } = auth()
  if (!userId) return false

  // 检查是否是管理员邮箱（简单方式）
  const adminEmails = ['admin@dentwise.com']

  const user = await prisma.user.findUnique({
    where: { clerkId: userId },
  })

  return user && adminEmails.includes(user.email)
}

export async function requireAdmin() {
  const admin = await isAdmin()
  if (!admin) {
    throw new Error('需要管理员权限')
  }
}
```

### 7.2 管理员仪表板

**文件位置：** `src/app/admin/page.tsx`

```tsx
import { requireAdmin } from '@/lib/auth'
import { prisma } from '@/lib/prisma'
import { redirect } from 'next/navigation'

export default async function AdminPage() {
  // 权限检查
  try {
    await requireAdmin()
  } catch {
    redirect('/')
  }

  // 获取统计数据
  const stats = {
    totalUsers: await prisma.user.count(),
    totalDoctors: await prisma.doctor.count(),
    totalAppointments: await prisma.appointment.count(),
    pendingAppointments: await prisma.appointment.count({
      where: { status: 'PENDING' },
    }),
  }

  // 获取最近预约
  const recentAppointments = await prisma.appointment.findMany({
    take: 10,
    orderBy: { createdAt: 'desc' },
    include: {
      user: true,
      doctor: true,
    },
  })

  return (
    <div className="container mx-auto p-8">
      <h1 className="text-3xl font-bold mb-8">管理员面板</h1>

      {/* 统计卡片 */}
      <div className="grid grid-cols-4 gap-6 mb-8">
        <StatCard title="总用户数" value={stats.totalUsers} />
        <StatCard title="医生数" value={stats.totalDoctors} />
        <StatCard title="总预约数" value={stats.totalAppointments} />
        <StatCard title="待确认" value={stats.pendingAppointments} />
      </div>

      {/* 最近预约列表 */}
      <div>
        <h2 className="text-2xl font-bold mb-4">最近预约</h2>
        <AppointmentTable appointments={recentAppointments} />
      </div>
    </div>
  )
}
```

---

## 8. AI语音助手集成

### 8.1 Vapi配置

```bash
# .env.local
NEXT_PUBLIC_VAPI_PUBLIC_KEY=xxxxx
```

### 8.2 语音助手实现

**文件位置：** `src/app/voice/page.tsx`

```tsx
'use client'

import { useEffect, useRef, useState } from 'react'
import Vapi from '@vapi-ai/web'
import { Button } from '@/components/ui/button'

export default function VoicePage() {
  const vapiRef = useRef<Vapi | null>(null)
  const [isCallActive, setIsCallActive] = useState(false)
  const [transcript, setTranscript] = useState('')

  useEffect(() => {
    // 初始化Vapi
    vapiRef.current = new Vapi(process.env.NEXT_PUBLIC_VAPI_PUBLIC_KEY!)

    // 监听事件
    vapiRef.current.on('call-start', () => {
      setIsCallActive(true)
    })

    vapiRef.current.on('call-end', () => {
      setIsCallActive(false)
    })

    vapiRef.current.on('speech-update', (message) => {
      setTranscript(message.transcript)
    })

    return () => {
      vapiRef.current?.stop()
    }
  }, [])

  async function startCall() {
    vapiRef.current?.start({
      model: {
        provider: 'openai',
        model: 'gpt-4',
        messages: [
          {
            role: 'system',
            content: '你是DentWise的AI牙科助手，帮助患者解答牙齿健康问题。',
          },
        ],
      },
      voice: {
        provider: 'elevenlabs',
        voiceId: 'rachel',
      },
    })
  }

  function endCall() {
    vapiRef.current?.stop()
  }

  return (
    <div className="container mx-auto p-8">
      <h1 className="text-3xl font-bold mb-8">AI语音助手</h1>

      <div className="max-w-2xl mx-auto">
        <div className="bg-gray-100 p-8 rounded-lg mb-6">
          <p className="text-center text-gray-600 mb-4">
            点击下方按钮开始与AI助手对话
          </p>

          {isCallActive ? (
            <Button onClick={endCall} variant="destructive" className="w-full">
              结束通话
            </Button>
          ) : (
            <Button onClick={startCall} className="w-full">
              开始通话
            </Button>
          )}
        </div>

        {transcript && (
          <div className="bg-white p-6 rounded-lg shadow">
            <h3 className="font-bold mb-2">对话记录：</h3>
            <p>{transcript}</p>
          </div>
        )}
      </div>
    </div>
  )
}
```

---

## 9. 实战项目

### 项目：完整的预约管理系统

**需求：**
1. 用户可以查看所有医生
2. 用户可以创建预约
3. 用户可以查看自己的预约
4. 用户可以取消预约
5. 系统发送邮件确认

**完成步骤：**
1. 创建医生列表页面
2. 创建预约表单
3. 实现Server Actions
4. 集成邮件发送
5. 添加错误处理

---

## 10. 验证清单

### 10.1 认证系统
- [ ] Clerk认证成功集成
- [ ] 登录/注册页面正常工作
- [ ] Webhook正确同步用户到数据库
- [ ] 路由保护正常工作

### 10.2 预约系统
- [ ] 可以查看所有医生
- [ ] 可以创建预约
- [ ] 表单验证正常工作
- [ ] 时间冲突检测正常
- [ ] 预约状态可以更新

### 10.3 邮件系统
- [ ] 邮件成功发送
- [ ] 邮件内容正确
- [ ] HTML格式正常

### 10.4 管理员功能
- [ ] 管理员权限检查正常
- [ ] 可以查看所有数据
- [ ] 统计数据正确

---

**文档信息 | Document Info:**
- 版本 | Version: v1.0
- 最后更新 | Last Updated: 2025-11-17

**继续努力！| Keep Going!** 🚀
