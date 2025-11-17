# 🎬 场景化提示词库 | Scenario-Based Prompts

> **文档用途：** 针对常见开发场景提供现成可用的提示词
> **适用对象：** 所有DentWise开发者
> **使用方式：** 找到匹配场景，复制提示词使用

---

## 📚 目录 | Table of Contents

1. [添加评论功能](#1-添加评论功能)
2. [修改登录页面样式](#2-修改登录页面样式)
3. [添加邮件通知](#3-添加邮件通知)
4. [数据导出Excel](#4-数据导出excel)
5. [添加搜索功能](#5-添加搜索功能)
6. [实现深色模式](#6-实现深色模式)
7. [添加预约提醒](#7-添加预约提醒)
8. [创建管理员报表](#8-创建管理员报表)

---

## 1. 添加评论功能

### 场景描述
用户可以对医生进行评论和评分（1-5星），其他用户可以查看评论

### 完整提示词

```
我想在DentWise中添加医生评论功能：

**功能需求：**
1. 用户可以对医生进行评分（1-5星）和文字评论
2. 每个用户对同一医生只能评论一次
3. 评论显示在医生详情页
4. 显示医生的平均评分

**数据模型需求：**
创建新的Review表：
- id (String, 主键)
- userId (String, 外键→User)
- doctorId (String, 外键→Doctor)
- rating (Int, 1-5)
- comment (String, 可选)
- createdAt (DateTime)

需要添加唯一约束：userId + doctorId（防止重复评论）

**需要实现：**

1. Prisma Schema更新
   - 添加Review模型
   - 更新User模型（添加reviews关系）
   - 更新Doctor模型（添加reviews关系）

2. Server Actions (src/lib/actions/reviews.ts)
   - createReview(doctorId, rating, comment) - 创建评论
   - getDoctorReviews(doctorId) - 获取医生的所有评论和平均分
   - deleteReview(id) - 删除评论（可选）

3. UI组件
   - ReviewForm - 评论表单（包含星级选择和文本输入）
   - ReviewList - 评论列表展示
   - StarRating - 星级显示组件

4. 页面集成
   - 在医生详情页（创建 src/app/doctors/[id]/page.tsx）显示
   - 只有登录用户可以评论
   - 显示所有评论列表

请提供：
1. 完整的Prisma Schema定义
2. 迁移命令
3. Server Actions完整代码
4. ReviewForm组件代码（使用React Hook Form + Zod验证）
5. ReviewList组件代码
6. 医生详情页面代码
7. 错误处理（重复评论、未登录等）

**技术栈：**
- Next.js 15 App Router
- Prisma ORM
- Clerk认证
- Shadcn/ui组件
- TypeScript
```

### 预期输出
AI会提供完整的代码实现，包括所有文件的创建和修改

---

## 2. 修改登录页面样式

### 场景描述
自定义Clerk登录/注册页面的外观，使其更符合品牌风格

### 完整提示词

```
我想自定义DentWise的登录页面样式：

**当前状态：**
- 使用Clerk默认的SignIn/SignUp组件
- 文件位置：
  - src/app/(auth)/sign-in/[[...sign-in]]/page.tsx
  - src/app/(auth)/sign-up/[[...sign-up]]/page.tsx

**期望样式：**
1. 品牌颜色
   - 主色：#2563eb（蓝色）
   - 按钮hover色：#1e40af

2. 卡片样式
   - 添加阴影：shadow-2xl
   - 圆角：rounded-2xl
   - 背景：白色

3. 布局
   - 居中显示
   - 添加品牌Logo在顶部
   - 添加背景渐变

4. 额外元素
   - 页面标题："欢迎来到DentWise"
   - 副标题："专业的牙科健康管理平台"
   - 底部链接："需要帮助？"

**需要实现：**
1. 更新SignIn页面
   - 自定义appearance配置
   - 添加页面包裹布局
   - 添加品牌元素

2. 更新SignUp页面
   - 保持与SignIn一致的风格

3. 创建共享布局
   - 背景渐变
   - Logo展示
   - 响应式设计

请提供：
1. 更新后的sign-in/page.tsx完整代码
2. 更新后的sign-up/page.tsx完整代码
3. 如果需要，提供共享的AuthLayout组件
4. Clerk appearance配置的详细说明
5. Tailwind样式类的使用

**参考Clerk文档：**
https://clerk.com/docs/components/customization/overview
```

---

## 3. 添加邮件通知

### 场景描述
当用户完成预约后，自动发送确认邮件

### 完整提示词

```
我想在DentWise中添加预约确认邮件功能：

**功能需求：**
当用户成功创建预约后，系统自动发送一封确认邮件

**邮件内容：**
- 标题："预约确认 - DentWise"
- 内容包含：
  - 问候语（用户姓名）
  - 预约详情（医生、日期、时间）
  - 预约编号
  - 温馨提示（提前10分钟到达）
  - 取消/修改链接（可选）

**技术要求：**
- 使用Resend服务
- HTML格式邮件
- 美观的样式
- 移动端友好

**需要实现：**

1. 环境配置
   - RESEND_API_KEY配置说明
   - 如何注册Resend账户

2. 邮件发送函数 (src/lib/email.ts)
   ```typescript
   sendAppointmentConfirmation({
     to: string,            // 收件人邮箱
     userName: string,      // 用户姓名
     doctorName: string,    // 医生姓名
     date: Date,            // 预约日期
     appointmentId: string  // 预约ID
   })
   ```

3. 集成到预约流程
   - 在createAppointment Server Action中调用
   - 只在预约成功后发送
   - 错误处理（发送失败不影响预约创建）

4. 邮件模板
   - HTML结构
   - 内联CSS样式
   - 响应式设计

请提供：
1. Resend注册和配置步骤
2. src/lib/email.ts完整代码
3. 更新后的createAppointment函数
4. 精美的HTML邮件模板
5. 错误处理逻辑
6. 如何测试邮件发送

**示例数据：**
```
用户: 张三
邮箱: zhang@example.com
医生: 李医生
日期: 2025年12月15日 14:00
预约ID: appt_abc123
```
```

---

## 4. 数据导出Excel

### 场景描述
管理员可以将预约数据导出为Excel文件

### 完整提示词

```
我想在DentWise管理员面板添加数据导出功能：

**功能需求：**
管理员点击"导出"按钮，下载包含所有预约数据的Excel文件

**导出数据字段：**
| 列名 | 数据来源 | 格式 |
|------|---------|------|
| 预约编号 | appointment.id | 文本 |
| 患者姓名 | user.firstName + lastName | 文本 |
| 患者邮箱 | user.email | 文本 |
| 医生姓名 | doctor.name | 文本 |
| 医生专科 | doctor.speciality | 文本 |
| 预约时间 | appointment.date | 2025-12-15 14:00 |
| 状态 | appointment.status | 已确认/待处理/已取消 |
| 创建时间 | appointment.createdAt | 2025-12-01 10:30 |

**技术要求：**
- 使用xlsx库
- 服务端生成Excel
- 前端触发下载
- 文件名包含日期：appointments_2025-12-01.xlsx

**需要实现：**

1. 安装依赖
   ```bash
   npm install xlsx
   ```

2. Server Action (src/lib/actions/export.ts)
   ```typescript
   exportAppointments(): Promise<{
     buffer: number[],  // Excel文件buffer转数组
     filename: string   // 文件名
   }>
   ```

3. 管理员页面按钮
   - 位置：src/app/admin/page.tsx
   - 点击调用Server Action
   - 触发浏览器下载

4. 样式和用户体验
   - 加载状态提示
   - 成功/失败反馈
   - 按钮样式

请提供：
1. 完整的exportAppointments Server Action代码
2. 如何在前端触发下载的代码
3. 管理员页面的导出按钮组件
4. 如何处理大量数据（分页导出，如果需要）
5. Excel表格样式配置（列宽、标题加粗等）

**额外需求（可选）：**
- 支持筛选导出（按日期范围、按状态）
- 导出前预览数据
```

---

## 5. 添加搜索功能

### 场景描述
在医生列表页面添加搜索框，用户可以按姓名或专科搜索医生

### 完整提示词

```
我想在DentWise的医生列表页面添加搜索功能：

**功能需求：**
1. 顶部显示搜索框
2. 用户输入医生姓名或专科
3. 实时过滤医生列表
4. 无结果时显示提示

**页面信息：**
- 页面路径：src/app/doctors/page.tsx（需创建）
- 数据来源：getDoctors() Server Action

**搜索逻辑：**
- 搜索字段：医生姓名(name)和专科(speciality)
- 搜索方式：包含匹配（不区分大小写）
- 搜索时机：用户输入时实时搜索（前端过滤）

**UI要求：**
1. 搜索框
   - 使用Shadcn/ui的Input组件
   - 占位符："搜索医生姓名或专科..."
   - 带搜索图标

2. 医生列表
   - 卡片网格布局
   - 每张卡片显示：头像、姓名、专科、评分
   - 响应式：桌面3列，平板2列，手机1列

3. 无结果状态
   - 显示："未找到匹配的医生"
   - 提示清空搜索或更换关键词

**需要实现：**

1. 医生列表页面 (src/app/doctors/page.tsx)
   - 服务端获取所有医生
   - 客户端搜索过滤

2. 搜索组件 (src/components/DoctorSearch.tsx)
   - 搜索输入框
   - 搜索逻辑
   - 结果展示

3. 医生卡片组件 (src/components/DoctorCard.tsx)
   - 头像、姓名、专科
   - 点击查看详情

请提供：
1. src/app/doctors/page.tsx完整代码
2. DoctorSearch组件代码
3. DoctorCard组件代码
4. 搜索过滤函数实现
5. 如何在Navbar添加"医生"链接

**示例数据：**
```typescript
const doctors = [
  { id: '1', name: '李医生', speciality: '口腔正畸', imageUrl: '/dr1.jpg' },
  { id: '2', name: '王医生', speciality: '种植牙', imageUrl: '/dr2.jpg' },
  { id: '3', name: '张医生', speciality: '儿童牙科', imageUrl: '/dr3.jpg' },
]
```
```

---

## 6. 实现深色模式

### 场景描述
用户可以切换浅色和深色主题

### 完整提示词

```
我想在DentWise中添加深色模式功能：

**功能需求：**
1. 用户可以点击按钮切换主题
2. 主题选择保存到浏览器（下次访问记住）
3. 支持跟随系统主题
4. 所有页面和组件适配深色模式

**技术方案：**
- 使用next-themes库
- Tailwind CSS的dark:类名
- 主题切换按钮在导航栏

**需要实现：**

1. 安装依赖
   ```bash
   npm install next-themes
   ```

2. 配置ThemeProvider
   - 创建src/components/providers/ThemeProvider.tsx
   - 在layout.tsx中使用

3. 配置Tailwind
   - 启用darkMode: 'class'
   - 确保所有组件支持深色样式

4. 主题切换按钮
   - 位置：Navbar右上角
   - 图标：🌙（深色）、☀️（浅色）
   - 点击切换主题

5. 样式适配
   - 主要颜色：
     - 背景：浅色模式白色，深色模式#1a1a1a
     - 文字：浅色模式黑色，深色模式白色
     - 卡片：浅色模式白色，深色模式#2a2a2a

请提供：
1. ThemeProvider组件代码
2. 更新后的layout.tsx
3. ThemeToggle按钮组件代码
4. Tailwind配置更新
5. 主要组件的深色样式示例（如Card、Button、Input）
6. 如何在Navbar中集成ThemeToggle

**参考示例：**
```tsx
// 组件中使用深色样式
<div className="bg-white dark:bg-gray-900 text-black dark:text-white">
  内容
</div>
```
```

---

## 7. 添加预约提醒

### 场景描述
在预约前24小时自动发送邮件提醒

### 完整提示词

```
我想在DentWise中添加自动预约提醒功能：

**功能需求：**
1. 每天自动检查未来24小时的预约
2. 给相关用户发送提醒邮件
3. 只提醒状态为"已确认"的预约
4. 每个预约只提醒一次

**技术方案：**
使用Vercel Cron Jobs实现定时任务

**提醒邮件内容：**
- 标题："预约提醒 - DentWise"
- 内容：
  - 问候语
  - 提醒时间（明天14:00）
  - 医生信息
  - 准备事项
  - 如何取消预约

**需要实现：**

1. 数据库修改
   - 在Appointment表添加reminderSent字段（Boolean，默认false）
   - 运行迁移

2. Cron Job API (src/app/api/cron/send-reminders/route.ts)
   - 查询24小时内的预约
   - 过滤未发送提醒的
   - 发送邮件
   - 更新reminderSent标志

3. 配置Vercel Cron
   - 创建vercel.json
   - 设置每天运行时间（如早上9点）
   - 配置CRON_SECRET

4. 提醒邮件模板
   - 创建sendReminderEmail函数
   - HTML邮件模板

5. 安全措施
   - 验证CRON_SECRET
   - 错误处理和日志

请提供：
1. Prisma Schema更新（添加reminderSent字段）
2. 迁移命令
3. Cron Job API完整代码
4. vercel.json配置
5. sendReminderEmail函数代码
6. 如何本地测试Cron Job
7. 如何在Vercel部署后验证

**环境变量：**
```
CRON_SECRET=your_secret_key
```
```

---

## 8. 创建管理员报表

### 场景描述
管理员仪表板显示数据统计图表

### 完整提示词

```
我想在DentWise管理员面板添加数据报表：

**报表需求：**

1. 统计卡片（4个）
   - 总用户数
   - 总医生数
   - 本月预约数
   - 待处理预约数

2. 图表（3个）
   - 柱状图：每月预约数量趋势（最近6个月）
   - 饼图：预约状态分布（已确认/待处理/已取消）
   - 折线图：用户增长趋势（最近6个月）

**技术方案：**
- 使用Recharts库（React图表库）
- 数据通过Server Actions获取

**需要实现：**

1. 安装依赖
   ```bash
   npm install recharts
   ```

2. Server Actions (src/lib/actions/stats.ts)
   ```typescript
   // 获取统计数据
   getAdminStats(): Promise<{
     totalUsers: number,
     totalDoctors: number,
     monthlyAppointments: number,
     pendingAppointments: number
   }>

   // 获取月度预约数据
   getMonthlyAppointments(): Promise<{
     month: string,
     count: number
   }[]>

   // 获取状态分布
   getStatusDistribution(): Promise<{
     status: string,
     count: number
   }[]>
   ```

3. 报表组件
   - StatsCards - 统计卡片组件
   - MonthlyChart - 月度趋势柱状图
   - StatusPieChart - 状态饼图

4. 管理员页面更新
   - 在src/app/admin/page.tsx集成报表
   - 布局：顶部卡片，下方图表

**样式要求：**
- 卡片有图标和颜色区分
- 图表有标题和说明
- 响应式布局
- 加载状态

请提供：
1. src/lib/actions/stats.ts完整代码（包含所有统计查询）
2. StatsCards组件代码
3. MonthlyChart组件代码
4. StatusPieChart组件代码
5. 更新后的admin/page.tsx
6. 如何处理空数据情况

**示例数据：**
```typescript
// 月度数据
[
  { month: '2025-07', count: 45 },
  { month: '2025-08', count: 52 },
  { month: '2025-09', count: 48 },
]

// 状态分布
[
  { status: '已确认', count: 120 },
  { status: '待处理', count: 30 },
  { status: '已取消', count: 15 },
]
```
```

---

## 💡 使用技巧

### 1. 如何选择合适的场景

```
遇到需求时：
1. 浏览目录，找到最接近的场景
2. 阅读场景描述，确认是否匹配
3. 复制完整提示词，修改具体参数
4. 发送给AI获取实现代码
```

### 2. 如何修改场景

```
如果场景不完全匹配：
1. 使用最接近的场景作为基础
2. 在"功能需求"部分修改
3. 在"需要实现"部分增删
4. 提供更具体的示例数据
```

### 3. 如何组合场景

```
实现复杂功能时：
1. 拆分成多个子场景
2. 逐个实现
3. 最后整合

例如："添加评论+评分统计+管理员审核"
→ 先实现"添加评论"
→ 再实现统计和审核功能
→ 最后整合
```

---

## 📋 场景清单

已包含场景：
- ✅ 评论系统
- ✅ 登录样式
- ✅ 邮件通知
- ✅ Excel导出
- ✅ 搜索功能
- ✅ 深色模式
- ✅ 预约提醒
- ✅ 管理报表

更多场景敬请期待，或在社区贡献你的场景！

---

**文档信息：**
- 版本：v1.0
- 最后更新：2025-11-17
- 场景数量：8个

**反馈：** 如果你需要其他场景的提示词，请在Issues中提出！
