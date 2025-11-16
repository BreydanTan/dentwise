# ⚙️ 后端架构分析 | Backend Architecture Analysis

> **架构模式 | Architecture Pattern:** Server Actions优先 + 最小化API路由
> **认证系统 | Authentication:** Clerk
> **数据库ORM | Database ORM:** Prisma
> **分析日期 | Analysis Date:** 2025-11-16

---

## 🎯 架构概览 | Architecture Overview

### 中文版
DentWise 采用 **Next.js 15 App Router** 架构，主要特点是：
- ✅ **Server Actions为主**：数据操作主要通过Server Actions完成，而非传统REST API
- ✅ **最小化API路由**：仅1个API路由用于发送邮件
- ✅ **Clerk集成认证**：无需自建认证系统
- ✅ **Prisma ORM**：类型安全的数据库操作
- ✅ **外部服务集成**：Resend（邮件）、Vapi AI（语音助手）

**优势：**
- 减少客户端JavaScript
- 更好的类型安全
- 简化认证流程
- 自动数据序列化

### English Version
DentWise uses **Next.js 15 App Router** architecture with these key features:
- ✅ **Server Actions First:** Data operations primarily through Server Actions, not traditional REST APIs
- ✅ **Minimal API Routes:** Only 1 API route for email sending
- ✅ **Clerk Authentication:** No need for custom auth system
- ✅ **Prisma ORM:** Type-safe database operations
- ✅ **External Integrations:** Resend (email), Vapi AI (voice assistant)

---

## 🗂️ 后端文件结构 | Backend File Structure

```
src/
├── lib/                           # 核心库 | Core Libraries
│   ├── actions/                   # Server Actions（主要后端逻辑）
│   │   ├── users.ts               # 用户操作（1个函数）
│   │   ├── doctors.ts             # 医生操作（4个函数）
│   │   └── appointments.ts        # 预约操作（6个函数）
│   │
│   ├── prisma.ts                  # Prisma客户端单例
│   ├── resend.ts                  # Resend客户端配置
│   ├── vapi.ts                    # Vapi AI客户端配置
│   ├── vapi-prompt.ts             # AI助手提示词模板
│   └── utils.ts                   # 工具函数
│
└── app/
    └── api/                       # API路由（REST端点）
        └── send-appointment-email/
            └── route.ts           # POST /api/send-appointment-email
```

---

## 📡 Server Actions详细分析 | Server Actions Analysis

### Server Actions vs API Routes

**项目选择 | Project Choice:**
```typescript
✅ Server Actions（11个函数）:
   - 用户操作：1个
   - 医生操作：4个
   - 预约操作：6个

⚠️ API Routes（1个端点）:
   - 邮件发送：1个
```

**为什么使用Server Actions：**
1. 自动CSRF保护
2. 类型安全（共享类型定义）
3. 无需手动序列化/反序列化
4. 减少客户端代码

---

### 1️⃣ 用户操作 | User Actions

**文件位置 | Location:** `src/lib/actions/users.ts`

#### Function: `syncUser()`

**用途 | Purpose:** 同步Clerk用户到本地数据库

**触发时机：** 用户首次登录时（通常在Layout或Dashboard页面）

**代码分析：**
```typescript
// 位置：src/lib/actions/users.ts:6-28
export async function syncUser() {
  try {
    const user = await currentUser();  // 从Clerk获取当前用户
    if (!user) return;

    // 检查用户是否已存在
    const existingUser = await prisma.user.findUnique({
      where: { clerkId: user.id }
    });
    if (existingUser) return existingUser;

    // 创建新用户记录
    const dbUser = await prisma.user.create({
      data: {
        clerkId: user.id,
        firstName: user.firstName,
        lastName: user.lastName,
        email: user.emailAddresses[0].emailAddress,
        phone: user.phoneNumbers[0]?.phoneNumber
      }
    });

    return dbUser;
  } catch (error) {
    console.log("Error in syncUser server action", error);
  }
}
```

**调用示例：**
```typescript
// 在页面组件中调用
import { syncUser } from "@/lib/actions/users"

export default async function DashboardPage() {
  await syncUser()  // 确保用户同步到数据库
  // ... 页面逻辑
}
```

**数据流：**
```
Clerk认证 → currentUser() → 检查数据库 → 创建User记录（如果不存在）
```

---

### 2️⃣ 医生操作 | Doctor Actions

**文件位置 | Location:** `src/lib/actions/doctors.ts`

#### Function 1: `getDoctors()`

**用途 | Purpose:** 获取所有医生列表（含预约统计）

**权限 | Permission:** 管理员

**代码分析：**
```typescript
// 位置：src/lib/actions/doctors.ts:8-25
export async function getDoctors() {
  try {
    const doctors = await prisma.doctor.findMany({
      include: {
        _count: { select: { appointments: true } }  // 统计预约数
      },
      orderBy: { createdAt: "desc" }
    });

    // 转换数据结构，添加appointmentCount字段
    return doctors.map((doctor) => ({
      ...doctor,
      appointmentCount: doctor._count.appointments
    }));
  } catch (error) {
    console.log("Error fetching doctors:", error);
    throw new Error("Failed to fetch doctors");
  }
}
```

**返回数据结构：**
```typescript
{
  id: string,
  name: string,
  email: string,
  phone: string,
  speciality: string,
  bio: string | null,
  imageUrl: string,
  gender: "MALE" | "FEMALE",
  isActive: boolean,
  appointmentCount: number  // ← 额外添加
}[]
```

---

#### Function 2: `createDoctor(input)`

**用途 | Purpose:** 创建新医生

**权限 | Permission:** 管理员

**输入参数：**
```typescript
interface CreateDoctorInput {
  name: string;
  email: string;
  phone: string;
  speciality: string;
  gender: Gender;  // "MALE" | "FEMALE"
  isActive: boolean;
}
```

**代码分析：**
```typescript
// 位置：src/lib/actions/doctors.ts:36-60
export async function createDoctor(input: CreateDoctorInput) {
  try {
    if (!input.name || !input.email) {
      throw new Error("Name and email are required");
    }

    const doctor = await prisma.doctor.create({
      data: {
        ...input,
        imageUrl: generateAvatar(input.name, input.gender)  // 自动生成头像
      }
    });

    revalidatePath("/admin");  // 重新验证管理页面缓存

    return doctor;
  } catch (error: any) {
    console.error("Error creating doctor:", error);

    // 处理邮箱唯一性冲突
    if (error?.code === "P2002") {  // Prisma错误码
      throw new Error("A doctor with this email already exists");
    }

    throw new Error("Failed to create doctor");
  }
}
```

**重要功能：**
1. **自动生成头像**：使用 `avatar.iran.liara.run` API
2. **错误处理**：捕获邮箱重复错误（P2002）
3. **缓存失效**：调用 `revalidatePath()` 更新页面

**头像生成逻辑：**
```typescript
// src/lib/utils.ts:8-14
export function generateAvatar(name: string, gender: "MALE" | "FEMALE") {
  const username = name.replace(/\s+/g, "").toLowerCase();
  const base = "https://avatar.iran.liara.run/public";
  if (gender === "FEMALE") return `${base}/girl?username=${username}`;
  return `${base}/boy?username=${username}`;
}
```

---

#### Function 3: `updateDoctor(input)`

**用途 | Purpose:** 更新医生信息

**输入参数：**
```typescript
interface UpdateDoctorInput extends Partial<CreateDoctorInput> {
  id: string;  // 必需
}
```

**代码分析：**
```typescript
// 位置：src/lib/actions/doctors.ts:66-107
export async function updateDoctor(input: UpdateDoctorInput) {
  try {
    if (!input.name || !input.email) {
      throw new Error("Name and email are required");
    }

    const currentDoctor = await prisma.doctor.findUnique({
      where: { id: input.id },
      select: { email: true }
    });

    if (!currentDoctor) throw new Error("Doctor not found");

    // 检查邮箱是否被其他医生占用
    if (input.email !== currentDoctor.email) {
      const existingDoctor = await prisma.doctor.findUnique({
        where: { email: input.email }
      });

      if (existingDoctor) {
        throw new Error("A doctor with this email already exists");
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
        isActive: input.isActive
      }
    });

    return doctor;
  } catch (error) {
    console.error("Error updating doctor:", error);
    throw new Error("Failed to update doctor");
  }
}
```

**关键逻辑：**
1. 先查询当前医生
2. 如果邮箱改变，检查新邮箱是否已存在
3. 执行更新操作

---

#### Function 4: `getAvailableDoctors()`

**用途 | Purpose:** 获取在职医生列表（用于预约页面）

**代码分析：**
```typescript
// 位置：src/lib/actions/doctors.ts:109-129
export async function getAvailableDoctors() {
  try {
    const doctors = await prisma.doctor.findMany({
      where: { isActive: true },  // 只查询在职医生
      include: {
        _count: { select: { appointments: true } }
      },
      orderBy: { name: "asc" }  // 按姓名排序
    });

    return doctors.map((doctor) => ({
      ...doctor,
      appointmentCount: doctor._count.appointments
    }));
  } catch (error) {
    console.error("Error fetching available doctors:", error);
    throw new Error("Failed to fetch available doctors");
  }
}
```

---

### 3️⃣ 预约操作 | Appointment Actions

**文件位置 | Location:** `src/lib/actions/appointments.ts`

#### 辅助函数：`transformAppointment()`

**用途 | Purpose:** 转换预约数据结构，添加计算字段

```typescript
// 位置：src/lib/actions/appointments.ts:7-16
function transformAppointment(appointment: any) {
  return {
    ...appointment,
    patientName: `${appointment.user.firstName || ""} ${appointment.user.lastName || ""}`.trim(),
    patientEmail: appointment.user.email,
    doctorName: appointment.doctor.name,
    doctorImageUrl: appointment.doctor.imageUrl || "",
    date: appointment.date.toISOString().split("T")[0]  // 格式化日期
  };
}
```

---

#### Function 1: `getAppointments()`

**用途 | Purpose:** 获取所有预约（管理员视图）

**代码分析：**
```typescript
// 位置：src/lib/actions/appointments.ts:18-39
export async function getAppointments() {
  try {
    const appointments = await prisma.appointment.findMany({
      include: {
        user: {
          select: {
            firstName: true,
            lastName: true,
            email: true
          }
        },
        doctor: { select: { name: true, imageUrl: true } }
      },
      orderBy: { createdAt: "desc" }
    });

    return appointments.map(transformAppointment);
  } catch (error) {
    console.log("Error fetching appointments:", error);
    throw new Error("Failed to fetch appointments");
  }
}
```

---

#### Function 2: `getUserAppointments()`

**用途 | Purpose:** 获取当前用户的预约

**权限 | Permission:** 需要登录

**代码分析：**
```typescript
// 位置：src/lib/actions/appointments.ts:41-65
export async function getUserAppointments() {
  try {
    const { userId } = await auth();  // 从Clerk获取用户ID
    if (!userId) throw new Error("You must be logged in to view appointments");

    // 根据clerkId查找用户
    const user = await prisma.user.findUnique({
      where: { clerkId: userId }
    });
    if (!user) throw new Error("User not found. Please ensure your account is properly set up.");

    const appointments = await prisma.appointment.findMany({
      where: { userId: user.id },
      include: {
        user: { select: { firstName: true, lastName: true, email: true } },
        doctor: { select: { name: true, imageUrl: true } }
      },
      orderBy: [{ date: "asc" }, { time: "asc" }]
    });

    return appointments.map(transformAppointment);
  } catch (error) {
    console.error("Error fetching user appointments:", error);
    throw new Error("Failed to fetch user appointments");
  }
}
```

**认证流程：**
```
auth() → 获取Clerk userId → 查找User记录 → 查询Appointments
```

---

#### Function 3: `getUserAppointmentStats()`

**用途 | Purpose:** 获取用户预约统计（总数、已完成数）

**代码分析：**
```typescript
// 位置：src/lib/actions/appointments.ts:67-97
export async function getUserAppointmentStats() {
  try {
    const { userId } = await auth();
    if (!userId) throw new Error("You must be authenticated");

    const user = await prisma.user.findUnique({
      where: { clerkId: userId }
    });

    if (!user) throw new Error("User not found");

    // 并行查询（性能优化）
    const [totalCount, completedCount] = await Promise.all([
      prisma.appointment.count({
        where: { userId: user.id }
      }),
      prisma.appointment.count({
        where: {
          userId: user.id,
          status: "COMPLETED"
        }
      })
    ]);

    return {
      totalAppointments: totalCount,
      completedAppointments: completedCount
    };
  } catch (error) {
    console.error("Error fetching user appointment stats:", error);
    return { totalAppointments: 0, completedAppointments: 0 };
  }
}
```

**性能优化：**
- 使用 `Promise.all()` 并行执行两个查询

---

#### Function 4: `getBookedTimeSlots(doctorId, date)`

**用途 | Purpose:** 获取医生某日已预约的时间段

**代码分析：**
```typescript
// 位置：src/lib/actions/appointments.ts:99-117
export async function getBookedTimeSlots(doctorId: string, date: string) {
  try {
    const appointments = await prisma.appointment.findMany({
      where: {
        doctorId,
        date: new Date(date),
        status: {
          in: ["CONFIRMED", "COMPLETED"]  // 已确认和已完成都算占用
        }
      },
      select: { time: true }
    });

    return appointments.map((appointment) => appointment.time);
  } catch (error) {
    console.error("Error fetching booked time slots:", error);
    return [];  // 失败时返回空数组（不阻塞UI）
    }
}
```

**返回示例：**
```typescript
["09:00", "09:30", "14:00", "15:30"]
```

---

#### Function 5: `bookAppointment(input)`

**用途 | Purpose:** 创建新预约

**输入参数：**
```typescript
interface BookAppointmentInput {
  doctorId: string;
  date: string;
  time: string;
  reason?: string;
}
```

**代码分析：**
```typescript
// 位置：src/lib/actions/appointments.ts:126-164
export async function bookAppointment(input: BookAppointmentInput) {
  try {
    const { userId } = await auth();
    if (!userId) throw new Error("You must be logged in to book an appointment");

    if (!input.doctorId || !input.date || !input.time) {
      throw new Error("Doctor, date, and time are required");
    }

    const user = await prisma.user.findUnique({
      where: { clerkId: userId }
    });
    if (!user) throw new Error("User not found. Please ensure your account is properly set up.");

    const appointment = await prisma.appointment.create({
      data: {
        userId: user.id,
        doctorId: input.doctorId,
        date: new Date(input.date),
        time: input.time,
        reason: input.reason || "General consultation",  // 默认值
        status: "CONFIRMED"
      },
      include: {
        user: {
          select: {
            firstName: true,
            lastName: true,
            email: true
          }
        },
        doctor: { select: { name: true, imageUrl: true } }
      }
    });

    return transformAppointment(appointment);
  } catch (error) {
    console.error("Error booking appointment:", error);
    throw new Error("Failed to book appointment. Please try again later.");
  }
}
```

**调用流程：**
```
1. 验证用户登录状态
2. 验证必填字段
3. 查找用户记录
4. 创建预约记录
5. 返回格式化数据（含用户和医生信息）
```

---

#### Function 6: `updateAppointmentStatus(input)`

**用途 | Purpose:** 更新预约状态（管理员）

**输入参数：**
```typescript
{
  id: string;
  status: "CONFIRMED" | "COMPLETED";
}
```

**代码分析：**
```typescript
// 位置：src/lib/actions/appointments.ts:166-178
export async function updateAppointmentStatus(input: { id: string; status: AppointmentStatus }) {
  try {
    const appointment = await prisma.appointment.update({
      where: { id: input.id },
      data: { status: input.status }
    });

    return appointment;
  } catch (error) {
    console.error("Error updating appointment:", error);
    throw new Error("Failed to update appointment");
  }
}
```

---

## 🌐 API路由分析 | API Routes Analysis

### API Route: POST `/api/send-appointment-email`

**文件位置 | Location:** `src/app/api/send-appointment-email/route.ts`

**用途 | Purpose:** 发送预约确认邮件

**为什么使用API路由而非Server Action：**
- Resend邮件发送需要异步处理
- 可能从客户端直接调用（如预约确认后）
- 需要返回详细的HTTP状态码

**请求参数：**
```typescript
{
  userEmail: string;           // 收件人邮箱
  doctorName: string;          // 医生姓名
  appointmentDate: string;     // 预约日期
  appointmentTime: string;     // 预约时间
  appointmentType: string;     // 预约类型
  duration: string;            // 持续时长
  price: string;               // 价格
}
```

**代码分析：**
```typescript
// 位置：src/app/api/send-appointment-email/route.ts:5-53
export async function POST(request: Request) {
  try {
    const body = await request.json();

    const {
      userEmail,
      doctorName,
      appointmentDate,
      appointmentTime,
      appointmentType,
      duration,
      price
    } = body;

    // 验证必填字段
    if (!userEmail || !doctorName || !appointmentDate || !appointmentTime) {
      return NextResponse.json(
        { error: "Missing required fields" },
        { status: 400 }
      );
    }

    // 发送邮件
    const { data, error } = await resend.emails.send({
      from: "DentWise <no-reply@resend.dev>",  // ⚠️ 测试邮箱
      to: [userEmail],
      subject: "Appointment Confirmation - DentWise",
      react: AppointmentConfirmationEmail({  // React组件作为邮件模板
        doctorName,
        appointmentDate,
        appointmentTime,
        appointmentType,
        duration,
        price
      })
    });

    if (error) {
      console.error("Resend error:", error);
      return NextResponse.json(
        { error: "Failed to send email" },
        { status: 500 }
      );
    }

    return NextResponse.json(
      { message: "Email sent successfully", emailId: data?.id },
      { status: 200 }
    );
  } catch (error) {
    console.error("Email sending error:", error);
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}
```

**响应示例：**

**成功：**
```json
{
  "message": "Email sent successfully",
  "emailId": "re_xxx..."
}
```

**失败：**
```json
{
  "error": "Missing required fields"
}
```

**调用示例：**
```typescript
// 从客户端调用
const response = await fetch("/api/send-appointment-email", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    userEmail: "patient@example.com",
    doctorName: "Dr. Smith",
    appointmentDate: "2025-11-20",
    appointmentTime: "14:30",
    appointmentType: "Regular Checkup",
    duration: "30 min",
    price: "$120"
  })
});

const result = await response.json();
```

---

## 🔐 认证系统 | Authentication System

### Clerk集成

**配置文件 | Configuration:**
- 公钥：`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
- 私钥：`CLERK_SECRET_KEY`

**使用方式：**

#### 1. 获取当前用户（服务端）

```typescript
import { currentUser } from "@clerk/nextjs/server"

const user = await currentUser()
// 返回：{ id, firstName, lastName, emailAddresses, phoneNumbers, ... }
```

#### 2. 获取认证状态（服务端）

```typescript
import { auth } from "@clerk/nextjs/server"

const { userId } = await auth()
if (!userId) {
  throw new Error("Unauthorized")
}
```

#### 3. 保护页面（服务端组件）

```typescript
import { auth } from "@clerk/nextjs/server"
import { redirect } from "next/navigation"

export default async function ProtectedPage() {
  const { userId } = await auth()
  if (!userId) redirect("/sign-in")

  // 受保护的内容
}
```

### 认证流程图

```
用户访问受保护页面
    ↓
检查Clerk Session
    ↓
┌───────────────┐
│ 已登录？      │
└───────┬───────┘
        │
   ┌────┴────┐
   │         │
  是         否
   │         │
   │         └──→ 重定向到 /sign-in
   │
   ├──→ 调用 syncUser()
   │        ↓
   │    查询数据库
   │        ↓
   │    ┌──────────┐
   │    │用户存在？│
   │    └────┬─────┘
   │         │
   │    ┌────┴────┐
   │    │         │
   │   是         否
   │    │         │
   │    │         └──→ 创建User记录
   │    │
   │    ↓
   └──→ 返回用户数据
        ↓
    渲染页面内容
```

---

## 🔌 外部服务集成 | External Service Integration

### 1. Resend（邮件服务）

**配置文件 | Location:** `src/lib/resend.ts`

```typescript
import { Resend } from "resend"

const resend = new Resend(process.env.RESEND_API_KEY)
export default resend
```

**使用场景：**
- 预约确认邮件
- 预约提醒邮件（未实现）
- 账单邮件（未实现）

**发送邮件示例：**
```typescript
import resend from "@/lib/resend"
import AppointmentConfirmationEmail from "@/components/emails/AppointmentConfirmationEmail"

await resend.emails.send({
  from: "DentWise <no-reply@resend.dev>",
  to: ["user@example.com"],
  subject: "Appointment Confirmation",
  react: AppointmentConfirmationEmail({ /* props */ })
})
```

**邮件模板位置：**
- `src/components/emails/AppointmentConfirmationEmail.tsx`（使用React Email）

---

### 2. Vapi AI（语音助手）

**配置文件 | Location:** `src/lib/vapi.ts`

```typescript
import Vapi from "@vapi-ai/web"

export const vapi = new Vapi(process.env.NEXT_PUBLIC_VAPI_API_KEY as string)
```

**系统提示词 | Location:** `src/lib/vapi-prompt.ts`

**助手身份：** Riley，牙科AI助手

**核心能力：**
1. 提供牙科建议
2. 解释治疗选项
3. 报价服务费用
4. 紧急情况指导

**价格信息：**
```
- Regular Checkup:     $120 (30-45分钟)
- Teeth Cleaning:      $90  (45-60分钟)
- Emergency Visit:     $150 (紧急处理)
- Dental Consultation: $60  (30分钟)
```

**重要限制：**
- ❌ 不能预约（引导用户使用平台预约系统）
- ❌ 不能处理支付
- ✅ 只提供咨询和建议

**使用示例（客户端）：**
```typescript
import { vapi } from "@/lib/vapi"

// 启动语音通话
vapi.start({
  assistantId: process.env.NEXT_PUBLIC_VAPI_ASSISTANT_ID
})

// 停止通话
vapi.stop()
```

---

### 3. PostgreSQL + Prisma

**配置文件 | Location:** `src/lib/prisma.ts`

**单例模式（防止开发环境连接泄漏）：**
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

**连接配置：**
- 环境变量：`DATABASE_URL`
- 格式：`postgresql://user:password@host:port/database`

---

## 🛡️ 中间件分析 | Middleware Analysis

### Clerk默认中间件

**发现 | Finding:** 项目中没有显式的 `middleware.ts` 文件

**Clerk自动保护：**
Clerk默认会保护以下路由（如果配置了）：
- `/dashboard`
- `/admin`
- `/appointments`
- `/pro`
- `/voice`

**如何工作：**
1. Clerk检查请求的Session Cookie
2. 如果未登录，重定向到 `/sign-in`
3. 如果已登录，继续处理请求

**自定义中间件（可选）：**
```typescript
// middleware.ts（未在项目中找到，但可以添加）
import { authMiddleware } from "@clerk/nextjs/server"

export default authMiddleware({
  publicRoutes: ["/", "/api/(.*)"],  // 公开路由
})

export const config = {
  matcher: ['/((?!.+\\.[\\w]+$|_next).*)', '/', '/(api|trpc)(.*)'],
}
```

---

## 🔄 数据流示例 | Data Flow Examples

### 示例1：用户预约流程

```
1. 用户访问 /appointments 页面
   ↓
2. Page组件调用 getAvailableDoctors()（Server Action）
   ↓
3. Prisma查询在职医生
   ↓
4. 返回医生列表到前端
   ↓
5. 用户选择医生、日期、时间
   ↓
6. 调用 getBookedTimeSlots(doctorId, date)（Server Action）
   ↓
7. Prisma查询已预约时间段
   ↓
8. 前端标记不可用时间
   ↓
9. 用户提交表单
   ↓
10. 调用 bookAppointment(input)（Server Action）
    ↓
11. Prisma创建Appointment记录
    ↓
12. 调用 POST /api/send-appointment-email（API Route）
    ↓
13. Resend发送确认邮件
    ↓
14. 返回成功响应
    ↓
15. 前端显示确认页面
```

**涉及的文件：**
```
src/app/appointments/page.tsx           # 前端页面
src/lib/actions/doctors.ts              # 获取医生
src/lib/actions/appointments.ts         # 预约操作
src/app/api/send-appointment-email/route.ts  # 发送邮件
src/lib/resend.ts                       # 邮件服务
```

---

### 示例2：管理员查看统计

```
1. 管理员访问 /admin 页面
   ↓
2. 检查用户邮箱是否为 ADMIN_EMAIL
   ↓
3. 并行调用：
   ├─ getAppointments()（Server Action）
   ├─ getDoctors()（Server Action）
   └─ [其他统计查询]
   ↓
4. Prisma并行查询数据库
   ↓
5. 返回数据到前端
   ↓
6. React组件渲染表格和图表
   ↓
7. 管理员点击"完成"按钮
   ↓
8. 调用 updateAppointmentStatus({ id, status: "COMPLETED" })
   ↓
9. Prisma更新Appointment记录
   ↓
10. TanStack Query自动重新获取数据
    ↓
11. UI实时更新
```

---

## ⚡ 性能优化技巧 | Performance Optimization

### 1. 并行查询

```typescript
// ❌ 串行查询（慢）
const total = await prisma.appointment.count({ where: { userId } })
const completed = await prisma.appointment.count({ where: { userId, status: "COMPLETED" } })

// ✅ 并行查询（快）
const [total, completed] = await Promise.all([
  prisma.appointment.count({ where: { userId } }),
  prisma.appointment.count({ where: { userId, status: "COMPLETED" } })
])
```

**位置 | Location:** `src/lib/actions/appointments.ts:77-87`

---

### 2. 选择性字段查询

```typescript
// ❌ 查询所有字段
const user = await prisma.user.findUnique({ where: { id } })

// ✅ 只查询需要的字段
const user = await prisma.user.findUnique({
  where: { id },
  select: { firstName: true, lastName: true, email: true }
})
```

**位置 | Location:** `src/lib/actions/appointments.ts:22-28`

---

### 3. 缓存失效控制

```typescript
import { revalidatePath } from "next/cache"

// 更新数据后，重新验证缓存
await createDoctor(input)
revalidatePath("/admin")  // 清除 /admin 页面缓存
```

**位置 | Location:** `src/lib/actions/doctors.ts:47`

---

## 🚨 错误处理模式 | Error Handling Patterns

### 1. Prisma错误处理

```typescript
try {
  await prisma.doctor.create({ data })
} catch (error: any) {
  // 处理唯一性约束冲突
  if (error?.code === "P2002") {
    throw new Error("A doctor with this email already exists")
  }
  throw new Error("Failed to create doctor")
}
```

**位置 | Location:** `src/lib/actions/doctors.ts:50-59`

**常见Prisma错误码：**
- `P2002`：唯一性约束冲突
- `P2025`：记录未找到
- `P2003`：外键约束失败

---

### 2. 认证错误处理

```typescript
const { userId } = await auth()
if (!userId) {
  throw new Error("You must be logged in to book an appointment")
}
```

**位置 | Location:** `src/lib/actions/appointments.ts:128-129`

---

### 3. 优雅降级

```typescript
export async function getBookedTimeSlots(doctorId: string, date: string) {
  try {
    // ... 查询逻辑
  } catch (error) {
    console.error("Error fetching booked time slots:", error)
    return []  // 返回空数组，不阻塞UI
  }
}
```

**位置 | Location:** `src/lib/actions/appointments.ts:99-117`

---

## 📊 API端点完整列表 | Complete API Endpoints

### Server Actions（11个）

| 函数名 | 权限 | 用途 | 返回类型 |
|--------|------|------|----------|
| `syncUser()` | Public | 同步Clerk用户到数据库 | `User \| undefined` |
| `getDoctors()` | Admin | 获取所有医生（含统计） | `Doctor[]` |
| `createDoctor(input)` | Admin | 创建新医生 | `Doctor` |
| `updateDoctor(input)` | Admin | 更新医生信息 | `Doctor` |
| `getAvailableDoctors()` | Public | 获取在职医生 | `Doctor[]` |
| `getAppointments()` | Admin | 获取所有预约 | `Appointment[]` |
| `getUserAppointments()` | User | 获取当前用户预约 | `Appointment[]` |
| `getUserAppointmentStats()` | User | 获取用户预约统计 | `{ total, completed }` |
| `getBookedTimeSlots(doctorId, date)` | Public | 获取已预约时间段 | `string[]` |
| `bookAppointment(input)` | User | 创建新预约 | `Appointment` |
| `updateAppointmentStatus(input)` | Admin | 更新预约状态 | `Appointment` |

---

### API Routes（1个）

| 端点 | 方法 | 权限 | 用途 | 请求体 |
|------|------|------|------|--------|
| `/api/send-appointment-email` | POST | Public | 发送预约确认邮件 | `{ userEmail, doctorName, appointmentDate, appointmentTime, appointmentType, duration, price }` |

---

## 🔧 工具函数 | Utility Functions

**文件位置 | Location:** `src/lib/utils.ts`

### 1. `cn(...inputs)`

**用途：** 合并CSS类名（Tailwind）

```typescript
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

**使用示例：**
```typescript
cn("px-4 py-2", isActive && "bg-blue-500", className)
// 输出："px-4 py-2 bg-blue-500 custom-class"
```

---

### 2. `generateAvatar(name, gender)`

**用途：** 生成医生头像URL

```typescript
export function generateAvatar(name: string, gender: "MALE" | "FEMALE") {
  const username = name.replace(/\s+/g, "").toLowerCase()
  const base = "https://avatar.iran.liara.run/public"
  if (gender === "FEMALE") return `${base}/girl?username=${username}`
  return `${base}/boy?username=${username}`
}
```

**示例输出：**
```
generateAvatar("张医生", "MALE")
→ "https://avatar.iran.liara.run/public/boy?username=张医生"
```

---

### 3. `formatPhoneNumber(value)`

**用途：** 格式化美国电话号码

```typescript
export const formatPhoneNumber = (value: string) => {
  if (!value) return value
  const phoneNumber = value.replace(/[^\d]/g, "")
  const phoneNumberLength = phoneNumber.length

  if (phoneNumberLength < 4) return phoneNumber
  if (phoneNumberLength < 7) {
    return `(${phoneNumber.slice(0, 3)}) ${phoneNumber.slice(3)}`
  }
  return `(${phoneNumber.slice(0, 3)}) ${phoneNumber.slice(3, 6)}-${phoneNumber.slice(6, 10)}`
}
```

**示例：**
```
formatPhoneNumber("1234567890")
→ "(123) 456-7890"
```

---

### 4. `getNext5Days()`

**用途：** 获取未来5天的日期

```typescript
export const getNext5Days = () => {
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
```

**示例输出：**
```typescript
["2025-11-17", "2025-11-18", "2025-11-19", "2025-11-20", "2025-11-21"]
```

---

### 5. `getAvailableTimeSlots()`

**用途：** 获取可选时间段

```typescript
export const getAvailableTimeSlots = () => {
  return [
    "09:00", "09:30", "10:00", "10:30", "11:00", "11:30",
    "14:00", "14:30", "15:00", "15:30", "16:00", "16:30"
  ]
}
```

**营业时间：**
- 上午：09:00 - 12:00
- 下午：14:00 - 17:00
- 每次预约30分钟

---

### 6. `APPOINTMENT_TYPES`（常量）

**用途：** 预约类型配置

```typescript
export const APPOINTMENT_TYPES = [
  { id: "checkup", name: "Regular Checkup", duration: "60 min", price: "$120" },
  { id: "cleaning", name: "Teeth Cleaning", duration: "45 min", price: "$90" },
  { id: "consultation", name: "Consultation", duration: "30 min", price: "$75" },
  { id: "emergency", name: "Emergency Visit", duration: "30 min", price: "$150" }
]
```

---

## 📝 后端架构总结 | Backend Summary

### ✅ 优点 | Strengths

1. **Server Actions优先：** 减少客户端代码，提升性能
2. **类型安全：** TypeScript + Prisma全链路类型安全
3. **认证简单：** Clerk集成，无需自建
4. **错误处理完善：** 捕获Prisma错误码，提供友好提示
5. **性能优化：** 并行查询、选择性字段

### ⚠️ 改进建议 | Improvements

1. **添加权限检查：**
   - 管理员操作应验证 `ADMIN_EMAIL`
   - 用户操作应验证所有权

2. **事务处理：**
```typescript
// 预约+发送邮件应放在事务中
await prisma.$transaction(async (tx) => {
  const appointment = await tx.appointment.create({ data })
  await sendEmail(appointment)
})
```

3. **添加日志：**
```typescript
import { logger } from "@/lib/logger"

logger.info("Appointment created", { appointmentId, userId })
```

4. **速率限制：**
```typescript
// 使用 Upstash Rate Limit 或 Vercel Rate Limit
import { ratelimit } from "@/lib/ratelimit"

const { success } = await ratelimit.limit(userId)
if (!success) throw new Error("Too many requests")
```

5. **环境变量验证：**
```typescript
// 使用 Zod 验证环境变量
import { z } from "zod"

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  RESEND_API_KEY: z.string().min(1),
  // ...
})

envSchema.parse(process.env)
```

---

**✓ 已保存：** `analysis/02-backend-analysis.md`
**进度：** 3/10 (30%)
