# 🗂️ 阶段2：理解项目结构 | Stage 2: Understanding Project Structure

> **阶段目标 | Stage Goal:** 理解文件如何组织，知道每个文件夹的作用，能够定位任何功能的代码
> **预计时间 | Estimated Time:** 3-5天 (每天2-3小时)
> **难度等级 | Difficulty:** ⭐⭐ 初级

---

## 📖 目录 | Table of Contents

1. [阶段概述](#1-阶段概述)
2. [学习目标](#2-学习目标)
3. [项目目录结构](#3-项目目录结构)
4. [任务清单](#4-任务清单)
5. [详细学习路径](#5-详细学习路径)
6. [实战练习](#6-实战练习)
7. [验证清单](#7-验证清单)
8. [常见问题](#8-常见问题)
9. [AI协作提示词](#9-ai协作提示词)
10. [下一步](#10-下一步)

---

## 1. 阶段概述

### 1.1 这个阶段要做什么？

**中文：**
想象你搬进了一个新房子：
- 阶段1：打开大门，开灯（✅ 已完成）
- **阶段2：熟悉房间布局**
  - 哪个是卧室？（`/dashboard`）
  - 哪个是厨房？（`/api`）
  - 哪个是客厅？（`/components`）
  - 工具箱在哪？（`/lib`）

这个阶段就是"熟悉新家"，目标是：
- ✅ 理解每个文件夹的作用
- ✅ 知道页面代码在哪里
- ✅ 知道组件代码在哪里
- ✅ 能够快速定位功能代码

**English:**
Imagine you moved into a new house:
- Stage 1: Open door, turn on lights (✅ Completed)
- **Stage 2: Learn room layout**
  - Which is bedroom? (`/dashboard`)
  - Which is kitchen? (`/api`)
  - Which is living room? (`/components`)
  - Where's the toolbox? (`/lib`)

This stage is "getting familiar with your new home", aiming to:
- ✅ Understand each folder's purpose
- ✅ Know where page code is
- ✅ Know where component code is
- ✅ Quickly locate feature code

### 1.2 为什么这个阶段重要？

```
❌ 不理解结构的后果：
- 想修改导航栏，不知道在哪个文件
- 想添加新页面，不知道放在哪里
- 看到错误信息，不知道错误在哪个文件
- 依赖AI时，无法提供准确的文件路径

✅ 理解结构的好处：
- 5秒内定位任何功能
- 自信地添加新页面
- 快速理解错误信息
- 更高效地使用AI辅助
```

---

## 2. 学习目标

### 2.1 知识目标

完成本阶段后，你将理解：
- 💡 什么是文件路由（File-based Routing）
- 💡 什么是组件（Component）
- 💡 页面、布局、组件的区别
- 💡 Server Actions的位置
- 💡 静态资源的存放位置

### 2.2 技能目标

完成本阶段后，你将能够：
- 🎯 绘制项目目录思维导图
- 🎯 给定功能需求，立即找到对应文件
- 🎯 创建新页面
- 🎯 使用现有组件
- 🎯 修改导航栏链接
- 🎯 理解URL和文件路径的映射关系

### 2.3 思维目标

- 🧠 建立"功能→文件"的思维模式
- 🧠 理解"关注点分离"的设计理念
- 🧠 养成查看文件结构的习惯

---

## 3. 项目目录结构

### 3.1 总览图（餐厅类比）

```
dentwise/                           就像一个完整的餐厅 | Like a complete restaurant
│
├── 📂 public/                     餐厅的装饰品（图片、logo）| Restaurant decorations
│   ├── logo.png                   餐厅标志 | Restaurant logo
│   ├── hero.png                   门面海报 | Front poster
│   └── ...                        其他装饰 | Other decorations
│
├── 📂 prisma/                     食材仓库管理系统 | Ingredient warehouse system
│   └── schema.prisma              食材清单和规则 | Ingredient list & rules
│
├── 📂 src/                        ⭐ 核心工作区 | Core workspace
│   │
│   ├── 📂 app/                    🏠 各个餐厅房间 | Restaurant rooms
│   │   ├── page.tsx               大堂（首页）| Lobby (homepage)
│   │   ├── layout.tsx             整体装修风格 | Overall decoration style
│   │   ├── dashboard/             VIP包厢（用户仪表板）| VIP room (dashboard)
│   │   ├── appointments/          预订台（预约页面）| Reservation desk
│   │   ├── admin/                 经理办公室（管理员）| Manager office
│   │   └── api/                   后厨（后端接口）| Kitchen (backend)
│   │
│   ├── 📂 components/             🧱 可复用的家具 | Reusable furniture
│   │   ├── Navbar.tsx             导航条（餐厅菜单栏）| Navigation bar
│   │   ├── landing/               首页专用家具 | Homepage furniture
│   │   ├── dashboard/             VIP包厢家具 | Dashboard furniture
│   │   └── ui/                    基础家具（按钮、桌椅）| Basic furniture
│   │
│   ├── 📂 lib/                    🔧 工具箱 | Toolbox
│   │   ├── prisma.ts              仓库管理工具 | Warehouse tool
│   │   ├── resend.ts              通知系统 | Notification system
│   │   ├── utils.ts               万能工具 | Universal tools
│   │   └── actions/               服务员的工作流程 | Waiter workflows
│   │
│   └── 📂 hooks/                  🪝 智能小助手 | Smart assistants
│       ├── use-doctors.ts         医生数据助手 | Doctor data helper
│       └── use-appointment.ts     预约数据助手 | Appointment helper
│
└── 📄 配置文件 | Config files
    ├── package.json               餐厅菜单和原料清单 | Menu & ingredient list
    ├── next.config.ts             餐厅运营规则 | Restaurant rules
    └── .env.local                 秘密配方 | Secret recipes
```

### 3.2 核心文件夹详解

#### 📂 `public/` - 静态资源文件夹

**作用：** 存放图片、图标、字体等静态文件

```
public/
├── logo.png              品牌Logo
├── hero.png              首页大图
├── cta.png               行动号召图片
├── calendar.png          日历图标
└── email-sent.png        邮件图标
```

**使用方式：**
```tsx
// 在代码中引用（自动以/public为根目录）
<img src="/logo.png" alt="DentWise Logo" />
<img src="/hero.png" alt="Hero Image" />
```

**记忆技巧：** public = 公开的，任何人都能访问的文件

---

#### 📂 `src/app/` - 页面路由文件夹（⭐ 最重要）

**作用：** 存放所有页面，文件夹结构直接映射到URL

**Next.js文件路由规则：**

```
文件路径                          对应的URL              说明
────────────────────────────────────────────────────────────────
app/page.tsx                  →  /                    首页
app/dashboard/page.tsx        →  /dashboard           仪表板
app/appointments/page.tsx     →  /appointments        预约列表
app/admin/page.tsx            →  /admin               管理员页面
app/voice/page.tsx            →  /voice               AI语音助手
```

**特殊文件说明：**

| 文件名 | 作用 | 示例 |
|--------|------|------|
| `page.tsx` | 页面内容 | 用户看到的主要内容 |
| `layout.tsx` | 布局包裹 | 导航栏、页脚等公共部分 |
| `loading.tsx` | 加载状态 | 页面加载时显示的内容 |
| `error.tsx` | 错误页面 | 出错时显示的内容 |

**详细结构：**

```
app/
│
├── page.tsx                     ⭐ 首页（落地页）
│   URL: http://localhost:3000/
│   作用：展示产品介绍、价格、CTA
│
├── layout.tsx                   ⭐ 全局布局
│   作用：包裹所有页面，提供Clerk认证、字体、元数据
│
├── globals.css                  ⭐ 全局样式
│   作用：Tailwind基础样式、自定义CSS
│
├── 📂 dashboard/                用户仪表板
│   └── page.tsx                 URL: /dashboard
│       作用：显示用户的预约、健康统计
│
├── 📂 appointments/             预约管理
│   └── page.tsx                 URL: /appointments
│       作用：创建新预约、查看预约列表
│
├── 📂 admin/                    管理员面板
│   ├── page.tsx                 URL: /admin
│   └── AdminDashboardClient.tsx 客户端组件
│       作用：查看所有用户、医生、预约数据
│
├── 📂 pro/                      Pro订阅页面
│   └── page.tsx                 URL: /pro
│       作用：展示Pro功能、订阅按钮
│
├── 📂 voice/                    AI语音助手
│   └── page.tsx                 URL: /voice
│       作用：Vapi AI语音对话界面
│
└── 📂 api/                      ⭐ API路由（后端接口）
    └── send-appointment-email/
        └── route.ts             POST /api/send-appointment-email
            作用：发送预约确认邮件
```

**实战示例：如何添加新页面**

假设你想添加一个"关于我们"页面：

```bash
# 1. 创建文件夹和文件
src/app/about/page.tsx

# 2. 文件内容
export default function AboutPage() {
  return (
    <div>
      <h1>关于DentWise</h1>
      <p>我们是一家专业的牙科诊所...</p>
    </div>
  )
}

# 3. 访问
http://localhost:3000/about
```

就这么简单！不需要配置路由，Next.js自动识别。

---

#### 📂 `src/components/` - 组件文件夹

**作用：** 存放可复用的UI组件

**组件是什么？** 就像乐高积木，可以在不同地方重复使用。

```
components/
│
├── Navbar.tsx                   ⭐ 全局导航栏
│   使用位置：app/layout.tsx
│   作用：显示Logo、菜单、用户头像
│
├── 📂 landing/                  首页专用组件
│   ├── Header.tsx               页头
│   ├── Hero.tsx                 英雄区域（大标题+大图）
│   ├── HowItWorks.tsx           使用说明
│   ├── WhatToAsk.tsx            AI提问建议
│   ├── PricingSection.tsx       价格表
│   ├── CTA.tsx                  行动号召按钮
│   └── Footer.tsx               页脚
│
├── 📂 dashboard/                仪表板专用组件
│   ├── WelcomeSection.tsx       欢迎区域
│   ├── MainActions.tsx          主要操作按钮
│   ├── NextAppointment.tsx      下次预约卡片
│   ├── NoNextAppointments.tsx   无预约提示
│   ├── ActivityOverview.tsx     活动概览
│   └── DentalHealthOverview.tsx 健康统计
│
├── 📂 providers/                Context提供者
│   └── TanStackProvider.tsx     React Query配置
│
└── 📂 ui/                       ⭐ 基础UI组件库（20+组件）
    ├── button.tsx               按钮
    ├── input.tsx                输入框
    ├── select.tsx               下拉选择
    ├── dialog.tsx               对话框
    ├── table.tsx                表格
    ├── card.tsx                 卡片
    ├── alert.tsx                警告提示
    └── ...                      更多组件
```

**使用组件示例：**

```tsx
// 在页面中使用组件
import { Button } from '@/components/ui/button'
import { Card } from '@/components/ui/card'

export default function MyPage() {
  return (
    <div>
      <Card>
        <h2>我的卡片</h2>
        <Button>点击我</Button>
      </Card>
    </div>
  )
}
```

---

#### 📂 `src/lib/` - 工具函数和配置

**作用：** 存放数据库连接、工具函数、Server Actions

```
lib/
│
├── prisma.ts                    ⭐ Prisma数据库客户端
│   作用：导出prisma实例，用于数据库操作
│
├── resend.ts                    Resend邮件客户端
│   作用：发送邮件的配置
│
├── vapi.ts                      Vapi AI配置
│   作用：AI语音助手的初始化
│
├── vapi-prompt.ts               AI提示词模板
│   作用：AI助手的行为指南
│
├── utils.ts                     ⭐ 通用工具函数
│   包含：cn() - 类名合并工具
│
└── 📂 actions/                  ⭐ Server Actions（后端逻辑）
    ├── users.ts                 用户CRUD操作
    │   - getUsers()             获取所有用户
    │   - getUserById()          获取单个用户
    │   - createUser()           创建用户
    │   - updateUser()           更新用户
    │   - deleteUser()           删除用户
    │
    ├── doctors.ts               医生CRUD操作
    │   - getDoctors()           获取所有医生
    │   - getDoctorById()        获取单个医生
    │   - createDoctor()         创建医生
    │
    └── appointments.ts          预约CRUD操作
        - getAppointments()      获取所有预约
        - createAppointment()    创建预约
        - updateAppointment()    更新预约
        - deleteAppointment()    删除预约
```

**Server Actions使用示例：**

```tsx
// 在页面中调用Server Action
import { getDoctors } from '@/lib/actions/doctors'

export default async function AppointmentsPage() {
  // 直接调用，无需fetch或axios
  const doctors = await getDoctors()

  return (
    <div>
      {doctors.map(doctor => (
        <div key={doctor.id}>{doctor.name}</div>
      ))}
    </div>
  )
}
```

---

#### 📂 `src/hooks/` - 自定义Hooks

**作用：** 存放React自定义Hooks，用于数据获取和状态管理

```
hooks/
│
├── use-doctors.ts               医生数据查询Hook
│   - useDoctors()               获取所有医生（带缓存）
│   - useDoctor(id)              获取单个医生
│
├── use-appointment.ts           预约数据查询Hook
│   - useAppointments()          获取所有预约
│   - useCreateAppointment()     创建预约（带loading状态）
│
└── use-mobile.ts                移动端检测Hook
    - useMobile()                判断是否是移动设备
```

**Hooks使用示例：**

```tsx
'use client'  // Hooks只能在客户端组件中使用

import { useDoctors } from '@/hooks/use-doctors'

export default function DoctorList() {
  const { data: doctors, isLoading, error } = useDoctors()

  if (isLoading) return <div>加载中...</div>
  if (error) return <div>错误：{error.message}</div>

  return (
    <div>
      {doctors.map(doctor => (
        <div key={doctor.id}>{doctor.name}</div>
      ))}
    </div>
  )
}
```

---

#### 📂 `prisma/` - 数据库配置

**作用：** 定义数据库模型和关系

```
prisma/
└── schema.prisma               ⭐ 数据库Schema定义

包含3个模型：
- User（用户）
- Doctor（医生）
- Appointment（预约）
```

**Schema示例：**

```prisma
model User {
  id           String        @id @default(cuid())
  email        String        @unique
  firstName    String?
  lastName     String?
  appointments Appointment[] // 一对多关系

  @@map("users")
}

model Appointment {
  id       String   @id @default(cuid())
  userId   String
  doctorId String
  date     DateTime

  user     User     @relation(fields: [userId], references: [id])
  doctor   Doctor   @relation(fields: [doctorId], references: [id])

  @@map("appointments")
}
```

---

### 3.3 文件命名规范

**Next.js特殊文件（必须遵守）：**

```
page.tsx        →  页面内容（必需）
layout.tsx      →  布局包裹
loading.tsx     →  加载状态
error.tsx       →  错误页面
not-found.tsx   →  404页面
route.ts        →  API路由
```

**组件命名规范（推荐）：**

```
PascalCase（大驼峰）：
✅ Navbar.tsx
✅ WelcomeSection.tsx
✅ MainActions.tsx

kebab-case（短横线）：
✅ button.tsx           （UI组件库习惯）
✅ input.tsx
✅ dropdown-menu.tsx
```

**工具文件命名（推荐）：**

```
camelCase（小驼峰）：
✅ use-doctors.ts       （Hooks）
✅ use-appointment.ts
```

---

## 4. 任务清单

### 第3天任务：总体结构

- [ ] **任务2.1** 绘制项目目录思维导图（手绘或工具）
- [ ] **任务2.2** 理解`src/app/`的文件路由规则
- [ ] **任务2.3** 找到首页、仪表板、预约页的代码位置
- [ ] **任务2.4** 理解`public/`和`src/`的区别
- [ ] **任务2.5** 列出所有`page.tsx`文件的URL

### 第4天任务：组件探索

- [ ] **任务2.6** 找到导航栏组件（`Navbar.tsx`）
- [ ] **任务2.7** 找到首页的所有子组件（`landing/`文件夹）
- [ ] **任务2.8** 修改导航栏的链接文字
- [ ] **任务2.9** 使用一个UI组件（如Button）
- [ ] **任务2.10** 理解组件的导入和使用

### 第5天任务：实战练习

- [ ] **任务2.11** 创建一个新页面`/test`
- [ ] **任务2.12** 在新页面中使用3个不同的UI组件
- [ ] **任务2.13** 修改`Navbar`增加一个新链接
- [ ] **任务2.14** 添加一张图片到`public/`并使用
- [ ] **任务2.15** 完成自我评估清单

---

## 5. 详细学习路径

### 5.1 第1步：绘制目录思维导图

**目标：** 通过可视化方式理解整体结构

**方法1：手绘（推荐初学者）**

```
拿出纸和笔，画出以下结构：

dentwise (根)
├── public (图片)
├── prisma (数据库)
└── src
    ├── app (页面)
    ├── components (组件)
    ├── lib (工具)
    └── hooks (钩子)
```

**方法2：使用VS Code的文件树**

1. 在VS Code中打开项目
2. 展开所有文件夹（点击文件夹前的▶）
3. 截图保存

**方法3：使用命令行生成**

```bash
# Mac/Linux
tree -L 3 -I 'node_modules' > structure.txt

# Windows (需安装tree命令)
tree /F /A > structure.txt
```

---

### 5.2 第2步：理解URL和文件的映射

**练习：填空题**

```
文件路径                              URL是什么？
────────────────────────────────────────────────
app/page.tsx                      →  ____________
app/dashboard/page.tsx            →  ____________
app/appointments/page.tsx         →  ____________
app/admin/page.tsx                →  ____________
app/voice/page.tsx                →  ____________

答案在本文档末尾
```

**实验：创建测试页面**

1. 创建 `src/app/hello/page.tsx`

```tsx
export default function HelloPage() {
  return <h1>Hello World!</h1>
}
```

2. 访问 `http://localhost:3000/hello`
3. 确认页面显示

**问题思考：**
- 如果我想创建 `/about/team` 页面，文件应该放在哪里？
- 如果我想创建 `/blog/[id]` 动态路由，应该如何命名文件夹？

---

### 5.3 第3步：探索组件

**任务A：找到导航栏**

1. 打开 `src/components/Navbar.tsx`
2. 找到链接部分（`<Link>`标签）
3. 修改一个链接文字

**原代码：**
```tsx
<Link href="/dashboard">Dashboard</Link>
```

**修改为：**
```tsx
<Link href="/dashboard">我的仪表板</Link>
```

4. 保存并观察浏览器变化

**任务B：理解组件复用**

1. 打开 `src/app/page.tsx`（首页）
2. 找到导入的组件

```tsx
import { Hero } from '@/components/landing/Hero'
import { HowItWorks } from '@/components/landing/HowItWorks'
import { PricingSection } from '@/components/landing/PricingSection'
```

3. 注意这些组件如何被使用

```tsx
<Hero />
<HowItWorks />
<PricingSection />
```

4. 打开 `src/components/landing/Hero.tsx` 查看组件内部

**理解：** 组件就像函数，可以在不同地方调用

---

### 5.4 第4步：使用UI组件库

DentWise使用Shadcn/ui提供20+个基础组件。

**任务：创建一个按钮**

1. 创建测试页面 `src/app/test-ui/page.tsx`

```tsx
import { Button } from '@/components/ui/button'
import { Card } from '@/components/ui/card'
import { Input } from '@/components/ui/input'

export default function TestUIPage() {
  return (
    <div className="p-8">
      <h1 className="text-2xl font-bold mb-4">UI组件测试</h1>

      <Card className="p-4 mb-4">
        <h2>卡片标题</h2>
        <p>这是一个卡片组件</p>
      </Card>

      <Input placeholder="输入你的名字" className="mb-4" />

      <div className="space-x-2">
        <Button>默认按钮</Button>
        <Button variant="secondary">次要按钮</Button>
        <Button variant="destructive">危险按钮</Button>
        <Button variant="outline">轮廓按钮</Button>
      </div>
    </div>
  )
}
```

2. 访问 `http://localhost:3000/test-ui`
3. 查看效果

**UI组件列表：**

| 组件 | 文件 | 用途 |
|------|------|------|
| Button | `ui/button.tsx` | 按钮 |
| Input | `ui/input.tsx` | 输入框 |
| Card | `ui/card.tsx` | 卡片容器 |
| Dialog | `ui/dialog.tsx` | 对话框/模态窗口 |
| Select | `ui/select.tsx` | 下拉选择 |
| Table | `ui/table.tsx` | 表格 |
| Alert | `ui/alert.tsx` | 警告提示 |
| Progress | `ui/progress.tsx` | 进度条 |

---

### 5.5 第5步：理解Server Actions

**什么是Server Action？**

传统方式（复杂）：
```
前端 → fetch请求 → API路由 → 数据库 → 返回JSON → 前端处理
```

Server Action方式（简单）：
```
前端 → 直接调用函数 → 数据库 → 返回数据
```

**查看示例：**

1. 打开 `src/lib/actions/doctors.ts`

```typescript
'use server'  // 标记为Server Action

import { prisma } from '@/lib/prisma'

export async function getDoctors() {
  const doctors = await prisma.doctor.findMany()
  return doctors
}
```

2. 查看如何使用（在页面中）

```tsx
// src/app/appointments/page.tsx
import { getDoctors } from '@/lib/actions/doctors'

export default async function AppointmentsPage() {
  // 直接调用，无需fetch
  const doctors = await getDoctors()

  return (
    <div>
      {doctors.map(doctor => (
        <div key={doctor.id}>{doctor.name}</div>
      ))}
    </div>
  )
}
```

**优势：**
- ✅ 无需写API路由
- ✅ 类型安全（TypeScript自动提示）
- ✅ 自动CSRF保护
- ✅ 代码更简洁

---

## 6. 实战练习

### 练习1：创建"团队介绍"页面

**需求：**
- URL: `/team`
- 标题：我们的团队
- 显示3位医生的信息（使用Card组件）

**步骤：**

1. 创建文件 `src/app/team/page.tsx`

```tsx
import { Card } from '@/components/ui/card'

export default function TeamPage() {
  const doctors = [
    { name: '张医生', specialty: '口腔正畸', image: '/doctor1.png' },
    { name: '李医生', specialty: '种植牙', image: '/doctor2.png' },
    { name: '王医生', specialty: '儿童牙科', image: '/doctor3.png' },
  ]

  return (
    <div className="container mx-auto p-8">
      <h1 className="text-3xl font-bold mb-8">我们的团队</h1>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
        {doctors.map((doctor, index) => (
          <Card key={index} className="p-6">
            <img src={doctor.image} alt={doctor.name} className="mb-4" />
            <h2 className="text-xl font-bold">{doctor.name}</h2>
            <p className="text-gray-600">{doctor.specialty}</p>
          </Card>
        ))}
      </div>
    </div>
  )
}
```

2. 访问 `http://localhost:3000/team` 查看效果

---

### 练习2：在导航栏添加新链接

**需求：**
在导航栏添加"团队"链接，指向`/team`页面

**步骤：**

1. 打开 `src/components/Navbar.tsx`

2. 找到导航链接部分（大约在第30-50行）

```tsx
<nav>
  <Link href="/">首页</Link>
  <Link href="/dashboard">仪表板</Link>
  <Link href="/appointments">预约</Link>
  {/* 在这里添加新链接 */}
</nav>
```

3. 添加新链接

```tsx
<nav>
  <Link href="/">首页</Link>
  <Link href="/dashboard">仪表板</Link>
  <Link href="/appointments">预约</Link>
  <Link href="/team">团队</Link>  {/* ← 新增 */}
</nav>
```

4. 保存并查看导航栏变化

---

### 练习3：添加自定义图片

**需求：**
在`/team`页面显示真实的医生头像

**步骤：**

1. 准备3张图片（或使用占位图）
   - doctor1.jpg
   - doctor2.jpg
   - doctor3.jpg

2. 将图片放入 `public/` 文件夹

```
public/
├── doctor1.jpg  ← 新增
├── doctor2.jpg  ← 新增
└── doctor3.jpg  ← 新增
```

3. 修改代码引用

```tsx
<img src="/doctor1.jpg" alt="张医生" />
```

**使用占位图（如果没有真实图片）：**

```tsx
<img src="https://placehold.co/300x300" alt="张医生" />
```

---

## 7. 验证清单

### 7.1 知识验证

回答以下问题（不看文档）：

- [ ] Q1: `src/app/about/page.tsx` 对应的URL是什么？
- [ ] Q2: 如果要创建 `/blog` 页面，文件应该放在哪里？
- [ ] Q3: 导航栏组件在哪个文件中？
- [ ] Q4: UI基础组件存放在哪个文件夹？
- [ ] Q5: Server Actions存放在哪个文件夹？
- [ ] Q6: 如何在代码中引用 `public/logo.png`？
- [ ] Q7: `layout.tsx` 和 `page.tsx` 有什么区别？
- [ ] Q8: 什么是文件路由（File-based Routing）？

**答案：**
```
Q1: /about
Q2: src/app/blog/page.tsx
Q3: src/components/Navbar.tsx
Q4: src/components/ui/
Q5: src/lib/actions/
Q6: <img src="/logo.png" />
Q7: layout是布局包裹，page是页面内容
Q8: 文件夹结构直接映射为URL路由
```

### 7.2 技能验证

完成以下任务：

- [ ] 在1分钟内找到首页代码
- [ ] 在1分钟内找到导航栏代码
- [ ] 创建一个新页面并成功访问
- [ ] 使用至少3个UI组件
- [ ] 修改导航栏并看到变化
- [ ] 添加一张图片到项目

### 7.3 思维验证

- [ ] 能画出项目的目录结构（不看文档）
- [ ] 能解释组件的作用
- [ ] 能解释为什么要分文件夹
- [ ] 能给新人讲解文件路由规则

---

## 8. 常见问题

### Q1: 为什么有的文件是`.tsx`，有的是`.ts`？

**A:**
- `.tsx` = TypeScript + JSX（包含HTML标签）
- `.ts` = 纯TypeScript（不包含HTML标签）

```tsx
// ✅ 需要用.tsx（有HTML标签）
export default function Page() {
  return <div>Hello</div>  // ← 有JSX
}

// ✅ 可以用.ts（纯逻辑，无HTML）
export function calculateTotal(price: number) {
  return price * 1.1  // ← 无JSX
}
```

---

### Q2: 什么时候用组件，什么时候写在页面里？

**原则：** 如果代码会被复用，就提取成组件

```
✅ 应该做成组件：
- 导航栏（多个页面使用）
- 按钮（重复出现）
- 卡片（多处展示）

❌ 不需要做成组件：
- 只在一个地方出现的内容
- 特定页面的独特布局
```

**示例：**

```tsx
// ❌ 不好的做法（每个页面重复写导航栏）
export default function Page1() {
  return (
    <div>
      <nav>首页 | 关于 | 联系</nav>  {/* ← 重复代码 */}
      <h1>页面1</h1>
    </div>
  )
}

export default function Page2() {
  return (
    <div>
      <nav>首页 | 关于 | 联系</nav>  {/* ← 重复代码 */}
      <h1>页面2</h1>
    </div>
  )
}

// ✅ 好的做法（提取成组件）
// components/Navbar.tsx
export function Navbar() {
  return <nav>首页 | 关于 | 联系</nav>
}

// 各个页面
import { Navbar } from '@/components/Navbar'

export default function Page1() {
  return (
    <div>
      <Navbar />  {/* ← 复用组件 */}
      <h1>页面1</h1>
    </div>
  )
}
```

---

### Q3: `@/` 符号是什么意思？

**A:** `@/` 是TypeScript的路径别名，指向 `src/` 文件夹

```tsx
// ✅ 使用路径别名（推荐）
import { Button } from '@/components/ui/button'

// ❌ 使用相对路径（不推荐，容易出错）
import { Button } from '../../components/ui/button'
```

**配置位置：** `tsconfig.json`

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]  // ← 定义@/指向src/
    }
  }
}
```

---

### Q4: 如何知道一个文件是页面还是组件？

**判断方法：**

| 特征 | 页面 | 组件 |
|------|------|------|
| 文件名 | 必须是`page.tsx` | 任意名称 |
| 位置 | 在`src/app/`下 | 在`src/components/`下 |
| 导出 | `export default` | `export`或`export default` |
| 用途 | 对应一个URL | 被页面引用 |

---

### Q5: 我修改了文件但没看到变化？

**排查步骤：**

1. **确认保存了文件**
   - Windows: `Ctrl + S`
   - Mac: `Cmd + S`

2. **检查终端是否有错误**
   - 查看运行`npm run dev`的终端
   - 红色错误信息需要先解决

3. **手动刷新浏览器**
   - 按`F5`或`Ctrl + R`

4. **清除缓存并强制刷新**
   - `Ctrl + Shift + R` (Mac: `Cmd + Shift + R`)

5. **重启开发服务器**
   - 终端按`Ctrl + C`停止
   - 重新运行`npm run dev`

---

## 9. AI协作提示词

### 9.1 文件定位问题

```
我想在DentWise项目中找到[功能名称]的代码。

功能描述：[详细描述]

我已经查看了以下位置：
- [位置1]
- [位置2]

请告诉我应该查看哪个文件，并解释为什么。
```

### 9.2 创建新页面

```
我想在DentWise项目中创建一个新页面：

URL: /[路径]
功能: [功能描述]
需要的组件: [列出需要使用的组件]

请提供：
1. 文件应该创建在哪里
2. 完整的代码示例
3. 如何在导航栏添加链接
```

### 9.3 组件使用

```
我想使用DentWise项目中的[组件名称]组件：

组件位置：[如果知道的话]
想要实现的效果：[描述]

请提供：
1. 如何导入这个组件
2. 使用示例代码
3. 可以传递哪些参数（props）
```

---

## 10. 下一步

### 10.1 恭喜你完成了阶段2！🎉

你已经：
- ✅ 理解了项目的目录结构
- ✅ 知道了文件路由的规则
- ✅ 学会了使用组件
- ✅ 能够创建新页面
- ✅ 能够快速定位功能代码

**这是一个重大进步！** 现在你对项目的理解不再是"黑盒子"，而是清晰的"透明盒子"。

### 10.2 巩固练习

**挑战1：速度测试**
- 计时：1分钟内找到首页的Hero组件
- 计时：2分钟内创建一个新页面

**挑战2：重构练习**
- 找到首页`page.tsx`中重复的代码
- 提取成独立组件
- 在原页面中使用新组件

**挑战3：文档练习**
- 为你创建的新页面写一个README
- 说明页面的作用、使用的组件、URL

### 10.3 进入阶段3

**准备好了吗？** 前往下一阶段：

👉 **[05-stage3-core-features.md](./05-stage3-core-features.md)** - 数据库连接与CRUD操作

**阶段3预告：**
- 🗄️ 学习Prisma数据库操作
- 📊 学习如何从数据库获取数据
- ✏️ 学习如何创建、修改、删除数据
- 🔄 理解数据在前后端的流动

---

## 附录

### A. 完整文件路由映射表

| 文件路径 | URL | 说明 |
|---------|-----|------|
| `app/page.tsx` | `/` | 首页 |
| `app/dashboard/page.tsx` | `/dashboard` | 用户仪表板 |
| `app/appointments/page.tsx` | `/appointments` | 预约管理 |
| `app/admin/page.tsx` | `/admin` | 管理员面板 |
| `app/pro/page.tsx` | `/pro` | Pro订阅 |
| `app/voice/page.tsx` | `/voice` | AI语音助手 |
| `app/test/page.tsx` | `/test` | 测试页面（你创建的） |
| `app/team/page.tsx` | `/team` | 团队页面（练习） |

### B. 组件导入路径速查

```tsx
// UI组件
import { Button } from '@/components/ui/button'
import { Card } from '@/components/ui/card'
import { Input } from '@/components/ui/input'

// 布局组件
import { Navbar } from '@/components/Navbar'

// Server Actions
import { getDoctors } from '@/lib/actions/doctors'
import { getAppointments } from '@/lib/actions/appointments'

// Hooks
import { useDoctors } from '@/hooks/use-doctors'

// 工具函数
import { cn } from '@/lib/utils'
import { prisma } from '@/lib/prisma'
```

### C. 填空题答案

```
文件路径                              URL
────────────────────────────────────────────────
app/page.tsx                      →  /
app/dashboard/page.tsx            →  /dashboard
app/appointments/page.tsx         →  /appointments
app/admin/page.tsx                →  /admin
app/voice/page.tsx                →  /voice
```

---

**文档信息 | Document Info:**
- 版本 | Version: v1.0
- 最后更新 | Last Updated: 2025-11-17
- 作者 | Author: DentWise教学团队

**继续加油！| Keep Going!** 🚀
