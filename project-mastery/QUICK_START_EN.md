# ⚡ DentWise 5-Minute Quick Start

> **Target Audience:** Developers who want to see the project running quickly
> **Estimated Time:** 5-10 minutes
> **Prerequisites:** Node.js 20+ and Git installed

---

## 🎯 Quick Goals

Complete in 5 minutes:
1. ✅ Clone project locally
2. ✅ Install dependencies
3. ✅ Configure environment variables
4. ✅ Start development server
5. ✅ See project running in browser

---

## 📋 Quick Steps

### Step 1: Clone Project (30 seconds)

```bash
# Clone the project
git clone https://github.com/BreydanTan/dentwise.git

# Navigate to project directory
cd dentwise
```

---

### Step 2: Install Dependencies (2-3 minutes)

```bash
# Install all dependencies
npm install
```

**⏳ Wait Time:** First-time installation may take 2-3 minutes. Please be patient.

**💡 Tip:** If installation is slow, use a mirror:
```bash
npm install --registry=https://registry.npmmirror.com
```

---

### Step 3: Configure Environment Variables (1 minute)

```bash
# Copy environment variable template
cp .env.example .env
```

**Edit the `.env` file and add required configurations:**

```bash
# Database connection (required)
DATABASE_URL="your_database_url_here"

# Clerk authentication (required)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="your_clerk_key_here"
CLERK_SECRET_KEY="your_clerk_secret_here"

# Other services can be configured later
```

**🚀 Quick Test Mode (Skip Database):**

If you don't have a database yet, you can temporarily skip database features to see the UI:

1. Open `src/middleware.ts`
2. Temporarily comment out database calls
3. Test frontend pages only

---

### Step 4: Run Database Migrations (30 seconds)

```bash
# Initialize database
npx prisma db push

# Generate Prisma Client
npx prisma generate
```

**⚠️ If No Database:** Skip this step and view UI only.

---

### Step 5: Start Development Server (10 seconds)

```bash
# Start the project
npm run dev
```

Success when you see:

```
✓ Ready in 2.3s
○ Local:        http://localhost:3000
○ Network:      http://192.168.x.x:3000
```

---

### Step 6: Open Browser (5 seconds)

**Visit in browser:** http://localhost:3000

You should see:
- ✅ DentWise homepage
- ✅ Navigation bar
- ✅ Sign In/Sign Up buttons

**Congratulations! 🎉 Project is running successfully!**

---

## 🔧 Quick Modification Test

### Modify Homepage Text (1 minute)

1. **Open file:** `src/app/page.tsx`

2. **Find this line:**
   ```tsx
   <h1>Welcome to DentWise</h1>
   ```

3. **Change to:**
   ```tsx
   <h1>Welcome to My Dental Clinic</h1>
   ```

4. **Save the file**

5. **Check browser** - Page auto-refreshes with your changes!

**🎊 Congratulations! You've completed your first code modification!**

---

## ❓ Quick Troubleshooting

### Q1: `npm install` error?

**Solution:**
```bash
# Clear cache
npm cache clean --force

# Remove node_modules
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

### Q2: Port 3000 already in use?

**Solution:**
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <process_id> /F

# macOS/Linux
lsof -ti:3000 | xargs kill -9

# Or use different port
PORT=3001 npm run dev
```

### Q3: Database connection failed?

**Temporary Solution:**
1. Skip database, view frontend only
2. Comment out database calls in `src/lib/db.ts`
3. Configure database later

**Permanent Solution:**
- Use free PostgreSQL database services:
  - [Neon](https://neon.tech) - Recommended
  - [Supabase](https://supabase.com)
  - [Railway](https://railway.app)

### Q4: Clerk authentication setup?

**Get free API keys quickly:**

1. Visit https://clerk.com
2. Sign up for free account
3. Create new application
4. Copy keys to `.env` file

**Detailed setup guide:** See `teaching-guide/06-stage4-full-replication.md`

---

## 📚 Next Steps

Congratulations on running DentWise! You have two paths:

### 🚀 Quick Exploration Mode

**Want to start modifying code immediately?**
1. Try changing more text and styles
2. Explore different pages in `src/app/`
3. Use Chrome DevTools to inspect elements

### 📖 Systematic Learning Mode (Recommended)

**Want to understand the project deeply?**

Read these documents in order:

1. **Read this first:** `specifications/PROJECT_SPEC_EN.md`
   → Understand overall architecture (1 hour)

2. **Then read this:** `teaching-guide/00-learning-overview.md`
   → Learn the learning roadmap (30 minutes)

3. **Start learning:** `teaching-guide/01-architecture-visuals.md`
   → Understand architecture design (1 hour)

4. **Follow stages:** `teaching-guide/03-stage1-foundation.md`
   → Begin Stage 1 learning (2 days)

**📅 Estimated Learning Time:** 4-6 weeks (2-3 hours/day)

**🎯 Learning Goal:** From beginner to independently developing similar projects

---

## 🆘 Need Help?

### Encountering Errors?

1. **Check Error Encyclopedia:** `teaching-guide/resources/error-encyclopedia.md`
   → Contains 20 most common errors

2. **Use Debugging Flowchart:** `teaching-guide/resources/debugging-flowchart.md`
   → Systematic problem diagnosis

3. **AI Collaboration:** `teaching-guide/prompts-library/debugging-prompts.md`
   → Copy prompts to ask AI for help

### Want to Learn More?

- **Complete Documentation:** 30+ detailed docs in `/project-mastery/`
- **Prompt Library:** 107 AI collaboration prompts ready to use
- **Practice Challenges:** 6 progressive challenge projects

### Community Support

- **GitHub Issues:** Submit questions and suggestions
- **Tech Communities:** See `COMMUNITY_EN.md`

---

## 🎉 Summary

**You just completed:**
- ✅ Project cloning and installation
- ✅ Development server startup
- ✅ Viewing running project in browser
- ✅ First code modification

**Next Steps:**
- 🚀 Immediate Exploration: Start modifying code, learn by doing
- 📖 Systematic Learning: Follow teaching guide for deep understanding (recommended)

---

**🌟 Tip:** If this quick start helped you, don't forget to give the project a Star ⭐!

**📧 Feedback:** Any questions or suggestions? Submit a GitHub Issue.

**Happy Learning! 🚀**

---

> **Document Version:** v1.0
> **Last Updated:** 2025-11-17
> **Project Version:** DentWise v1.0
