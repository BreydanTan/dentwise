# 🏆 里程碑挑战 | Milestone Challenges

> **文档用途：** 提供阶段性实战挑战，检验学习成果
> **适用对象：** 完成各阶段学习的开发者
> **使用方式：** 选择挑战，独立完成，验证掌握程度

---

## 📖 使用说明

### 什么是里程碑挑战？

里程碑挑战是精心设计的实战项目，每个挑战：
- ✅ 对应特定学习阶段
- ✅ 包含明确的需求和验收标准
- ✅ 提供完成时间参考
- ✅ 有提示但不直接给答案

### 如何使用？

```
1. 完成对应阶段的学习
2. 阅读挑战需求
3. 独立完成（尽量不看提示）
4. 对照验收标准检查
5. 查看参考实现（如果卡住）
```

---

## 🎯 挑战列表

| 挑战 | 难度 | 预计时间 | 对应阶段 |
|------|------|----------|----------|
| [挑战1: 极简版DentWise](#挑战1-极简版dentwise) | ⭐ | 1天 | 阶段1-2 |
| [挑战2: 数据展示仪表板](#挑战2-数据展示仪表板) | ⭐⭐ | 3天 | 阶段3 |
| [挑战3: 完整CRUD预约系统](#挑战3-完整crud预约系统) | ⭐⭐⭐ | 1周 | 阶段4 |
| [挑战4: 评论系统](#挑战4-评论系统) | ⭐⭐⭐ | 3-5天 | 阶段5 |
| [挑战5: 管理员数据分析](#挑战5-管理员数据分析) | ⭐⭐⭐⭐ | 5-7天 | 阶段5 |
| [挑战6: 完整功能集成](#挑战6-完整功能集成) | ⭐⭐⭐⭐⭐ | 2周 | 所有阶段 |

---

## 挑战1: 极简版DentWise

### 📋 挑战描述

创建一个超级简化版的DentWise，只包含最核心的功能

### 🎯 学习目标

- 理解Next.js项目结构
- 掌握基本的路由和组件
- 学会使用Tailwind CSS
- 能够修改和创建页面

### 📝 需求清单

#### 必须实现（Must Have）

1. **首页（/）**
   - 显示标题："DentWise - 牙科诊所"
   - 一段简介文字
   - 一个"开始预约"按钮（链接到预约页面）

2. **预约页面（/appointments）**
   - 显示标题："预约服务"
   - 一个简单的表单：
     - 姓名输入框
     - 电话输入框
     - 日期选择器
     - 提交按钮
   - 点击提交显示alert："预约成功！"

3. **关于页面（/about）**
   - 显示诊所介绍
   - 显示3位医生的卡片（虚拟数据即可）
   - 每张卡片包含：姓名、专科、照片

4. **导航栏**
   - 包含：首页、预约、关于的链接
   - 在所有页面显示

#### 可选实现（Nice to Have）

- 页脚组件（联系信息）
- 响应式设计（移动端适配）
- 深色模式切换按钮
- 页面过渡动画

### ✅ 验收标准

- [ ] 项目可以成功运行（`npm run dev`）
- [ ] 三个页面都可以访问
- [ ] 导航栏在所有页面显示
- [ ] 预约表单可以提交
- [ ] 样式美观（使用Tailwind CSS）
- [ ] 没有Console错误
- [ ] 代码格式规范

### 💡 提示

<details>
<summary>点击查看提示1：文件结构</summary>

```
src/app/
├── page.tsx              # 首页
├── appointments/
│   └── page.tsx          # 预约页面
├── about/
│   └── page.tsx          # 关于页面
└── layout.tsx            # 根布局（包含导航栏）

src/components/
├── Navbar.tsx            # 导航栏组件
└── DoctorCard.tsx        # 医生卡片组件
```
</details>

<details>
<summary>点击查看提示2：导航栏实现</summary>

```tsx
// components/Navbar.tsx
import Link from 'next/link'

export function Navbar() {
  return (
    <nav className="bg-blue-600 text-white p-4">
      <div className="container mx-auto flex gap-6">
        <Link href="/">首页</Link>
        <Link href="/appointments">预约</Link>
        <Link href="/about">关于</Link>
      </div>
    </nav>
  )
}

// 在layout.tsx中使用
import { Navbar } from '@/components/Navbar'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <Navbar />
        {children}
      </body>
    </html>
  )
}
```
</details>

<details>
<summary>点击查看提示3：表单处理</summary>

```tsx
'use client'  // 表单需要交互，使用客户端组件

import { useState } from 'react'

export default function AppointmentsPage() {
  const [formData, setFormData] = useState({
    name: '',
    phone: '',
    date: ''
  })

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    alert(`预约成功！\n姓名: ${formData.name}`)
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={formData.name}
        onChange={e => setFormData({...formData, name: e.target.value})}
        placeholder="姓名"
      />
      {/* 其他字段... */}
      <button type="submit">提交预约</button>
    </form>
  )
}
```
</details>

### 🏁 完成后

- [ ] 截图保存三个页面
- [ ] 记录遇到的问题和解决方案
- [ ] 思考：如果要连接真实数据库，需要怎么改？

---

## 挑战2: 数据展示仪表板

### 📋 挑战描述

创建一个数据仪表板，从数据库获取并展示数据

### 🎯 学习目标

- 掌握Prisma数据库操作
- 理解Server Actions
- 学会数据查询和展示
- 掌握加载和错误状态处理

### 📝 需求清单

#### 必须实现

1. **医生列表页（/doctors）**
   - 从数据库获取所有医生
   - 卡片网格展示
   - 每张卡片显示：姓名、专科、照片、是否在职

2. **预约列表页（/appointments）**
   - 从数据库获取所有预约
   - 表格形式展示
   - 每行显示：患者姓名、医生姓名、日期、状态
   - 支持按状态筛选（已确认/待处理/已取消）

3. **统计卡片**
   - 总医生数
   - 总预约数
   - 本月预约数
   - 待处理预约数

#### 可选实现

- 搜索功能（按医生姓名搜索）
- 分页功能（每页10条）
- 排序功能（按日期排序）
- 导出Excel功能

### ✅ 验收标准

- [ ] Prisma Studio中有测试数据
- [ ] 页面正确显示数据库数据
- [ ] 有加载状态提示
- [ ] 空数据时有提示
- [ ] 数据更新后页面刷新
- [ ] 筛选功能正常工作

### 💡 提示

<details>
<summary>点击查看提示1：Server Action</summary>

```typescript
// src/lib/actions/doctors.ts
'use server'

import { prisma } from '@/lib/prisma'

export async function getDoctors() {
  try {
    const doctors = await prisma.doctor.findMany({
      where: { isActive: true },
      orderBy: { name: 'asc' }
    })
    return doctors
  } catch (error) {
    console.error('获取医生失败:', error)
    throw new Error('无法获取医生列表')
  }
}
```
</details>

<details>
<summary>点击查看提示2：加载状态</summary>

```tsx
// 使用React Suspense
import { Suspense } from 'react'

export default function DoctorsPage() {
  return (
    <Suspense fallback={<div>加载中...</div>}>
      <DoctorsList />
    </Suspense>
  )
}

async function DoctorsList() {
  const doctors = await getDoctors()  // Server Component可以直接await
  return (
    <div>
      {doctors.map(doctor => (
        <DoctorCard key={doctor.id} doctor={doctor} />
      ))}
    </div>
  )
}
```
</details>

<details>
<summary>点击查看提示3：添加测试数据</summary>

```bash
# 使用Prisma Studio手动添加
npx prisma studio
# 浏览器打开 http://localhost:5555
# 点击"Doctor" → "Add record" → 填写数据 → Save

# 或创建seed脚本
# prisma/seed.ts
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

async function main() {
  await prisma.doctor.createMany({
    data: [
      { name: '李医生', speciality: '口腔正畸', ... },
      { name: '王医生', speciality: '种植牙', ... },
    ]
  })
}

main()
```
</details>

### 🏁 完成后

- [ ] 数据库中至少有5位医生和10个预约
- [ ] 所有页面正常展示数据
- [ ] 完成性能测试（Lighthouse > 80分）
- [ ] 记录Prisma查询心得

---

## 挑战3: 完整CRUD预约系统

### 📋 挑战描述

实现完整的预约系统，包括创建、读取、更新、删除功能

### 🎯 学习目标

- 掌握完整的CRUD操作
- 理解表单验证（Zod）
- 学会错误处理
- 掌握用户认证集成

### 📝 需求清单

#### 必须实现

1. **创建预约**
   - 表单包含：医生选择、日期时间、就诊原因
   - 使用Zod验证
   - 检查时间冲突
   - 只有登录用户可以创建
   - 创建成功后重定向到仪表板

2. **查看预约**
   - 用户只能看到自己的预约
   - 显示预约详情
   - 显示医生信息
   - 显示状态（待处理/已确认/已取消）

3. **更新预约**
   - 用户可以修改就诊原因
   - 用户可以更改日期时间（需重新检查冲突）
   - 更新后显示成功提示

4. **取消预约**
   - 显示确认对话框
   - 更新状态为"已取消"
   - 不真正删除记录

#### 可选实现

- 邮件通知（创建和取消时）
- 管理员可以确认预约
- 预约历史记录
- 预约统计图表

### ✅ 验收标准

- [ ] 所有CRUD操作正常工作
- [ ] 表单验证有效
- [ ] 时间冲突检测正常
- [ ] 权限控制正确（只能操作自己的预约）
- [ ] 错误有友好提示
- [ ] 数据持久化到数据库
- [ ] 没有安全漏洞（如SQL注入）

### 💡 提示

<details>
<summary>点击查看提示1：表单验证</summary>

```typescript
// src/lib/validations.ts
import { z } from 'zod'

export const appointmentSchema = z.object({
  doctorId: z.string().min(1, '请选择医生'),
  date: z.date().min(new Date(), '日期不能是过去'),
  reason: z.string().optional()
})

// 在Server Action中使用
export async function createAppointment(data: unknown) {
  const validated = appointmentSchema.parse(data)  // 会抛出错误如果验证失败
  // 或使用safeParse
  const result = appointmentSchema.safeParse(data)
  if (!result.success) {
    return { error: result.error.message }
  }
  // 继续处理...
}
```
</details>

<details>
<summary>点击查看提示2：时间冲突检测</summary>

```typescript
// 检查医生在该时间是否已有预约
const conflicting = await prisma.appointment.findFirst({
  where: {
    doctorId: data.doctorId,
    date: data.date,
    status: { not: 'CANCELLED' }  // 排除已取消的
  }
})

if (conflicting) {
  return { error: '该时间段已被预约' }
}
```
</details>

<details>
<summary>点击查看提示3：权限检查</summary>

```typescript
import { auth } from '@clerk/nextjs/server'

export async function updateAppointment(id: string, data: any) {
  const { userId: clerkId } = auth()

  // 获取预约
  const appointment = await prisma.appointment.findUnique({
    where: { id },
    include: { user: true }
  })

  // 检查是否是预约的所有者
  if (appointment.user.clerkId !== clerkId) {
    throw new Error('无权操作此预约')
  }

  // 继续更新...
}
```
</details>

### 🏁 完成后

- [ ] 录制操作视频演示完整流程
- [ ] 编写测试用例文档
- [ ] 思考：如何防止恶意用户刷预约？

---

## 挑战4: 评论系统

### 📋 挑战描述

为DentWise添加医生评论和评分功能

### 🎯 学习目标

- 掌握多对多关系设计
- 学会扩展数据模型
- 理解聚合查询（平均评分）
- 掌握组件化开发

### 📝 需求清单

#### 必须实现

1. **数据模型**
   - 创建Review表
   - 关联User和Doctor
   - 包含rating（1-5星）和comment字段
   - 添加唯一约束（用户对同一医生只能评论一次）

2. **评论表单**
   - 星级选择器（可点击1-5颗星）
   - 评论文本框
   - 提交按钮
   - 只有登录用户可以评论
   - 检查是否已评论过

3. **评论展示**
   - 显示医生的平均评分
   - 显示所有评论列表
   - 每条评论显示：评分、内容、用户名、时间
   - 按时间倒序排列

4. **评分统计**
   - 显示总评论数
   - 显示各星级的数量（5星X条，4星X条...）

#### 可选实现

- 评论点赞功能
- 回复评论
- 管理员审核评论
- 举报不当评论
- 图片上传（带图评论）

### ✅ 验收标准

- [ ] Schema正确定义（运行迁移成功）
- [ ] 可以成功提交评论
- [ ] 防止重复评论
- [ ] 平均评分计算正确
- [ ] 评论正确显示
- [ ] 星级选择器交互流畅
- [ ] 响应式设计

### 💡 提示

<details>
<summary>点击查看提示1：数据模型</summary>

```prisma
// prisma/schema.prisma

model Review {
  id        String   @id @default(cuid())
  userId    String
  doctorId  String
  rating    Int      // 1-5
  comment   String?
  createdAt DateTime @default(now())

  user      User     @relation(fields: [userId], references: [id])
  doctor    Doctor   @relation(fields: [doctorId], references: [id])

  @@unique([userId, doctorId])  // 防止重复评论
  @@map("reviews")
}

model User {
  // ... 现有字段
  reviews   Review[]  // 添加这个
}

model Doctor {
  // ... 现有字段
  reviews   Review[]  // 添加这个
}
```
</details>

<details>
<summary>点击查看提示2：星级选择器</summary>

```tsx
'use client'

import { useState } from 'react'

export function StarRating({ value, onChange }: {
  value: number
  onChange: (rating: number) => void
}) {
  const [hover, setHover] = useState(0)

  return (
    <div className="flex gap-1">
      {[1, 2, 3, 4, 5].map(star => (
        <button
          key={star}
          type="button"
          onClick={() => onChange(star)}
          onMouseEnter={() => setHover(star)}
          onMouseLeave={() => setHover(0)}
          className="text-2xl"
        >
          {(hover || value) >= star ? '★' : '☆'}
        </button>
      ))}
    </div>
  )
}
```
</details>

<details>
<summary>点击查看提示3：平均评分计算</summary>

```typescript
export async function getDoctorWithReviews(doctorId: string) {
  const doctor = await prisma.doctor.findUnique({
    where: { id: doctorId },
    include: {
      reviews: {
        include: { user: true },
        orderBy: { createdAt: 'desc' }
      }
    }
  })

  if (!doctor) return null

  // 计算平均评分
  const avgRating = doctor.reviews.length > 0
    ? doctor.reviews.reduce((sum, r) => sum + r.rating, 0) / doctor.reviews.length
    : 0

  // 统计各星级数量
  const ratingDistribution = {
    5: doctor.reviews.filter(r => r.rating === 5).length,
    4: doctor.reviews.filter(r => r.rating === 4).length,
    3: doctor.reviews.filter(r => r.rating === 3).length,
    2: doctor.reviews.filter(r => r.rating === 2).length,
    1: doctor.reviews.filter(r => r.rating === 1).length,
  }

  return {
    ...doctor,
    avgRating,
    totalReviews: doctor.reviews.length,
    ratingDistribution
  }
}
```
</details>

### 🏁 完成后

- [ ] 创建至少10条测试评论
- [ ] 验证平均分计算正确
- [ ] 测试重复评论拦截
- [ ] 优化评论展示UI

---

## 挑战5: 管理员数据分析

### 📋 挑战描述

创建管理员专属的数据分析和可视化仪表板

### 🎯 学习目标

- 掌握复杂数据查询
- 学会使用图表库（Recharts）
- 理解权限控制
- 掌握数据聚合和统计

### 📝 需求清单

#### 必须实现

1. **权限控制**
   - 只有管理员可以访问
   - 非管理员访问重定向到首页
   - 管理员标识方式（邮箱白名单或数据库角色字段）

2. **统计卡片**
   - 总用户数
   - 总医生数
   - 总预约数
   - 本月预约数
   - 本月收入（如果有支付功能）
   - 增长率（与上月对比）

3. **图表**
   - 月度预约趋势（柱状图，最近6个月）
   - 预约状态分布（饼图）
   - 热门医生排行（条形图，按预约数）
   - 用户增长曲线（折线图，最近6个月）

4. **数据表格**
   - 最近预约列表（前20条）
   - 支持快速操作（确认/取消预约）

#### 可选实现

- 日期范围筛选
- 数据导出（Excel/CSV）
- 实时数据更新
- 自定义报表
- 数据对比（同比/环比）

### ✅ 验收标准

- [ ] 权限检查有效
- [ ] 所有统计数字正确
- [ ] 图表渲染正常
- [ ] 数据实时更新
- [ ] 响应式设计
- [ ] 性能良好（加载< 2秒）

### 💡 提示

<details>
<summary>点击查看提示1：权限检查</summary>

```typescript
// src/lib/auth.ts
import { auth } from '@clerk/nextjs/server'
import { prisma } from '@/lib/prisma'

export async function isAdmin() {
  const { userId } = auth()
  if (!userId) return false

  const adminEmails = [
    'admin@dentwise.com',
    'manager@dentwise.com'
  ]

  const user = await prisma.user.findUnique({
    where: { clerkId: userId }
  })

  return user && adminEmails.includes(user.email)
}

// 在页面中使用
export default async function AdminPage() {
  if (!await isAdmin()) {
    redirect('/')
  }
  // ...
}
```
</details>

<details>
<summary>点击查看提示2：数据统计</summary>

```typescript
// src/lib/actions/stats.ts
'use server'

export async function getAdminStats() {
  const now = new Date()
  const thisMonth = new Date(now.getFullYear(), now.getMonth(), 1)
  const lastMonth = new Date(now.getFullYear(), now.getMonth() - 1, 1)

  const [
    totalUsers,
    totalDoctors,
    totalAppointments,
    thisMonthAppointments,
    lastMonthAppointments
  ] = await Promise.all([
    prisma.user.count(),
    prisma.doctor.count(),
    prisma.appointment.count(),
    prisma.appointment.count({
      where: { createdAt: { gte: thisMonth } }
    }),
    prisma.appointment.count({
      where: {
        createdAt: {
          gte: lastMonth,
          lt: thisMonth
        }
      }
    })
  ])

  // 计算增长率
  const growthRate = lastMonthAppointments > 0
    ? ((thisMonthAppointments - lastMonthAppointments) / lastMonthAppointments) * 100
    : 0

  return {
    totalUsers,
    totalDoctors,
    totalAppointments,
    thisMonthAppointments,
    growthRate
  }
}
```
</details>

<details>
<summary>点击查看提示3：图表实现</summary>

```bash
# 安装Recharts
npm install recharts
```

```tsx
'use client'

import { BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer } from 'recharts'

export function MonthlyChart({ data }: { data: any[] }) {
  return (
    <ResponsiveContainer width="100%" height={300}>
      <BarChart data={data}>
        <CartesianGrid strokeDasharray="3 3" />
        <XAxis dataKey="month" />
        <YAxis />
        <Tooltip />
        <Bar dataKey="count" fill="#2563eb" />
      </BarChart>
    </ResponsiveContainer>
  )
}

// 数据格式
const data = [
  { month: '2025-07', count: 45 },
  { month: '2025-08', count: 52 },
  { month: '2025-09', count: 48 },
  // ...
]
```
</details>

### 🏁 完成后

- [ ] 所有图表展示正常
- [ ] 数据准确性验证
- [ ] 性能测试通过
- [ ] 导出功能正常

---

## 挑战6: 完整功能集成

### 📋 挑战描述

整合所有学到的知识，创建一个功能完整、可上线的DentWise

### 🎯 学习目标

- 系统化项目开发
- 完整的用户体验设计
- 生产环境部署
- 性能优化

### 📝 需求清单

#### 核心功能

1. **用户系统**
   - Clerk认证（邮箱、Google、GitHub）
   - 用户个人资料管理
   - 角色权限（患者/医生/管理员）

2. **预约系统**
   - 完整CRUD
   - 时间冲突检测
   - 状态管理
   - 邮件通知

3. **医生管理**
   - 医生列表
   - 医生详情
   - 评论评分
   - 专科筛选

4. **管理员功能**
   - 数据统计
   - 可视化图表
   - 用户管理
   - 预约管理

5. **AI功能**
   - 语音助手（Vapi AI）
   - 智能推荐（可选）

#### 必须优化

- 响应式设计（完美支持移动端）
- 深色模式
- SEO优化
- 性能优化（Lighthouse > 90分）
- 错误处理（友好的错误页面）
- 加载状态（骨架屏/Loading）

#### 部署要求

- 部署到Vercel
- 配置自定义域名（可选）
- 环境变量配置
- 数据库迁移

### ✅ 验收标准

**功能完整性：**
- [ ] 所有核心功能正常工作
- [ ] 没有明显bug
- [ ] 边界情况处理

**用户体验：**
- [ ] 界面美观统一
- [ ] 操作流畅
- [ ] 移动端体验良好
- [ ] 加载速度快

**代码质量：**
- [ ] 代码规范
- [ ] 注释清晰
- [ ] 组件复用好
- [ ] 无TypeScript错误

**部署成功：**
- [ ] 可以通过URL访问
- [ ] 所有功能正常
- [ ] 环境变量正确配置

### 💡 最终检查清单

```
功能测试：
□ 注册/登录流程
□ 创建预约流程
□ 查看和管理预约
□ 评论医生
□ 管理员功能
□ AI语音助手

性能测试：
□ Lighthouse性能 > 90
□ 首屏加载 < 2秒
□ 图片优化
□ 代码分割

安全测试：
□ SQL注入防护
□ XSS防护
□ CSRF防护
□ 权限检查

用户体验：
□ 移动端适配
□ 错误提示友好
□ 加载状态明确
□ 操作反馈及时

部署检查：
□ 环境变量完整
□ 数据库连接正常
□ 邮件发送正常
□ 域名解析正常
```

### 🏁 完成后

恭喜你完成了所有挑战！

现在你可以：
- [ ] 录制完整的功能演示视频
- [ ] 编写项目README
- [ ] 分享到社交媒体
- [ ] 添加到简历和作品集
- [ ] 考虑开源贡献

---

## 💡 通用建议

### 如何开始挑战

```
1. 评估准备度
   - 是否完成对应阶段学习？
   - 是否理解相关概念？

2. 制定计划
   - 将需求拆分成小任务
   - 估算每个任务的时间
   - 制定时间表

3. 独立尝试
   - 尽量不看提示
   - 遇到问题先Google
   - 实在卡住再看提示

4. 记录过程
   - 记下遇到的问题
   - 记下解决方案
   - 总结经验教训
```

### 如果卡住了

```
第1步：明确问题
- 具体卡在哪里？
- 错误信息是什么？

第2步：搜索答案
- Google错误信息
- 查看error-encyclopedia.md
- 查看相关阶段教学文档

第3步：求助AI
- 使用提示词模板
- 提供完整上下文
- 说明已尝试的方法

第4步：查看提示
- 从第一个提示开始
- 逐步查看
- 理解后自己实现

第5步：参考实现
- 如果还是不行
- 查看完整参考代码
- 理解原理后重新实现
```

### 完成后做什么

```
1. 自我评估
   - 完成度如何？
   - 哪里做得好？
   - 哪里需要改进？

2. 代码审查
   - 有没有重复代码？
   - 能不能优化？
   - 遵循最佳实践吗？

3. 文档记录
   - 写README
   - 记录技术决策
   - 整理学习笔记

4. 展示分享
   - 截图/录屏
   - 写技术博客
   - 分享给朋友
```

---

## 🎓 结语

完成这些挑战，你将：
- 掌握完整的全栈开发技能
- 具备独立开发项目的能力
- 拥有可展示的作品集
- 建立自信和成就感

**记住：** 编程是技能，技能靠练习。每个挑战都是你成长的阶梯！

加油，未来的全栈工程师！🚀

---

**文档信息：**
- 版本：v1.0
- 最后更新：2025-11-17
- 挑战数量：6个

**反馈：** 完成挑战后，欢迎分享你的作品和心得！
