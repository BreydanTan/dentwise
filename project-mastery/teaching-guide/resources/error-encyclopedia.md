# 📚 错误百科 | Error Encyclopedia

> **文档用途：** 收录DentWise开发中最常见的20个错误及解决方案
> **适用对象：** 遇到错误的所有开发者
> **使用方式：** 搜索错误信息，查看解决方案

---

## 📖 目录 | Table of Contents

### 环境和安装错误
1. [Node版本不兼容](#1-node版本不兼容)
2. [npm install失败](#2-npm-install失败)
3. [端口被占用](#3-端口被占用)

### TypeScript错误
4. [Property不存在](#4-property不存在)
5. [Type不可赋值](#5-type不可赋值)
6. [Cannot find module](#6-cannot-find-module)

### Next.js错误
7. [useXXX hooks错误](#7-usexxx-hooks错误)
8. [Hydration错误](#8-hydration错误)
9. [Server Component错误](#9-server-component错误)

### 数据库错误
10. [Prisma连接失败](#10-prisma连接失败)
11. [外键约束失败](#11-外键约束失败)
12. [唯一约束冲突](#12-唯一约束冲突)

### 认证错误
13. [Clerk Session未找到](#13-clerk-session未找到)
14. [Middleware重定向循环](#14-middleware重定向循环)

### API错误
15. [CORS错误](#15-cors错误)
16. [401未授权](#16-401未授权)
17. [500服务器错误](#17-500服务器错误)

### 运行时错误
18. [Cannot read property of undefined](#18-cannot-read-property-of-undefined)
19. [Maximum update depth exceeded](#19-maximum-update-depth-exceeded)
20. [Memory leak警告](#20-memory-leak警告)

---

## 环境和安装错误

### 1. Node版本不兼容

#### ❌ 错误示例
```
error: This project requires Node.js version 20.0.0 or higher
```

#### 💡 什么意思
DentWise需要Node.js 20或更高版本，你当前的版本太低了

#### ✅ 怎么解决

**方案1：升级Node.js（推荐）**
```bash
# 查看当前版本
node -v

# 访问 https://nodejs.org/ 下载LTS版本

# 验证升级
node -v  # 应该显示 v20.x.x 或更高
```

**方案2：使用nvm管理多版本**
```bash
# 安装nvm: https://github.com/nvm-sh/nvm

# 安装Node 20
nvm install 20

# 使用Node 20
nvm use 20
```

#### 🎯 AI帮助提示词
```
我的Node版本是[当前版本]，DentWise需要20+，请告诉我：
1. 如何安全升级Node.js（不影响其他项目）
2. 升级步骤
3. 如何验证升级成功
操作系统：[Windows/Mac/Linux]
```

#### 🛡️ 预防措施
- 开始项目前先检查Node版本
- 定期更新Node.js到LTS版本

---

### 2. npm install失败

#### ❌ 错误示例
```
npm ERR! code ENETUNREACH
npm ERR! errno ENETUNREACH
npm ERR! network request failed
```

或

```
npm ERR! code EACCES
npm ERR! errno -13
npm ERR! EACCES: permission denied
```

#### 💡 什么意思
**情况1**：网络问题，无法访问npm仓库
**情况2**：权限问题，无法写入文件

#### ✅ 怎么解决

**情况1：网络问题**
```bash
# 使用国内镜像（淘宝镜像）
npm install --registry=https://registry.npmmirror.com

# 或永久配置
npm config set registry https://registry.npmmirror.com

# 验证
npm config get registry
```

**情况2：权限问题**

Windows:
```bash
# 以管理员身份运行PowerShell
# 然后运行 npm install
```

Mac/Linux:
```bash
# 不要使用sudo！修改npm目录权限
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'

# 添加到PATH（在 ~/.bashrc 或 ~/.zshrc）
export PATH=~/.npm-global/bin:$PATH

# 重新加载配置
source ~/.bashrc  # 或 source ~/.zshrc
```

#### 🎯 AI帮助提示词
```
我运行npm install时报错：
[粘贴完整错误信息]

操作系统：[系统]
已尝试：[你的尝试]

请帮我解决。
```

#### 🛡️ 预防措施
- 配置npm镜像源
- 不要使用sudo运行npm
- 定期清理npm缓存：`npm cache clean --force`

---

### 3. 端口被占用

#### ❌ 错误示例
```
Error: listen EADDRINUSE: address already in use :::3000
```

#### 💡 什么意思
端口3000已经被其他程序占用了

#### ✅ 怎么解决

**方案1：结束占用进程**

Windows:
```bash
# 查找占用3000端口的进程
netstat -ano | findstr :3000

# 结束进程（PID是上一步得到的进程ID）
taskkill /PID <PID> /F
```

Mac/Linux:
```bash
# 查找并结束进程
lsof -ti:3000 | xargs kill -9
```

**方案2：使用其他端口**
```bash
# 使用3001端口
npm run dev -- -p 3001

# 访问 http://localhost:3001
```

#### 🎯 AI帮助提示词
```
我的3000端口被占用，系统是[Windows/Mac/Linux]，
请给我完整的命令来：
1. 查找占用进程
2. 结束进程
3. 验证端口已释放
```

#### 🛡️ 预防措施
- 关闭开发服务器后确认进程结束
- 使用专用端口（如3001）避免冲突

---

## TypeScript错误

### 4. Property不存在

#### ❌ 错误示例
```typescript
Property 'appointments' does not exist on type 'User'
```

#### 💡 什么意思
你试图访问User类型上不存在的appointments属性

#### ✅ 怎么解决

**原因1：忘记include关联数据**
```typescript
// ❌ 错误
const user = await prisma.user.findUnique({
  where: { id }
})
user.appointments  // appointments不存在！

// ✅ 正确
const user = await prisma.user.findUnique({
  where: { id },
  include: { appointments: true }  // 包含关联数据
})
user.appointments  // 现在存在了
```

**原因2：类型定义不完整**
```typescript
// ❌ 自定义类型遗漏字段
type User = {
  id: string
  email: string
  // 缺少 appointments
}

// ✅ 使用Prisma生成的类型
import { User } from '@prisma/client'
// 或者添加完整定义
type UserWithAppointments = User & {
  appointments: Appointment[]
}
```

#### 🎯 AI帮助提示词
```
我的代码报错：Property 'X' does not exist on type 'Y'

代码：
[粘贴出错代码]

Prisma查询：
[粘贴查询代码]

请帮我：
1. 分析原因
2. 提供修复代码
```

#### 🛡️ 预防措施
- 使用Prisma生成的类型
- 需要关联数据时记得include
- 安装VS Code的Prisma扩展获得智能提示

---

### 5. Type不可赋值

#### ❌ 错误示例
```typescript
Type 'string | undefined' is not assignable to type 'string'
```

#### 💡 什么意思
你试图把可能是undefined的值赋给一个必须是string的变量

#### ✅ 怎么解决

**方案1：添加空值检查**
```typescript
// ❌ 错误
const email: string = user.email  // user.email可能是undefined

// ✅ 方案1：条件检查
if (user.email) {
  const email: string = user.email  // 现在TypeScript知道它不是undefined
}

// ✅ 方案2：使用非空断言（确定不为空时）
const email: string = user.email!

// ✅ 方案3：提供默认值
const email: string = user.email || 'default@example.com'

// ✅ 方案4：使用可选类型
const email: string | undefined = user.email
```

**方案2：修改类型定义**
```typescript
// 如果email确实可能为空，允许undefined
type User = {
  email: string | undefined  // 或 string | null
}
```

#### 🎯 AI帮助提示词
```
TypeScript类型错误：
Type 'X' is not assignable to type 'Y'

代码：
[粘贴代码]

请帮我：
1. 解释为什么类型不兼容
2. 提供3种解决方案
3. 推荐最佳方案
```

#### 🛡️ 预防措施
- 始终处理可选字段
- 使用TypeScript严格模式
- 利用VS Code的类型提示

---

### 6. Cannot find module

#### ❌ 错误示例
```typescript
Cannot find module '@/components/Button' or its corresponding type declarations
```

#### 💡 什么意思
TypeScript找不到你导入的模块

#### ✅ 怎么解决

**原因1：文件不存在**
```typescript
// 检查文件是否存在
// src/components/Button.tsx ← 确认这个文件存在

// 检查文件名大小写
import { Button } from '@/components/button'  // ❌ 小写b
import { Button } from '@/components/Button'  // ✅ 大写B
```

**原因2：路径错误**
```typescript
// ❌ 错误路径
import { Button } from '@/component/Button'  // 少了s

// ✅ 正确路径
import { Button } from '@/components/Button'
```

**原因3：导出问题**
```typescript
// Button.tsx 必须有导出
export function Button() { ... }  // ✅ 导出了
// 或
export default function Button() { ... }

// 导入方式要匹配
import { Button } from '...'  // 对应 export function
import Button from '...'      // 对应 export default
```

**原因4：需要重启TypeScript服务**
```
VS Code中：
1. Ctrl+Shift+P（Mac: Cmd+Shift+P）
2. 输入 "TypeScript: Restart TS Server"
3. 回车
```

#### 🎯 AI帮助提示词
```
Cannot find module错误：
[粘贴错误信息]

导入语句：
[粘贴import语句]

文件是否存在：[是/否]
文件内容：
[如果文件存在，粘贴export部分]

请帮我找出问题。
```

#### 🛡️ 预防措施
- 使用VS Code的自动导入功能
- 检查文件名大小写
- 修改文件后重启TS服务

---

## Next.js错误

### 7. useXXX hooks错误

#### ❌ 错误示例
```
You're importing a component that needs useState. It only works in a Client Component
but none of its parents are marked with "use client"
```

#### 💡 什么意思
你在Server Component中使用了Client Hooks（useState, useEffect等）

#### ✅ 怎么解决

**在文件顶部添加'use client'**
```typescript
// ❌ 错误（默认是Server Component）
import { useState } from 'react'

function MyComponent() {
  const [count, setCount] = useState(0)  // 错误！
  return <div>{count}</div>
}

// ✅ 正确
'use client'  // ← 添加这一行

import { useState } from 'react'

function MyComponent() {
  const [count, setCount] = useState(0)  // 现在可以了
  return <div>{count}</div>
}
```

#### 🎯 AI帮助提示词
```
我遇到hooks错误：
[粘贴错误]

组件代码：
[粘贴组件代码]

这个组件需要是Client Component还是Server Component？
如果是Client Component，具体应该如何修改？
```

#### 🛡️ 预防措施
- 需要交互的组件添加'use client'
- 记住哪些功能需要Client Component：
  - useState, useEffect等hooks
  - 事件处理（onClick, onChange等）
  - 浏览器API（localStorage, window等）

---

### 8. Hydration错误

#### ❌ 错误示例
```
Hydration failed because the initial UI does not match what was rendered on the server
```

#### 💡 什么意思
服务端渲染的HTML和客户端渲染的不一致

#### ✅ 怎么解决

**常见原因1：使用了浏览器专属API**
```typescript
// ❌ 错误
function Component() {
  return (
    <div>
      当前时间: {new Date().toLocaleString()}  // 每次渲染结果不同
    </div>
  )
}

// ✅ 正确：只在客户端渲染
'use client'

import { useEffect, useState } from 'react'

function Component() {
  const [time, setTime] = useState('')

  useEffect(() => {
    setTime(new Date().toLocaleString())
  }, [])

  return <div>当前时间: {time || '加载中...'}</div>
}
```

**常见原因2：HTML结构不匹配**
```typescript
// ❌ 错误：<p>里面不能嵌套<div>
<p>
  <div>内容</div>
</p>

// ✅ 正确
<div>
  <div>内容</div>
</div>
```

**常见原因3：使用了suppressHydrationWarning但错误使用**
```typescript
// 只在确实需要时使用
<html lang="zh-CN" suppressHydrationWarning>
```

#### 🎯 AI帮助提示词
```
Hydration错误：
[粘贴错误]

组件代码：
[粘贴代码]

请帮我：
1. 找出导致不一致的原因
2. 提供修复方案
```

#### 🛡️ 预防措施
- 避免在Server Component中使用会变化的值（如时间、随机数）
- 检查HTML标签嵌套是否正确
- 使用useEffect处理客户端专属逻辑

---

### 9. Server Component错误

#### ❌ 错误示例
```
async/await is only allowed in async Server Components
```

#### 💡 什么意思
你在Client Component中使用了async，但这只在Server Component中允许

#### ✅ 怎么解决

**移除'use client'（如果可以）**
```typescript
// ❌ 错误
'use client'

async function Page() {  // Client Component不能是async
  const data = await fetchData()
  return <div>{data}</div>
}

// ✅ 方案1：移除'use client'（如果不需要交互）
async function Page() {  // 这是Server Component，可以async
  const data = await fetchData()
  return <div>{data}</div>
}

// ✅ 方案2：使用React Query（如果需要Client Component）
'use client'

import { useQuery } from '@tanstack/react-query'

function Page() {
  const { data } = useQuery({
    queryKey: ['data'],
    queryFn: fetchData
  })
  return <div>{data}</div>
}
```

#### 🎯 AI帮助提示词
```
Server Component错误：
[粘贴错误]

组件代码：
[粘贴代码]

请告诉我：
1. 这个组件应该是Server还是Client Component
2. 如何正确实现数据获取
```

#### 🛡️ 预防措施
- 理解Server/Client Component的区别
- 数据获取优先用Server Component
- 需要交互用Client Component + React Query

---

## 数据库错误

### 10. Prisma连接失败

#### ❌ 错误示例
```
PrismaClientInitializationError: Can't reach database server at localhost:5432
```

#### 💡 什么意思
Prisma无法连接到数据库

#### ✅ 怎么解决

**1. 检查DATABASE_URL**
```bash
# .env.local
DATABASE_URL="postgresql://user:password@host:5432/database?sslmode=require"

# 确认：
# - 用户名密码正确
# - 主机地址正确
# - 端口号正确（PostgreSQL默认5432）
# - 数据库名存在
```

**2. 确认数据库服务运行**
```bash
# 本地PostgreSQL
# Windows: 检查服务管理器中PostgreSQL服务是否运行
# Mac: pg_ctl status

# 云数据库（如Neon）
# 访问控制台确认数据库在线
```

**3. 测试连接**
```bash
npx prisma db push
# 如果成功，说明连接正常
```

#### 🎯 AI帮助提示词
```
Prisma连接数据库失败：
[粘贴错误]

DATABASE_URL配置：（隐藏密码）
postgresql://user:***@host:5432/db

数据库类型：[本地PostgreSQL / Neon / Supabase / ...]

请帮我排查问题。
```

#### 🛡️ 预防措施
- 使用环境变量，不要硬编码数据库URL
- 定期检查数据库服务状态
- 备份DATABASE_URL配置

---

### 11. 外键约束失败

#### ❌ 错误示例
```
Foreign key constraint failed on the field: `userId`
```

#### 💡 什么意思
你试图创建/更新的记录引用了一个不存在的外键

#### ✅ 怎么解决

**确认关联记录存在**
```typescript
// ❌ 错误：userId不存在
await prisma.appointment.create({
  data: {
    userId: 'user_notexist',  // 这个user不存在
    doctorId: 'doc_123',
    date: new Date()
  }
})

// ✅ 方案1：先创建或查找user
const user = await prisma.user.findUnique({
  where: { id: userId }
})

if (!user) {
  throw new Error('用户不存在')
}

await prisma.appointment.create({
  data: {
    userId: user.id,  // 确认存在
    doctorId: 'doc_123',
    date: new Date()
  }
})

// ✅ 方案2：使用Prisma Studio确认ID
// 打开 npx prisma studio
// 查看User表，复制正确的ID
```

#### 🎯 AI帮助提示词
```
外键约束失败：
[粘贴错误]

创建代码：
[粘贴代码]

使用的ID：
userId: [值]
doctorId: [值]

请帮我：
1. 检查为什么约束失败
2. 如何验证ID存在
3. 提供修复代码
```

#### 🛡️ 预防措施
- 创建记录前先验证外键存在
- 使用Prisma Studio查看数据
- 添加适当的错误处理

---

### 12. 唯一约束冲突

#### ❌ 错误示例
```
Unique constraint failed on the fields: (`email`)
```

#### 💡 什么意思
你试图插入一个已存在的唯一字段值（如email）

#### ✅ 怎么解决

**先检查是否存在**
```typescript
// ❌ 错误：直接创建，可能冲突
await prisma.user.create({
  data: {
    email: 'user@example.com',
    // ...
  }
})

// ✅ 方案1：先查询
const existing = await prisma.user.findUnique({
  where: { email: 'user@example.com' }
})

if (existing) {
  throw new Error('邮箱已被使用')
}

await prisma.user.create({
  data: { ... }
})

// ✅ 方案2：使用upsert（如果是更新场景）
await prisma.user.upsert({
  where: { email: 'user@example.com' },
  update: { ... },  // 如果存在，更新
  create: { ... }   // 如果不存在，创建
})

// ✅ 方案3：使用createMany + skipDuplicates
await prisma.user.createMany({
  data: [...],
  skipDuplicates: true  // 跳过重复
})
```

#### 🎯 AI帮助提示词
```
唯一约束冲突：
[粘贴错误]

字段：[字段名]
尝试的值：[值]

场景：[创建新用户 / 更新用户 / ...]

请提供：
1. 如何检查是否重复
2. 合适的处理方式
3. 完整代码示例
```

#### 🛡️ 预防措施
- 创建前检查唯一字段
- 使用upsert代替create（适当场景）
- 给用户友好的错误提示

---

## 认证错误

### 13. Clerk Session未找到

#### ❌ 错误示例
```
Clerk: No user is signed in
```

或浏览器显示无限重定向

#### 💡 什么意思
用户未登录，但访问了需要登录的页面

#### ✅ 怎么解决

**1. 确认路由保护配置正确**
```typescript
// src/middleware.ts
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server'

const isPublicRoute = createRouteMatcher([
  '/',
  '/sign-in(.*)',
  '/sign-up(.*)',
  '/api/webhooks(.*)'
])

export default clerkMiddleware((auth, req) => {
  if (!isPublicRoute(req)) {
    auth().protect()  // 保护非公开路由
  }
})
```

**2. 确认ClerkProvider配置**
```typescript
// src/app/layout.tsx
import { ClerkProvider } from '@clerk/nextjs'

export default function RootLayout({ children }) {
  return (
    <ClerkProvider>
      <html>
        <body>{children}</body>
      </html>
    </ClerkProvider>
  )
}
```

**3. 检查环境变量**
```bash
# .env.local
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxxxx
CLERK_SECRET_KEY=sk_test_xxxxx

# 确认两个都配置了
```

#### 🎯 AI帮助提示词
```
Clerk认证问题：
[描述问题：无法登录 / 重定向循环 / Session丢失]

middleware.ts配置：
[粘贴配置]

环境变量：
[确认是否配置，隐藏密钥]

请帮我排查问题。
```

#### 🛡️ 预防措施
- 正确配置公开路由
- 确保环境变量存在
- 不要在公开路由使用auth().protect()

---

### 14. Middleware重定向循环

#### ❌ 错误示例
浏览器显示：ERR_TOO_MANY_REDIRECTS

#### 💡 什么意思
Middleware配置导致无限重定向

#### ✅ 怎么解决

**常见原因：登录页面未标记为公开**
```typescript
// ❌ 错误
const isPublicRoute = createRouteMatcher([
  '/',
  // 忘记添加 /sign-in 和 /sign-up
])

// ✅ 正确
const isPublicRoute = createRouteMatcher([
  '/',
  '/sign-in(.*)',   // ← 必须添加
  '/sign-up(.*)',   // ← 必须添加
  '/api/webhooks(.*)'
])
```

**检查matcher配置**
```typescript
export const config = {
  matcher: [
    '/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)',
    '/(api|trpc)(.*)',
  ],
}
// 确保静态文件被排除
```

#### 🎯 AI帮助提示词
```
Clerk重定向循环：

middleware.ts完整代码：
[粘贴代码]

访问的URL：[URL]

请帮我：
1. 找出循环原因
2. 提供修复后的配置
```

#### 🛡️ 预防措施
- 登录/注册页面必须是公开路由
- 检查matcher不要过于宽泛
- 测试所有路由的访问权限

---

## 更多错误持续更新中...

---

## 💡 使用技巧

### 如何快速定位错误

```
1. 复制完整错误信息
2. 在本文档中搜索（Ctrl+F）
3. 查看最相似的错误条目
4. 尝试提供的解决方案
5. 如果还是不行，使用AI帮助提示词
```

### 如何预防错误

```
✅ 开发前检查：
- Node版本
- npm源配置
- 环境变量

✅ 开发中注意：
- TypeScript类型检查
- 及时处理警告
- 使用VS Code智能提示

✅ 提交前验证：
- 运行npm run build
- 检查所有页面
- 测试核心功能
```

---

**文档信息：**
- 版本：v1.0
- 最后更新：2025-11-17
- 收录错误：20个

**反馈：** 遇到新错误？请在Issues中提交，我们会添加到百科中！
