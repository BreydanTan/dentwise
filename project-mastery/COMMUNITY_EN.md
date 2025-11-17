# 🤝 DentWise Community Support Guide

> **Purpose:** Help you find appropriate support channels when encountering issues
> **Audience:** All DentWise learners and developers

---

## 📖 Table of Contents

1. [Before Asking for Help](#1-before-asking-for-help)
2. [GitHub Issues Guide](#2-github-issues-guide)
3. [Tech Community Recommendations](#3-tech-community-recommendations)
4. [AI Assistant Collaboration](#4-ai-assistant-collaboration)
5. [How to Ask Good Questions](#5-how-to-ask-good-questions)
6. [Community Etiquette](#6-community-etiquette)
7. [Contribution Guide](#7-contribution-guide)

---

## 1. Before Asking for Help

### 1.1 Try to Solve It Yourself First (Important!)

**Before asking for help, please complete these steps:**

#### ✅ Step 1: Check Project Documentation

```
1. Check Error Encyclopedia
   → teaching-guide/resources/error-encyclopedia.md

2. Use Debugging Flowchart
   → teaching-guide/resources/debugging-flowchart.md

3. Search Concept Dictionary
   → teaching-guide/02-concept-dictionary.md

4. Review relevant stage teaching guides
   → teaching-guide/03-stage1-foundation.md (etc.)
```

#### ✅ Step 2: Use AI Assistants

```
1. Use project-provided prompt templates
   → teaching-guide/prompts-library/debugging-prompts.md

2. Describe the issue in detail to AI (include error messages, code snippets)

3. Try solutions provided by AI
```

#### ✅ Step 3: Search Existing Resources

```
1. Google the error message (use English keywords)
2. Search similar issues in project GitHub Issues
3. Search on Stack Overflow
4. Search in tech communities
```

**🎯 Goal: 80% of problems can be self-resolved through these steps**

---

### 1.2 Prepare Problem Information

If the above methods don't work, prepare this information before asking:

#### 📋 Basic Information Checklist

```markdown
**Environment:**
- OS: [Windows 11 / macOS 14 / Ubuntu 22.04]
- Node.js version: [output of `node -v`]
- npm version: [output of `npm -v`]
- Project version: [Git commit hash or tag]

**Problem Description:**
[Clearly describe the issue in 1-2 sentences]

**Steps to Reproduce:**
1. [What you did in step 1]
2. [What you did in step 2]
3. [What problem occurred]

**Error Message:**
```
[Complete error stack, using code block format]
```

**Attempted Solutions:**
1. [Attempt 1 - result]
2. [Attempt 2 - result]

**Expected Result:**
[What you expected to see]

**Actual Result:**
[What actually happened]
```

#### 📸 Screenshots and Logs

- Screenshot of error message
- Browser console screenshot (F12)
- Terminal output screenshot
- Relevant code snippets

---

## 2. GitHub Issues Guide

### 2.1 When to Use GitHub Issues

**✅ Appropriate for Issues:**
- 🐛 Found a bug (program error)
- 💡 Feature suggestions
- 📖 Documentation errors or unclear content
- ❓ Problems that couldn't be resolved after trying all methods

**❌ Not Appropriate for Issues:**
- Basic JavaScript/React learning questions → Go to tech communities or AI assistants
- Duplicate issues already in Issues → Comment on original Issue
- Environment setup problems (not project-specific) → Check official docs
- Too broad questions ("how to learn programming") → Check learning guides

---

### 2.2 How to Submit Quality Issues

#### Step 1: Search for Similar Existing Issues

```
1. Visit https://github.com/BreydanTan/dentwise/issues
2. Use search box with keywords
3. Check closed Issues (may already have solutions)
```

#### Step 2: Choose Correct Issue Template

Project provides these templates:

- **🐛 Bug Report** - Report program errors
- **💡 Feature Request** - Suggest new features
- **📖 Documentation** - Documentation-related issues
- **❓ Question** - Usage questions

#### Step 3: Fill in Complete Information

**Good Issue Title Examples:**
```
✅ [Bug] npm install fails on Windows 11 with EACCES error
✅ [Feature] Request for dark mode support
✅ [Doc] Database config steps unclear in Stage 3 guide
✅ [Question] Prisma migrate error P1001

❌ Not working
❌ Help
❌ Problem
```

**Issue Content Template:**

````markdown
## Problem Description
[Clearly and concisely describe the issue]

## Environment
- OS: Windows 11
- Node: v20.10.0
- npm: v10.2.3

## Steps to Reproduce
1. Clone project
2. Run `npm install`
3. Following error appears

## Error Message
```
[Paste complete error message]
```

## Attempted Solutions
1. Deleted node_modules and reinstalled - didn't work
2. Cleared npm cache - didn't work

## Expected Behavior
Dependencies should install successfully

## Screenshots
[Add screenshots if helpful]

## Additional Information
[Any other relevant information]
````

---

### 2.3 Issue Etiquette

**✅ Should Do:**
- Use polite language
- Thank those who help you
- Close Issue promptly when resolved
- If you find solution yourself, share it to help others

**❌ Should Not Do:**
- Rush maintainers for responses (they're volunteers)
- Discuss multiple unrelated issues in one Issue
- Post offensive or disrespectful comments
- Submit duplicate Issues

---

## 3. Tech Community Recommendations

### 3.1 Stack Overflow (Essential)
- **URL:** https://stackoverflow.com
- **Best For:** All programming questions
- **Features:** World's largest tech Q&A community
- **Usage Tips:**
  - Must search before asking
  - Follow question guidelines
  - Provide minimal reproducible example

### 3.2 Reddit
- **Relevant Subreddits:**
  - r/nextjs - https://reddit.com/r/nextjs
  - r/reactjs - https://reddit.com/r/reactjs
  - r/typescript - https://reddit.com/r/typescript
- **Features:** Friendly community, active discussions

### 3.3 Next.js Official Forum
- **URL:** https://github.com/vercel/next.js/discussions
- **Best For:** Next.js-specific questions
- **Features:** Official team participation

---

### 3.4 Discord Servers (Recommended)

**React Official Discord:**
- Invite: https://discord.gg/reactiflux
- Channels: #next-js, #help-react

**Usage Tips:**
- Read channel rules
- Use search to find historical messages
- Mention relevant roles when asking

---

## 4. AI Assistant Collaboration

### 4.1 Recommended AI Assistants

#### ChatGPT (OpenAI)
- **Best For:** Code explanation, debugging, learning guidance
- **Tip:** Using project prompt templates works better

#### Claude (Anthropic)
- **Best For:** Deep technical discussions, code review
- **Tip:** Excels at handling large code blocks

#### GitHub Copilot
- **Best For:** Real-time code completion
- **Tip:** Free for students and open source contributors

---

### 4.2 How to Use AI Assistants Effectively

#### ✅ Good Question Format

```
I'm having an issue with the DentWise project:

**Background:**
I'm learning Stage 3 (Database Operations), trying to create my first appointment record.

**Problem:**
Getting error "PrismaClientKnownRequestError: P2002" when running the following code

**Code:**
```typescript
const appointment = await prisma.appointment.create({
  data: {
    userId: "user_123",
    doctorId: "doc_456",
    date: new Date(),
  }
})
```

**Error Message:**
[Complete error stack]

**My Understanding:**
Seems to be a unique constraint violation, but not sure which field.

**Questions:**
1. What's causing this error specifically?
2. How to fix it?
3. How to prevent it in the future?
```

#### ❌ Poor Question Format

```
Code doesn't work, what to do?

[Pastes large block of irrelevant code]

Help me write an appointment system
```

---

### 4.3 Use Project Prompt Library

Project provides **107+ professional prompt templates**:

```
📁 teaching-guide/prompts-library/
├── basic-prompts.md          (36 basic operation prompts)
├── debugging-prompts.md      (30 debugging prompts)
├── extension-prompts.md      (25 feature extension prompts)
└── scenario-prompts.md       (8 complete scenario prompts)
```

**How to Use:**
1. Find relevant prompt template
2. Fill in your specific information
3. Copy and paste to AI assistant
4. Get targeted help

---

## 5. How to Ask Good Questions

### 5.1 Characteristics of Good Questions

**🎯 SMART Principles:**

- **Specific** - Clearly identify the problem
- **Measurable** - Has clear success criteria
- **Achievable** - Problem is solvable
- **Relevant** - Related to project/technology
- **Time-bound** - Indicate urgency level

### 5.2 Question Comparison Examples

#### ❌ Poor Question

```
Q: "Why doesn't my code work?"

Problems:
- Too vague
- No error message
- No code
- Can't help
```

#### ✅ Good Question

```
Q: "In DentWise project, why does Prisma query return empty array instead of appointment records?"

**Environment:** Next.js 15, Prisma 6, PostgreSQL 14
**File:** src/app/api/appointments/route.ts:34

**Code:**
```typescript
const appointments = await prisma.appointment.findMany({
  where: { userId: currentUser.id }
})
console.log(appointments) // Output: []
```

**Database Status:**
- Ran prisma db push
- Manually inserted test data in database
- Confirmed userId exists and is correct

**Expected:** Returns all appointments for this user
**Actual:** Returns empty array

**Tried:**
1. Checked DATABASE_URL - correct
2. Ran prisma studio to view data - data exists
3. Tried findFirst - also returns null

**Question:**
Could it be that Clerk's userId format doesn't match database format?
```

**Why it's good:**
- ✅ Specific problem description
- ✅ Complete environment info
- ✅ Relevant code snippet
- ✅ Attempted solutions
- ✅ Proposed possible cause

---

### 5.3 XY Problem Warning

**What is an XY Problem?**

You have problem X, you think solution is Y, so you ask how to implement Y, but Y isn't actually the right approach.

**Example:**

```
❌ XY Problem:
Q: "How to use jQuery in Next.js?"

Actual problem (X): Want to show/hide element on button click
Wrong approach (Y): Think jQuery is needed
Right approach: Use React's useState

✅ Correct Question:
Q: "In DentWise project, how to show/hide appointment details on button click?"

This way others can directly tell you to use React state management instead of struggling with jQuery integration.
```

**How to Avoid:**
- Describe your **end goal**, not a specific implementation you thought of
- Explain **why** you need this solution
- Allow others to suggest different approaches

---

## 6. Community Etiquette

### 6.1 Basic Etiquette

**✅ Should Do:**

- 📝 **Use Clear Titles**
  - Good: `[Bug] Prisma migrate fails on macOS`
  - Bad: `Help me`

- 🙏 **Express Thanks**
  - "Thank you for your help!"
  - "This solution worked, thanks!"

- 📚 **Share Solutions**
  - If you find answer yourself, reply with explanation
  - Help others with same problem

- ⏱️ **Be Patient**
  - Maintainers and community members are volunteers
  - Usually get responses within 24-48 hours

**❌ Should Not Do:**

- ❌ Post offensive comments
- ❌ Repeatedly rush for responses
- ❌ Cross-post (post same question on multiple platforms)
- ❌ Delete question immediately after asking

---

### 6.2 Give Back to Community

**When you've learned, help others:**

1. **Answer Questions**
   - Help newcomers in GitHub Issues
   - Share experience in tech communities

2. **Improve Documentation**
   - Submit PRs to fix doc errors
   - Add missing explanations

3. **Share Learning Experience**
   - Write blog posts about learning journey
   - Create video tutorials

4. **Contribute Code**
   - Fix bugs
   - Add new features

---

## 7. Contribution Guide

### 7.1 How to Contribute

**Documentation Contribution (Easiest):**

```bash
1. Fork the project
2. Find document to modify
3. Edit and improve
4. Submit Pull Request
```

**Code Contribution:**

```bash
1. Check CONTRIBUTING.md (if exists)
2. Look for Issues tagged "good first issue"
3. Comment on Issue that you want to work on it
4. Fork project and create branch
5. Complete changes and test
6. Submit Pull Request
```

---

### 7.2 Pull Request Guidelines

**Good PR Titles:**
```
✅ Fix: Resolve timezone issue in appointment creation
✅ Docs: Update database config in Stage 3 teaching guide
✅ Feature: Add dark mode support

❌ Update
❌ Fix
```

**PR Description Template:**

````markdown
## Change Type
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Code refactor

## Description
[Describe what changes you made]

## Related Issue
Closes #123

## Testing
- [ ] Local tests pass
- [ ] Added new tests
- [ ] All existing tests pass

## Screenshots
[If UI changes, add before/after screenshots]
````

---

## 📞 Contact Information

### Project Related

- **GitHub Issues:** https://github.com/BreydanTan/dentwise/issues
- **GitHub Discussions:** https://github.com/BreydanTan/dentwise/discussions

### Urgent Issues

If you discover a **security vulnerability**, do not publish publicly:
- Email: [Project maintainer email]
- Use GitHub's private vulnerability reporting feature

---

## 🎉 Summary

**Golden Process for Seeking Help:**

```
1. Check project documentation (error encyclopedia, teaching guides)
   ↓
2. Use AI assistants (with project prompts)
   ↓
3. Search existing resources (Google, Stack Overflow)
   ↓
4. Prepare complete problem information
   ↓
5. Ask on appropriate platform (GitHub Issues / Tech communities)
   ↓
6. Wait patiently, communicate politely
   ↓
7. After resolved, share solution to help others
```

**Remember:**
- 🙏 Try yourself before asking
- 📝 Provide complete problem information
- 🤝 Be polite, patient, grateful
- 💡 Give back to community after learning

---

**Wishing you success in learning and development! 🚀**

Questions? Check docs first, then AI, finally community!

---

> **Document Version:** v1.0
> **Last Updated:** 2025-11-17
> **Maintainer:** DentWise Community
