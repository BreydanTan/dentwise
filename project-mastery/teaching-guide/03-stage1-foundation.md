# 🚀 阶段1：基础环境搭建 | Stage 1: Foundation Setup

> **阶段目标 | Stage Goal:** 看到项目在浏览器中运行，修改一个简单的文字并看到变化
> **预计时间 | Estimated Time:** 1-2天 (每天2-3小时)
> **难度等级 | Difficulty:** ⭐ 入门级

---

## 📖 目录 | Table of Contents

1. [阶段概述](#1-阶段概述)
2. [学习目标](#2-学习目标)
3. [前置准备](#3-前置准备)
4. [任务清单](#4-任务清单)
5. [详细步骤](#5-详细步骤)
6. [验证清单](#6-验证清单)
7. [常见问题](#7-常见问题)
8. [AI协作提示词](#8-ai协作提示词)
9. [下一步](#9-下一步)

---

## 1. 阶段概述

### 1.1 这个阶段要做什么？

**中文：**
想象你买了一个新的智能手机：
- 第1步：开箱、充电（安装工具）
- 第2步：开机（运行项目）
- 第3步：修改壁纸（修改简单文字）
- 第4步：确认能用（看到变化）

这个阶段就是"开箱体验"，目标是让你：
- ✅ 安装所有必需工具
- ✅ 成功运行DentWise项目
- ✅ 修改首页的一个文字
- ✅ 在浏览器中看到你的修改

**English:**
Imagine you bought a new smartphone:
- Step 1: Unbox, charge (install tools)
- Step 2: Power on (run project)
- Step 3: Change wallpaper (modify simple text)
- Step 4: Confirm it works (see changes)

This stage is the "unboxing experience", aiming to:
- ✅ Install all required tools
- ✅ Successfully run DentWise project
- ✅ Modify text on homepage
- ✅ See your changes in browser

### 1.2 为什么从这里开始？

```
传统学习方式：
先学HTML → 学CSS → 学JavaScript → 学React → 然后运行项目
❌ 问题：学了2周还没看到成果，容易放弃

我们的方式：
先运行项目 → 看到效果 → 再逐步理解原理
✅ 优势：第1天就看到成果，建立信心
```

---

## 2. 学习目标

### 2.1 知识目标

完成本阶段后，你将理解：
- 💡 什么是开发环境
- 💡 什么是依赖包
- 💡 什么是开发服务器
- 💡 代码修改如何反映到浏览器

### 2.2 技能目标

完成本阶段后，你将能够：
- 🎯 安装Node.js、Git、VS Code
- 🎯 克隆GitHub项目到本地
- 🎯 运行`npm install`安装依赖
- 🎯 启动开发服务器
- 🎯 修改`.tsx`文件中的文字
- 🎯 使用浏览器查看变化

### 2.3 心态目标

- 😊 不害怕终端/命令行
- 😊 相信自己能学会
- 😊 敢于尝试和犯错

---

## 3. 前置准备

### 3.1 硬件要求

```
✅ 电脑（Windows/Mac/Linux均可）
✅ 至少4GB内存（推荐8GB）
✅ 至少5GB可用硬盘空间
✅ 稳定的网络连接
```

### 3.2 软件准备

在开始之前，你需要安装以下工具：

| 工具 | 版本要求 | 下载链接 | 说明 |
|------|---------|---------|------|
| **Node.js** | v20.0.0+ | https://nodejs.org/ | JavaScript运行环境 |
| **Git** | 最新版 | https://git-scm.com/ | 版本控制工具 |
| **VS Code** | 最新版 | https://code.visualstudio.com/ | 代码编辑器 |

**重要提示：** 安装Node.js时，选择"LTS"版本（长期支持版本）

### 3.3 账户准备（可选）

如果你想部署项目，可以提前注册：
- GitHub账户（免费）: https://github.com
- Vercel账户（免费）: https://vercel.com

---

## 4. 任务清单

### 第1天任务

- [ ] **任务1.1** 安装Node.js并验证
- [ ] **任务1.2** 安装Git并验证
- [ ] **任务1.3** 安装VS Code
- [ ] **任务1.4** 克隆DentWise项目
- [ ] **任务1.5** 安装项目依赖

### 第2天任务

- [ ] **任务1.6** 启动开发服务器
- [ ] **任务1.7** 在浏览器中打开项目
- [ ] **任务1.8** 修改首页标题
- [ ] **任务1.9** 看到浏览器自动刷新
- [ ] **任务1.10** 探索其他文字修改

---

## 5. 详细步骤

### 步骤1：安装Node.js

**为什么需要：** Node.js是JavaScript的运行环境，就像安卓手机需要安卓系统才能运行APP

#### Windows用户

1. 访问 https://nodejs.org/
2. 下载"LTS"版本（左侧的绿色按钮）
3. 双击安装文件，一路点击"Next"
4. 安装完成后，重启终端

#### Mac用户

```bash
# 方法1：使用官网安装包
# 访问 https://nodejs.org/ 下载.pkg文件

# 方法2：使用Homebrew（如果已安装）
brew install node@20
```

#### Linux用户

```bash
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# 其他发行版请访问: https://nodejs.org/en/download/package-manager
```

#### 验证安装

打开终端（Windows用户打开"命令提示符"或"PowerShell"），运行：

```bash
node -v
# 应该显示: v20.x.x 或更高

npm -v
# 应该显示: 10.x.x 或更高
```

**❌ 如果命令不工作：**
- 重启你的终端
- 重启电脑
- 参考 `resources/error-encyclopedia.md#node-not-found`

---

### 步骤2：安装Git

**为什么需要：** Git用于下载和管理代码版本，就像网盘的"同步"功能

#### Windows用户

1. 访问 https://git-scm.com/download/win
2. 下载并安装
3. 安装时选项保持默认即可

#### Mac用户

```bash
# 方法1：使用Homebrew
brew install git

# 方法2：Mac通常已预装Git
git --version
```

#### Linux用户

```bash
# Ubuntu/Debian
sudo apt-get install git

# Fedora
sudo dnf install git
```

#### 验证安装

```bash
git --version
# 应该显示: git version 2.x.x
```

---

### 步骤3：安装VS Code

**为什么需要：** VS Code是一个代码编辑器，就像Word是文字编辑器

1. 访问 https://code.visualstudio.com/
2. 下载对应操作系统的版本
3. 安装后打开VS Code

#### 推荐安装的VS Code扩展（可选）

打开VS Code，点击左侧的"扩展"图标（四个方块），搜索并安装：

```
✅ Chinese (Simplified) Language Pack （中文语言包）
✅ Prettier - Code formatter （代码格式化）
✅ ESLint （代码检查）
✅ Tailwind CSS IntelliSense （CSS提示）
```

---

### 步骤4：克隆DentWise项目

**什么是克隆：** 就像把云端的文件下载到本地

#### 方法1：使用命令行（推荐）

1. 创建一个工作文件夹（比如`C:\Projects`或`~/Projects`）
2. 打开终端，进入这个文件夹

```bash
# Windows
cd C:\Projects

# Mac/Linux
cd ~/Projects
```

3. 克隆项目

```bash
# 如果你有GitHub账户并设置了SSH
git clone git@github.com:你的用户名/dentwise.git

# 如果你没有设置SSH（推荐新手使用）
git clone https://github.com/你的用户名/dentwise.git
```

**注意：** 把`你的用户名`替换成实际的GitHub用户名

4. 进入项目文件夹

```bash
cd dentwise
```

#### 方法2：使用VS Code（更简单）

1. 打开VS Code
2. 按 `Ctrl+Shift+P` (Mac: `Cmd+Shift+P`)
3. 输入 "Git: Clone"
4. 粘贴项目URL: `https://github.com/你的用户名/dentwise.git`
5. 选择保存位置
6. 等待克隆完成

---

### 步骤5：安装项目依赖

**什么是依赖：** 就像盖房子需要砖头、水泥，项目需要各种库和工具

1. 确保你在项目文件夹中

```bash
# 查看当前路径
pwd  # Mac/Linux
cd   # Windows

# 应该看到类似: /Users/你的名字/Projects/dentwise
```

2. 安装依赖包

```bash
npm install
```

**这个过程会：**
- ⏱️ 耗时：3-10分钟（取决于网速）
- 📦 下载：约300MB的依赖包
- 📁 创建：`node_modules`文件夹（包含所有依赖）

**等待时你会看到：**
```
npm info it worked if it ends with ok
npm info using npm@10.x.x
npm info using node@v20.x.x
...
added 1234 packages in 3m
```

**❌ 如果出现错误：**
- 网络问题：使用国内镜像
  ```bash
  npm install --registry=https://registry.npmmirror.com
  ```
- 权限问题：Windows用户以管理员身份运行PowerShell
- 其他错误：查看 `resources/error-encyclopedia.md`

---

### 步骤6：配置环境变量（简化版）

**什么是环境变量：** 就像给项目配置"设置"，告诉它数据库在哪、密钥是什么

1. 在项目根目录创建 `.env.local` 文件

```bash
# 在VS Code中右键点击左侧文件列表
# 选择"新建文件"
# 命名为: .env.local
```

2. 暂时使用最简配置（先让项目跑起来）

```bash
# .env.local 文件内容

# Clerk认证（暂时跳过，后续配置）
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_placeholder
CLERK_SECRET_KEY=sk_test_placeholder

# 数据库（暂时使用SQLite，无需配置）
# DATABASE_URL="file:./dev.db"

# 其他服务（暂时跳过）
# RESEND_API_KEY=
# NEXT_PUBLIC_VAPI_PUBLIC_KEY=
```

**注意：** 这只是最简配置，让你能运行项目。完整配置在阶段4学习。

---

### 步骤7：启动开发服务器

**什么是开发服务器：** 就像打开一个本地网站，让你在浏览器中看到项目

1. 在终端中运行

```bash
npm run dev
```

2. 你会看到类似的输出

```
  ▲ Next.js 15.5.0
  - Local:        http://localhost:3000
  - Environments: .env.local

 ✓ Starting...
 ✓ Ready in 2.3s
```

**这表示：**
- ✅ 开发服务器已启动
- ✅ 访问地址：http://localhost:3000
- ✅ 热重载已启用（修改代码自动刷新）

**重要：** 保持这个终端窗口打开！关闭它会停止服务器。

---

### 步骤8：在浏览器中打开项目

1. 打开浏览器（推荐Chrome或Edge）
2. 访问：http://localhost:3000

**你应该看到：**
- 🏠 DentWise的首页
- 🎨 漂亮的设计
- 📝 "Book Your Dental Appointment Online"等文字

**🎉 恭喜！** 如果你看到了页面，说明项目已经成功运行！

**❌ 如果看不到页面：**
- 检查终端是否有错误信息
- 确认地址是 http://localhost:3000 （不是https）
- 尝试使用隐私/无痕模式
- 查看浏览器控制台（F12）是否有错误

---

### 步骤9：修改首页标题

现在让我们修改一些文字，体验"代码→浏览器"的即时反馈！

#### 9.1 找到首页文件

在VS Code中打开：
```
src/app/page.tsx
```

**文件位置导航：**
```
dentwise/
└── src/
    └── app/
        └── page.tsx  ← 这就是首页
```

#### 9.2 理解文件结构

`page.tsx` 大约有30-50行代码，不用害怕！我们只修改文字。

找到这一行（大约在第20行）：

```tsx
<h1 className="text-4xl font-bold">
  Book Your Dental Appointment Online
</h1>
```

#### 9.3 修改文字

把它改成：

```tsx
<h1 className="text-4xl font-bold">
  欢迎来到DentWise牙科诊所
</h1>
```

或者任何你想要的文字：

```tsx
<h1 className="text-4xl font-bold">
  你好，世界！这是我的第一次修改！
</h1>
```

#### 9.4 保存文件

- Windows: `Ctrl + S`
- Mac: `Cmd + S`

#### 9.5 观察浏览器

**神奇的事情发生了！**

1. ✨ 浏览器自动刷新
2. ✨ 你看到了修改后的文字
3. ✨ 不需要手动刷新页面

这就是**热重载（Hot Reload）**的魔力！

---

### 步骤10：探索更多修改

现在你已经掌握了基本流程，试试修改其他内容：

#### 10.1 修改副标题

找到：
```tsx
<p className="text-xl text-gray-600">
  Simple, fast, and secure way to manage your dental health
</p>
```

改成：
```tsx
<p className="text-xl text-gray-600">
  简单、快速、安全的牙科健康管理方式
</p>
```

#### 10.2 修改按钮文字

找到：
```tsx
<button className="...">
  Get Started
</button>
```

改成：
```tsx
<button className="...">
  立即开始
</button>
```

#### 10.3 实验：修改颜色（进阶）

找到带有 `className` 的元素，尝试修改颜色：

```tsx
// 原来（蓝色背景）
<div className="bg-blue-500">

// 修改成红色
<div className="bg-red-500">

// 修改成绿色
<div className="bg-green-500">
```

**Tailwind颜色对照表：**
```
bg-blue-500    → 蓝色
bg-red-500     → 红色
bg-green-500   → 绿色
bg-purple-500  → 紫色
bg-pink-500    → 粉色
bg-gray-500    → 灰色
```

**数字说明：**
- 100-300: 浅色
- 400-600: 中等
- 700-900: 深色

---

## 6. 验证清单

### 6.1 必须完成（✅ 必选）

在继续下一阶段前，确认以下所有项：

- [ ] ✅ 运行 `node -v` 显示版本号
- [ ] ✅ 运行 `npm -v` 显示版本号
- [ ] ✅ 运行 `git --version` 显示版本号
- [ ] ✅ VS Code已安装并能打开
- [ ] ✅ DentWise项目已克隆到本地
- [ ] ✅ `node_modules`文件夹存在（说明依赖已安装）
- [ ] ✅ 运行 `npm run dev` 无错误
- [ ] ✅ 浏览器能打开 http://localhost:3000
- [ ] ✅ 修改文字后浏览器自动刷新
- [ ] ✅ 能看到自己修改的内容

### 6.2 建议完成（🟡 可选）

- [ ] 🟡 安装了VS Code中文语言包
- [ ] 🟡 安装了Prettier、ESLint扩展
- [ ] 🟡 尝试修改了3种以上不同的文字
- [ ] 🟡 尝试修改了颜色
- [ ] 🟡 理解了 `className` 是用来设置样式的

---

## 7. 常见问题

### Q1: npm install 很慢怎么办？

**A:** 使用国内镜像源

```bash
# 临时使用
npm install --registry=https://registry.npmmirror.com

# 永久配置
npm config set registry https://registry.npmmirror.com

# 验证配置
npm config get registry
```

---

### Q2: 端口3000已被占用

**错误信息：**
```
Error: listen EADDRINUSE: address already in use :::3000
```

**解决方案：**

**方法1：使用其他端口**
```bash
npm run dev -- -p 3001
# 然后访问 http://localhost:3001
```

**方法2：关闭占用3000端口的程序**

Windows:
```bash
# 查找占用端口的程序
netstat -ano | findstr :3000

# 结束进程（PID是上一步得到的进程ID）
taskkill /PID <PID> /F
```

Mac/Linux:
```bash
# 查找并结束
lsof -ti:3000 | xargs kill -9
```

---

### Q3: 修改代码后浏览器没有自动刷新

**可能原因和解决方案：**

1. **检查终端是否有错误**
   - 查看运行 `npm run dev` 的终端
   - 如果有红色错误信息，先解决错误

2. **手动刷新浏览器**
   - 按 `Ctrl + R` (Mac: `Cmd + R`)
   - 或者按 `F5`

3. **重启开发服务器**
   - 在终端按 `Ctrl + C` 停止服务器
   - 重新运行 `npm run dev`

4. **清除浏览器缓存**
   - 按 `Ctrl + Shift + R` (Mac: `Cmd + Shift + R`)
   - 强制刷新，忽略缓存

---

### Q4: VS Code中文字显示乱码

**解决方案：**

1. 确认文件编码是UTF-8
   - 在VS Code右下角查看编码
   - 点击编码 → 选择"通过编码重新打开" → 选择UTF-8

2. 安装中文语言包
   - 扩展中搜索"Chinese"
   - 安装"Chinese (Simplified) Language Pack"
   - 重启VS Code

---

### Q5: 我不小心删除了一些代码，怎么恢复？

**解决方案：**

**方法1：使用VS Code的撤销**
```
Ctrl + Z (Mac: Cmd + Z)  # 撤销
Ctrl + Y (Mac: Cmd + Y)  # 重做
```

**方法2：使用Git恢复**
```bash
# 恢复单个文件
git checkout -- src/app/page.tsx

# 恢复所有文件
git checkout -- .
```

**方法3：重新克隆项目**
```bash
# 如果改得太乱，最简单的方法是重新开始
cd ..
rm -rf dentwise  # 删除旧项目（注意：会丢失所有修改）
git clone https://github.com/你的用户名/dentwise.git
cd dentwise
npm install
```

---

## 8. AI协作提示词

在这个阶段，你可以使用AI助手帮助你解决问题。以下是精选的提示词模板：

### 8.1 安装问题

```
我在安装DentWise项目时遇到问题：

操作系统：[Windows 11 / macOS 14 / Ubuntu 22.04]
Node.js版本：[运行 node -v 的结果]
错误信息：
[粘贴完整的错误信息]

我已经尝试过：
1. [你的尝试1]
2. [你的尝试2]

请帮我分析问题并提供解决方案。
```

### 8.2 运行错误

```
我运行 npm run dev 时报错：

错误信息：
[粘贴错误信息]

项目状态：
- 是否完成 npm install: [是/否]
- .env.local 文件是否存在: [是/否]
- node_modules 文件夹是否存在: [是/否]

请帮我解决这个问题。
```

### 8.3 代码修改问题

```
我在修改DentWise首页时遇到问题：

文件位置：src/app/page.tsx
修改内容：[描述你的修改]
期望效果：[描述你期望看到的效果]
实际效果：[描述实际发生的情况]

相关代码：
[粘贴相关代码片段]

请帮我找出问题并提供修正方案。
```

### 8.4 概念理解

```
我在学习DentWise项目时遇到不理解的概念：

概念名称：[如: className, tsx, npm等]
上下文：[在哪里看到这个概念]

请用通俗易懂的语言解释这个概念，最好能举例说明。
```

---

## 9. 下一步

### 9.1 恭喜你完成了阶段1！🎉

你已经：
- ✅ 成功搭建了开发环境
- ✅ 运行了DentWise项目
- ✅ 进行了第一次代码修改
- ✅ 体验了热重载的魔力

**这是一个重大的里程碑！** 很多人在这一步就放弃了，但你坚持下来了。

### 9.2 巩固练习

在进入下一阶段前，建议进行以下练习：

**练习1：文字探索**
- 找出首页上至少5处文字
- 全部改成中文
- 记录每处文字在代码中的位置

**练习2：颜色实验**
- 尝试10种不同的背景颜色
- 观察效果
- 选择你最喜欢的配色

**练习3：创建学习日志**
```markdown
# 学习日志 - 第1天

## 今天学到的
- [列出3-5个要点]

## 遇到的问题
- [问题1]: [如何解决的]
- [问题2]: [如何解决的]

## 明天计划
- [列出明天要完成的任务]
```

### 9.3 进入阶段2

**准备好了吗？** 前往下一阶段：

👉 **[04-stage2-skeleton.md](./04-stage2-skeleton.md)** - 理解项目结构

**阶段2预告：**
- 🗂️ 学习项目文件如何组织
- 📍 学习如何定位任何功能的代码
- 🎨 学习组件的概念
- 🔍 创建你的第一个新页面

---

## 附录

### A. 快捷键参考

**VS Code常用快捷键：**

| 功能 | Windows | Mac |
|------|---------|-----|
| 保存 | Ctrl + S | Cmd + S |
| 撤销 | Ctrl + Z | Cmd + Z |
| 查找 | Ctrl + F | Cmd + F |
| 替换 | Ctrl + H | Cmd + H |
| 命令面板 | Ctrl + Shift + P | Cmd + Shift + P |
| 终端 | Ctrl + ` | Cmd + ` |
| 侧边栏 | Ctrl + B | Cmd + B |

**浏览器快捷键：**

| 功能 | 快捷键 |
|------|--------|
| 刷新 | F5 或 Ctrl + R |
| 强制刷新 | Ctrl + Shift + R |
| 打开控制台 | F12 |

### B. 术语表

| 术语 | 简单解释 | 详细说明 |
|------|---------|---------|
| **Node.js** | JavaScript运行环境 | 就像安卓系统让手机能运行APP |
| **npm** | 包管理器 | 就像应用商店，用来下载和管理工具包 |
| **依赖** | 项目需要的工具包 | 就像盖房子需要的砖头和水泥 |
| **localhost** | 本地服务器 | 你电脑上的临时网站，只有你能访问 |
| **端口** | 服务器的"门牌号" | 3000就是第3000号门 |
| **热重载** | 自动刷新 | 改代码后浏览器自动更新 |

### C. 资源链接

**官方文档：**
- Next.js文档: https://nextjs.org/docs
- React文档: https://react.dev
- TypeScript文档: https://www.typescriptlang.org/docs

**中文学习资源：**
- Next.js中文文档: https://www.nextjs.cn/
- React中文文档: https://zh-hans.react.dev/
- 菜鸟教程: https://www.runoob.com/

**视频教程（推荐）：**
- B站搜索"Next.js 入门"
- B站搜索"React 零基础"

---

**文档信息 | Document Info:**
- 版本 | Version: v1.0
- 最后更新 | Last Updated: 2025-11-17
- 作者 | Author: DentWise教学团队

**祝你学习愉快！| Happy Learning!** 🚀
