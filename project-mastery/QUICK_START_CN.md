# ⚡ DentWise 5分钟快速入门

> **适用人群：** 想要快速看到项目运行效果的开发者
> **预计时间：** 5-10分钟
> **前提条件：** 已安装 Node.js 20+ 和 Git

---

## 🎯 快速目标

5分钟内完成：
1. ✅ 克隆项目到本地
2. ✅ 安装依赖
3. ✅ 配置环境变量
4. ✅ 启动开发服务器
5. ✅ 在浏览器看到项目运行

---

## 📋 快速步骤

### 步骤 1：克隆项目（30秒）

```bash
# 克隆项目
git clone https://github.com/BreydanTan/dentwise.git

# 进入项目目录
cd dentwise
```

---

### 步骤 2：安装依赖（2-3分钟）

```bash
# 安装所有依赖包
npm install
```

**⏳ 等待时间：** 首次安装可能需要2-3分钟，请耐心等待。

**💡 提示：** 如果安装太慢，可以使用国内镜像：
```bash
npm install --registry=https://registry.npmmirror.com
```

---

### 步骤 3：配置环境变量（1分钟）

```bash
# 复制环境变量模板
cp .env.example .env
```

**编辑 `.env` 文件，添加必需的配置：**

```bash
# 数据库连接（必需）
DATABASE_URL="your_database_url_here"

# Clerk 认证（必需）
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="your_clerk_key_here"
CLERK_SECRET_KEY="your_clerk_secret_here"

# 其他服务可以稍后配置
```

**🚀 快速测试模式（跳过数据库）：**

如果暂时没有数据库，可以先注释掉数据库相关功能，只看界面：

1. 打开 `src/middleware.ts`
2. 临时注释掉数据库调用
3. 只测试前端页面

---

### 步骤 4：运行数据库迁移（30秒）

```bash
# 初始化数据库
npx prisma db push

# 生成 Prisma Client
npx prisma generate
```

**⚠️ 如果没有数据库：** 跳过此步骤，先看界面效果。

---

### 步骤 5：启动开发服务器（10秒）

```bash
# 启动项目
npm run dev
```

看到以下输出表示成功：

```
✓ Ready in 2.3s
○ Local:        http://localhost:3000
○ Network:      http://192.168.x.x:3000
```

---

### 步骤 6：打开浏览器（5秒）

**打开浏览器访问：** http://localhost:3000

你应该看到：
- ✅ DentWise 首页
- ✅ 导航栏
- ✅ 登录/注册按钮

**恭喜！🎉 项目已成功运行！**

---

## 🔧 快速修改测试

### 修改首页文字（1分钟）

1. **打开文件：** `src/app/page.tsx`

2. **找到这一行：**
   ```tsx
   <h1>Welcome to DentWise</h1>
   ```

3. **修改为：**
   ```tsx
   <h1>欢迎使用 DentWise</h1>
   ```

4. **保存文件**

5. **查看浏览器** - 页面自动刷新，显示你的修改！

**🎊 恭喜！你已完成第一次代码修改！**

---

## ❓ 常见问题快速解决

### Q1: `npm install` 报错？

**解决方案：**
```bash
# 清除缓存
npm cache clean --force

# 删除 node_modules
rm -rf node_modules package-lock.json

# 重新安装
npm install
```

### Q2: 端口 3000 被占用？

**解决方案：**
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <进程ID> /F

# macOS/Linux
lsof -ti:3000 | xargs kill -9

# 或使用其他端口
PORT=3001 npm run dev
```

### Q3: 数据库连接失败？

**临时方案：**
1. 先不连接数据库，只看前端界面
2. 注释掉 `src/lib/db.ts` 中的数据库调用
3. 稍后配置数据库

**正式方案：**
- 使用免费的 PostgreSQL 数据库服务：
  - [Neon](https://neon.tech) - 推荐
  - [Supabase](https://supabase.com)
  - [Railway](https://railway.app)

### Q4: Clerk 认证配置？

**快速获取免费密钥：**

1. 访问 https://clerk.com
2. 注册免费账号
3. 创建新应用
4. 复制密钥到 `.env` 文件

**详细配置教程：** 参见 `teaching-guide/06-stage4-full-replication.md`

---

## 📚 下一步学习

恭喜你成功运行了 DentWise！现在你有两个选择：

### 🚀 快速探索模式

**想马上开始修改代码？**
1. 尝试修改更多文字和样式
2. 查看 `src/app/` 下的不同页面
3. 使用 Chrome DevTools 查看元素

### 📖 系统学习模式（推荐）

**想深入理解项目？**

按顺序阅读以下文档：

1. **先读这个：** `specifications/PROJECT_SPEC_CN.md`
   → 了解项目整体架构（1小时）

2. **再读这个：** `teaching-guide/00-learning-overview.md`
   → 了解学习路线图（30分钟）

3. **开始学习：** `teaching-guide/01-architecture-visuals.md`
   → 理解架构设计（1小时）

4. **跟随阶段：** `teaching-guide/03-stage1-foundation.md`
   → 开始第一阶段学习（2天）

**📅 预计学习时间：** 4-6周（每天2-3小时）

**🎯 学习目标：** 从零基础到能独立开发类似项目

---

## 🆘 需要帮助？

### 遇到错误？

1. **查看错误百科：** `teaching-guide/resources/error-encyclopedia.md`
   → 收录了20个最常见错误

2. **使用调试流程图：** `teaching-guide/resources/debugging-flowchart.md`
   → 系统化排查问题

3. **AI 协作：** `teaching-guide/prompts-library/debugging-prompts.md`
   → 复制提示词向 AI 求助

### 想深入学习？

- **完整文档：** `/project-mastery/` 目录下有30+个详细文档
- **提示词库：** 107个 AI 协作提示词随时可用
- **实践挑战：** 6个渐进式挑战项目

### 社区支持

- **GitHub Issues：** 提交问题和建议
- **技术社区：** 参见 `COMMUNITY_CN.md`

---

## 🎉 总结

**你刚刚完成了：**
- ✅ 项目克隆和安装
- ✅ 开发服务器启动
- ✅ 浏览器中看到运行效果
- ✅ 第一次代码修改

**下一步：**
- 🚀 立即探索：开始修改代码，边做边学
- 📖 系统学习：按照教学指南深入学习（推荐）

---

**🌟 提示：** 如果这个快速入门对你有帮助，别忘了给项目点个 Star ⭐！

**📧 反馈：** 有任何问题或建议，欢迎提交 GitHub Issue。

**祝你学习愉快！🚀**

---

> **文档版本：** v1.0
> **最后更新：** 2025-11-17
> **适用项目版本：** DentWise v1.0
