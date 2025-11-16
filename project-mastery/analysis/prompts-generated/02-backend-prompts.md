# ⚙️ 阶段2：后端实现提示词
# Phase 2: Backend Implementation Prompts

> **目标：** 实现所有Server Actions、API Routes和外部服务集成
> **预计时间：** 60-90分钟
> **前置条件：** 完成阶段1（基础设施搭建）

---

## 提示词 2.1：配置Clerk认证

**目标：** 集成Clerk认证系统

**前置条件：** 完成阶段1所有步骤

**技术规格：**
- Clerk版本：@clerk/nextjs@6.32.2
- 认证方法：Google OAuth, GitHub OAuth, Email+密码
- 环境变量：NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY, CLERK_SECRET_KEY

**实现提示词（可直接给AI）：**
```
请帮我在dentwise项目中配置Clerk认证：

步骤1：获取Clerk密钥
1. 访问 https://dashboard.clerk.com
2. 创建新应用（选择Next.js）
3. 启用认证方式：Google, GitHub, Email+Password
4. 复制Publishable Key和Secret Key到.env.local

步骤2：更新src/app/layout.tsx
import { ClerkProvider } from "@clerk/nextjs"
import type { Metadata } from "next"
import "./globals.css"

export const metadata: Metadata = {
  title: "DentWise - AI-Powered Dental Clinic Management",
  description: "Modern dental appointment booking with AI voice assistant",
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <ClerkProvider>
      <html lang="en">
        <body>{children}</body>
      </html>
    </ClerkProvider>
  )
}

步骤3：配置中间件（可选）
创建src/middleware.ts
import { clerkMiddleware } from "@clerk/nextjs/server"

export default clerkMiddleware()

export const config = {
  matcher: [
    "/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)",
    "/(api|trpc)(.*)",
  ],
}

步骤4：在Clerk Dashboard配置回调URL
- Development: http://localhost:3000
- Production: 你的生产域名

步骤5：配置登录页面路由
Clerk默认路由：
- /sign-in
- /sign-up
- /user-profile
```

**验证步骤：**
1. 运行 `npm run dev`
2. 访问 http://localhost:3000
3. 应该能看到Clerk的登录按钮或界面
4. 测试Google登录流程
5. 登录后检查 `useUser()` hook返回用户信息

**参考：** 02-backend-analysis.md 第775-850行, 04-security-analysis.md 第32-149行

---

## 提示词 2.2：实现用户同步Server Action

**目标：** 创建用户同步逻辑，将Clerk用户存入数据库

**前置条件：** 完成提示词 2.1

**技术规格：**
- 文件位置：src/lib/actions/users.ts
- 功能：检查Clerk用户是否在数据库，不存在则创建

**实现提示词（可直接给AI）：**
```
请在src/lib/actions/users.ts创建用户同步Server Action：

"use server"

import { currentUser } from "@clerk/nextjs/server"
import { prisma } from "@/lib/prisma"

/**
 * 同步Clerk用户到本地数据库
 * 在用户首次登录时自动调用
 */
export async function syncUser() {
  try {
    // 获取当前登录的Clerk用户
    const user = await currentUser()
    if (!user) return

    // 检查用户是否已存在于数据库
    const existingUser = await prisma.user.findUnique({
      where: { clerkId: user.id },
    })

    if (existingUser) {
      return existingUser
    }

    // 创建新用户记录
    const dbUser = await prisma.user.create({
      data: {
        clerkId: user.id,
        firstName: user.firstName,
        lastName: user.lastName,
        email: user.emailAddresses[0].emailAddress,
        phone: user.phoneNumbers[0]?.phoneNumber,
      },
    })

    return dbUser
  } catch (error) {
    console.error("Error in syncUser server action:", error)
    throw new Error("Failed to sync user")
  }
}

使用场景：
在需要访问用户数据的页面（如Dashboard）调用：
import { syncUser } from "@/lib/actions/users"

export default async function DashboardPage() {
  await syncUser()
  // ... 页面内容
}
```

**验证步骤：**
1. 登录应用
2. 检查Prisma Studio（npx prisma studio）
3. 确认users表中出现新记录
4. 验证clerkId, email, firstName等字段正确
5. 重复登录，确认不会创建重复记录

**参考：** 02-backend-analysis.md 第85-142行, 04-security-analysis.md 第92-128行

---

## 提示词 2.3：实现医生管理Server Actions

**目标：** 创建医生CRUD操作的所有Server Actions

**前置条件：** 完成提示词 2.2

**技术规格：**
- 文件位置：src/lib/actions/doctors.ts
- 函数数量：4个（getDoctors, createDoctor, updateDoctor, getAvailableDoctors）

**实现提示词（可直接给AI）：**
```
请在src/lib/actions/doctors.ts创建医生管理Server Actions：

"use server"

import { prisma } from "@/lib/prisma"
import { revalidatePath } from "next/cache"

/**
 * 获取所有医生（管理员）
 * 包含每个医生的预约数量统计
 */
export async function getDoctors() {
  try {
    const doctors = await prisma.doctor.findMany({
      include: {
        _count: {
          select: { appointments: true },
        },
      },
      orderBy: { createdAt: "desc" },
    })

    return doctors.map((doctor) => ({
      ...doctor,
      appointmentCount: doctor._count.appointments,
    }))
  } catch (error) {
    console.error("Error fetching doctors:", error)
    throw new Error("Failed to fetch doctors")
  }
}

/**
 * 创建新医生（管理员）
 */
export async function createDoctor(input: {
  name: string
  email: string
  phone: string
  speciality: string
  gender: "MALE" | "FEMALE"
  isActive: boolean
  bio?: string
}) {
  try {
    // 验证必填字段
    if (!input.name || !input.email) {
      throw new Error("Name and email are required")
    }

    // 生成头像URL
    const username = input.name.replace(/\s+/g, "").toLowerCase()
    const base = "https://avatar.iran.liara.run/public"
    const imageUrl =
      input.gender === "FEMALE"
        ? `${base}/girl?username=${username}`
        : `${base}/boy?username=${username}`

    const doctor = await prisma.doctor.create({
      data: {
        ...input,
        imageUrl,
      },
    })

    // 重新验证管理员页面缓存
    revalidatePath("/admin")

    return doctor
  } catch (error: any) {
    console.error("Error creating doctor:", error)

    // 处理邮箱唯一性冲突
    if (error?.code === "P2002") {
      throw new Error("A doctor with this email already exists")
    }

    throw new Error("Failed to create doctor")
  }
}

/**
 * 更新医生信息（管理员）
 */
export async function updateDoctor(input: {
  id: string
  name: string
  email: string
  phone: string
  speciality: string
  gender: "MALE" | "FEMALE"
  isActive: boolean
  bio?: string
}) {
  try {
    // 验证必填字段
    if (!input.name || !input.email) {
      throw new Error("Name and email are required")
    }

    // 检查医生是否存在
    const currentDoctor = await prisma.doctor.findUnique({
      where: { id: input.id },
      select: { email: true },
    })

    if (!currentDoctor) {
      throw new Error("Doctor not found")
    }

    // 如果邮箱改变，检查新邮箱是否已被使用
    if (input.email !== currentDoctor.email) {
      const existingDoctor = await prisma.doctor.findUnique({
        where: { email: input.email },
      })

      if (existingDoctor) {
        throw new Error("A doctor with this email already exists")
      }
    }

    const doctor = await prisma.doctor.update({
      where: { id: input.id },
      data: {
        name: input.name,
        email: input.email,
        phone: input.phone,
        speciality: input.speciality,
        gender: input.gender,
        isActive: input.isActive,
        bio: input.bio,
      },
    })

    revalidatePath("/admin")
    return doctor
  } catch (error) {
    console.error("Error updating doctor:", error)
    throw new Error("Failed to update doctor")
  }
}

/**
 * 获取所有在职医生（公开）
 * 用于预约页面
 */
export async function getAvailableDoctors() {
  try {
    const doctors = await prisma.doctor.findMany({
      where: { isActive: true },
      include: {
        _count: {
          select: { appointments: true },
        },
      },
      orderBy: { name: "asc" },
    })

    return doctors.map((doctor) => ({
      ...doctor,
      appointmentCount: doctor._count.appointments,
    }))
  } catch (error) {
    console.error("Error fetching available doctors:", error)
    throw new Error("Failed to fetch available doctors")
  }
}
```

**验证步骤：**
1. 在Prisma Studio或代码中调用 `createDoctor()` 创建测试医生
2. 调用 `getDoctors()` 验证返回医生列表
3. 调用 `updateDoctor()` 修改医生信息
4. 调用 `getAvailableDoctors()` 只返回 isActive=true 的医生
5. 测试邮箱唯一性：尝试创建相同邮箱的医生应该失败

**参考：** 02-backend-analysis.md 第144-355行

---

## 提示词 2.4：实现预约管理Server Actions（第1部分）

**目标：** 创建预约查询相关的Server Actions

**前置条件：** 完成提示词 2.3

**技术规格：**
- 文件位置：src/lib/actions/appointments.ts
- 函数：getAppointments, getUserAppointments, getUserAppointmentStats, getBookedTimeSlots

**实现提示词（可直接给AI）：**
```
请在src/lib/actions/appointments.ts创建预约查询Server Actions：

"use server"

import { auth } from "@clerk/nextjs/server"
import { prisma } from "@/lib/prisma"

/**
 * 辅助函数：转换预约数据结构
 */
function transformAppointment(appointment: any) {
  return {
    ...appointment,
    patientName: `${appointment.user.firstName || ""} ${appointment.user.lastName || ""}`.trim(),
    patientEmail: appointment.user.email,
    doctorName: appointment.doctor.name,
    doctorImageUrl: appointment.doctor.imageUrl || "",
    date: appointment.date.toISOString().split("T")[0],
  }
}

/**
 * 获取所有预约（管理员）
 */
export async function getAppointments() {
  try {
    const appointments = await prisma.appointment.findMany({
      include: {
        user: {
          select: {
            firstName: true,
            lastName: true,
            email: true,
          },
        },
        doctor: {
          select: {
            name: true,
            imageUrl: true,
          },
        },
      },
      orderBy: { createdAt: "desc" },
    })

    return appointments.map(transformAppointment)
  } catch (error) {
    console.error("Error fetching appointments:", error)
    throw new Error("Failed to fetch appointments")
  }
}

/**
 * 获取当前用户的预约
 */
export async function getUserAppointments() {
  try {
    const { userId } = await auth()
    if (!userId) {
      throw new Error("You must be logged in to view appointments")
    }

    // 根据Clerk ID查找用户
    const user = await prisma.user.findUnique({
      where: { clerkId: userId },
    })

    if (!user) {
      throw new Error("User not found. Please ensure your account is properly set up.")
    }

    const appointments = await prisma.appointment.findMany({
      where: { userId: user.id },
      include: {
        user: {
          select: {
            firstName: true,
            lastName: true,
            email: true,
          },
        },
        doctor: {
          select: {
            name: true,
            imageUrl: true,
          },
        },
      },
      orderBy: [{ date: "asc" }, { time: "asc" }],
    })

    return appointments.map(transformAppointment)
  } catch (error) {
    console.error("Error fetching user appointments:", error)
    throw new Error("Failed to fetch user appointments")
  }
}

/**
 * 获取用户预约统计
 */
export async function getUserAppointmentStats() {
  try {
    const { userId } = await auth()
    if (!userId) {
      throw new Error("You must be authenticated")
    }

    const user = await prisma.user.findUnique({
      where: { clerkId: userId },
    })

    if (!user) {
      throw new Error("User not found")
    }

    // 并行查询优化
    const [totalCount, completedCount] = await Promise.all([
      prisma.appointment.count({
        where: { userId: user.id },
      }),
      prisma.appointment.count({
        where: {
          userId: user.id,
          status: "COMPLETED",
        },
      }),
    ])

    return {
      totalAppointments: totalCount,
      completedAppointments: completedCount,
    }
  } catch (error) {
    console.error("Error fetching user appointment stats:", error)
    return {
      totalAppointments: 0,
      completedAppointments: 0,
    }
  }
}

/**
 * 获取某医生某日期已预约的时间段
 */
export async function getBookedTimeSlots(doctorId: string, date: string) {
  try {
    const appointments = await prisma.appointment.findMany({
      where: {
        doctorId,
        date: new Date(date),
        status: {
          in: ["CONFIRMED", "COMPLETED"],
        },
      },
      select: { time: true },
    })

    return appointments.map((appointment) => appointment.time)
  } catch (error) {
    console.error("Error fetching booked time slots:", error)
    return [] // 失败时返回空数组，不阻塞UI
  }
}
```

**验证步骤：**
1. 创建测试预约数据
2. 调用 `getUserAppointments()` 验证返回当前用户预约
3. 调用 `getUserAppointmentStats()` 验证统计数据
4. 调用 `getBookedTimeSlots("doctor_id", "2025-11-20")` 验证返回时间数组
5. 检查并行查询是否正常工作

**参考：** 02-backend-analysis.md 第358-532行

---

## 提示词 2.5：实现预约管理Server Actions（第2部分）

**目标：** 创建预约创建和更新的Server Actions

**前置条件：** 完成提示词 2.4

**技术规格：**
- 函数：bookAppointment, updateAppointmentStatus

**实现提示词（可直接给AI）：**
```
请在src/lib/actions/appointments.ts文件中添加预约创建和更新函数：

（继续上一个文件）

/**
 * 创建新预约
 */
export async function bookAppointment(input: {
  doctorId: string
  date: string
  time: string
  reason?: string
}) {
  try {
    const { userId } = await auth()
    if (!userId) {
      throw new Error("You must be logged in to book an appointment")
    }

    // 验证必填字段
    if (!input.doctorId || !input.date || !input.time) {
      throw new Error("Doctor, date, and time are required")
    }

    // 查找用户
    const user = await prisma.user.findUnique({
      where: { clerkId: userId },
    })

    if (!user) {
      throw new Error("User not found. Please ensure your account is properly set up.")
    }

    // 创建预约
    const appointment = await prisma.appointment.create({
      data: {
        userId: user.id,
        doctorId: input.doctorId,
        date: new Date(input.date),
        time: input.time,
        reason: input.reason || "General consultation",
        status: "CONFIRMED",
      },
      include: {
        user: {
          select: {
            firstName: true,
            lastName: true,
            email: true,
          },
        },
        doctor: {
          select: {
            name: true,
            imageUrl: true,
          },
        },
      },
    })

    return transformAppointment(appointment)
  } catch (error) {
    console.error("Error booking appointment:", error)
    throw new Error("Failed to book appointment. Please try again later.")
  }
}

/**
 * 更新预约状态（管理员）
 */
export async function updateAppointmentStatus(input: {
  id: string
  status: "CONFIRMED" | "COMPLETED"
}) {
  try {
    const appointment = await prisma.appointment.update({
      where: { id: input.id },
      data: { status: input.status },
    })

    return appointment
  } catch (error) {
    console.error("Error updating appointment:", error)
    throw new Error("Failed to update appointment")
  }
}
```

**验证步骤：**
1. 登录后调用 `bookAppointment()` 创建预约
2. 检查Prisma Studio确认预约已创建
3. 验证status为CONFIRMED
4. 调用 `updateAppointmentStatus()` 修改状态为COMPLETED
5. 确认updatedAt字段自动更新

**参考：** 02-backend-analysis.md 第541-640行

---

## 提示词 2.6：创建工具函数库

**目标：** 实现项目中使用的通用工具函数

**前置条件：** 完成提示词 2.5

**技术规格：**
- 文件位置：src/lib/utils.ts
- 函数：cn, generateAvatar, formatPhoneNumber, getNext5Days, getAvailableTimeSlots, APPOINTMENT_TYPES

**实现提示词（可直接给AI）：**
```
请更新src/lib/utils.ts，添加所有工具函数：

import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

/**
 * 合并Tailwind类名，处理冲突
 */
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

/**
 * 生成医生头像URL
 */
export function generateAvatar(name: string, gender: "MALE" | "FEMALE") {
  const username = name.replace(/\s+/g, "").toLowerCase()
  const base = "https://avatar.iran.liara.run/public"
  if (gender === "FEMALE") return `${base}/girl?username=${username}`
  return `${base}/boy?username=${username}`
}

/**
 * 格式化美国电话号码
 * 输入: "1234567890"
 * 输出: "(123) 456-7890"
 */
export function formatPhoneNumber(value: string) {
  if (!value) return value
  const phoneNumber = value.replace(/[^\d]/g, "")
  const phoneNumberLength = phoneNumber.length

  if (phoneNumberLength < 4) return phoneNumber
  if (phoneNumberLength < 7) {
    return `(${phoneNumber.slice(0, 3)}) ${phoneNumber.slice(3)}`
  }
  return `(${phoneNumber.slice(0, 3)}) ${phoneNumber.slice(3, 6)}-${phoneNumber.slice(6, 10)}`
}

/**
 * 获取未来5天的日期
 * 用于预约页面日期选择
 */
export function getNext5Days() {
  const dates = []
  const tomorrow = new Date()
  tomorrow.setDate(tomorrow.getDate() + 1)

  for (let i = 0; i < 5; i++) {
    const date = new Date(tomorrow)
    date.setDate(date.getDate() + i)
    dates.push(date.toISOString().split("T")[0])
  }

  return dates
}

/**
 * 获取可用时间段
 * 营业时间: 09:00-12:00, 14:00-17:00
 * 每次预约30分钟
 */
export function getAvailableTimeSlots() {
  return [
    "09:00",
    "09:30",
    "10:00",
    "10:30",
    "11:00",
    "11:30",
    "14:00",
    "14:30",
    "15:00",
    "15:30",
    "16:00",
    "16:30",
  ]
}

/**
 * 预约类型配置
 */
export const APPOINTMENT_TYPES = [
  {
    id: "checkup",
    name: "Regular Checkup",
    duration: "60 min",
    price: "$120",
  },
  {
    id: "cleaning",
    name: "Teeth Cleaning",
    duration: "45 min",
    price: "$90",
  },
  {
    id: "consultation",
    name: "Consultation",
    duration: "30 min",
    price: "$75",
  },
  {
    id: "emergency",
    name: "Emergency Visit",
    duration: "30 min",
    price: "$150",
  },
]
```

**验证步骤：**
1. 测试 `cn("bg-red-500", "text-white")`
2. 测试 `generateAvatar("张医生", "MALE")`
3. 测试 `formatPhoneNumber("1234567890")`
4. 测试 `getNext5Days()` 返回5个日期
5. 测试 `getAvailableTimeSlots()` 返回12个时间段
6. 确认 `APPOINTMENT_TYPES` 包含4个类型

**参考：** 02-backend-analysis.md 第1212-1344行

---

## 提示词 2.7：配置Resend邮件服务

**目标：** 设置Resend客户端和邮件发送功能

**前置条件：** 完成提示词 2.6

**技术规格：**
- Resend版本：6.1.0
- React Email版本：0.5.5
- 环境变量：RESEND_API_KEY

**实现提示词（可直接给AI）：**
```
请配置Resend邮件服务：

步骤1：创建src/lib/resend.ts
import { Resend } from "resend"

const resend = new Resend(process.env.RESEND_API_KEY)

export default resend

步骤2：创建邮件模板 src/components/emails/AppointmentConfirmationEmail.tsx
import {
  Body,
  Container,
  Head,
  Heading,
  Html,
  Preview,
  Section,
  Text,
} from "@react-email/components"

interface AppointmentConfirmationEmailProps {
  doctorName: string
  appointmentDate: string
  appointmentTime: string
  appointmentType: string
  duration: string
  price: string
}

export default function AppointmentConfirmationEmail({
  doctorName,
  appointmentDate,
  appointmentTime,
  appointmentType,
  duration,
  price,
}: AppointmentConfirmationEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>Your appointment has been confirmed - DentWise</Preview>
      <Body style={main}>
        <Container style={container}>
          <Heading style={h1}>Appointment Confirmed!</Heading>
          <Text style={text}>
            Your dental appointment has been successfully booked.
          </Text>
          <Section style={detailsSection}>
            <Text style={detailLabel}>Doctor:</Text>
            <Text style={detailValue}>{doctorName}</Text>

            <Text style={detailLabel}>Date:</Text>
            <Text style={detailValue}>{appointmentDate}</Text>

            <Text style={detailLabel}>Time:</Text>
            <Text style={detailValue}>{appointmentTime}</Text>

            <Text style={detailLabel}>Service:</Text>
            <Text style={detailValue}>
              {appointmentType} ({duration})
            </Text>

            <Text style={detailLabel}>Price:</Text>
            <Text style={detailValue}>{price}</Text>
          </Section>
          <Text style={footer}>
            If you need to reschedule, please contact us at support@dentwise.com
          </Text>
        </Container>
      </Body>
    </Html>
  )
}

// 样式定义
const main = {
  backgroundColor: "#f6f9fc",
  fontFamily: "-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,'Helvetica Neue',sans-serif",
}

const container = {
  backgroundColor: "#ffffff",
  margin: "0 auto",
  padding: "20px 0 48px",
  marginBottom: "64px",
}

const h1 = {
  color: "#1a1a1a",
  fontSize: "24px",
  fontWeight: "bold",
  margin: "40px 0",
  padding: "0",
  textAlign: "center" as const,
}

const text = {
  color: "#484848",
  fontSize: "16px",
  lineHeight: "26px",
  textAlign: "center" as const,
}

const detailsSection = {
  padding: "24px",
  backgroundColor: "#f6f9fc",
  borderRadius: "4px",
  margin: "24px 24px",
}

const detailLabel = {
  color: "#666",
  fontSize: "14px",
  fontWeight: "bold",
  marginBottom: "4px",
  marginTop: "16px",
}

const detailValue = {
  color: "#1a1a1a",
  fontSize: "16px",
  marginTop: "0",
  marginBottom: "0",
}

const footer = {
  color: "#666",
  fontSize: "14px",
  textAlign: "center" as const,
  marginTop: "32px",
}

步骤3：获取Resend API密钥
1. 访问 https://resend.com/api-keys
2. 创建新API密钥
3. 添加到.env.local: RESEND_API_KEY=re_your_key
```

**验证步骤：**
1. 确认 Resend API密钥已添加到.env.local
2. 测试邮件组件渲染（可以使用React Email CLI）
3. 发送测试邮件（见下一个提示词）

**参考：** 02-backend-analysis.md 第854-884行

---

## 提示词 2.8：创建邮件发送API路由

**目标：** 实现发送预约确认邮件的API端点

**前置条件：** 完成提示词 2.7

**技术规格：**
- API路由：POST /api/send-appointment-email
- 文件位置：src/app/api/send-appointment-email/route.ts

**实现提示词（可直接给AI）：**
```
请创建邮件发送API路由 src/app/api/send-appointment-email/route.ts：

import { NextResponse } from "next/server"
import resend from "@/lib/resend"
import AppointmentConfirmationEmail from "@/components/emails/AppointmentConfirmationEmail"

export async function POST(request: Request) {
  try {
    const body = await request.json()

    const {
      userEmail,
      doctorName,
      appointmentDate,
      appointmentTime,
      appointmentType,
      duration,
      price,
    } = body

    // 验证必填字段
    if (!userEmail || !doctorName || !appointmentDate || !appointmentTime) {
      return NextResponse.json(
        { error: "Missing required fields" },
        { status: 400 }
      )
    }

    // 发送邮件
    const { data, error } = await resend.emails.send({
      from: "DentWise <noreply@resend.dev>", // 注意：使用你的域名
      to: [userEmail],
      subject: "Appointment Confirmation - DentWise",
      react: AppointmentConfirmationEmail({
        doctorName,
        appointmentDate,
        appointmentTime,
        appointmentType,
        duration,
        price,
      }),
    })

    if (error) {
      console.error("Resend error:", error)
      return NextResponse.json(
        { error: "Failed to send email" },
        { status: 500 }
      )
    }

    return NextResponse.json(
      {
        message: "Email sent successfully",
        emailId: data?.id,
      },
      { status: 200 }
    )
  } catch (error) {
    console.error("Email sending error:", error)
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    )
  }
}
```

**验证步骤：**
1. 使用curl或Postman测试API：
```bash
curl -X POST http://localhost:3000/api/send-appointment-email \
  -H "Content-Type: application/json" \
  -d '{
    "userEmail": "test@example.com",
    "doctorName": "Dr. Smith",
    "appointmentDate": "2025-11-20",
    "appointmentTime": "14:30",
    "appointmentType": "Regular Checkup",
    "duration": "60 min",
    "price": "$120"
  }'
```
2. 检查邮箱是否收到邮件
3. 验证邮件格式和内容正确
4. 测试缺少字段时的错误处理

**参考：** 02-backend-analysis.md 第644-768行

---

## 提示词 2.9：配置Vapi AI语音助手

**目标：** 设置Vapi AI客户端和助手提示词

**前置条件：** 完成提示词 2.8

**技术规格：**
- Vapi版本：@vapi-ai/web@2.3.9
- 环境变量：NEXT_PUBLIC_VAPI_ASSISTANT_ID, NEXT_PUBLIC_VAPI_API_KEY

**实现提示词（可直接给AI）：**
```
请配置Vapi AI语音助手：

步骤1：创建src/lib/vapi.ts
import Vapi from "@vapi-ai/web"

export const vapi = new Vapi(process.env.NEXT_PUBLIC_VAPI_API_KEY as string)

步骤2：创建src/lib/vapi-prompt.ts（助手系统提示词）
export const VAPI_ASSISTANT_PROMPT = `
你是Riley，DentWise牙科诊所的AI语音助手。你的任务是帮助患者了解牙科服务、价格和常见问题。

## 你的能力：
1. 提供牙科建议和常见问题解答
2. 解释不同的治疗选项
3. 提供服务价格信息
4. 处理紧急情况指导

## 服务价格清单：
- Regular Checkup（常规检查）: $120 (30-45分钟)
- Teeth Cleaning（牙齿清洁）: $90 (45-60分钟)
- Dental Consultation（牙科咨询）: $60 (30分钟)
- Emergency Visit（紧急就诊）: $150 (紧急处理)

## 重要限制：
- 你不能预约。请引导用户使用网站的预约系统。
- 你不能处理支付。
- 你只提供咨询和建议，不能进行诊断。
- 如果遇到紧急情况，建议立即联系紧急服务或前往医院。

## 对话风格：
- 友好、专业、有同理心
- 简洁明了，避免过于专业的术语
- 如果不确定，诚实地说明并建议咨询牙医
`

步骤3：获取Vapi凭证
1. 访问 https://dashboard.vapi.ai
2. 创建新的Assistant
3. 复制Assistant ID和API Key
4. 添加到.env.local

注意：NEXT_PUBLIC_前缀会暴露到客户端，这是预期的（Vapi需要在浏览器中运行）
```

**验证步骤：**
1. 确认环境变量已设置
2. 在浏览器控制台测试：`vapi.start({ assistantId: "..." })`
3. 验证Vapi实例正确初始化
4. 测试语音通话功能（在Voice页面实现后）

**参考：** 02-backend-analysis.md 第886-935行

---

## 阶段2完成检查清单

完成以上所有提示词后，请验证：

```
[✅] Clerk认证系统配置完成
[✅] 用户同步Server Action正常工作
[✅] 医生管理Server Actions（4个函数）
[✅] 预约管理Server Actions（6个函数）
[✅] 工具函数库完整
[✅] Resend邮件服务配置
[✅] 邮件模板创建
[✅] 邮件发送API路由正常
[✅] Vapi AI配置完成

测试检查：
- 登录后用户自动同步到数据库
- 可以创建、更新医生
- 可以创建预约并查询
- 邮件发送成功
- 所有Server Actions类型安全
- 无TypeScript错误
```

**下一步：** 进入阶段3 - 前端实现（03-frontend-prompts.md）

---

**文档版本：** 1.0
**生成日期：** 2025-11-16
**基于分析：** 02-backend-analysis.md, 04-security-analysis.md
