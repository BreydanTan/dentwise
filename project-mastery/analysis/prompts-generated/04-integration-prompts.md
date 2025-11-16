# 🔗 阶段4：集成测试与部署提示词
# Phase 4: Integration Testing & Deployment Prompts

> **目标：** 完成系统集成、测试验证和生产部署
> **预计时间：** 45-60分钟
> **前置条件：** 完成阶段1、2、3

---

## 提示词 4.1：完整功能集成测试

**目标：** 测试完整的用户流程

**前置条件：** 完成前3个阶段所有步骤

**技术规格：**
- 测试场景：用户注册 → 预约 → 邮件 → 管理
- 测试方法：手动端到端测试

**实现提示词（可直接给AI）：**
```
请帮我进行DentWise项目的完整集成测试，按以下流程操作：

## 测试流程1：用户注册和同步

步骤：
1. 访问 http://localhost:3000
2. 点击"Get Started Free"或"Sign In"
3. 使用Google或Email注册新账户
4. 成功登录后应自动跳转到 /dashboard
5. 打开Prisma Studio（npx prisma studio）
6. 检查users表中是否出现新用户记录
7. 验证clerkId, email, firstName字段是否正确

预期结果：
✅ 登录成功
✅ 自动跳转到Dashboard
✅ 用户数据同步到数据库
✅ 无控制台错误

---

## 测试流程2：医生管理（管理员）

前置条件：
- 登录的邮箱必须是 .env.local 中的 ADMIN_EMAIL

步骤：
1. 访问 /admin
2. 如果非管理员，应被重定向到 /dashboard
3. 管理员应看到医生列表和"Add Doctor"按钮
4. 点击"Add Doctor"
5. 填写表单：
   - Name: Dr. Sarah Johnson
   - Email: sarah.j@dentwise.com
   - Phone: (555) 123-4567
   - Speciality: Orthodontics
   - Gender: FEMALE
   - Active: Yes
6. 提交表单
7. 确认医生出现在列表中
8. 确认自动生成了头像（女性头像）
9. 点击"Edit"按钮测试更新功能
10. 修改医生信息并保存
11. 确认更改成功

预期结果：
✅ 管理员可以访问 /admin
✅ 可以创建新医生
✅ 头像自动生成
✅ 可以编辑医生信息
✅ 列表实时刷新

---

## 测试流程3：预约流程（3步）

步骤：
1. 访问 /appointments
2. 看到预约流程的3个步骤指示器

**步骤1：选择医生**
3. 看到可用医生列表（只显示isActive=true的医生）
4. 点击一个医生卡片选中
5. 点击"Continue"进入下一步

**步骤2：选择日期和时间**
6. 选择预约类型（如"Regular Checkup"）
7. 选择日期（未来5天之一）
8. 看到可用时间段（09:00-11:30, 14:00-16:30）
9. 已被预约的时间段应该被禁用
10. 选择一个可用时间
11. 填写就诊原因（可选）
12. 点击"Continue"

**步骤3：确认预约**
13. 看到完整的预约摘要
14. 确认医生、日期、时间、类型信息正确
15. 点击"Confirm Booking"

**预约成功**
16. 看到确认模态框
17. 收到确认邮件（检查邮箱）
18. 页面显示"已预约"列表，新预约出现
19. 在Prisma Studio确认appointments表有新记录

预期结果：
✅ 3步流程顺畅
✅ 已预约时间不可选
✅ 预约创建成功
✅ 邮件发送成功
✅ 数据库记录正确
✅ UI实时更新

---

## 测试流程4：Dashboard查看

步骤：
1. 访问 /dashboard
2. 确认WelcomeSection显示正确的问候和用户名
3. 确认"Dental Health Overview"显示：
   - Total Appointments: 1（刚创建的）
   - Completed Visits: 0
4. 确认"Next Appointment"显示刚创建的预约
5. 点击"Book Appointment"跳转到预约页面
6. 点击"AI Assistant"跳转到语音页面

预期结果：
✅ 统计数据正确
✅ 下一个预约显示正确
✅ 所有链接跳转正常

---

## 测试流程5：管理员更新预约状态

步骤：
1. 以管理员身份访问 /admin
2. 看到"Recent Appointments"部分
3. 找到刚创建的预约
4. 点击"Mark as Completed"
5. 确认状态更新为COMPLETED
6. 返回普通用户的 /dashboard
7. 确认"Completed Visits"增加到1

预期结果：
✅ 管理员可以更新状态
✅ 状态实时反映在用户Dashboard

---

## 测试流程6：邮件系统

检查收到的邮件：
✅ 发件人：DentWise <noreply@resend.dev>
✅ 主题：Appointment Confirmation - DentWise
✅ 内容包含：
   - 医生姓名
   - 预约日期
   - 预约时间
   - 服务类型
   - 价格
✅ 邮件格式美观（使用React Email模板）

---

## 测试流程7：错误处理

测试各种错误场景：
1. 尝试访问 /admin（非管理员用户）→ 应重定向到 /dashboard
2. 尝试创建重复邮箱的医生 → 应显示错误信息
3. 尝试预约已被占用的时间 → 应被禁用
4. 网络错误时 → 应显示友好的错误消息

预期结果：
✅ 所有错误场景都有适当的处理
✅ 错误消息清晰友好
✅ 无未捕获的异常

---

## 完整集成测试检查清单

请完成以上所有测试流程，并确认：

```
用户流程：
[✅] 注册登录正常
[✅] 用户同步到数据库
[✅] Dashboard显示正确
[✅] 预约流程完整（3步）
[✅] 预约成功创建
[✅] 邮件发送成功

管理员功能：
[✅] 管理员权限检查正常
[✅] 创建医生成功
[✅] 编辑医生成功
[✅] 查看所有预约
[✅] 更新预约状态

数据完整性：
[✅] 所有数据正确存储
[✅] 外键关系正确
[✅] 级联删除配置（可选测试）
[✅] 时间戳自动更新

UI/UX：
[✅] 响应式布局正常
[✅] 加载状态显示
[✅] 错误处理友好
[✅] 成功提示清晰
```

如果所有测试通过，进入下一个提示词：部署准备。
```

**验证步骤：**
1. 按照上述7个测试流程逐一执行
2. 记录所有发现的问题
3. 修复问题后重新测试
4. 确认所有检查项都打勾

**参考：** 03-frontend-analysis.md 第614-880行（用户流程）

---

## 提示词 4.2：环境变量安全检查

**目标：** 确保生产环境的环境变量配置正确

**前置条件：** 完成提示词 4.1

**技术规格：**
- 检查所有必需的环境变量
- 验证密钥格式
- 确认敏感信息不在Git中

**实现提示词（可直接给AI）：**
```
请帮我检查DentWise项目的环境变量配置：

## 步骤1：验证所有必需变量

检查.env.local文件是否包含所有必需变量：

必需变量清单：
[✅] NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY（以pk_开头）
[✅] CLERK_SECRET_KEY（以sk_开头）
[✅] DATABASE_URL（postgresql://格式）
[✅] NEXT_PUBLIC_VAPI_ASSISTANT_ID
[✅] NEXT_PUBLIC_VAPI_API_KEY
[✅] ADMIN_EMAIL（有效邮箱格式）
[✅] RESEND_API_KEY（以re_开头）
[✅] NEXT_PUBLIC_APP_URL

## 步骤2：格式验证

运行以下检查：
```bash
# 检查DATABASE_URL格式
echo $DATABASE_URL | grep -E "^postgresql://.*@.*:\d+/.*"

# 检查Clerk密钥格式
echo $NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY | grep "^pk_"
echo $CLERK_SECRET_KEY | grep "^sk_"

# 检查Resend密钥格式
echo $RESEND_API_KEY | grep "^re_"
```

## 步骤3：Git安全检查

确认.gitignore包含：
```
.env
.env*.local
.env.production
.env.development.local
```

运行检查：
```bash
git status
# .env.local 不应出现在待提交列表

git log --all --full-history -- .env.local
# 应该没有历史记录（如果有，需要清理Git历史）
```

## 步骤4：创建环境变量验证脚本（可选）

创建 scripts/check-env.js：
```javascript
const requiredEnvVars = [
  "NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY",
  "CLERK_SECRET_KEY",
  "DATABASE_URL",
  "NEXT_PUBLIC_VAPI_ASSISTANT_ID",
  "NEXT_PUBLIC_VAPI_API_KEY",
  "ADMIN_EMAIL",
  "RESEND_API_KEY",
  "NEXT_PUBLIC_APP_URL",
]

const missing = requiredEnvVars.filter((key) => !process.env[key])

if (missing.length > 0) {
  console.error("❌ Missing environment variables:")
  missing.forEach((key) => console.error(`  - ${key}`))
  process.exit(1)
}

console.log("✅ All environment variables are set!")
```

运行：
```bash
node scripts/check-env.js
```

## 步骤5：生产环境变量准备

创建 .env.production.example（用于部署平台）：
```
# 生产环境配置 - 替换为实际值

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_xxx
CLERK_SECRET_KEY=sk_live_xxx
DATABASE_URL=postgresql://prod_user:xxx@xxx.neon.tech/xxx
NEXT_PUBLIC_VAPI_ASSISTANT_ID=xxx
NEXT_PUBLIC_VAPI_API_KEY=xxx
ADMIN_EMAIL=admin@yourdomain.com
RESEND_API_KEY=re_xxx
NEXT_PUBLIC_APP_URL=https://yourdomain.com
```

注意：
⚠️ 生产环境应使用 Clerk 的 live 密钥（pk_live_, sk_live_）
⚠️ DATABASE_URL 应指向生产数据库
⚠️ NEXT_PUBLIC_APP_URL 应为实际域名
```

**验证步骤：**
1. 运行所有检查脚本
2. 确认所有环境变量存在且格式正确
3. 确认.env文件未被Git追踪
4. 准备好生产环境变量清单

**参考：** 04-security-analysis.md 第402-498行, 05-deployment-analysis.md 第256-272行

---

## 提示词 4.3：构建优化和检查

**目标：** 优化生产构建，检查包大小

**前置条件：** 完成提示词 4.2

**技术规格：**
- 构建命令：npm run build
- 检查包大小、类型错误、代码质量

**实现提示词（可直接给AI）：**
```
请帮我优化和检查DentWise项目的生产构建：

## 步骤1：运行生产构建

```bash
npm run build
```

这会执行：
1. prisma generate（生成Prisma客户端）
2. next build --turbopack（使用Turbopack构建）

观察输出：
- Route (app)：各页面的大小
- Route (pages)：API路由
- First Load JS：首次加载的JS大小

理想情况：
✅ 首次加载 < 300KB
✅ 无TypeScript错误
✅ 无构建警告

## 步骤2：分析包大小

安装分析工具（可选）：
```bash
npm install -D @next/bundle-analyzer
```

更新 next.config.ts：
```typescript
import type { NextConfig } from "next"

const withBundleAnalyzer = require("@next/bundle-analyzer")({
  enabled: process.env.ANALYZE === "true",
})

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      { hostname: "images.unsplash.com" },
      { hostname: "avatar.iran.liara.run" },
      { hostname: "img.clerk.com" },
    ],
    unoptimized: true,
  },
}

export default withBundleAnalyzer(nextConfig)
```

运行分析：
```bash
ANALYZE=true npm run build
```

检查大型依赖：
- @radix-ui 组件
- @clerk/nextjs
- recharts（如果使用图表）

优化建议：
- 使用动态导入延迟加载大型组件
- 只导入需要的Radix组件

## 步骤3：代码质量检查

运行Biome检查：
```bash
npm run lint
```

应该没有错误。如果有，修复后重新检查。

运行TypeScript类型检查：
```bash
npx tsc --noEmit
```

应该没有类型错误。

## 步骤4：性能优化建议

### 动态导入示例：
```typescript
// 对于大型图表组件
const Chart = dynamic(() => import("@/components/Chart"), {
  loading: () => <p>Loading...</p>,
  ssr: false,
})

// 对于仅在特定条件下使用的组件
const AdminPanel = dynamic(() => import("@/components/admin/AdminPanel"))
```

### 图片优化：
确保在生产环境启用Next.js图片优化：
```typescript
// next.config.ts
images: {
  remotePatterns: [...],
  unoptimized: false, // 生产环境改为false
  formats: ["image/webp", "image/avif"],
}
```

### 字体优化：
使用Next.js字体优化：
```typescript
// app/layout.tsx
import { Inter } from "next/font/google"

const inter = Inter({ subsets: ["latin"] })

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={inter.className}>
      {children}
    </html>
  )
}
```

## 步骤5：构建检查清单

完成构建后确认：

```
构建成功：
[✅] npm run build 无错误
[✅] 所有页面成功编译
[✅] 无TypeScript错误
[✅] 无Biome lint错误

性能指标：
[✅] 首次加载JS < 300KB
[✅] 各页面大小合理
[✅] 无过大的依赖包
[✅] 图片优化启用

代码质量：
[✅] 无console.log（生产环境）
[✅] 无any类型
[✅] 所有导入正确
[✅] 无未使用的变量
```

如果所有检查通过，准备部署。
```

**验证步骤：**
1. 运行 `npm run build` 成功
2. 检查构建输出无警告
3. 验证包大小合理
4. 确认代码质量检查通过

**参考：** 05-deployment-analysis.md 第29-192行, 第652-770行

---

## 提示词 4.4：数据库生产准备

**目标：** 准备生产数据库并初始化数据

**前置条件：** 完成提示词 4.3

**技术规格：**
- 数据库：PostgreSQL（推荐Neon或Supabase）
- 初始化：Prisma迁移

**实现提示词（可直接给AI）：**
```
请帮我准备DentWise的生产数据库：

## 步骤1：创建生产数据库

### 选项A：使用Neon（推荐）

1. 访问 https://neon.tech
2. 创建新项目：dentwise-production
3. 选择区域（推荐：美国东部或西部，或靠近用户的区域）
4. 复制连接字符串
5. 添加到生产环境变量

### 选项B：使用Supabase

1. 访问 https://supabase.com
2. 创建新项目：dentwise-production
3. 等待数据库初始化（约2分钟）
4. 进入 Settings → Database
5. 复制连接字符串（URI模式）
6. 添加到生产环境变量

## 步骤2：配置生产DATABASE_URL

生产环境的DATABASE_URL格式：
```
postgresql://user:password@host.region.provider.tech:5432/database?sslmode=require
```

⚠️ 确保包含 `?sslmode=require` 参数

## 步骤3：推送Schema到生产数据库

### 开发环境方式（快速）：
```bash
# 设置生产DATABASE_URL
export DATABASE_URL="postgresql://..."

# 推送schema
npx prisma db push

# 验证
npx prisma studio
```

### 生产环境方式（推荐）：
```bash
# 生成迁移文件
npx prisma migrate dev --name init

# 部署到生产
npx prisma migrate deploy
```

## 步骤4：创建种子数据（可选）

创建 prisma/seed.ts：
```typescript
import { PrismaClient } from "@prisma/client"

const prisma = new PrismaClient()

async function main() {
  console.log("Seeding database...")

  // 创建示例医生
  const doctor1 = await prisma.doctor.create({
    data: {
      name: "Dr. Sarah Johnson",
      email: "sarah.j@dentwise.com",
      phone: "(555) 123-4567",
      speciality: "Orthodontics",
      bio: "Specialized in braces and aligners with 15 years of experience",
      imageUrl: "https://avatar.iran.liara.run/public/girl?username=sarahjohnson",
      gender: "FEMALE",
      isActive: true,
    },
  })

  const doctor2 = await prisma.doctor.create({
    data: {
      name: "Dr. Michael Chen",
      email: "michael.c@dentwise.com",
      phone: "(555) 234-5678",
      speciality: "General Dentistry",
      bio: "Expert in preventive care and cosmetic dentistry",
      imageUrl: "https://avatar.iran.liara.run/public/boy?username=michaelchen",
      gender: "MALE",
      isActive: true,
    },
  })

  const doctor3 = await prisma.doctor.create({
    data: {
      name: "Dr. Emily Rodriguez",
      email: "emily.r@dentwise.com",
      phone: "(555) 345-6789",
      speciality: "Pediatric Dentistry",
      bio: "Gentle care for children with a friendly approach",
      imageUrl: "https://avatar.iran.liara.run/public/girl?username=emilyrodriguez",
      gender: "FEMALE",
      isActive: true,
    },
  })

  console.log("Created doctors:", { doctor1, doctor2, doctor3 })
  console.log("Seeding completed!")
}

main()
  .catch((e) => {
    console.error(e)
    process.exit(1)
  })
  .finally(async () => {
    await prisma.$disconnect()
  })
```

更新 package.json：
```json
{
  "prisma": {
    "seed": "tsx prisma/seed.ts"
  }
}
```

安装tsx（如果还没有）：
```bash
npm install -D tsx
```

运行种子：
```bash
npx prisma db seed
```

## 步骤5：数据库安全配置

### 连接池配置：
更新 DATABASE_URL 添加连接池参数：
```
postgresql://...?sslmode=require&connection_limit=10&pool_timeout=20
```

### 备份策略：
- Neon：自动每日备份（保留7天）
- Supabase：自动每日备份（保留7天）

手动备份：
```bash
# 导出Schema
npx prisma db pull

# 导出数据（使用pg_dump）
pg_dump $DATABASE_URL > backup-$(date +%Y%m%d).sql

# 恢复数据
psql $DATABASE_URL < backup-20251116.sql
```

## 步骤6：数据库检查清单

```
数据库创建：
[✅] 生产数据库已创建（Neon/Supabase）
[✅] DATABASE_URL已配置
[✅] SSL模式已启用

Schema部署：
[✅] Prisma schema已推送
[✅] 3张表已创建（users, doctors, appointments）
[✅] 枚举类型已创建
[✅] 索引和约束正确

种子数据（可选）：
[✅] 示例医生已创建
[✅] 数据验证正确

安全性：
[✅] 连接池配置
[✅] 备份策略已了解
[✅] 数据库访问限制（IP白名单）
```

完成后，数据库已准备好生产部署。
```

**验证步骤：**
1. 成功连接到生产数据库
2. Schema正确部署
3. 种子数据创建成功
4. 使用Prisma Studio验证

**参考：** 05-deployment-analysis.md 第579-649行, 01-database-analysis.md 第651-675行

---

## 提示词 4.5：Vercel部署（推荐平台）

**目标：** 部署到Vercel生产环境

**前置条件：** 完成提示词 4.4

**技术规格：**
- 平台：Vercel
- 部署方式：Git连接自动部署
- 域名：自动生成或自定义

**实现提示词（可直接给AI）：**
```
请帮我将DentWise部署到Vercel：

## 步骤1：准备Git仓库

确保代码已推送到GitHub：
```bash
git add .
git commit -m "Production ready"
git push origin main
```

## 步骤2：在Vercel创建项目

1. 访问 https://vercel.com
2. 点击 "Add New Project"
3. 导入GitHub仓库：dentwise
4. 框架预设：Next.js（自动检测）

## 步骤3：配置构建设置

Vercel会自动检测，确认以下配置：
- Framework Preset: Next.js
- Root Directory: ./
- Build Command: `npm run build`
- Output Directory: `.next`
- Install Command: `npm install`

## 步骤4：配置环境变量

在Vercel项目设置中添加所有环境变量：

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_xxx
CLERK_SECRET_KEY=sk_live_xxx
DATABASE_URL=postgresql://...
NEXT_PUBLIC_VAPI_ASSISTANT_ID=xxx
NEXT_PUBLIC_VAPI_API_KEY=xxx
ADMIN_EMAIL=admin@yourdomain.com
RESEND_API_KEY=re_xxx
NEXT_PUBLIC_APP_URL=https://your-app.vercel.app
```

⚠️ 重要提示：
- 使用Clerk的 **live** 密钥（pk_live_, sk_live_）
- DATABASE_URL指向生产数据库
- NEXT_PUBLIC_APP_URL使用Vercel分配的域名

## 步骤5：触发部署

1. 点击 "Deploy"
2. Vercel会自动：
   - 安装依赖
   - 运行prisma generate
   - 运行next build
   - 部署到全球CDN
3. 等待构建完成（约2-3分钟）

## 步骤6：验证部署

部署成功后：
1. 访问Vercel分配的URL（如：dentwise.vercel.app）
2. 测试登录流程
3. 测试预约流程
4. 检查邮件发送
5. 测试管理员功能

## 步骤7：配置自定义域名（可选）

在Vercel项目设置中：
1. 进入 Domains
2. 添加自定义域名（如：dentwise.com）
3. 按照指引配置DNS
4. 等待SSL证书自动生成（约5分钟）

更新环境变量：
```
NEXT_PUBLIC_APP_URL=https://dentwise.com
```

重新部署（Vercel会自动检测环境变量变化）

## 步骤8：配置Clerk域名

在Clerk Dashboard中：
1. 进入 Domains
2. 添加生产域名：dentwise.vercel.app（或自定义域名）
3. 更新授权的回调URL

## 步骤9：配置自动部署

Vercel默认配置：
- 推送到 `main` 分支 → 自动部署到生产
- 推送到其他分支 → 自动部署到预览环境
- 打开PR → 自动生成预览链接

可以在Vercel项目设置中自定义。

## 步骤10：监控和日志

Vercel提供：
- **Analytics**：访问统计、性能指标
- **Logs**：实时日志查看
- **Deployments**：部署历史

启用 Vercel Analytics（可选）：
```bash
npm install @vercel/analytics
```

在 layout.tsx 添加：
```typescript
import { Analytics } from "@vercel/analytics/react"

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  )
}
```

## Vercel部署检查清单

```
准备工作：
[✅] 代码推送到GitHub
[✅] 生产数据库已准备
[✅] 环境变量已准备

Vercel配置：
[✅] 项目已创建并连接GitHub
[✅] 构建设置正确
[✅] 所有环境变量已添加
[✅] 使用live密钥（Clerk）

部署验证：
[✅] 构建成功无错误
[✅] 网站可访问
[✅] 登录功能正常
[✅] 预约功能正常
[✅] 邮件发送正常
[✅] 管理员功能正常

优化配置：
[✅] 自定义域名（可选）
[✅] Analytics启用
[✅] 自动部署配置
[✅] SSL证书正常
```

恭喜！DentWise已成功部署到生产环境。
```

**验证步骤：**
1. 访问生产URL
2. 完整测试所有功能
3. 检查性能指标
4. 确认自动部署工作

**参考：** 05-deployment-analysis.md 第312-362行

---

## 提示词 4.6：Sevalla部署（备选平台）

**目标：** 部署到Sevalla免费层

**前置条件：** 完成提示词 4.4

**技术规格：**
- 平台：Sevalla
- 特点：免费层、内置PostgreSQL

**实现提示词（可直接给AI）：**
```
请帮我将DentWise部署到Sevalla（免费层友好平台）：

## 步骤1：创建Sevalla账户

1. 访问 Sevalla Dashboard
2. 注册新账户（免费）
3. 验证邮箱

## 步骤2：创建新项目

1. 点击 "New Project"
2. 选择 "Import from Git"
3. 连接GitHub账户
4. 选择 dentwise 仓库
5. 选择 main 分支

## 步骤3：配置构建设置

```
Framework:          Next.js
Build Command:      npm run build
Output Directory:   .next
Install Command:    npm install
Node Version:       20.x
```

## 步骤4：添加PostgreSQL数据库（可选）

Sevalla提供内置PostgreSQL：
1. 在项目设置中添加 PostgreSQL 插件
2. 选择免费层
3. 数据库会自动创建
4. DATABASE_URL会自动添加到环境变量

或者使用外部数据库（Neon/Supabase），手动添加DATABASE_URL

## 步骤5：配置环境变量

添加所有环境变量：
```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_xxx
CLERK_SECRET_KEY=sk_live_xxx
DATABASE_URL=postgresql://...
NEXT_PUBLIC_VAPI_ASSISTANT_ID=xxx
NEXT_PUBLIC_VAPI_API_KEY=xxx
ADMIN_EMAIL=admin@yourdomain.com
RESEND_API_KEY=re_xxx
NEXT_PUBLIC_APP_URL=https://your-app.sevalla.app
```

## 步骤6：初始化数据库

在Sevalla Dashboard的终端中执行：
```bash
npx prisma db push
npx prisma db seed  # 如果有种子数据
```

## 步骤7：部署

1. 点击 "Deploy"
2. Sevalla会自动构建和部署
3. 等待完成（约3-5分钟）

## 步骤8：验证部署

访问生成的URL（如：dentwise.sevalla.app）并测试所有功能

## Sevalla部署检查清单

```
[✅] Sevalla项目已创建
[✅] GitHub仓库已连接
[✅] 构建设置正确
[✅] 环境变量已配置
[✅] 数据库已初始化
[✅] 部署成功
[✅] 网站可访问
[✅] 所有功能正常
```
```

**验证步骤：**
（同Vercel部署验证）

**参考：** 05-deployment-analysis.md 第233-310行

---

## 提示词 4.7：生产监控和维护

**目标：** 设置监控、日志和错误追踪

**前置条件：** 完成部署（Vercel或Sevalla）

**技术规格：**
- 错误追踪：Sentry
- 日志：Vercel Logs或第三方服务
- 监控：Uptime监控

**实现提示词（可直接给AI）：**
```
请帮我设置DentWise的生产监控：

## 步骤1：集成Sentry错误追踪（推荐）

### 安装Sentry：
```bash
npm install @sentry/nextjs
```

### 初始化Sentry：
```bash
npx @sentry/wizard@latest -i nextjs
```

按照向导完成配置，会自动创建：
- `sentry.client.config.ts`
- `sentry.server.config.ts`
- `sentry.edge.config.ts`

### 获取Sentry DSN：
1. 访问 https://sentry.io
2. 创建新项目（Next.js）
3. 复制DSN
4. 添加到环境变量：`NEXT_PUBLIC_SENTRY_DSN`

### 测试错误捕获：
```typescript
// 在任意组件中测试
throw new Error("Test error for Sentry")
```

在Sentry Dashboard查看错误报告

## 步骤2：配置日志记录

### 选项A：使用Vercel Logs（如果在Vercel部署）
- 自动启用，无需配置
- 在Vercel Dashboard查看实时日志

### 选项B：使用结构化日志（推荐）
```bash
npm install pino pino-pretty
```

创建 `src/lib/logger.ts`：
```typescript
import pino from "pino"

export const logger = pino({
  level: process.env.LOG_LEVEL || "info",
  browser: {
    asObject: true,
  },
  ...(process.env.NODE_ENV === "development" && {
    transport: {
      target: "pino-pretty",
      options: {
        colorize: true,
      },
    },
  }),
})
```

使用：
```typescript
import { logger } from "@/lib/logger"

logger.info("User logged in", { userId })
logger.error("Failed to create appointment", { error })
```

## 步骤3：性能监控

### Vercel Analytics（免费）：
```bash
npm install @vercel/analytics
```

在 layout.tsx 添加：
```typescript
import { Analytics } from "@vercel/analytics/react"
import { SpeedInsights } from "@vercel/speed-insights/next"

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
        <SpeedInsights />
      </body>
    </html>
  )
}
```

## 步骤4：正常运行时间监控

### 选项A：UptimeRobot（免费）
1. 访问 https://uptimerobot.com
2. 创建新监控
3. 类型：HTTPS
4. URL：你的生产域名
5. 检查间隔：5分钟
6. 配置告警邮箱

### 选项B：Vercel内置监控
- 在Vercel Dashboard查看
- 自动检测故障

## 步骤5：数据库监控

### Neon Dashboard：
- 查看连接数
- 查看查询性能
- 设置告警阈值

### Supabase Dashboard：
- Database Health
- Query Performance
- Storage Usage

## 步骤6：配置告警

### Sentry告警：
1. 在Sentry项目设置
2. 配置告警规则
3. 添加通知渠道（邮箱、Slack等）

### 数据库告警：
1. 在数据库提供商Dashboard
2. 设置连接数告警
3. 设置存储空间告警

## 监控检查清单

```
错误追踪：
[✅] Sentry已集成
[✅] 错误能正确捕获
[✅] 告警已配置

日志记录：
[✅] 日志系统已配置
[✅] 可以查看实时日志
[✅] 日志级别正确

性能监控：
[✅] Analytics已启用
[✅] 核心Web指标正常
[✅] 页面加载速度 < 3秒

可用性监控：
[✅] Uptime监控已配置
[✅] 告警邮箱已设置
[✅] 检查间隔合理

数据库监控：
[✅] 连接数正常
[✅] 查询性能良好
[✅] 存储空间充足
```

定期检查：
- 每天：查看错误报告
- 每周：查看性能指标
- 每月：查看资源使用情况
```

**验证步骤：**
1. 触发测试错误，确认Sentry捕获
2. 检查日志输出正常
3. 验证Analytics数据收集
4. 确认告警通知工作

**参考：** 05-deployment-analysis.md 第809-814行, 04-security-analysis.md 第597-625行

---

## 阶段4完成检查清单

完成所有提示词后，确认生产环境已就绪：

```
集成测试：
[✅] 所有用户流程测试通过
[✅] 管理员功能正常
[✅] 邮件系统工作
[✅] 错误处理正确

环境配置：
[✅] 所有环境变量正确
[✅] 无敏感信息泄露
[✅] Git安全检查通过

构建优化：
[✅] 生产构建成功
[✅] 包大小合理（< 300KB首次加载）
[✅] 无TypeScript错误
[✅] 代码质量良好

数据库：
[✅] 生产数据库已创建
[✅] Schema已部署
[✅] 种子数据已添加（可选）
[✅] 备份策略已了解

部署：
[✅] 已部署到Vercel/Sevalla
[✅] 网站可访问
[✅] 所有功能正常
[✅] 自定义域名（可选）

监控：
[✅] 错误追踪已配置（Sentry）
[✅] 日志系统可用
[✅] 性能监控启用
[✅] Uptime监控配置
[✅] 告警已设置
```

---

## 项目完成！

恭喜！你已成功从零开始重建并部署DentWise项目。

**总结：**
- **阶段1**：基础设施搭建 ✅
- **阶段2**：后端实现 ✅
- **阶段3**：前端实现 ✅
- **阶段4**：集成测试与部署 ✅

**下一步建议：**
1. 添加更多测试（单元测试、E2E测试）
2. 实现更多功能（通知系统、数据分析等）
3. 优化性能（图片优化、代码分割等）
4. 增强安全性（速率限制、CSP头等）
5. 改进用户体验（动画、交互反馈等）

**资源链接：**
- 项目文档：`project-mastery/analysis/`
- 部署文档：05-deployment-analysis.md
- 安全文档：04-security-analysis.md

---

**文档版本：** 1.0
**生成日期：** 2025-11-16
**基于分析：** 04-security-analysis.md, 05-deployment-analysis.md
