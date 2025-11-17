# 🐛 调试提示词库 | Debugging Prompts

> **文档用途：** 帮助快速定位和解决DentWise项目中的各种错误
> **适用对象：** 遇到Bug的所有开发者
> **使用方式：** 根据错误类型选择对应模板

---

## 📚 目录 | Table of Contents

1. [错误信息解读](#1-错误信息解读)
2. [日志分析](#2-日志分析)
3. [性能问题](#3-性能问题)
4. [网络问题](#4-网络问题)
5. [数据库问题](#5-数据库问题)

---

## 1. 错误信息解读

### 1.1 TypeScript类型错误

**场景：** VS Code或终端显示TypeScript错误

**提示词模板：**
```
DentWise项目TypeScript类型错误：

**文件位置：** src/[路径]:[行号]

**错误信息：**
```
[完整的错误信息，如：
  Type 'string | undefined' is not assignable to type 'string']
```

**相关代码：**
```typescript
[粘贴出错代码及前后10行]
```

**我的理解：**
[如果你理解错误含义，说明你的理解；如果不理解，说"不理解"]

请帮我：
1. 用通俗语言解释这个错误是什么意思
2. 为什么会出现这个错误
3. 提供3种修复方案（从简单到高级）
4. 推荐使用哪种方案，为什么
```

**常见TypeScript错误快速参考：**

| 错误信息 | 含义 | 常见原因 |
|---------|------|---------|
| `Property 'X' does not exist on type 'Y'` | 类型Y上不存在属性X | 拼写错误，或类型定义不正确 |
| `Type 'X' is not assignable to type 'Y'` | X类型无法赋值给Y类型 | 类型不匹配 |
| `Object is possibly 'undefined'` | 对象可能是undefined | 缺少空值检查 |
| `Argument of type 'X' is not assignable to parameter of type 'Y'` | 参数类型错误 | 传入的参数类型不符合函数定义 |

---

### 1.2 运行时错误（Runtime Errors）

**场景：** 浏览器控制台显示JavaScript错误

**提示词模板：**
```
DentWise运行时错误：

**页面URL：** http://localhost:3000/[路径]

**错误类型：**
- [ ] ReferenceError（引用错误）
- [ ] TypeError（类型错误）
- [ ] SyntaxError（语法错误）
- [ ] Other: ___

**完整错误信息：**（浏览器Console）
```
[粘贴错误信息，包括堆栈跟踪]
```

**复现步骤：**
1. [第一步操作]
2. [第二步操作]
3. [触发错误]

**相关代码：**（如果错误指向特定文件）
```typescript
// src/[文件路径]
[粘贴相关代码]
```

**环境信息：**
- 浏览器：[Chrome 120 / Firefox 121 / Safari 17]
- 操作系统：[Windows / macOS / Linux]

请帮我：
1. 分析错误根本原因
2. 提供修复代码
3. 解释如何避免类似错误
```

**常见运行时错误：**

```
❌ Cannot read property 'X' of undefined
→ 原因：试图访问undefined对象的属性
→ 解决：添加可选链操作符 obj?.X

❌ X is not a function
→ 原因：试图调用非函数类型
→ 解决：检查变量类型

❌ Maximum update depth exceeded
→ 原因：无限循环渲染（React）
→ 解决：检查useEffect依赖数组

❌ Hydration failed
→ 原因：服务端和客户端渲染不一致
→ 解决：确保初始HTML相同
```

---

### 1.3 Next.js特定错误

**场景：** Next.js框架相关错误

**提示词模板：**
```
DentWise Next.js错误：

**错误类型：**
- [ ] Build错误（npm run build失败）
- [ ] Server Component错误
- [ ] Client Component错误
- [ ] Middleware错误
- [ ] API Route错误

**错误信息：**
```
[粘贴完整错误]
```

**相关文件：**
- [列出相关文件]

**最近修改：**
[说明最近改了什么，可能导致错误]

请帮我：
1. 解读错误信息
2. 提供修复方案
3. 说明Next.js相关最佳实践
```

**Next.js常见错误：**

```
❌ Error: Invariant: headers() expects to have requestAsyncStorage...
→ 原因：在错误的地方使用了headers()
→ 解决：确保在Server Component或Server Action中使用

❌ You're importing a component that needs useState...
→ 原因：在Server Component中使用了Client Hooks
→ 解决：在文件顶部添加'use client'

❌ Error: Route "/path" used `params.slug` but it...
→ 原因：动态路由参数使用错误
→ 解决：检查文件夹命名和参数解构
```

---

## 2. 日志分析

### 2.1 控制台日志分析

**场景：** 通过console.log调试，需要分析输出

**提示词模板：**
```
我在调试DentWise时打印了一些日志，需要帮助分析：

**场景：** [描述在做什么]

**日志输出：**
```javascript
console.log('User:', user)
// 输出：
{
  id: 'user_123',
  email: 'test@example.com',
  appointments: []
}

console.log('Appointments:', appointments)
// 输出：
undefined
```

**期望：**
appointments应该是一个数组

**相关代码：**
```typescript
[粘贴获取appointments的代码]
```

请帮我：
1. 分析为什么appointments是undefined
2. 如何修复这个问题
3. 推荐更好的调试方法
```

---

### 2.2 Network请求分析

**场景：** API请求失败或返回异常

**提示词模板：**
```
DentWise API请求问题：

**请求信息：**（浏览器F12 → Network → 选中请求）
- URL: [完整URL]
- 方法: [GET / POST / PUT / DELETE]
- 状态码: [200 / 400 / 404 / 500 / ...]

**请求头：**
```
[粘贴Request Headers]
```

**请求体：**（如果是POST/PUT）
```json
[粘贴Payload]
```

**响应：**
```json
[粘贴Response]
```

**期望响应：**
[描述期望得到什么]

**后端代码：**（如果知道）
```typescript
// src/app/api/[路径]/route.ts
[粘贴相关代码]
```

请帮我：
1. 分析请求失败原因
2. 检查请求和响应格式是否正确
3. 提供修复建议
```

**常见HTTP状态码：**

| 状态码 | 含义 | 可能原因 |
|-------|------|---------|
| 200 | 成功 | - |
| 400 | 错误请求 | 参数格式错误、验证失败 |
| 401 | 未授权 | 未登录、Token过期 |
| 403 | 禁止访问 | 没有权限 |
| 404 | 未找到 | URL错误、资源不存在 |
| 500 | 服务器错误 | 后端代码错误、数据库连接失败 |

---

## 3. 性能问题

### 3.1 页面加载慢

**场景：** 页面加载时间过长

**提示词模板：**
```
DentWise页面加载性能问题：

**问题页面：** [URL]
**加载时间：** 约[X]秒

**Lighthouse得分：**（Chrome DevTools → Lighthouse）
- Performance: [分数]/100
- First Contentful Paint: [X]s
- Largest Contentful Paint: [X]s

**Network分析：**（F12 → Network）
- 总请求数: [X]
- 总传输大小: [X]MB
- 最慢的请求: [URL] - [X]s

**当前优化措施：**
- [ ] 使用了Next.js Image组件
- [ ] 使用了动态导入
- [ ] 已压缩图片
- [ ] 其他：___

**代码：**
```typescript
// 页面主要代码
[粘贴page.tsx核心代码]
```

请帮我：
1. 分析性能瓶颈
2. 提供优化建议（优先级排序）
3. 提供具体的优化代码示例
```

---

### 3.2 内存泄漏

**场景：** 页面使用一段时间后变卡

**提示词模板：**
```
DentWise可能存在内存泄漏：

**症状：**
- [ ] 页面越用越卡
- [ ] 浏览器占用内存持续增长
- [ ] 某些操作后内存不释放

**复现步骤：**
1. [操作1]
2. [操作2]
3. [重复多次后卡顿]

**相关组件：** src/[组件路径]

**代码：**
```typescript
[粘贴组件代码，特别是useEffect和事件监听]
```

请帮我：
1. 检查是否有内存泄漏风险
2. 指出问题代码
3. 提供修复方案
```

**常见内存泄漏原因：**

```typescript
// ❌ useEffect未清理
useEffect(() => {
  const timer = setInterval(() => {}, 1000)
  // 忘记清理
}, [])

// ✅ 正确清理
useEffect(() => {
  const timer = setInterval(() => {}, 1000)
  return () => clearInterval(timer)  // 清理
}, [])

// ❌ 事件监听未移除
useEffect(() => {
  window.addEventListener('scroll', handleScroll)
}, [])

// ✅ 正确移除
useEffect(() => {
  window.addEventListener('scroll', handleScroll)
  return () => window.removeEventListener('scroll', handleScroll)
}, [])
```

---

## 4. 网络问题

### 4.1 CORS错误

**场景：** 跨域请求被浏览器阻止

**提示词模板：**
```
DentWise CORS错误：

**错误信息：**（浏览器Console）
```
Access to fetch at 'XXX' from origin 'http://localhost:3000'
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header
```

**请求信息：**
- 前端URL: http://localhost:3000
- API URL: [被请求的URL]
- 请求方法: [GET/POST/...]

**API类型：**
- [ ] DentWise自己的API（src/app/api/）
- [ ] 外部API（如Clerk、Resend）

**代码：**
```typescript
[粘贴发起请求的代码]
```

请帮我：
1. 解释为什么会出现CORS错误
2. 如何修复（区分自己的API和外部API）
3. 如何配置Next.js允许跨域
```

---

### 4.2 请求超时

**场景：** 请求时间过长或超时

**提示词模板：**
```
DentWise API请求超时：

**超时请求：**
- URL: [API路径]
- 预期响应时间: [X]秒内
- 实际情况: [超过X秒 / 永不响应]

**后端代码：**
```typescript
// src/app/api/[路径]/route.ts 或 src/lib/actions/[文件]
[粘贴代码]
```

**数据库查询：**（如果涉及）
```typescript
[粘贴Prisma查询]
```

**数据量：**
- 相关表的记录数: [X]条

请帮我：
1. 找出性能瓶颈
2. 优化查询
3. 添加超时处理
```

---

## 5. 数据库问题

### 5.1 Prisma查询错误

**场景：** Prisma查询报错或返回意外结果

**提示词模板：**
```
DentWise Prisma查询问题：

**错误类型：**
- [ ] 查询报错
- [ ] 查询返回null/undefined（期望有数据）
- [ ] 查询返回空数组（期望有数据）
- [ ] 关联数据未加载

**查询代码：**
```typescript
// src/lib/actions/[文件].ts
[粘贴查询代码]
```

**错误信息：**（如果有）
```
[粘贴错误信息]
```

**数据库状态：**
- [ ] 已用Prisma Studio确认数据存在
- 数据条数: [X]条
- 相关表: [列出相关表名]

**Schema定义：**（相关模型）
```prisma
// prisma/schema.prisma
[粘贴相关模型定义]
```

请帮我：
1. 检查查询语法是否正确
2. 分析为什么没有返回预期数据
3. 提供修复后的查询代码
```

---

### 5.2 数据库迁移问题

**场景：** 运行`prisma db push`或`prisma migrate`时报错

**提示词模板：**
```
DentWise数据库迁移错误：

**命令：** [npx prisma db push / npx prisma migrate dev]

**错误信息：**
```
[粘贴完整错误]
```

**Schema修改：**
[说明你对schema.prisma做了什么修改]

**当前Schema：**
```prisma
// prisma/schema.prisma
[粘贴相关模型]
```

**数据库状态：**
- 数据库类型: [PostgreSQL / MySQL / SQLite]
- 是否有重要数据: [是/否]

请帮我：
1. 解释错误原因
2. 提供安全的修复步骤
3. 如何避免数据丢失
```

---

### 5.3 外键约束错误

**场景：** 创建/删除数据时外键约束失败

**提示词模板：**
```
DentWise外键约束错误：

**操作类型：** [Create / Update / Delete]

**错误信息：**
```
Foreign key constraint failed on the field: `userId`
```

**操作代码：**
```typescript
[粘贴创建/删除数据的代码]
```

**相关模型关系：**
```prisma
// prisma/schema.prisma
[粘贴涉及的模型及关系]
```

**数据检查：**
- 尝试关联的ID: [ID值]
- 该ID在对应表中是否存在: [是/否/不确定]

请帮我：
1. 解释为什么外键约束失败
2. 如何修复
3. 如何正确处理关联数据
```

---

## 💡 调试最佳实践

### 1. 系统化排查

```
第1步：复现问题
- 找到稳定的复现步骤
- 记录每个操作

第2步：隔离变量
- 注释掉部分代码
- 逐步缩小问题范围

第3步：检查日志
- 添加console.log
- 查看浏览器Console
- 查看Network请求

第4步：查阅文档
- 查看官方文档
- 搜索类似问题

第5步：求助AI
- 使用本文档的提示词模板
- 提供完整上下文
```

### 2. 使用调试工具

**浏览器DevTools：**
```
Console - 查看错误和日志
Network - 查看网络请求
Sources - 设置断点调试
Performance - 性能分析
Application - 查看存储和缓存
```

**VS Code调试：**
```javascript
// 在代码中设置断点
// 按F5启动调试
// 逐步执行查看变量值
```

### 3. 防御性编程

```typescript
// ✅ 添加空值检查
if (!user) {
  throw new Error('User not found')
}

// ✅ 使用可选链
const email = user?.email

// ✅ 提供默认值
const name = user?.firstName || 'Guest'

// ✅ 验证输入
if (!email || !email.includes('@')) {
  return { error: 'Invalid email' }
}

// ✅ 处理错误
try {
  await createAppointment(data)
} catch (error) {
  console.error('Failed to create appointment:', error)
  return { error: 'Creation failed' }
}
```

---

## 📚 常用调试命令

**清理和重置：**
```bash
# 删除node_modules重新安装
rm -rf node_modules package-lock.json
npm install

# 清除Next.js缓存
rm -rf .next
npm run dev

# 重置数据库
npx prisma db push --force-reset

# 重新生成Prisma Client
npx prisma generate
```

**查看详细日志：**
```bash
# 显示详细npm日志
npm run dev --verbose

# 显示Prisma查询SQL
# 在prisma.ts中设置: log: ['query']
```

---

**文档信息：**
- 版本：v1.0
- 最后更新：2025-11-17
- 覆盖错误类型：20+

**下一步：** 查看 [extension-prompts.md](./extension-prompts.md) 学习功能扩展提示词
