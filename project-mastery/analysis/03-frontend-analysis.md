# DentWise 前端架构深度分析

## 1. 路由结构与页面架构

### 1.1 路由映射

```
/                          → Landing Page (未认证用户)
/dashboard                 → 用户仪表板 (受保护)
/appointments              → 预约管理页面 (受保护)
/admin                     → 管理员仪表板 (受保护 - 仅Admin)
/pro                       → Pro订阅页面 (受保护)
/voice                     → AI语音助手 (受保护 - Pro计划)
/api/send-appointment-email → 邮件API (内部API)
```

### 1.2 路由保护机制

**认证流程：**
- 使用 **Clerk** 作为认证提供商
- Middleware: `/src/middleware.ts:1-13` - 使用 `clerkMiddleware()` 拦截所有请求
- 路由级保护：
  - Landing 页面：若用户已登录，重定向到 `/dashboard`
  - Admin 页面：验证用户是否为管理员（通过 `ADMIN_EMAIL` 环保变量）
  - Voice 页面：检查用户订阅计划 `has({ plan: "ai_basic" | "ai_pro" })`

### 1.3 动态路由

- **无动态路由段**：应用使用静态路由结构
- 动态数据通过 **Server Actions** 和 **TanStack Query** 获取

---

## 2. 页面组件详细分析

### 2.1 登陆页 `/` (Landing)
**文件：** `/src/app/page.tsx:1-32`

```
├── Header                  - 导航栏组件
├── Hero                    - 英雄部分
├── HowItWorks             - 功能介绍
├── WhatToAsk              - AI能力展示
├── PricingSection         - 定价表
├── CTA                    - 行动号召
└── Footer                 - 页脚
```

**核心功能：**
- 用户同步：`syncUser()` Action - 自动创建数据库用户记录
- 认证检查：已登录用户自动重定向到 `/dashboard`
- 服务器端获取用户信息：`currentUser()` from Clerk

**关键代码片段：**
```typescript
// /src/app/page.tsx:8-16
const user = await currentUser();
await syncUser();  // 同步Clerk用户到数据库
if (user) redirect("/dashboard");
```

### 2.2 仪表板页 `/dashboard`
**文件：** `/src/app/dashboard/page.tsx:1-20`

**组件树：**
```
DashboardPage
├── Navbar                      - 导航栏
├── WelcomeSection             - 欢迎信息 (SSR)
│   └── currentUser() 获取用户信息
├── MainActions                - 主操作卡片
│   ├── AI Voice Assistant 链接
│   └── Book Appointment 链接
└── ActivityOverview           - 活动概览
    ├── DentalHealthOverview   - 牙齿健康统计 (SSR)
    │   └── getUserAppointmentStats() 
    └── NextAppointment        - 下一个约会 (SSR)
        └── getUserAppointments()
```

**数据流：**
- DentalHealthOverview：调用 `getUserAppointmentStats()` Action
  - 返回：`{ totalAppointments, completedAppointments }`
  - 执行并行查询优化
  
- NextAppointment：调用 `getUserAppointments()` Action
  - 过滤条件：CONFIRMED 状态 + 未来日期
  - 排序：按日期和时间升序

### 2.3 预约页 `/appointments`
**文件：** `/src/app/appointments/page.tsx:1-191`

**页面状态机：**
```
Step 1: DoctorSelectionStep
  ↓ onContinue()
Step 2: TimeSelectionStep
  ↓ onContinue()
Step 3: BookingConfirmationStep
  ↓ onConfirm()
Success: AppointmentConfirmationModal
```

**核心状态 (Line 17-23)：**
```typescript
const [selectedDentistId, setSelectedDentistId] = useState<string | null>(null);
const [selectedDate, setSelectedDate] = useState("");
const [selectedTime, setSelectedTime] = useState("");
const [selectedType, setSelectedType] = useState("");
const [currentStep, setCurrentStep] = useState(1);
const [bookedAppointment, setBookedAppointment] = useState<any>(null);
```

**预约流程 (3步)：**

**Step 1 - DoctorSelectionStep (Line 107-113)**
- 使用 Hook：`useAvailableDoctors()`
- 显示可用医生列表
- 选择医生后允许继续

**Step 2 - TimeSelectionStep (Line 115-127)**
- 输入：`selectedDentistId`, `selectedDate`, `selectedTime`, `selectedType`
- 预约类型选择：来自 `APPOINTMENT_TYPES` 常量
- 日期选择：使用 `getNext5Days()` 获取未来5天
- 时间选择：使用 `getAvailableTimeSlots()` 获取时间槽
- 已预约槽位：通过 `useBookedTimeSlots()` Hook 查询
- 已预约的时间段被禁用

**Step 3 - BookingConfirmationStep (Line 129-140)**
- 显示完整预约摘要
- 医生信息通过 `DoctorInfo` 组件加载
- 修改或确认选项

**预约提交流程 (Line 37-92)：**
```typescript
bookAppointmentMutation.mutate(
  {
    doctorId, date, time, reason
  },
  {
    onSuccess: async (appointment) => {
      // 1. 显示预约详情
      setBookedAppointment(appointment);
      
      // 2. 发送确认邮件
      await fetch("/api/send-appointment-email", {
        method: "POST",
        body: JSON.stringify({
          userEmail, doctorName, appointmentDate, ...
        })
      });
      
      // 3. 显示成功模态框
      setShowConfirmationModal(true);
      
      // 4. 重置表单
      setCurrentStep(1);
    }
  }
);
```

**已预约显示 (Line 157-186)：**
- 查询用户现有预约
- 网格展示 (md:2列, lg:3列)
- 显示医生信息、日期、时间

### 2.4 管理员页 `/admin`
**文件：** `/src/app/admin/page.tsx:1-20`

**服务器端保护（权限检查）：**
```typescript
// 行 6-15
const user = await currentUser();
if (!user) redirect("/");

const adminEmail = process.env.ADMIN_EMAIL;
const userEmail = user.emailAddresses[0]?.emailAddress;
if (!adminEmail || userEmail !== adminEmail) redirect("/dashboard");
```

**客户端组件：** `AdminDashboardClient.tsx`

**组件树：**
```
AdminDashboardClient (Client Component)
├── Navbar
├── AdminStats (4个统计卡片)
│   ├── Total Doctors
│   ├── Active Doctors
│   ├── Total Appointments
│   └── Completed Appointments
├── DoctorsManagement
│   ├── 医生列表
│   ├── AddDoctorDialog
│   └── EditDoctorDialog
└── RecentAppointments
```

**数据获取 (Line 12-15)：**
```typescript
const { data: doctors = [] } = useGetDoctors();
const { data: appointments = [] } = useGetAppointments();

// 计算统计数据 (Line 18-23)
const stats = {
  totalDoctors: doctors.length,
  activeDoctors: doctors.filter(doc => doc.isActive).length,
  totalAppointments: appointments.length,
  completedAppointments: appointments.filter(app => app.status === "COMPLETED").length
};
```

### 2.5 Pro订阅页 `/pro`
**文件：** `/src/app/pro/page.tsx:1-59`

**功能：**
- 使用 Clerk 的内置 `PricingTable` 组件
- 展示订阅计划选项
- 集成 Clerk 订阅管理

**保护：**
- 未认证用户重定向到首页

### 2.6 语音助手页 `/voice`
**文件：** `/src/app/voice/page.tsx:1-29`

**访问控制：**
```typescript
const { has } = await auth();
const hasProPlan = has({ plan: "ai_basic" }) || has({ plan: "ai_pro" });
if (!hasProPlan) return <ProPlanRequired />;
```

**组件树：**
```
VoicePage
├── Navbar
├── WelcomeSection
├── FeatureCards
└── VapiWidget (VAPI AI集成)
```

---

## 3. 组件层次分析

### 3.1 组件分类

**总数：79个组件文件**

#### A. 页面级组件 (6个)
- `/` - Landing
- `/dashboard` - Dashboard
- `/appointments` - Appointments  
- `/admin` - Admin
- `/pro` - Pro
- `/voice` - Voice

#### B. 功能组件 (7个功能模块)

**1. Landing页面组件 (7个)**
```
landing/
├── Header.tsx           - 顶部导航
├── Hero.tsx            - 英雄部分
├── HowItWorks.tsx      - 功能展示
├── WhatToAsk.tsx       - Q&A部分
├── PricingSection.tsx  - 定价表
├── CTA.tsx             - 行动号召
└── Footer.tsx          - 页脚
```

**2. 仪表板组件 (6个)**
```
dashboard/
├── WelcomeSection.tsx      - 欢迎信息
├── MainActions.tsx         - 主操作卡片 (Voice + Appointments)
├── ActivityOverview.tsx    - 活动概览容器
├── DentalHealthOverview.tsx - 牙齿健康统计 (SSR)
├── NextAppointment.tsx     - 下一个约会 (SSR)
└── NoNextAppointments.tsx  - 无约会提示
```

**3. 预约组件 (8个)**
```
appointments/
├── DoctorSelectionStep.tsx        - 步骤1: 医生选择
├── TimeSelectionStep.tsx          - 步骤2: 时间选择
├── BookingConfirmationStep.tsx    - 步骤3: 确认预约
├── ProgressSteps.tsx              - 进度指示器
├── DoctorInfo.tsx                 - 医生信息卡片
├── DoctorCardsLoading.tsx         - 加载骨架
├── AppointmentConfirmationModal.tsx - 确认模态框
└── ProgressSteps.tsx
```

**4. 管理员组件 (6个)**
```
admin/
├── AdminStats.tsx           - 统计卡片
├── DoctorsManagement.tsx    - 医生管理容器
├── AddDoctorDialog.tsx      - 添加医生对话框
├── EditDoctorDialog.tsx     - 编辑医生对话框
├── RecentAppointments.tsx   - 最近预约列表
```

**5. 语音组件 (4个)**
```
voice/
├── VapiWidget.tsx           - VAPI集成组件
├── WelcomeSection.tsx       - 欢迎部分
├── FeatureCards.tsx         - 功能卡片
└── ProPlanRequired.tsx      - Pro计划提示
```

**6. UI库组件 (39个)**
```
ui/
├── accordion.tsx, alert.tsx, alert-dialog.tsx
├── avatar.tsx, badge.tsx, button.tsx
├── card.tsx, checkbox.tsx, dialog.tsx
├── form.tsx, input.tsx, label.tsx
├── ... (total 39 UI components - Shadcn/ui)
```

**7. 核心组件 (3个)**
```
├── Navbar.tsx           - 主导航栏
├── UserSync.tsx         - 用户同步组件
└── providers/
    └── TanStackProvider.tsx - 查询客户端提供者
```

#### C. 邮件组件 (1个)
```
emails/
└── AppointmentConfirmationEmail.tsx - 预约确认邮件模板
```

### 3.2 组件通信与数据流

**数据流向图：**
```
Server Components (SSR)
├── currentUser() ─→ WelcomeSection
├── getUserAppointmentStats() ─→ DentalHealthOverview
├── getUserAppointments() ─→ NextAppointment
└── currentUser() ─→ Navbar

Client Components (CSR + TanStack Query)
├── useAvailableDoctors() ─→ DoctorSelectionStep
├── useBookedTimeSlots() ─→ TimeSelectionStep
├── useBookAppointment() ─→ BookingConfirmationStep
├── useGetDoctors() ─→ DoctorsManagement
├── useGetAppointments() ─→ AdminDashboardClient
└── useGetDoctors() ─→ DoctorsManagement

External Services
├── Clerk → UserButton, useUser()
├── Resend → Email API
└── VAPI → VapiWidget
```

---

## 4. 状态管理与数据流

### 4.1 TanStack Query 配置

**文件：** `/src/components/providers/TanStackProvider.tsx:1-43`

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,  // 60秒内不重新获取
    },
  },
});
```

**特点：**
- 服务器/浏览器分离的QueryClient实例
- 防止SSR中重复创建客户端

### 4.2 Query Keys 管理

```
[Key]                      [用途]
────────────────────────────────────
"getDoctors"              → 所有医生列表 (Admin)
"getAvailableDoctors"     → 可用医生 (预约)
"getUserAppointments"     → 用户预约
"getAppointments"         → 所有预约 (Admin)
"getBookedTimeSlots"      → 已预约时间槽
```

### 4.3 Server Actions 集成

**架构模式：**
```
Server Actions (Backend)
├── /lib/actions/appointments.ts
│   ├── getAppointments()           - 获取所有预约
│   ├── getUserAppointments()       - 获取用户预约
│   ├── getBookedTimeSlots()        - 获取已预约时间
│   ├── bookAppointment()           - 创建预约
│   └── updateAppointmentStatus()   - 更新预约状态
│
├── /lib/actions/doctors.ts
│   ├── getDoctors()                - 获取所有医生
│   ├── getAvailableDoctors()       - 获取可用医生
│   ├── createDoctor()              - 创建医生
│   └── updateDoctor()              - 更新医生
│
└── /lib/actions/users.ts
    └── syncUser()                   - 同步Clerk用户
```

**Server Actions 权限检查：**
```typescript
// 示例：getUserAppointments (Line 41-65)
export async function getUserAppointments() {
  const { userId } = await auth();
  if (!userId) throw new Error("Must be logged in");
  
  const user = await prisma.user.findUnique({ 
    where: { clerkId: userId } 
  });
  if (!user) throw new Error("User not found");
  
  return appointments;
}
```

### 4.4 页面级状态管理

**预约页状态 (Appointments)：**
- 使用 `useState` 管理本地状态
- 步骤流程：1 → 2 → 3
- 表单数据：`selectedDentistId`, `selectedDate`, `selectedTime`, `selectedType`

**Admin页状态：**
- 使用 TanStack Query 获取医生和预约
- 本地对话框状态：`isAddDialogOpen`, `isEditDialogOpen`, `selectedDoctor`

**Voice页状态：**
- 通话状态：`callActive`, `connecting`, `isSpeaking`
- 消息历史：`messages[]`

---

## 5. 自定义Hooks 分析

### 5.1 预约相关Hooks

**文件：** `/src/hooks/use-appointment.ts:1-61`

#### useGetAppointments()
```typescript
// Line 12-19
const result = useQuery({
  queryKey: ["getAppointments"],
  queryFn: getAppointments,
});
```
- 用途：Admin获取所有预约
- 缓存键：`["getAppointments"]`

#### useBookedTimeSlots(doctorId, date)
```typescript
// Line 21-27
const result = useQuery({
  queryKey: ["getBookedTimeSlots"],
  queryFn: () => getBookedTimeSlots(doctorId!, date),
  enabled: !!doctorId && !!date,
});
```
- 用途：获取某医生某日期已预约的时间槽
- 条件执行：仅当 `doctorId` 和 `date` 都存在时执行
- 防止未定义参数的查询

#### useBookAppointment()
```typescript
// Line 29-39
return useMutation({
  mutationFn: bookAppointment,
  onSuccess: () => {
    queryClient.invalidateQueries({ 
      queryKey: ["getUserAppointments"] 
    });
  },
  onError: (error) => console.error("Failed to book:", error),
});
```
- 用途：创建新预约
- 副作用：成功后重新验证 `getUserAppointments` 查询
- 错误处理：记录错误信息

#### useUserAppointments()
```typescript
// Line 42-49
const result = useQuery({
  queryKey: ["getUserAppointments"],
  queryFn: getUserAppointments,
});
```
- 用途：获取当前用户的预约
- 在预约页和仪表板使用

#### useUpdateAppointmentStatus()
```typescript
// Line 51-61
return useMutation({
  mutationFn: updateAppointmentStatus,
  onSuccess: () => {
    queryClient.invalidateQueries({ 
      queryKey: ["getAppointments"] 
    });
  },
});
```
- 用途：更新预约状态
- 副作用：重新验证所有预约和可用医生列表

### 5.2 医生相关Hooks

**文件：** `/src/hooks/use-doctors.ts:1-52`

#### useGetDoctors()
```typescript
// Line 6-13
const result = useQuery({
  queryKey: ["getDoctors"],
  queryFn: getDoctors,
});
```
- 用途：获取所有医生（包括非活跃）
- 使用场景：Admin管理界面

#### useAvailableDoctors()
```typescript
// Line 44-51
const result = useQuery({
  queryKey: ["getAvailableDoctors"],
  queryFn: getAvailableDoctors,
});
```
- 用途：获取可用（活跃）医生
- 使用场景：预约步骤1 (医生选择)

#### useCreateDoctor()
```typescript
// Line 15-28
return useMutation({
  mutationFn: createDoctor,
  onSuccess: () => {
    queryClient.invalidateQueries({ 
      queryKey: ["getDoctors"] 
    });
  },
});
```
- 用途：创建新医生
- 副作用：重新验证医生列表

#### useUpdateDoctor()
```typescript
// Line 30-41
return useMutation({
  mutationFn: updateDoctor,
  onSuccess: () => {
    queryClient.invalidateQueries({ 
      queryKey: ["getDoctors"] 
    });
    queryClient.invalidateQueries({ 
      queryKey: ["getAvailableDoctors"] 
    });
  },
});
```
- 用途：更新医生信息
- 副作用：重新验证两个查询列表

### 5.3 移动设备检测Hook

**文件：** `/src/hooks/use-mobile.ts:1-20`

```typescript
const MOBILE_BREAKPOINT = 768;

export function useIsMobile() {
  const [isMobile, setIsMobile] = useState<boolean | undefined>(undefined);
  
  useEffect(() => {
    const mql = window.matchMedia(`(max-width: ${MOBILE_BREAKPOINT - 1}px)`);
    const onChange = () => {
      setIsMobile(window.innerWidth < MOBILE_BREAKPOINT);
    };
    mql.addEventListener("change", onChange);
    setIsMobile(window.innerWidth < MOBILE_BREAKPOINT);
    return () => mql.removeEventListener("change", onChange);
  }, []);
  
  return !!isMobile;
}
```
- 用途：响应式设计中检测移动设备
- 实现：监听媒体查询变化

---

## 6. 关键交互流程详解

### 6.1 用户认证流程

```
User -> Landing Page
  ↓
  [未登录] → Clerk SignUp Modal
  ↓
  User logs in
  ↓
  Clerk → currentUser() 获取用户信息
  ↓
  syncUser() Server Action (Page.tsx:16)
    ├── 检查 Clerk 用户是否在数据库中
    ├── 如果不存在，创建新用户记录
    └── 映射字段：firstName, lastName, email, phone
  ↓
  redirect("/dashboard")
  ↓
  Dashboard Page
```

**关键文件引用：**
- Sync逻辑：`/src/lib/actions/users.ts:6-28`
- 页面重定向：`/src/app/page.tsx:12-19`

### 6.2 预约流程（3步骤）

```
┌─────────────────────────────────────────────┐
│     AppointmentsPage 初始化                  │
│  - 7个 useState 初始化                       │
│  - useBookAppointment() 和 useUserAppointments() │
└────────────┬────────────────────────────────┘
             │
             ↓ currentStep = 1
   ┌────────────────────────────────────────────┐
   │  STEP 1: DoctorSelectionStep               │
   ├────────────────────────────────────────────┤
   │  Hooks Used:                               │
   │  • useAvailableDoctors()                   │
   │                                            │
   │  Actions:                                  │
   │  • handleSelectDentist() - 存储选择        │
   │  • onContinue() - 进入步骤2                │
   │                                            │
   │  Data Flow:                                │
   │  Action: getAvailableDoctors()             │
   │    ↓                                       │
   │  Query: { isActive: true }                 │
   │    ↓                                       │
   │  返回：Doctor[]，显示在网格中               │
   └────────────┬─────────────────────────────┘
                │
                ↓ currentStep = 2
   ┌────────────────────────────────────────────┐
   │  STEP 2: TimeSelectionStep                │
   ├────────────────────────────────────────────┤
   │  Hooks Used:                               │
   │  • useBookedTimeSlots(doctorId, date)     │
   │                                            │
   │  Inputs:                                   │
   │  • appointmentType 选择                    │
   │  • date 选择 (getNext5Days())              │
   │  • time 选择 (getAvailableTimeSlots())    │
   │                                            │
   │  Logic:                                    │
   │  const bookedSlots = useBookedTimeSlots()  │
   │  const available = timeSlots.filter(       │
   │    t => !bookedSlots.includes(t)           │
   │  )                                         │
   │                                            │
   │  Actions:                                  │
   │  • onTypeChange() - 选择预约类型           │
   │  • onDateChange() - 选择日期并重置时间    │
   │  • onTimeChange() - 选择时间              │
   │  • onContinue() - 进入步骤3                │
   │                                            │
   │  Data Flow:                                │
   │  Action: getBookedTimeSlots(doctorId, date)
   │    ↓                                       │
   │  Query: { doctorId, date, status: CONFIRMED/COMPLETED }
   │    ↓                                       │
   │  返回：预约的时间数组 → 在UI中禁用        │
   └────────────┬─────────────────────────────┘
                │
                ↓ currentStep = 3
   ┌────────────────────────────────────────────┐
   │  STEP 3: BookingConfirmationStep           │
   ├────────────────────────────────────────────┤
   │  Hooks Used:                               │
   │  • 无（仅显示摘要）                       │
   │                                            │
   │  Display:                                  │
   │  • 医生信息 (DoctorInfo)                  │
   │  • 预约类型详情                            │
   │  • 日期和时间                              │
   │  • 成本信息                                │
   │                                            │
   │  Actions:                                  │
   │  • onModify() - 回到步骤2修改             │
   │  • onConfirm() → handleBookAppointment() │
   └────────────┬─────────────────────────────┘
                │
                ↓ handleBookAppointment()
   ┌────────────────────────────────────────────┐
   │  预约提交与确认                            │
   ├────────────────────────────────────────────┤
   │  bookAppointmentMutation.mutate({          │
   │    doctorId, date, time, reason            │
   │  })                                        │
   │                                            │
   │  onSuccess:                                │
   │  1. 存储 bookedAppointment 对象            │
   │  2. 调用邮件API:                          │
   │     fetch("/api/send-appointment-email", {
   │       userEmail, doctorName,               │
   │       appointmentDate, appointmentTime,    │
   │       appointmentType, duration, price     │
   │     })                                     │
   │  3. 显示 AppointmentConfirmationModal     │
   │  4. 重置所有表单状态                      │
   │  5. 重置 currentStep = 1                  │
   │                                            │
   │  onError:                                  │
   │  → toast.error("Failed to book...")        │
   │                                            │
   │  Server Action: bookAppointment()          │
   │  - 验证：userId 必须登录                  │
   │  - 验证：doctorId, date, time 必需        │
   │  - 创建：Appointment 记录                  │
   │  - 状态：CONFIRMED                        │
   │  - 返回：transformAppointment()            │
   │                                            │
   │  Query Invalidation:                       │
   │  → invalidateQueries("getUserAppointments")
   └────────────┬─────────────────────────────┘
                │
                ↓ Email Sending
   ┌────────────────────────────────────────────┐
   │  /api/send-appointment-email (Next.js API) │
   ├────────────────────────────────────────────┤
   │  Route: /src/app/api/send-appointment-email/route.ts
   │                                            │
   │  流程：                                    │
   │  1. 从请求体解析数据                      │
   │  2. 验证必需字段                          │
   │  3. 创建邮件：AppointmentConfirmationEmail│
   │  4. 使用 Resend API 发送邮件              │
   │  5. 返回成功/错误响应                     │
   │                                            │
   │  邮件模板：                                │
   │  /src/components/emails/AppointmentConfirmationEmail.tsx
   └────────────┬─────────────────────────────┘
                │
                ↓ UI Confirmation
   ┌────────────────────────────────────────────┐
   │  AppointmentConfirmationModal              │
   ├────────────────────────────────────────────┤
   │  显示：                                    │
   │  • 成功图标                                │
   │  • 邮件已发送提示                          │
   │  • 预约摘要                                │
   │  • 操作按钮：查看预约 / 关闭              │
   └────────────────────────────────────────────┘
```

**代码引用：**
- 预约页逻辑：`/src/app/appointments/page.tsx:15-92`
- Doctor选择：`/src/components/appointments/DoctorSelectionStep.tsx:20-96`
- 时间选择：`/src/components/appointments/TimeSelectionStep.tsx:19-144`
- 确认步骤：`/src/components/appointments/BookingConfirmationStep.tsx:18-100`
- 邮件API：`/src/app/api/send-appointment-email/route.ts:5-53`

### 6.3 管理员操作流程

```
Admin Dashboard
├─ DoctorsManagement
│  ├─ 医生列表显示
│  │  └─ useGetDoctors() → getAvailableDoctors()
│  │
│  ├─ Add Doctor Button → AddDoctorDialog
│  │  └─ useCreateDoctor().mutate()
│  │     └─ createDoctor() Server Action
│  │        ├─ 验证：name, email 必需
│  │        ├─ 生成：Avatar (generateAvatar)
│  │        ├─ 创建：Doctor 记录
│  │        └─ 缓存失效：invalidateQueries("getDoctors")
│  │
│  └─ Edit Button (per doctor) → EditDoctorDialog
│     └─ useUpdateDoctor().mutate()
│        └─ updateDoctor() Server Action
│           ├─ 验证：name, email
│           ├─ 检查：email 唯一性
│           ├─ 更新：Doctor 记录
│           └─ 缓存失效：
│              ├─ invalidateQueries("getDoctors")
│              └─ invalidateQueries("getAvailableDoctors")
│
├─ AdminStats
│  └─ 计算统计数据
│     ├─ totalDoctors: doctors.length
│     ├─ activeDoctors: doctors.filter(d => d.isActive).length
│     ├─ totalAppointments: appointments.length
│     └─ completedAppointments: appointments.filter(a => a.status === "COMPLETED").length
│
└─ RecentAppointments
   └─ useGetAppointments() → getAppointments()
      ├─ 获取：所有预约 (按 createdAt DESC)
      └─ 显示：最近预约列表
```

### 6.4 AI语音通话流程

```
VoicePage (受 Pro Plan 保护)
  ↓
VapiWidget 初始化
  ├─ State: callActive, connecting, isSpeaking, messages[]
  ├─ useUser() 获取用户信息
  └─ ref: messageContainerRef (消息自动滚动)

事件监听器设置 (VAPI SDK)
├─ call-start → setCallActive(true)
├─ call-end → setCallActive(false), setIsSpeaking(false)
├─ speech-start → setIsSpeaking(true)
├─ speech-end → setIsSpeaking(false)
├─ message → 处理转录信息
│   └─ 条件：type === "transcript" && transcriptType === "final"
│   └─ 添加到 messages[]
└─ error → 处理错误，重置状态

用户交互
  ↓
toggleCall()
  ├─ 如果通话活跃：vapi.stop()
  └─ 否则：
     ├─ setConnecting(true)
     ├─ clearMessages
     └─ vapi.start(NEXT_PUBLIC_VAPI_ASSISTANT_ID)

UI 显示
├─ AI Assistant Card
│  ├─ 语音波动画 (当 isSpeaking 时)
│  ├─ DentWise Logo
│  ├─ 状态标志 (Speaking / Listening / Call ended)
│  └─ 脉冲动画 (使用 animate-pulse)
│
├─ User Card
│  ├─ 用户头像
│  ├─ 用户名称
│  └─ Ready 状态
│
├─ Message Container (如果有消息)
│  └─ 显示转录对话
│     ├─ DentWise AI 消息
│     └─ User 消息
│
└─ Control Button
   ├─ 状态：Start Call → Connecting → Listening → Speaking
   ├─ 色彩：Primary (未开始) → Destructive (通话中) → Red (已结束)
   └─ 禁用：connecting || callEnded
```

**关键代码引用：**
- VAPI集成：`/src/components/voice/VapiWidget.tsx:1-282`
- 事件处理：Line 28-85 (事件监听器)
- 通话控制：Line 87-101 (toggleCall 函数)
- UI渲染：Line 105-279 (完整UI)

---

## 7. 数据验证与错误处理

### 7.1 Server Actions 验证

**预约创建验证 (`bookAppointment`)：**
```typescript
// /src/lib/actions/appointments.ts:126-163
if (!userId) throw new Error("You must be logged in");
if (!input.doctorId || !input.date || !input.time) {
  throw new Error("Doctor, date, and time are required");
}
const user = await prisma.user.findUnique();
if (!user) throw new Error("User not found");
```

**医生创建验证 (`createDoctor`)：**
```typescript
// /src/lib/actions/doctors.ts:36-59
if (!input.name || !input.email) throw new Error("Name and email required");
// 处理唯一约束违反
if (error?.code === "P2002") {
  throw new Error("A doctor with this email already exists");
}
```

### 7.2 客户端错误处理

**预约页面：**
```typescript
// /src/app/appointments/page.tsx:37-92
if (!selectedDentistId || !selectedDate || !selectedTime) {
  toast.error("Please fill in all required fields");
  return;
}

bookAppointmentMutation.mutate(
  { ... },
  {
    onError: (error) => toast.error(`Failed to book: ${error.message}`)
  }
);
```

### 7.3 条件查询执行

```typescript
// /src/hooks/use-appointment.ts:21-27
const result = useQuery({
  queryKey: ["getBookedTimeSlots"],
  queryFn: () => getBookedTimeSlots(doctorId!, date),
  enabled: !!doctorId && !!date,  // 防止未定义值查询
});
```

---

## 8. 性能优化策略

### 8.1 查询缓存

**TanStack Query 配置：**
```typescript
staleTime: 60 * 1000  // 60秒内使用缓存数据
```

**影响：**
- 避免重复请求
- 改善用户体验

### 8.2 查询失效策略

```typescript
// 精确失效
queryClient.invalidateQueries({ 
  queryKey: ["getUserAppointments"] 
});

// 或级别失效
queryClient.invalidateQueries({ 
  queryKey: ["getDoctors"] 
});
```

### 8.3 并行数据获取

```typescript
// /src/lib/actions/appointments.ts:67-97
const [totalCount, completedCount] = await Promise.all([
  prisma.appointment.count({ ... }),
  prisma.appointment.count({ ... }),
]);
```

### 8.4 条件渲染与加载状态

```typescript
// DoctorSelectionStep
if (isLoading) return <DoctorCardsLoading />;

// AdminDashboardClient
if (doctorsLoading || appointmentsLoading) return <LoadingUI />;
```

---

## 9. 关键文件结构速查表

| 功能层 | 文件路径 | 行数 | 主要内容 |
|--------|---------|------|---------|
| **路由与页面** | | | |
| Landing | `/src/app/page.tsx` | 32 | 用户同步、重定向逻辑 |
| Dashboard | `/src/app/dashboard/page.tsx` | 20 | 仪表板布局 |
| Appointments | `/src/app/appointments/page.tsx` | 191 | 3步预约流程 |
| Admin | `/src/app/admin/page.tsx` | 20 | 权限检查 |
| **Hooks** | | | |
| Appointments | `/src/hooks/use-appointment.ts` | 61 | 5个预约相关hooks |
| Doctors | `/src/hooks/use-doctors.ts` | 52 | 4个医生管理hooks |
| Mobile | `/src/hooks/use-mobile.ts` | 20 | 响应式检测 |
| **Server Actions** | | | |
| Appointments | `/src/lib/actions/appointments.ts` | 178 | 预约数据操作 |
| Doctors | `/src/lib/actions/doctors.ts` | 130 | 医生数据操作 |
| Users | `/src/lib/actions/users.ts` | 28 | 用户同步 |
| **组件** | | | |
| TanStackProvider | `/src/components/providers/TanStackProvider.tsx` | 43 | QueryClient配置 |
| Navbar | `/src/components/Navbar.tsx` | 85 | 导航栏 |
| Dashboard | `/src/components/dashboard/*.tsx` | ~200 | 6个仪表板组件 |
| Appointments | `/src/components/appointments/*.tsx` | ~350 | 8个预约相关组件 |
| Admin | `/src/components/admin/*.tsx` | ~200 | 4个管理组件 |
| Voice | `/src/components/voice/VapiWidget.tsx` | 282 | VAPI集成 |
| **API** | | | |
| Email | `/src/app/api/send-appointment-email/route.ts` | 53 | 邮件发送 |
| **Utils** | | | |
| Utilities | `/src/lib/utils.ts` | 68 | 时间槽、头像、预约类型 |

---

## 10. 架构优点与改进建议

### 优点：
1. **清晰的分离关注点** - Server Components vs Client Components
2. **强大的类型安全** - TypeScript + Prisma
3. **现代化的状态管理** - TanStack Query + Server Actions
4. **安全的数据获取** - Server-side 验证
5. **模块化组件结构** - 易于维护和扩展
6. **完整的错误处理** - Try-catch + Toast通知

### 改进建议：
1. **状态管理** - 考虑使用 Zustand 管理复杂的预约流程状态
2. **表单处理** - 集成 React Hook Form 简化表单验证
3. **API路由** - 增加更多的 Next.js API 路由而不仅限于邮件
4. **缓存策略** - 使用 Next.js ISR 缓存静态内容
5. **日志记录** - 添加更详细的日志用于监控和调试
6. **单元测试** - 为 hooks 和 components 添加测试
7. **性能监控** - 集成性能监控工具（如 Vercel Analytics）

