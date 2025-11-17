# DentWise Project Specification (English Version)

> **Document Version:** v1.0
> **Generated Date:** 2025-11-16
> **Project Name:** DentWise - Modern Dental Clinic Management Platform
> **Target Audience:** Non-professional developers, tech enthusiasts, secondary developers

---

## 📚 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Technical Architecture](#2-technical-architecture)
3. [Database Design](#3-database-design)
4. [Core Business Processes](#4-core-business-processes)
5. [Frontend-Backend Interaction](#5-frontend-backend-interaction)
6. [API Interface Documentation](#6-api-interface-documentation)
7. [Environment Configuration Guide](#7-environment-configuration-guide)
8. [Secondary Development Guide](#8-secondary-development-guide)
9. [Deployment Guide](#9-deployment-guide)
10. [Appendix](#10-appendix)

---

## 1. Project Overview

### 1.1 Project Introduction

DentWise is a **modern dental clinic management platform**, functioning as an "intelligent clinic assistant" that helps dental clinics:
- 📅 **Manage Appointments** - Like a hotel front desk system for managing patient appointments
- 👥 **Manage Users** - Separate management of patient and doctor information
- 🤖 **AI Assistant** - Allows patients to consult about dental issues via voice (similar to Siri/Alexa)
- 💳 **Subscription System** - Offers free and paid plans (like Netflix's subscription model)
- 📧 **Automatic Notifications** - Automatically sends email reminders after appointment confirmation

**Simple Explanation:**
Imagine "Uber Eats," but:
- Food delivery platform → Dental clinic platform
- Customers → Patients
- Restaurants → Doctors
- Placing an order → Booking an appointment
- Delivery notification → Email notification

### 1.2 Main Features List

| Feature Module | Description | User Type |
|---------|---------|---------|
| 👤 **User Registration/Login** | Supports email/password, Google, GitHub login | All users |
| 📅 **Appointment System** | Select doctor, choose time, confirm appointment | Patients |
| 📊 **User Dashboard** | View appointment history, next appointment, health statistics | Patients |
| 🏥 **Doctor Management** | Manage doctor information, specialties, available times | Admin |
| 🤖 **AI Voice Assistant** | Voice consultation for dental issues (requires Pro subscription) | Pro users |
| 💳 **Subscription Management** | Free, AI Basic, Pro tiers | All users |
| 📧 **Email Notifications** | Appointment confirmation and reminder emails | Patients |
| 🎛️ **Admin Panel** | View all appointments, users, doctor data | Admin |

### 1.3 Technical Highlights

- ✅ **Latest Tech Stack** - Next.js 15 + React 19 + TypeScript
- ✅ **Server Actions First** - No need to write traditional REST APIs
- ✅ **Type Safety** - Full TypeScript + Prisma ORM
- ✅ **Enterprise Authentication** - Clerk provides out-of-the-box authentication
- ✅ **Modern UI** - Shadcn/ui + Tailwind CSS
- ✅ **AI Integration** - Vapi AI voice assistant
- ✅ **Ultra-fast Build** - Turbopack bundler (10x faster than Webpack)

### 1.4 Use Cases

1. **Small Dental Clinics** - Need digital appointment management
2. **Private Practices** - Small teams with 1-5 doctors
3. **Learning Projects** - Complete example for learning modern full-stack development
4. **Secondary Development Base** - Extensible to other clinic types (beauty, health checkups, etc.)

---

## 2. Technical Architecture

### 2.1 Overall Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         User Browser                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Landing  │  │Dashboard │  │Appointmnt│  │  Admin   │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       │             │             │             │           │
│       └─────────────┴─────────────┴─────────────┘           │
│                         │                                    │
└─────────────────────────┼────────────────────────────────────┘
                          │ HTTPS
┌─────────────────────────▼────────────────────────────────────┐
│                   Next.js 15 Application                     │
│  ┌────────────────────────────────────────────────────────┐ │
│  │          App Router (File-based Routing)               │ │
│  │  /         /dashboard    /appointments    /admin        │ │
│  └───────────────────┬────────────────────────────────────┘ │
│                      │                                       │
│  ┌──────────────────┴───────────────────────────────┐      │
│  │           Middleware (Auth Interceptor)          │      │
│  │           Clerk Auth Check → Route Protection    │      │
│  └──────────────────┬───────────────────────────────┘      │
│                     │                                       │
│  ┌─────────────────┴────────────┬──────────────────────┐   │
│  │                              │                       │   │
│  │  Server Actions              │  API Routes          │   │
│  │  (Server-side functions)     │  (REST endpoints)    │   │
│  │  ├─ users.ts                 │  └─ send-email/      │   │
│  │  ├─ doctors.ts               │      route.ts        │   │
│  │  └─ appointments.ts          │                       │   │
│  │                              │                       │   │
│  └─────────┬────────────────────┴───────────────────────┘   │
│            │                                                 │
└────────────┼─────────────────────────────────────────────────┘
             │
    ┌────────┴─────────┐
    │                  │
┌───▼────┐      ┌─────▼──────┐
│ Prisma │      │   External │
│  ORM   │      │   Services │
└───┬────┘      │ ┌─────────┐│
    │           │ │ Clerk   ││  Auth
┌───▼────────┐  │ │ Resend  ││  Email
│ PostgreSQL │  │ │ Vapi AI ││  Voice
│  Database  │  │ └─────────┘│
└────────────┘  └────────────┘
```

**Simple Explanation (Restaurant Analogy):**

| Technical Component | Restaurant Analogy | Description |
|---------|---------|------|
| Frontend Pages | Dining Hall | Where customers see the menu and seating |
| Server Actions | Waiters | Take orders and pass them to the kitchen |
| Prisma ORM | Kitchen Management System | Standardized kitchen operation procedures |
| PostgreSQL | Ingredient Storage | Stores all raw materials (data) |
| Clerk | Doorman | Checks customer membership cards (login verification) |
| Resend | SMS Notification | Tells customers "your order is ready" |
| Vapi AI | Smart Ordering Machine | Voice-interactive ordering assistant |

### 2.2 Technology Stack Explanation

#### Frontend Tech Stack

```
┌─ React 19 ───────────────────────────┐
│  Modern frontend UI library          │
│  Purpose: Build user interface comp. │
│  Like LEGO blocks for building pages │
└──────────────────────────────────────┘
         │
┌─ Next.js 15 ────────────────────────┐
│  Full-stack React framework          │
│  Purpose: Routing, Server Actions, SEO│
│  Like a house framework supporting   │
│  the entire application              │
└──────────────────────────────────────┘
         │
┌─ TypeScript ────────────────────────┐
│  Type-safe JavaScript                │
│  Purpose: Catch errors early         │
│  Like spell-check for code           │
└──────────────────────────────────────┘
         │
┌─ Tailwind CSS ──────────────────────┐
│  Atomic CSS framework                │
│  Purpose: Quickly design beautiful UI │
│  Like building blocks for styles     │
└──────────────────────────────────────┘
         │
┌─ Shadcn/ui ─────────────────────────┐
│  Beautiful UI component library      │
│  Purpose: Provides buttons, forms,   │
│  dialogs, etc.                       │
│  Like IKEA furniture - ready to use  │
└──────────────────────────────────────┘
```

#### Backend Tech Stack

```
┌─ Server Actions ────────────────────┐
│  Next.js server-side functions       │
│  Purpose: Handle database ops and    │
│  business logic                      │
│  Advantages: Auto type-safety, CSRF  │
│  protection                          │
│  Replaces traditional REST APIs      │
└──────────────────────────────────────┘
         │
┌─ Prisma ORM ────────────────────────┐
│  Modern database toolkit             │
│  Purpose: Type-safe database ops     │
│  Like a translator converting code   │
│  to SQL                              │
└──────────────────────────────────────┘
         │
┌─ PostgreSQL ────────────────────────┐
│  Powerful relational database        │
│  Purpose: Store all user, doctor,    │
│  appointment data                    │
│  Like a super-enhanced Excel         │
└──────────────────────────────────────┘
```

#### External Service Integration

```
┌─ Clerk ─────────────────────────────┐
│  Enterprise authentication service   │
│  Purpose: User registration, login,  │
│  permission management               │
│  Supports: Email/password, Google,   │
│  GitHub                              │
│  Advantage: No need to write auth    │
│  code yourself                       │
└──────────────────────────────────────┘

┌─ Resend ────────────────────────────┐
│  Modern email delivery service       │
│  Purpose: Send appointment           │
│  confirmation emails                 │
│  Advantage: Simple API, high         │
│  delivery rate                       │
└──────────────────────────────────────┘

┌─ Vapi AI ───────────────────────────┐
│  Voice AI assistant platform         │
│  Purpose: Let users consult about    │
│  dental issues via voice             │
│  Like Siri-style voice interaction   │
└──────────────────────────────────────┘
```

### 2.3 Frontend-Backend Interaction Diagram

```
┌───────────────────────────────────────────────────────────────┐
│                    User Operation Flow                         │
└───────────────────────────────────────────────────────────────┘

User clicks "Book Doctor" button in browser
         │
         ▼
┌────────────────────────┐
│  1. Frontend Validation │  Using Zod Schema
│     Check if input valid│  e.g.: Date cannot be in the past
└──────────┬─────────────┘
           │
           ▼ (Validation passed)
┌────────────────────────┐
│  2. Call Server Action │  e.g.: createAppointment()
│     "use server"       │  Call directly in component
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  3. Server-side Process│
│     ├─ Verify user perms│ Get current user via Clerk
│     ├─ Database ops    │  Insert data via Prisma
│     └─ Return result   │  Success/failure message
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  4. Call External Svc  │
│     └─ Send email notif│ Via Resend API
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  5. Update UI          │
│     ├─ Show success msg│  "Appointment successful!"
│     ├─ Refresh data    │  Auto-fetch appointment list
│     └─ Redirect to dash│  redirect('/dashboard')
└────────────────────────┘
```

**Code Example:**

```typescript
// Frontend component - src/app/appointments/page.tsx
"use client"

import { createAppointment } from "@/lib/actions/appointments"

function BookingForm() {
  const handleSubmit = async (data: FormData) => {
    // Step 1: Frontend collects data
    const appointmentData = {
      doctorId: data.get('doctorId'),
      date: data.get('date'),
      time: data.get('time')
    }

    // Step 2: Call Server Action
    const result = await createAppointment(appointmentData)

    // Step 5: Update UI
    if (result.success) {
      alert("Appointment successful!")
      router.push('/dashboard')
    }
  }

  return <form onSubmit={handleSubmit}>...</form>
}

// Backend Server Action - src/lib/actions/appointments.ts
"use server"

import { auth } from "@clerk/nextjs"
import { prisma } from "@/lib/prisma"

export async function createAppointment(data: AppointmentData) {
  // Step 3: Server-side processing
  const { userId } = await auth() // Verify user

  // Step 3: Database operation
  const appointment = await prisma.appointment.create({
    data: {
      userId: userId,
      doctorId: data.doctorId,
      date: data.date,
      time: data.time,
      status: "PENDING"
    }
  })

  // Step 4: Send email
  await fetch('/api/send-appointment-email', {
    method: 'POST',
    body: JSON.stringify({ appointmentId: appointment.id })
  })

  return { success: true, appointment }
}
```

### 2.4 Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│         Complete Data Flow: User Views Appointment List      │
└─────────────────────────────────────────────────────────────┘

1️⃣ User visits /dashboard
         │
         ▼
2️⃣ Next.js renders page (server-side)
         │
         ├─ Call currentUser() ──→ Clerk API ──→ Get user info
         │
         ├─ Call getUserAppointments() ──→ Server Action
         │                                    │
         │                                    ▼
         │                            Prisma queries database
         │                                    │
         │                                    ▼
         │                            SELECT * FROM appointments
         │                            WHERE userId = '...'
         │                            ORDER BY date ASC
         │                                    │
         │                                    ▼
         │                            Return appointment array
         │                                    │
         ◀────────────────────────────────────┘
         │
         ▼
3️⃣ Render HTML and send to browser
         │
         ▼
4️⃣ User sees appointment list
```

---

## 3. Database Design

### 3.1 Data Model Relationship Diagram

```
┌──────────────────┐
│      User        │  User table (patients)
│──────────────────│
│ id (Primary Key) │
│ clerkId (Unique) │  ◄─── Links to Clerk auth system
│ email (Unique)   │
│ firstName        │
│ lastName         │
│ phone            │
│ createdAt        │
│ updatedAt        │
└────────┬─────────┘
         │
         │ 1:N (One user has many appointments)
         │
         ▼
┌──────────────────┐
│   Appointment    │  Appointment table
│──────────────────│
│ id (Primary Key) │
│ userId (FK) ─────┼──→ Points to User.id
│ doctorId (FK)────┼──→ Points to Doctor.id
│ date             │
│ time             │
│ status           │  PENDING/CONFIRMED/COMPLETED/CANCELLED
│ notes            │
│ createdAt        │
│ updatedAt        │
└────────┬─────────┘
         │
         │ N:1 (Many appointments belong to one doctor)
         │
         ▼
┌──────────────────┐
│     Doctor       │  Doctor table
│──────────────────│
│ id (Primary Key) │
│ name             │
│ specialty        │  Specialty (orthodontics, implants, etc.)
│ availability     │  Available time slots (JSON format)
│ createdAt        │
│ updatedAt        │
└──────────────────┘
```

**Simple Explanation (Library Analogy):**

- **User table** = Library membership card database (records each member's info)
- **Doctor table** = Librarian roster (records each librarian's expertise)
- **Appointment table** = Book borrowing records (records who borrowed what from which librarian and when)

### 3.2 User Table Detailed Explanation

**Table Name:** `users`

**Purpose:** Store all registered patient information

**Field Explanation:**

| Field Name | Type | Required | Default | Description | Example |
|--------|------|------|--------|------|----------|
| `id` | String | ✅ | cuid() | Unique identifier | `clxyz123abc...` |
| `clerkId` | String | ✅ | - | Clerk system user ID | `user_2abc3def...` |
| `email` | String | ✅ | - | User email (for login) | `john@example.com` |
| `firstName` | String | ❌ | null | First name | `John` |
| `lastName` | String | ❌ | null | Last name | `Doe` |
| `phone` | String | ❌ | null | Phone number | `+1234567890` |
| `createdAt` | DateTime | ✅ | now() | Registration time | `2025-01-15 10:30:00` |
| `updatedAt` | DateTime | ✅ | auto | Update time | `2025-03-20 14:20:00` |

**Code Definition:**

```prisma
// Location: prisma/schema.prisma:17-31

model User {
  id           String        @id @default(cuid())
  clerkId      String        @unique
  email        String        @unique
  firstName    String?
  lastName     String?
  phone        String?
  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt
  appointments Appointment[]

  @@map("users")
}
```

**Usage Example:**

```typescript
// Create new user
const newUser = await prisma.user.create({
  data: {
    clerkId: "user_2abc3def",
    email: "john@example.com",
    firstName: "John",
    lastName: "Doe"
  }
})

// Query user
const user = await prisma.user.findUnique({
  where: { clerkId: "user_2abc3def" }
})

// Query user with all appointments
const userWithAppointments = await prisma.user.findUnique({
  where: { id: "clxyz123" },
  include: { appointments: true }
})
```

### 3.3 Doctor Table Detailed Explanation

**Table Name:** `doctors`

**Purpose:** Store all doctor information and available times

**Field Explanation:**

| Field Name | Type | Required | Default | Description | Example |
|--------|------|------|--------|------|----------|
| `id` | String | ✅ | cuid() | Unique identifier | `doctor_abc123...` |
| `name` | String | ✅ | - | Doctor name | `Dr. Smith` |
| `specialty` | String | ✅ | - | Specialty | `Orthodontics` |
| `availability` | String | ✅ | - | Available times (JSON) | `{"monday": ["09:00", "14:00"]}` |
| `createdAt` | DateTime | ✅ | now() | Creation time | `2025-01-01 00:00:00` |
| `updatedAt` | DateTime | ✅ | auto | Update time | `2025-02-15 10:00:00` |

**Code Definition:**

```prisma
// Location: prisma/schema.prisma:33-42

model Doctor {
  id           String        @id @default(cuid())
  name         String
  specialty    String
  availability String        // JSON string storing time slots
  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt
  appointments Appointment[]

  @@map("doctors")
}
```

**Availability Field Explanation:**

```json
{
  "monday": ["09:00-12:00", "14:00-17:00"],
  "tuesday": ["09:00-12:00", "14:00-17:00"],
  "wednesday": ["09:00-12:00"],
  "thursday": ["14:00-17:00"],
  "friday": ["09:00-12:00", "14:00-17:00"],
  "saturday": [],
  "sunday": []
}
```

**Usage Example:**

```typescript
// Create doctor
const doctor = await prisma.doctor.create({
  data: {
    name: "Dr. Smith",
    specialty: "Orthodontics",
    availability: JSON.stringify({
      monday: ["09:00-12:00", "14:00-17:00"],
      friday: ["09:00-12:00"]
    })
  }
})

// Get all orthodontists
const orthodontists = await prisma.doctor.findMany({
  where: { specialty: "Orthodontics" }
})
```

### 3.4 Appointment Table Detailed Explanation

**Table Name:** `appointments`

**Purpose:** Store all appointment records, linking users and doctors

**Field Explanation:**

| Field Name | Type | Required | Default | Description | Example |
|--------|------|------|--------|------|----------|
| `id` | String | ✅ | cuid() | Unique identifier | `appt_xyz789...` |
| `userId` | String | ✅ | - | Patient ID (FK) | Points to User.id |
| `doctorId` | String | ✅ | - | Doctor ID (FK) | Points to Doctor.id |
| `date` | String | ✅ | - | Appointment date | `2025-03-20` |
| `time` | String | ✅ | - | Appointment time | `14:00` |
| `status` | Enum | ✅ | PENDING | Appointment status | `CONFIRMED` |
| `notes` | String | ❌ | null | Notes | `Tooth pain for 2 weeks` |
| `createdAt` | DateTime | ✅ | now() | Creation time | `2025-03-01 10:00:00` |
| `updatedAt` | DateTime | ✅ | auto | Update time | `2025-03-02 09:00:00` |

**Status Enum Values:**

```typescript
enum AppointmentStatus {
  PENDING    // Pending (user just booked)
  CONFIRMED  // Confirmed (admin confirmed)
  COMPLETED  // Completed (visit finished)
  CANCELLED  // Cancelled (user or admin cancelled)
}
```

**Code Definition:**

```prisma
// Location: prisma/schema.prisma:44-60

model Appointment {
  id        String            @id @default(cuid())
  userId    String
  doctorId  String
  date      String
  time      String
  status    AppointmentStatus @default(PENDING)
  notes     String?
  createdAt DateTime          @default(now())
  updatedAt DateTime          @updatedAt

  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  doctor Doctor @relation(fields: [doctorId], references: [id], onDelete: Cascade)

  @@map("appointments")
}

enum AppointmentStatus {
  PENDING
  CONFIRMED
  COMPLETED
  CANCELLED
}
```

**Relationship Explanation:**

```
Appointment.userId ──→ User.id (Cascade delete)
  - If a user is deleted, all their appointments are also deleted

Appointment.doctorId ──→ Doctor.id (Cascade delete)
  - If a doctor is deleted, all their appointments are also deleted
```

**Usage Example:**

```typescript
// Create appointment
const appointment = await prisma.appointment.create({
  data: {
    userId: "user_123",
    doctorId: "doctor_456",
    date: "2025-03-20",
    time: "14:00",
    notes: "Tooth pain for 2 weeks",
    status: "PENDING"
  }
})

// Query appointment (including user and doctor info)
const appointmentDetails = await prisma.appointment.findUnique({
  where: { id: "appt_789" },
  include: {
    user: true,   // Include complete user info
    doctor: true  // Include complete doctor info
  }
})

// Update appointment status
await prisma.appointment.update({
  where: { id: "appt_789" },
  data: { status: "CONFIRMED" }
})

// Query user's all future appointments
const futureAppointments = await prisma.appointment.findMany({
  where: {
    userId: "user_123",
    status: "CONFIRMED",
    date: { gte: new Date().toISOString().split('T')[0] }
  },
  orderBy: [
    { date: 'asc' },
    { time: 'asc' }
  ]
})
```

---

## 4. Core Business Processes

### 4.1 User Registration/Login Flow

```
┌─────────────────────────────────────────────────────────────┐
│                User Registration/Login Flow                  │
└─────────────────────────────────────────────────────────────┘

1️⃣ User visits DentWise website (/)
         │
         ▼
2️⃣ Click "Login" or "Sign Up" button
         │
         ▼
┌────────────────────────┐
│   Clerk Login Modal    │
│  ┌──────────────────┐ │
│  │ 📧 Email + Password│ │
│  │ 🔵 Google Login   │ │
│  │ 🐙 GitHub Login   │ │
│  └──────────────────┘ │
└───────────┬────────────┘
            │
            ▼
3️⃣ Clerk verifies identity
            │
        ┌───┴───┐
        │       │
     Success  Failed
        │       │
        │       └──→ Show error message (email exists/wrong password, etc.)
        │
        ▼
4️⃣ Clerk creates Session
    Generates JWT Token
        │
        ▼
5️⃣ Redirect to home page (/)
        │
        ▼
6️⃣ Execute syncUser() Server Action
        │
        ▼
7️⃣ Query local database
    prisma.user.findUnique({ where: { clerkId } })
        │
    ┌───┴───┐
    │       │
  Found   Not Found
    │       │
    │       └──→ Create new user record
    │            prisma.user.create({
    │              clerkId, email, firstName, lastName
    │            })
    │
    └──→ Return user info
         │
         ▼
8️⃣ Auto redirect to /dashboard
         │
         ▼
9️⃣ User sees personal dashboard
```

**Related Code Files:**

- `src/app/page.tsx:8-16` - Login redirect logic
- `src/lib/actions/users.ts:14-22` - syncUser function
- `src/middleware.ts:1-13` - Clerk authentication middleware

**Example Code:**

```typescript
// src/app/page.tsx
import { currentUser } from "@clerk/nextjs/server"
import { syncUser } from "@/lib/actions/users"
import { redirect } from "next/navigation"

export default async function HomePage() {
  const user = await currentUser() // Get Clerk user

  if (user) {
    await syncUser() // Sync to local database
    redirect("/dashboard") // Redirect to dashboard
  }

  return <LandingPage /> // Show landing page
}

// src/lib/actions/users.ts
"use server"
import { auth, currentUser } from "@clerk/nextjs/server"
import { prisma } from "@/lib/prisma"

export async function syncUser() {
  const { userId: clerkId } = await auth()
  const user = await currentUser()

  if (!user || !clerkId) return null

  // Check if user exists
  const existingUser = await prisma.user.findUnique({
    where: { clerkId }
  })

  if (existingUser) return existingUser

  // Create new user
  const newUser = await prisma.user.create({
    data: {
      clerkId: clerkId,
      email: user.emailAddresses[0].emailAddress,
      firstName: user.firstName || "",
      lastName: user.lastName || "",
    }
  })

  return newUser
}
```

### 4.2 Doctor Appointment Booking Flow

```
┌─────────────────────────────────────────────────────────────┐
│                Complete Doctor Booking Flow                  │
└─────────────────────────────────────────────────────────────┘

1️⃣ User logs in and visits /appointments
         │
         ▼
2️⃣ 【Step 1: Select Doctor】
    ┌─────────────────────────┐
    │ Show all available docs │
    │ ┌─────┐  ┌─────┐  ┌────┐│
    │ │Dr.Li│  │Dr.Wang│ │Dr.Z││
    │ │Ortho│  │Implnt│  │Whit││
    │ └─────┘  └─────┘  └────┘│
    └────────────┬────────────┘
                 │
                 ▼ (User selects "Dr. Li")
3️⃣ Call getDoctors() Server Action
    Return all doctors list
         │
         ▼
4️⃣ 【Step 2: Select Date and Time】
    ┌─────────────────────────┐
    │ Date picker:            │
    │ 📅 2025-03-20           │
    │                         │
    │ Available time slots:   │
    │ ⭕ 09:00  ⭕ 10:00     │
    │ ⭕ 14:00  ❌ 15:00 Taken│
    │ ⭕ 16:00               │
    └────────────┬────────────┘
                 │
                 ▼ (User selects "2025-03-20 14:00")
5️⃣ Frontend validation
    ├─ Date cannot be in the past
    ├─ Time within doctor's availability
    └─ Time not already booked by others
         │
         ▼ (Validation passed)
6️⃣ 【Step 3: Confirm Appointment】
    ┌─────────────────────────┐
    │ Appointment summary:    │
    │ Doctor: Dr. Li          │
    │ Date: 2025-03-20        │
    │ Time: 14:00             │
    │ Notes: [Optional input] │
    │                         │
    │ [Confirm] [Go Back]     │
    └────────────┬────────────┘
                 │
                 ▼ (User clicks "Confirm")
7️⃣ Call createAppointment() Server Action
    ├─ Get current user ID (via Clerk)
    ├─ Insert database record
    │   status: "PENDING"
    └─ Return new appointment ID
         │
         ▼
8️⃣ Call email API
    POST /api/send-appointment-email
    ├─ Send to patient: confirmation email
    └─ Optional: Send to doctor/admin
         │
         ▼
9️⃣ Show success message
    "Appointment successful! We've sent a confirmation email."
         │
         ▼
🔟 Redirect to /dashboard
    User can see new appointment in dashboard
```

**Related Code Files:**

- `src/app/appointments/page.tsx:1-191` - Appointment page main logic
- `src/lib/actions/doctors.ts` - Doctor-related operations
- `src/lib/actions/appointments.ts` - Appointment-related operations
- `src/app/api/send-appointment-email/route.ts` - Email sending API

**Key Code Snippets:**

```typescript
// Step 1: Get doctors list
const doctors = await getDoctors()

// Step 2: Frontend validation (Zod Schema)
const appointmentSchema = z.object({
  doctorId: z.string(),
  date: z.string().refine(val => new Date(val) >= new Date(), {
    message: "Date cannot be in the past"
  }),
  time: z.string(),
  notes: z.string().optional()
})

// Step 3: Create appointment
const appointment = await createAppointment({
  doctorId: selectedDoctor.id,
  date: "2025-03-20",
  time: "14:00",
  notes: userNotes
})

// Step 4: Send email
await fetch('/api/send-appointment-email', {
  method: 'POST',
  body: JSON.stringify({
    appointmentId: appointment.id,
    patientEmail: user.email,
    doctorName: selectedDoctor.name
  })
})
```

### 4.3 Admin Appointment Confirmation Flow

```
1️⃣ Admin logs in (email must be ADMIN_EMAIL)
         │
         ▼
2️⃣ Visit /admin page
    ├─ Middleware checks user email
    │   if (user.email !== ADMIN_EMAIL) → Deny access
    └─ Allow entry
         │
         ▼
3️⃣ Show admin dashboard
    ┌─────────────────────────────┐
    │ 📊 Statistics               │
    │ - Total appointments: 125   │
    │ - Pending: 8                │
    │ - Today's appointments: 12  │
    └─────────────────────────────┘
         │
         ▼
4️⃣ View pending appointments list
    Call getAllAppointments({ status: "PENDING" })
    ┌─────────────────────────────┐
    │ ID   Patient Doctor  Date  Status│
    │ #123 John   Dr.Li  03-20  🟡Pending│
    │ #124 Jane   Dr.Wang 03-21 🟡Pending│
    └─────────────┬───────────────┘
                  │
                  ▼ (Admin clicks "Confirm" button)
5️⃣ Call updateAppointmentStatus()
    Parameters: {
      appointmentId: "123",
      status: "CONFIRMED"
    }
         │
         ▼
6️⃣ Database update
    prisma.appointment.update({
      where: { id: "123" },
      data: { status: "CONFIRMED" }
    })
         │
         ▼
7️⃣ Send confirmation email to patient
    "Your appointment has been confirmed!"
         │
         ▼
8️⃣ Refresh admin page
    Pending count: 8 → 7
```

**Related Code Files:**

- `src/app/admin/page.tsx` - Admin page
- `src/lib/actions/appointments.ts` - updateAppointmentStatus function
- `src/middleware.ts` - Admin permission check

### 4.4 AI Voice Assistant Usage Flow

```
1️⃣ User logs in and subscribes to Pro plan
         │
         ▼
2️⃣ Visit /voice page
    ├─ Middleware checks subscription status
    │   if (!user.has({ plan: "ai_basic" | "ai_pro" }))
    │   → Redirect to /pro upgrade page
    └─ Allow entry
         │
         ▼
3️⃣ Initialize Vapi AI client
    useVapi({
      publicKey: VAPI_PUBLIC_KEY,
      assistant: VAPI_ASSISTANT_ID
    })
         │
         ▼
4️⃣ User clicks "Start Conversation" button
         │
         ▼
5️⃣ Browser requests microphone permission
    navigator.mediaDevices.getUserMedia()
         │
         ▼ (User allows)
6️⃣ Establish WebSocket connection to Vapi server
    wss://api.vapi.ai/...
         │
         ▼
7️⃣ User speaks: "My tooth hurts, what should I do?"
         │
         ├─→ Speech-to-Text
         │   "My tooth hurts, what should I do?"
         │
         ├─→ AI Processing (based on preset prompts)
         │   Vapi AI analyzes + generates answer
         │
         └─→ Text-to-Speech
             Plays AI answer: "Tooth pain can be caused by various reasons..."
         │
         ▼
8️⃣ Conversation continues
    User can ask follow-ups or end conversation
         │
         ▼
9️⃣ Click "End Conversation"
    Disconnect WebSocket connection
```

**Related Code Files:**

- `src/app/voice/page.tsx` - Voice assistant page
- `src/lib/vapi.ts` - Vapi client configuration
- `src/lib/vapi-prompt.ts` - AI assistant prompt template

**AI Prompt Example:**

```typescript
// src/lib/vapi-prompt.ts
export const vapiPrompt = `
You are a professional dental consultation assistant. Your tasks are:
1. Answer common dental health questions
2. Provide basic care advice
3. Recommend when to seek medical attention
4. Cannot diagnose diseases or prescribe medication

Example user questions:
- "My teeth are sensitive, what should I do?"
- "How to prevent cavities?"
- "What should I watch out for after teeth cleaning?"

Answer requirements:
- Concise and clear (within 30 seconds)
- Friendly and professional tone
- Recommend booking a doctor when necessary
`
```

---

## 5. Frontend-Backend Interaction

### 5.1 Server Actions vs API Routes

**DentWise primarily uses Server Actions**, with only 1 API Route for email sending.

#### Why Choose Server Actions?

| Comparison | Server Actions | Traditional API Routes |
|---------|----------------|----------------|
| **Type Safety** | ✅ Auto type inference | ❌ Manual type definition |
| **Code Volume** | ✅ Less (no routes needed) | ❌ More (need endpoints) |
| **CSRF Protection** | ✅ Built-in automatically | ❌ Must add manually |
| **Calling Method** | ✅ Call like functions | ❌ Need fetch + JSON |
| **Error Handling** | ✅ try/catch works | ❌ Need to check HTTP status codes |

**Simple Explanation:**

- **Server Actions** = Directly call waiter to order
- **API Routes** = Pick up phone to order delivery

### 5.2 Server Actions Calling Methods

#### Method 1: Direct Call in Component

```typescript
// src/app/dashboard/page.tsx
import { getUserAppointments } from "@/lib/actions/appointments"

export default async function DashboardPage() {
  // Call directly like a regular function
  const appointments = await getUserAppointments()

  return (
    <div>
      {appointments.map(apt => (
        <div key={apt.id}>{apt.date} {apt.time}</div>
      ))}
    </div>
  )
}
```

#### Method 2: Use in Form Submission

```typescript
// src/app/appointments/page.tsx
"use client"
import { createAppointment } from "@/lib/actions/appointments"

function BookingForm() {
  const handleSubmit = async (formData: FormData) => {
    const result = await createAppointment({
      doctorId: formData.get('doctorId') as string,
      date: formData.get('date') as string,
      time: formData.get('time') as string
    })

    if (result.success) {
      alert("Appointment successful!")
    }
  }

  return (
    <form action={handleSubmit}>
      {/* Form fields */}
    </form>
  )
}
```

#### Method 3: Using TanStack Query (React Query)

```typescript
// src/components/AppointmentList.tsx
"use client"
import { useQuery } from "@tanstack/react-query"
import { getUserAppointments } from "@/lib/actions/appointments"

function AppointmentList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['appointments'],
    queryFn: getUserAppointments
  })

  if (isLoading) return <div>Loading...</div>
  if (error) return <div>Loading failed</div>

  return (
    <div>
      {data?.map(apt => (
        <AppointmentCard key={apt.id} appointment={apt} />
      ))}
    </div>
  )
}
```

### 5.3 Data Fetching Patterns

#### Pattern 1: Server-Side Rendering (SSR)

```typescript
// Server component (default)
export default async function DashboardPage() {
  // Fetch data on server
  const user = await currentUser()
  const stats = await getUserAppointmentStats()

  // Render directly, no useEffect needed
  return (
    <div>
      <h1>Welcome, {user.firstName}!</h1>
      <p>Total appointments: {stats.totalAppointments}</p>
    </div>
  )
}
```

**Advantages:**
- ✅ SEO-friendly (search engines can see content)
- ✅ Fast first page load (server returns complete HTML)
- ✅ No loading state needed

#### Pattern 2: Client-Side Fetching (CSR)

```typescript
// Client component
"use client"
import { useState, useEffect } from "react"
import { getDoctors } from "@/lib/actions/doctors"

export default function DoctorSelector() {
  const [doctors, setDoctors] = useState([])

  useEffect(() => {
    getDoctors().then(setDoctors)
  }, [])

  return (
    <select>
      {doctors.map(doc => (
        <option key={doc.id}>{doc.name}</option>
      ))}
    </select>
  )
}
```

**Use Cases:**
- Load after user interaction
- Frequently updated data
- SEO not needed

#### Pattern 3: Hybrid Mode (Recommended)

```typescript
// Server component loads initial data
export default async function AppointmentsPage() {
  const initialAppointments = await getUserAppointments()

  // Pass to client component
  return <AppointmentList initialData={initialAppointments} />
}

// Client component handles interaction
"use client"
function AppointmentList({ initialData }) {
  const { data } = useQuery({
    queryKey: ['appointments'],
    queryFn: getUserAppointments,
    initialData: initialData  // Use SSR data
  })

  // User can refresh, filter, etc.
  return <div>{/* Render list */}</div>
}
```

### 5.4 Form Validation Flow

```
┌─────────────────────────────────────────────────────────────┐
│                  Dual Form Validation Protection             │
└─────────────────────────────────────────────────────────────┘

1️⃣ User fills out form
    ┌─────────────────┐
    │ Date: 2025-01-01│  ← Input past date
    │ Time: 99:99     │  ← Input invalid time
    └────────┬────────┘
             │
             ▼
2️⃣ 【Frontend Validation】Using Zod Schema
    const schema = z.object({
      date: z.string().refine(val => new Date(val) >= new Date()),
      time: z.string().regex(/^([0-1]?[0-9]|2[0-3]):[0-5][0-9]$/)
    })
             │
        ┌────┴────┐
        │         │
      Pass      Fail
        │         │
        │         └──→ Show error tooltip (real-time)
        │              "Date cannot be in the past"
        │              "Invalid time format"
        │
        ▼
3️⃣ Submit to Server Action
    await createAppointment(data)
             │
             ▼
4️⃣ 【Backend Validation】Check again
    ├─ Verify user is logged in
    ├─ Verify data format
    ├─ Verify business rules (time conflict check)
    └─ Verify permissions
             │
        ┌────┴────┐
        │         │
      Pass      Fail
        │         │
        │         └──→ Return error message
        │              { success: false, error: "Time slot already booked" }
        │
        ▼
5️⃣ Write to database
```

**Code Example:**

```typescript
// Frontend validation Schema
import { z } from "zod"

const appointmentSchema = z.object({
  doctorId: z.string().min(1, "Please select a doctor"),
  date: z.string().refine(val => {
    return new Date(val) >= new Date()
  }, "Date cannot be in the past"),
  time: z.string().regex(
    /^([0-1]?[0-9]|2[0-3]):[0-5][0-9]$/,
    "Invalid time format"
  ),
  notes: z.string().max(500, "Notes max 500 characters").optional()
})

// Using React Hook Form
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"

function BookingForm() {
  const form = useForm({
    resolver: zodResolver(appointmentSchema)
  })

  const onSubmit = async (data) => {
    // Frontend validation passed, call Server Action
    const result = await createAppointment(data)

    if (!result.success) {
      // Handle backend validation error
      form.setError("root", { message: result.error })
    }
  }

  return <form onSubmit={form.handleSubmit(onSubmit)}>...</form>
}

// Server Action backend validation
"use server"
export async function createAppointment(data: AppointmentData) {
  // 1. Verify user login
  const { userId } = await auth()
  if (!userId) {
    return { success: false, error: "Please login first" }
  }

  // 2. Validate data format again
  const validated = appointmentSchema.safeParse(data)
  if (!validated.success) {
    return { success: false, error: "Invalid data format" }
  }

  // 3. Business rule validation: Check time conflicts
  const existing = await prisma.appointment.findFirst({
    where: {
      doctorId: data.doctorId,
      date: data.date,
      time: data.time,
      status: { not: "CANCELLED" }
    }
  })

  if (existing) {
    return { success: false, error: "Time slot already booked" }
  }

  // 4. Write to database
  const appointment = await prisma.appointment.create({
    data: { ...validated.data, userId }
  })

  return { success: true, appointment }
}
```

---

## 6. API Interface Documentation

### 6.1 Server Actions Interfaces

#### User Operations (users.ts)

##### `syncUser()`

**Function:** Sync Clerk user to local database

**File Location:** `src/lib/actions/users.ts:14-22`

**Calling Method:**
```typescript
import { syncUser } from "@/lib/actions/users"

const user = await syncUser()
```

**Return Value:**
```typescript
{
  id: string
  clerkId: string
  email: string
  firstName: string | null
  lastName: string | null
  phone: string | null
  createdAt: Date
  updatedAt: Date
} | null
```

**Business Logic:**
1. Get current logged-in user's Clerk ID
2. Query local database for existing user
3. If not exists, create new user record
4. Return user information

---

#### Doctor Operations (doctors.ts)

##### `getDoctors()`

**Function:** Get all doctors list

**File Location:** `src/lib/actions/doctors.ts`

**Calling Method:**
```typescript
import { getDoctors } from "@/lib/actions/doctors"

const doctors = await getDoctors()
```

**Return Value:**
```typescript
[
  {
    id: string
    name: string
    specialty: string
    availability: string  // JSON format
    createdAt: Date
    updatedAt: Date
  },
  ...
]
```

##### `getDoctorById(id: string)`

**Function:** Get single doctor information by ID

**Parameters:**
```typescript
{
  id: string  // Doctor ID
}
```

**Return Value:**
```typescript
{
  id: string
  name: string
  specialty: string
  availability: string
  appointments: Appointment[]  // All appointments included
} | null
```

##### `createDoctor(data)`

**Function:** Create new doctor (admin only)

**Parameters:**
```typescript
{
  name: string
  specialty: string
  availability: {
    monday: string[]
    tuesday: string[]
    // ... other days
  }
}
```

**Return Value:**
```typescript
{
  success: boolean
  doctor?: Doctor
  error?: string
}
```

##### `updateDoctor(id, data)`

**Function:** Update doctor information (admin only)

**Parameters:**
```typescript
{
  id: string
  data: {
    name?: string
    specialty?: string
    availability?: object
  }
}
```

---

#### Appointment Operations (appointments.ts)

##### `getUserAppointments()`

**Function:** Get all appointments for current user

**Calling Method:**
```typescript
import { getUserAppointments } from "@/lib/actions/appointments"

const appointments = await getUserAppointments()
```

**Return Value:**
```typescript
[
  {
    id: string
    date: string
    time: string
    status: "PENDING" | "CONFIRMED" | "COMPLETED" | "CANCELLED"
    notes: string | null
    doctor: {
      id: string
      name: string
      specialty: string
    }
    createdAt: Date
  },
  ...
]
```

##### `getUserAppointmentStats()`

**Function:** Get user appointment statistics

**Return Value:**
```typescript
{
  totalAppointments: number      // Total appointments
  completedAppointments: number  // Completed count
}
```

**Example:**
```typescript
const stats = await getUserAppointmentStats()
// { totalAppointments: 15, completedAppointments: 12 }
```

##### `createAppointment(data)`

**Function:** Create new appointment

**Parameters:**
```typescript
{
  doctorId: string
  date: string       // Format: "YYYY-MM-DD"
  time: string       // Format: "HH:MM"
  notes?: string     // Optional notes
}
```

**Example Call:**
```typescript
const result = await createAppointment({
  doctorId: "doctor_abc123",
  date: "2025-03-20",
  time: "14:00",
  notes: "Tooth pain for 2 weeks"
})
```

**Return Value:**
```typescript
{
  success: boolean
  appointment?: Appointment
  error?: string
}
```

**Possible Errors:**
- "Please login first"
- "Time slot already booked"
- "Date cannot be in the past"
- "Doctor does not exist"

##### `updateAppointmentStatus(id, status)`

**Function:** Update appointment status (admin)

**Parameters:**
```typescript
{
  appointmentId: string
  status: "PENDING" | "CONFIRMED" | "COMPLETED" | "CANCELLED"
}
```

**Example:**
```typescript
await updateAppointmentStatus("appt_123", "CONFIRMED")
```

##### `cancelAppointment(id)`

**Function:** Cancel appointment (user or admin)

**Parameters:**
```typescript
{
  appointmentId: string
}
```

**Return Value:**
```typescript
{
  success: boolean
  error?: string
}
```

##### `getAllAppointments(filters?)`

**Function:** Get all appointments (admin only)

**Parameters:**
```typescript
{
  status?: AppointmentStatus
  doctorId?: string
  date?: string
}
```

**Example:**
```typescript
// Get all pending appointments
const pending = await getAllAppointments({ status: "PENDING" })

// Get all appointments for a specific doctor
const doctorAppts = await getAllAppointments({ doctorId: "doctor_123" })

// Get all appointments for a specific date
const todayAppts = await getAllAppointments({ date: "2025-03-20" })
```

---

### 6.2 API Routes Interfaces

#### POST /api/send-appointment-email

**Function:** Send appointment confirmation email

**File Location:** `src/app/api/send-appointment-email/route.ts`

**Request Method:** POST

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "appointmentId": "appt_abc123"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Email sent successfully"
}
```

**Error Response (400/500):**
```json
{
  "success": false,
  "error": "Appointment does not exist"
}
```

**Usage Example:**
```typescript
const response = await fetch('/api/send-appointment-email', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    appointmentId: "appt_abc123"
  })
})

const result = await response.json()

if (result.success) {
  console.log("Email sent")
}
```

**Email Content Example:**

```
Subject: DentWise Appointment Confirmation

Dear John,

Your appointment has been confirmed!

Appointment Details:
- Doctor: Dr. Li
- Specialty: Orthodontics
- Date: March 20, 2025
- Time: 2:00 PM

Clinic Address: XXX Street, XXX City

To cancel or modify, please login to your account.

Stay healthy!
DentWise Team
```

---

## 7. Environment Configuration Guide

### 7.1 All Environment Variables Checklist

Create `.env.local` file (in project root directory):

```bash
# Database connection (Required)
DATABASE_URL="postgresql://username:password@host:5432/database"

# Clerk authentication (Required)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_..."
CLERK_SECRET_KEY="sk_test_..."
NEXT_PUBLIC_CLERK_SIGN_IN_URL="/sign-in"
NEXT_PUBLIC_CLERK_SIGN_UP_URL="/sign-up"

# Resend email service (Required)
RESEND_API_KEY="re_..."

# Vapi AI voice assistant (Optional, Pro feature)
NEXT_PUBLIC_VAPI_PUBLIC_KEY="..."
NEXT_PUBLIC_VAPI_ASSISTANT_ID="..."

# Admin email (Required)
ADMIN_EMAIL="admin@example.com"
```

### 7.2 Environment Variable Detailed Explanation

#### DATABASE_URL

**Purpose:** PostgreSQL database connection string

**Format:**
```
postgresql://[username]:[password]@[host]:[port]/[database]
```

**Acquisition Steps:**

1. **Choose database provider (recommended free options):**
   - [Neon](https://neon.tech) - Free 500MB
   - [Supabase](https://supabase.com) - Free 500MB
   - [Railway](https://railway.app) - Free 500MB

2. **Using Neon as example:**
   - Visit https://neon.tech
   - Click "Sign Up" to register
   - Create new project: "New Project"
   - Project name: `dentwise-db`
   - Region: Choose closest to you
   - Click "Create Project"
   - Copy connection string (includes username and password)

   Example:
   ```
   postgresql://john:abc123xyz@ep-cool-breeze-123456.us-east-2.aws.neon.tech/dentwise?sslmode=require
   ```

3. **Paste into `.env.local`:**
   ```bash
   DATABASE_URL="postgresql://john:abc123xyz@ep-cool-breeze-123456.us-east-2.aws.neon.tech/dentwise?sslmode=require"
   ```

---

#### Clerk Authentication Variables

**Purpose:** User registration and login system

**Acquisition Steps:**

1. **Register Clerk account:**
   - Visit https://clerk.com
   - Click "Start Building for Free"
   - Sign up with GitHub or email

2. **Create application:**
   - Click "+ Create Application"
   - Application name: `DentWise`
   - Select authentication methods:
     - ✅ Email + Password
     - ✅ Google OAuth
     - ✅ GitHub OAuth
   - Click "Create Application"

3. **Get API keys:**
   - After entering application, click "API Keys" on left
   - Copy two keys:
     - `Publishable key` (public key, frontend)
     - `Secret key` (private key, backend)

4. **Configure environment variables:**
   ```bash
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_c29tZS1yYW5kb20tc3RyaW5nLTEyMzQ1Njc4OTA"
   CLERK_SECRET_KEY="sk_test_YW5vdGhlci1yYW5kb20tc3RyaW5nLTk4NzY1NDMyMTA"
   NEXT_PUBLIC_CLERK_SIGN_IN_URL="/sign-in"
   NEXT_PUBLIC_CLERK_SIGN_UP_URL="/sign-up"
   ```

**Note:**
- `NEXT_PUBLIC_` prefixed variables are exposed to browser (public)
- `CLERK_SECRET_KEY` must not be leaked (private)

---

#### RESEND_API_KEY

**Purpose:** Send email notifications

**Acquisition Steps:**

1. **Register Resend account:**
   - Visit https://resend.com
   - Click "Get Started"
   - Register with email

2. **Verify domain (optional, production environment):**
   - If you have your own domain (e.g., dentwise.com)
   - Add DNS records to verify domain ownership
   - Send emails from that domain (e.g., noreply@dentwise.com)

3. **Use test domain (development environment):**
   - Resend provides test domain: `onboarding@resend.dev`
   - Can only send to your own email
   - Free quota: 100 emails per month

4. **Get API key:**
   - Click "API Keys" on left
   - Click "Create API Key"
   - Name: `dentwise-dev`
   - Permission: `Sending access`
   - Click "Create"
   - Copy key (shown only once!)

5. **Configure environment variable:**
   ```bash
   RESEND_API_KEY="re_AbCdEfGh_1234567890aBcDeFgHiJkLmNoPqRsTuVwXyZ"
   ```

**Test email sending:**
```typescript
import { resend } from '@/lib/resend'

await resend.emails.send({
  from: 'DentWise <onboarding@resend.dev>',
  to: 'your@email.com',  // Your email
  subject: 'Test Email',
  html: '<p>This is a test email</p>'
})
```

---

#### Vapi AI Variables (Optional)

**Purpose:** AI voice assistant feature

**Acquisition Steps:**

1. **Register Vapi account:**
   - Visit https://vapi.ai
   - Click "Get Started"
   - Register account

2. **Create assistant:**
   - Enter Dashboard
   - Click "Create Assistant"
   - Configure assistant:
     - Name: `DentWise Dental Consultation Assistant`
     - Language: English
     - Voice: Choose natural English voice
     - Prompt: Paste content from `src/lib/vapi-prompt.ts`

3. **Get keys:**
   - Click "Settings" → "API Keys"
   - Copy:
     - Public Key (public key)
     - Assistant ID (assistant ID)

4. **Configure environment variables:**
   ```bash
   NEXT_PUBLIC_VAPI_PUBLIC_KEY="pk_vapi_abc123..."
   NEXT_PUBLIC_VAPI_ASSISTANT_ID="asst_xyz789..."
   ```

**Note:**
- Vapi has free trial quota
- Formal use requires payment
- If AI feature not needed, can skip configuration

---

#### ADMIN_EMAIL

**Purpose:** Designate admin account

**Configuration Method:**
```bash
ADMIN_EMAIL="admin@yourdomain.com"
```

**Explanation:**
- Only users logged in with this email can access `/admin` page
- Can set multiple admins (requires code modification)
- Recommended to use your own email

---

### 7.3 Local Development Environment Configuration

**Complete Steps:**

```bash
# 1. Clone project (if new project)
git clone <repository-url>
cd dentwise

# 2. Install dependencies
npm install

# 3. Create .env.local file
touch .env.local

# 4. Edit .env.local (refer to above instructions to fill in)
nano .env.local
# Or use VS Code: code .env.local

# 5. Generate Prisma client
npx prisma generate

# 6. Sync database structure
npx prisma db push

# 7. (Optional) Seed test data
npx prisma db seed  # If seed script exists

# 8. Start development server
npm run dev

# 9. Open browser
# Visit http://localhost:3000
```

**Verify Configuration is Correct:**

1. **Database connection:**
   ```bash
   npx prisma studio
   # Should open database management interface (http://localhost:5555)
   ```

2. **Clerk authentication:**
   - Visit http://localhost:3000
   - Click "Login" button
   - Should show Clerk login modal

3. **Email service:**
   - Create a test appointment
   - Check if confirmation email received in mailbox

### 7.4 Production Environment Configuration

**When deploying to Vercel/Sevalla, environment variable configuration:**

1. **Add environment variables on platform:**
   - Vercel: Settings → Environment Variables
   - Sevalla: Project Settings → Environment

2. **Add all variables (same as `.env.local`):**
   ```
   DATABASE_URL
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
   CLERK_SECRET_KEY
   RESEND_API_KEY
   ADMIN_EMAIL
   ...
   ```

3. **Important settings:**
   - `DATABASE_URL`: Use production database (don't use local database!)
   - `RESEND_API_KEY`: Use verified domain
   - Ensure all `NEXT_PUBLIC_*` variables are also added

4. **Database migration:**
   ```bash
   # Execute when deploying to production for first time
   npx prisma db push
   ```

---

### 7.5 Common Configuration Issues Troubleshooting

#### Issue 1: Database Connection Failed

**Error Message:**
```
Error: P1001: Can't reach database server at `localhost:5432`
```

**Solutions:**
1. Check if `DATABASE_URL` is correct
2. Confirm database service is running
3. Check network connection
4. If using Neon/Supabase, confirm project is not suspended

#### Issue 2: Clerk Authentication Not Working

**Error Message:**
```
Clerk: Invalid publishable key
```

**Solutions:**
1. Check if `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` is correct
2. Confirm key prefix is `pk_test_` or `pk_live_`
3. Re-copy key from Clerk Dashboard
4. Restart development server (`npm run dev`)

#### Issue 3: Email Sending Failed

**Error Message:**
```
Error: Invalid API key
```

**Solutions:**
1. Check if `RESEND_API_KEY` is correct
2. Confirm key prefix is `re_`
3. Check if Resend account is activated
4. Confirm email sending quota not exhausted

#### Issue 4: Environment Variables Not Taking Effect

**Symptoms:** Code reads `undefined`

**Solutions:**
1. Confirm variable name prefix:
   - Frontend use: Must be `NEXT_PUBLIC_*`
   - Backend use: No prefix needed
2. Restart development server (must restart after modifying `.env.local`)
3. Clear cache:
   ```bash
   rm -rf .next
   npm run dev
   ```

---

## 8. Secondary Development Guide

### 8.1 Development Environment Setup

#### Essential Tools

```bash
# 1. Node.js (must be v20 or higher)
node -v  # Should show v20.x.x or higher

# If version too low, install latest:
# macOS/Linux: Use nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20

# Windows: Download installer
# https://nodejs.org/

# 2. Git
git --version

# 3. Code editor (recommended VS Code)
# Download: https://code.visualstudio.com/

# 4. Recommended VS Code extensions
code --install-extension bradlc.vscode-tailwindcss
code --install-extension Prisma.prisma
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
```

#### Clone and Start Project

```bash
# 1. Clone repository
git clone <your-repo-url>
cd dentwise

# 2. Install dependencies
npm install

# 3. Configure environment variables (refer to section 7.3)
cp .env.example .env.local
# Edit .env.local to fill in real values

# 4. Initialize database
npx prisma generate
npx prisma db push

# 5. Start development server
npm run dev

# 6. Open browser
# http://localhost:3000
```

---

### 8.2 Project Structure Explanation

```
dentwise/
│
├── prisma/
│   └── schema.prisma          # Database model definition (start here to modify table structure)
│
├── src/
│   ├── app/                   # Pages and routes (App Router)
│   │   ├── page.tsx           # Home page (/)
│   │   ├── dashboard/         # Dashboard page
│   │   │   └── page.tsx       # /dashboard
│   │   ├── appointments/      # Appointments page
│   │   │   └── page.tsx       # /appointments
│   │   ├── admin/             # Admin page
│   │   │   └── page.tsx       # /admin
│   │   ├── api/               # API routes
│   │   │   └── send-appointment-email/
│   │   │       └── route.ts   # POST /api/send-appointment-email
│   │   ├── layout.tsx         # Root layout (Clerk Provider here)
│   │   └── globals.css        # Global styles
│   │
│   ├── components/            # Reusable components
│   │   ├── ui/                # Shadcn UI components
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   └── ...
│   │   ├── Navbar.tsx         # Navigation bar
│   │   ├── Footer.tsx         # Footer
│   │   └── ...
│   │
│   └── lib/                   # Core library files
│       ├── actions/           # Server Actions (main business logic)
│       │   ├── users.ts       # User operations
│       │   ├── doctors.ts     # Doctor operations
│       │   └── appointments.ts # Appointment operations
│       ├── prisma.ts          # Prisma client singleton
│       ├── resend.ts          # Resend email client
│       ├── vapi.ts            # Vapi AI client
│       ├── utils.ts           # Utility functions
│       └── vapi-prompt.ts     # AI prompts
│
├── public/                    # Static assets (images, fonts, etc.)
│   ├── logo.svg
│   └── ...
│
├── .env.local                 # Environment variables (don't commit to Git!)
├── .gitignore                 # Git ignore rules
├── next.config.ts             # Next.js configuration
├── package.json               # Dependency management
├── tsconfig.json              # TypeScript configuration
├── tailwind.config.ts         # Tailwind CSS configuration
└── README.md                  # Project description
```

**File Modification Frequency Guide:**

| File/Folder | Frequency | Description |
|-----------|---------|------|
| `src/app/*` | 🔴 High | Add new pages, modify UI |
| `src/components/*` | 🔴 High | Create and modify components |
| `src/lib/actions/*` | 🟡 Medium | Add new business logic |
| `prisma/schema.prisma` | 🟡 Medium | Add new data models |
| `src/lib/utils.ts` | 🟢 Low | Add utility functions |
| `next.config.ts` | 🟢 Low | Adjust Next.js config |
| `tailwind.config.ts` | 🟢 Low | Customize theme colors |

---

### 8.3 Common Development Task Examples

#### Task 1: Adding New Data Model

**Scenario:** Add "Review" feature to let users leave reviews for doctors

**Steps:**

1. **Modify Database Schema:**

```prisma
// prisma/schema.prisma

// Add new model
model Review {
  id        String   @id @default(cuid())
  rating    Int      // Rating 1-5
  comment   String   // Review content
  userId    String   // Reviewer
  doctorId  String   // Reviewed doctor
  createdAt DateTime @default(now())

  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  doctor Doctor @relation(fields: [doctorId], references: [id], onDelete: Cascade)

  @@map("reviews")
}

// Modify User model (add relationship)
model User {
  // ... existing fields
  reviews Review[]  // New: one user can write multiple reviews
}

// Modify Doctor model (add relationship)
model Doctor {
  // ... existing fields
  reviews Review[]  // New: one doctor can receive multiple reviews
}
```

2. **Sync Database:**

```bash
npx prisma generate  # Generate new types
npx prisma db push   # Push to database
```

3. **Create Server Actions:**

```typescript
// src/lib/actions/reviews.ts
"use server"

import { auth } from "@clerk/nextjs/server"
import { prisma } from "@/lib/prisma"

// Create review
export async function createReview(data: {
  doctorId: string
  rating: number
  comment: string
}) {
  const { userId } = await auth()

  if (!userId) {
    return { success: false, error: "Please login first" }
  }

  // Validate rating range
  if (data.rating < 1 || data.rating > 5) {
    return { success: false, error: "Rating must be between 1-5" }
  }

  const review = await prisma.review.create({
    data: {
      ...data,
      userId: userId
    }
  })

  return { success: true, review }
}

// Get all reviews for a doctor
export async function getDoctorReviews(doctorId: string) {
  const reviews = await prisma.review.findMany({
    where: { doctorId },
    include: {
      user: {
        select: {
          firstName: true,
          lastName: true
        }
      }
    },
    orderBy: { createdAt: 'desc' }
  })

  return reviews
}
```

4. **Create Review Component:**

```typescript
// src/components/ReviewForm.tsx
"use client"

import { useState } from "react"
import { createReview } from "@/lib/actions/reviews"
import { Button } from "@/components/ui/button"

export function ReviewForm({ doctorId }: { doctorId: string }) {
  const [rating, setRating] = useState(5)
  const [comment, setComment] = useState("")

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()

    const result = await createReview({
      doctorId,
      rating,
      comment
    })

    if (result.success) {
      alert("Review submitted successfully!")
      setComment("")
    } else {
      alert(result.error)
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Rating:</label>
        <select value={rating} onChange={e => setRating(Number(e.target.value))}>
          <option value={5}>⭐⭐⭐⭐⭐</option>
          <option value={4}>⭐⭐⭐⭐</option>
          <option value={3}>⭐⭐⭐</option>
          <option value={2}>⭐⭐</option>
          <option value={1}>⭐</option>
        </select>
      </div>

      <div>
        <label>Comment:</label>
        <textarea
          value={comment}
          onChange={e => setComment(e.target.value)}
          placeholder="Share your visit experience..."
          required
        />
      </div>

      <Button type="submit">Submit Review</Button>
    </form>
  )
}
```

5. **Display Reviews on Doctor Page:**

```typescript
// src/app/doctors/[id]/page.tsx
import { getDoctorReviews } from "@/lib/actions/reviews"
import { ReviewForm } from "@/components/ReviewForm"

export default async function DoctorDetailPage({
  params
}: {
  params: { id: string }
}) {
  const reviews = await getDoctorReviews(params.id)

  return (
    <div>
      <h1>Doctor Details</h1>

      {/* Reviews list */}
      <div>
        <h2>Patient Reviews</h2>
        {reviews.map(review => (
          <div key={review.id}>
            <p>{"⭐".repeat(review.rating)}</p>
            <p>{review.comment}</p>
            <small>
              {review.user.firstName} {review.user.lastName}
            </small>
          </div>
        ))}
      </div>

      {/* Review form */}
      <ReviewForm doctorId={params.id} />
    </div>
  )
}
```

---

#### Task 2: Creating New API Endpoint

**Scenario:** Create API endpoint to get statistics (for external system calls)

**Steps:**

1. **Create API Route File:**

```typescript
// src/app/api/stats/route.ts
import { NextRequest, NextResponse } from "next/server"
import { auth } from "@clerk/nextjs/server"
import { prisma } from "@/lib/prisma"

export async function GET(request: NextRequest) {
  try {
    // 1. Verify user permissions (optional)
    const { userId } = await auth()
    if (!userId) {
      return NextResponse.json(
        { error: "Unauthorized" },
        { status: 401 }
      )
    }

    // 2. Get statistics
    const [totalUsers, totalDoctors, totalAppointments] = await Promise.all([
      prisma.user.count(),
      prisma.doctor.count(),
      prisma.appointment.count()
    ])

    const stats = {
      users: totalUsers,
      doctors: totalDoctors,
      appointments: totalAppointments,
      timestamp: new Date().toISOString()
    }

    // 3. Return JSON response
    return NextResponse.json(stats)

  } catch (error) {
    console.error("Statistics retrieval failed:", error)
    return NextResponse.json(
      { error: "Server error" },
      { status: 500 }
    )
  }
}
```

2. **Test API:**

```bash
# Method 1: Browser access
# http://localhost:3000/api/stats

# Method 2: curl command
curl http://localhost:3000/api/stats

# Method 3: JavaScript fetch
fetch('/api/stats')
  .then(res => res.json())
  .then(data => console.log(data))
```

**Response Example:**
```json
{
  "users": 150,
  "doctors": 8,
  "appointments": 342,
  "timestamp": "2025-03-20T10:30:00.000Z"
}
```

---

#### Task 3: Adding New Page

**Scenario:** Add a "Help Center" page

**Steps:**

1. **Create Page File:**

```typescript
// src/app/help/page.tsx
import { Navbar } from "@/components/Navbar"
import { Footer } from "@/components/Footer"

export default function HelpPage() {
  return (
    <div>
      <Navbar />

      <main className="container mx-auto px-4 py-8">
        <h1 className="text-3xl font-bold mb-6">Help Center</h1>

        <div className="space-y-8">
          <section>
            <h2 className="text-2xl font-semibold mb-4">How to Book an Appointment?</h2>
            <ol className="list-decimal list-inside space-y-2">
              <li>Login to your account</li>
              <li>Click "Book Doctor"</li>
              <li>Select doctor and time</li>
              <li>Confirm appointment</li>
            </ol>
          </section>

          <section>
            <h2 className="text-2xl font-semibold mb-4">How to Cancel an Appointment?</h2>
            <p>
              Go to "My Dashboard" → Find appointment → Click "Cancel" button
            </p>
          </section>

          <section>
            <h2 className="text-2xl font-semibold mb-4">FAQ</h2>
            <div className="space-y-4">
              <details className="border p-4 rounded">
                <summary className="cursor-pointer font-medium">
                  How long until I receive confirmation email?
                </summary>
                <p className="mt-2 text-gray-600">
                  Usually within 1 minute after booking. If not received, check spam folder.
                </p>
              </details>

              <details className="border p-4 rounded">
                <summary className="cursor-pointer font-medium">
                  Can I modify appointment time?
                </summary>
                <p className="mt-2 text-gray-600">
                  Yes. Cancel existing appointment first, then select new time.
                </p>
              </details>
            </div>
          </section>
        </div>
      </main>

      <Footer />
    </div>
  )
}
```

2. **Add Metadata (SEO Optimization):**

```typescript
// src/app/help/page.tsx
import { Metadata } from "next"

export const metadata: Metadata = {
  title: "Help Center | DentWise",
  description: "DentWise user guide and FAQ"
}

export default function HelpPage() {
  // ... page content
}
```

3. **Add Navigation Link:**

```typescript
// src/components/Navbar.tsx
<nav>
  <Link href="/">Home</Link>
  <Link href="/dashboard">Dashboard</Link>
  <Link href="/help">Help Center</Link>  {/* New */}
</nav>
```

4. **Visit Page:**
```
http://localhost:3000/help
```

---

#### Task 4: Modifying Component Styles

**Scenario:** Change button theme color

**Steps:**

1. **Modify Tailwind Config (Global Theme):**

```typescript
// tailwind.config.ts
import type { Config } from "tailwindcss"

const config: Config = {
  theme: {
    extend: {
      colors: {
        // Change primary color (from blue to green)
        primary: {
          50: '#f0fdf4',
          100: '#dcfce7',
          200: '#bbf7d0',
          300: '#86efac',
          400: '#4ade80',
          500: '#22c55e',  // Main color
          600: '#16a34a',
          700: '#15803d',
          800: '#166534',
          900: '#14532d',
        }
      }
    }
  }
}

export default config
```

2. **Modify Single Component Style:**

```typescript
// src/components/ui/button.tsx

// Original code
<button className="bg-blue-500 hover:bg-blue-600 text-white">
  Click Me
</button>

// Modified (using new theme color)
<button className="bg-primary-500 hover:bg-primary-600 text-white">
  Click Me
</button>
```

3. **Using CSS Variables (More Flexible):**

```css
/* src/app/globals.css */
@layer base {
  :root {
    --primary: 142 71% 45%;  /* HSL color value */
    --primary-foreground: 0 0% 100%;
  }
}
```

```typescript
// Component using CSS variables
<button className="bg-primary text-primary-foreground">
  Click Me
</button>
```

---

### 8.4 Debugging Tips

#### Tip 1: Using Console.log

```typescript
// Debugging in Server Action
"use server"

export async function createAppointment(data: AppointmentData) {
  console.log("📌 Received data:", data)

  const { userId } = await auth()
  console.log("👤 Current user ID:", userId)

  const appointment = await prisma.appointment.create({ data })
  console.log("✅ Created appointment:", appointment)

  return { success: true, appointment }
}

// View output: Terminal (not browser console!)
```

#### Tip 2: Using Prisma Studio to View Database

```bash
npx prisma studio

# Opens http://localhost:5555
# Can visually view/edit all data
```

#### Tip 3: Using React DevTools

1. Install browser extension:
   - Chrome: [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)

2. How to use:
   - F12 to open developer tools
   - Switch to "Components" tab
   - View component tree and props/state

#### Tip 4: Using Next.js Error Pages

```typescript
// src/app/error.tsx (Global error handling)
"use client"

export default function Error({
  error,
  reset
}: {
  error: Error
  reset: () => void
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

#### Tip 5: Using TypeScript Type Checking

```bash
# Run type checking
npx tsc --noEmit

# View all type errors
# Fix them before running code
```

---

### 8.5 Performance Optimization Recommendations

#### 1. Image Optimization

```typescript
// ❌ Not recommended: Using regular <img>
<img src="/large-image.jpg" alt="Doctor photo" />

// ✅ Recommended: Using Next.js Image component
import Image from "next/image"

<Image
  src="/large-image.jpg"
  alt="Doctor photo"
  width={400}
  height={300}
  loading="lazy"  // Lazy loading
  quality={85}    // Compression quality
/>
```

#### 2. Database Query Optimization

```typescript
// ❌ N+1 query problem
const appointments = await prisma.appointment.findMany()
for (const apt of appointments) {
  const doctor = await prisma.doctor.findUnique({
    where: { id: apt.doctorId }
  })
  // Query for each appointment, slow!
}

// ✅ Use include to fetch all at once
const appointments = await prisma.appointment.findMany({
  include: {
    doctor: true,  // Auto JOIN query
    user: true
  }
})
// Only one query, fast!
```

#### 3. Parallel Queries

```typescript
// ❌ Serial queries (slow)
const users = await prisma.user.count()
const doctors = await prisma.doctor.count()
const appointments = await prisma.appointment.count()
// Total time = time1 + time2 + time3

// ✅ Parallel queries (fast)
const [users, doctors, appointments] = await Promise.all([
  prisma.user.count(),
  prisma.doctor.count(),
  prisma.appointment.count()
])
// Total time = max(time1, time2, time3)
```

#### 4. Using React.memo to Avoid Re-renders

```typescript
// ❌ Re-renders every time parent updates
function DoctorCard({ doctor }) {
  console.log("Rendering DoctorCard")
  return <div>{doctor.name}</div>
}

// ✅ Only re-renders when props change
import { memo } from "react"

const DoctorCard = memo(function DoctorCard({ doctor }) {
  console.log("Rendering DoctorCard")
  return <div>{doctor.name}</div>
})
```

---

## 9. Deployment Guide

### 9.1 Deployment Platform Selection

| Platform | Free Tier | Advantages | Use Cases |
|------|---------|------|---------|
| **Vercel** | Free tier sufficient for small projects | Next.js official, zero config | Personal projects, rapid prototypes |
| **Sevalla** | Has free tier | Supports multiple frameworks | Budget-limited projects |
| **Railway** | $5 free credits | Simple and easy to use | Small applications |
| **Own Server** | Self-funded | Complete control | Enterprise applications |

### 9.2 Deploy to Vercel (Recommended)

**Why Choose Vercel?**
- Next.js official platform, best compatibility
- Automatic CI/CD (Git push auto-deploys)
- Global CDN acceleration
- Free SSL certificates

**Steps:**

1. **Preparation:**
   ```bash
   # Ensure code is committed to Git
   git add .
   git commit -m "Ready for deployment"
   git push origin main
   ```

2. **Register Vercel Account:**
   - Visit https://vercel.com
   - Login with GitHub account (recommended)

3. **Import Project:**
   - Click "Add New" → "Project"
   - Select your GitHub repository (dentwise)
   - Click "Import"

4. **Configure Environment Variables:**
   - In "Environment Variables" section add:
   ```
   DATABASE_URL
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
   CLERK_SECRET_KEY
   RESEND_API_KEY
   ADMIN_EMAIL
   NEXT_PUBLIC_VAPI_PUBLIC_KEY
   NEXT_PUBLIC_VAPI_ASSISTANT_ID
   ```
   - Note: Use production environment values (don't use local test values!)

5. **Deployment Settings:**
   - Framework Preset: Next.js (auto-detected)
   - Build Command: `npm run build` (default)
   - Output Directory: `.next` (default)
   - Install Command: `npm install` (default)

6. **Start Deployment:**
   - Click "Deploy"
   - Wait 3-5 minutes
   - After successful deployment, domain generated: `https://your-app.vercel.app`

7. **Initialize Production Database:**
   ```bash
   # Connect to production database locally and push schema
   DATABASE_URL="your-production-database-url" npx prisma db push
   ```

8. **Verify Deployment:**
   - Visit generated domain
   - Test login functionality
   - Create a test appointment
   - Check if email is sent

**Automatic Re-deployment:**
```bash
# Every code update thereafter
git add .
git commit -m "Update features"
git push origin main

# Vercel auto-detects and re-deploys
```

---

### 9.3 Custom Domain

**Steps:**

1. **Purchase Domain:**
   - Recommended platforms: Namecheap, GoDaddy, Alibaba Cloud
   - Example: `dentwise.com`

2. **Add Domain in Vercel:**
   - Enter project → Settings → Domains
   - Input domain: `dentwise.com`
   - Click "Add"

3. **Configure DNS Records:**
   - Add in domain provider's DNS settings:
   ```
   Type: A
   Name: @
   Value: 76.76.21.21 (Vercel's IP)

   Type: CNAME
   Name: www
   Value: cname.vercel-dns.com
   ```

4. **Wait for DNS Propagation:**
   - Usually takes 10 minutes to 24 hours
   - Can use https://dnschecker.org to check

5. **Automatic HTTPS:**
   - Vercel automatically configures SSL certificate
   - Your site will automatically use `https://dentwise.com`

---

### 9.4 Common Deployment Issues Troubleshooting

#### Issue 1: Build Failed

**Error Message:**
```
Error: Build failed with exit code 1
```

**Troubleshooting Steps:**
1. Check specific error in build logs
2. Common causes:
   - TypeScript type errors
   - Missing environment variables
   - Dependency version conflicts

3. Test production build locally:
   ```bash
   npm run build
   # If local build fails, fix errors before deploying
   ```

#### Issue 2: Database Connection Failed

**Error Message:**
```
PrismaClientInitializationError: Can't reach database
```

**Solutions:**
1. Check if `DATABASE_URL` is correct
2. Confirm production database allows Vercel's IP access
3. Check if database is initialized:
   ```bash
   npx prisma db push
   ```

#### Issue 3: Environment Variables Not Taking Effect

**Symptoms:** Some features not working (e.g., login fails)

**Solutions:**
1. Check if environment variable names are correct (case-sensitive)
2. Confirm `NEXT_PUBLIC_*` prefix for client-side variables
3. Re-deploy:
   - Vercel Dashboard → Deployments
   - Click three dots next to latest deployment → "Redeploy"

#### Issue 4: Email Sending Failed

**Solutions:**
1. Confirm using verified domain (production environment)
2. Check if Resend API key is correct
3. View Vercel logs:
   - Dashboard → Functions
   - Click failed request to view detailed errors

---

## 10. Appendix

### 10.1 Technical Terminology Glossary

| Term | Simple Explanation | Analogy |
|------|---------|------|
| **Next.js** | React full-stack framework | Like house framework, provides structure and support |
| **React** | Frontend UI library | Like LEGO blocks, component-based UI building |
| **TypeScript** | Type-safe JavaScript | Like spell-check, catches errors early |
| **Prisma** | Database ORM tool | Like translator, converts code to SQL |
| **PostgreSQL** | Relational database | Like Excel super-enhanced version |
| **Clerk** | Authentication service | Like doorman, manages who can enter |
| **Server Actions** | Server-side functions | Like restaurant waiter, handles user requests |
| **API Route** | REST API endpoint | Like phone number, each provides different service |
| **Tailwind CSS** | Atomic CSS framework | Like building blocks for combining styles |
| **Shadcn/ui** | UI component library | Like IKEA furniture, ready to use |
| **CRUD** | Create Read Update Delete | Four basic data operations |
| **SSR** | Server-side rendering | Server generates HTML then sends to browser |
| **CSR** | Client-side rendering | Browser runs JavaScript to generate page |
| **JWT** | Authentication token | Like ticket, proves who you are |
| **ORM** | Object-relational mapping | Operate database with code, no SQL needed |
| **Middleware** | Middleware | Like security check, checks before request arrives |

### 10.2 Common Commands Quick Reference

#### Development Commands

```bash
# Start development server
npm run dev

# Build production version
npm run build

# Start production server
npm run start

# Code linting
npm run lint

# Code formatting
npm run format
```

#### Database Commands

```bash
# Generate Prisma client (must execute after modifying schema)
npx prisma generate

# Push schema to database (development environment)
npx prisma db push

# Create migration file (production environment)
npx prisma migrate dev --name migration-name

# Open Prisma Studio (visual database management)
npx prisma studio

# Reset database (deletes all data!)
npx prisma migrate reset
```

#### Git Commands

```bash
# View status
git status

# Add all changes
git add .

# Commit
git commit -m "Commit message"

# Push to remote
git push origin main

# Pull latest code
git pull origin main

# Create new branch
git checkout -b feature/new-feature-name

# Switch branch
git checkout main

# Merge branch
git merge feature/new-feature-name
```

#### Dependency Management

```bash
# Install dependencies
npm install

# Install specific package
npm install package-name

# Install dev dependency
npm install -D package-name

# Uninstall package
npm uninstall package-name

# Update all dependencies
npm update

# Clear cache
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### 10.3 Learning Resources Recommendations

#### Official Documentation

- **Next.js**: https://nextjs.org/docs
- **React**: https://react.dev
- **TypeScript**: https://www.typescriptlang.org/docs
- **Prisma**: https://www.prisma.io/docs
- **Tailwind CSS**: https://tailwindcss.com/docs
- **Clerk**: https://clerk.com/docs

#### Video Tutorials

- **YouTube Search**:
  - "Next.js 15 Tutorial"
  - "React 2024 Complete Course"
  - "Prisma ORM Getting Started"
  - "Tailwind CSS Quick Start"

#### Community Resources

- **Dev.to**: https://dev.to (English tech community)
- **Stack Overflow**: https://stackoverflow.com (Most comprehensive Q&A)
- **GitHub Discussions**: Official discussion areas for each technology
- **Reddit r/nextjs**: https://reddit.com/r/nextjs

### 10.4 Common Questions FAQ

#### Q1: How to reset forgotten password?

**A:** DentWise uses Clerk to manage authentication, password reset is handled automatically by Clerk:
1. Click "Forgot Password" on login page
2. Enter email
3. Click reset link in email
4. Set new password

#### Q2: How to add new admin?

**A:** Modify `ADMIN_EMAIL` in `.env.local`:
```bash
# Single admin
ADMIN_EMAIL="admin@example.com"

# Multiple admins (requires code modification)
# src/middleware.ts or permission check logic
const ADMIN_EMAILS = [
  "admin1@example.com",
  "admin2@example.com"
]
```

#### Q3: How to modify email template?

**A:** Edit email sending code:
```typescript
// src/app/api/send-appointment-email/route.ts

await resend.emails.send({
  from: 'DentWise <noreply@dentwise.com>',
  to: patientEmail,
  subject: 'Appointment Confirmation',  // Modify title
  html: `
    <h1>Your appointment has been confirmed</h1>  <!-- Custom HTML -->
    <p>Doctor: ${doctorName}</p>
    <p>Time: ${date} ${time}</p>
  `
})
```

#### Q4: How to export all appointment data?

**A:**
1. Using Prisma Studio:
   ```bash
   npx prisma studio
   ```
   - Open Appointments table
   - Click "Export" button in top right

2. Export CSV using code:
   ```typescript
   // Create a Server Action
   export async function exportAppointments() {
     const appointments = await prisma.appointment.findMany({
       include: { user: true, doctor: true }
     })

     // Convert to CSV format
     const csv = appointments.map(apt =>
       `${apt.id},${apt.user.email},${apt.doctor.name},${apt.date}`
     ).join('\n')

     return csv
   }
   ```

#### Q5: How to backup database?

**A:**
1. **Using database platform backup feature** (recommended):
   - Neon: Auto-backup, can restore in Dashboard
   - Supabase: Settings → Database → Backups

2. **Manual export**:
   ```bash
   # PostgreSQL command-line tool
   pg_dump -h [host] -U [username] -d [database] > backup.sql
   ```

3. **Using Prisma**:
   ```bash
   # Export schema
   npx prisma db pull
   ```

#### Q6: How to restrict appointment times (e.g., weekdays only)?

**A:** Modify frontend validation and backend logic:

```typescript
// Frontend validation
const appointmentSchema = z.object({
  date: z.string().refine(val => {
    const date = new Date(val)
    const day = date.getDay()
    return day >= 1 && day <= 5  // 1=Monday, 5=Friday
  }, "Can only book weekdays (Monday-Friday)")
})

// Backend validation
export async function createAppointment(data) {
  const date = new Date(data.date)
  const day = date.getDay()

  if (day === 0 || day === 6) {
    return { success: false, error: "No bookings on weekends" }
  }

  // ... other logic
}
```

#### Q7: How to add SMS notifications?

**A:** Integrate SMS service (e.g., Twilio):

1. Install Twilio SDK:
   ```bash
   npm install twilio
   ```

2. Configure environment variables:
   ```bash
   TWILIO_ACCOUNT_SID="..."
   TWILIO_AUTH_TOKEN="..."
   TWILIO_PHONE_NUMBER="+1234567890"
   ```

3. Create SMS sending function:
   ```typescript
   import twilio from 'twilio'

   const client = twilio(
     process.env.TWILIO_ACCOUNT_SID,
     process.env.TWILIO_AUTH_TOKEN
   )

   export async function sendSMS(to: string, message: string) {
     await client.messages.create({
       body: message,
       from: process.env.TWILIO_PHONE_NUMBER,
       to: to
     })
   }
   ```

4. Call after appointment creation:
   ```typescript
   await sendSMS(
     user.phone,
     `Your appointment has been confirmed! Doctor: ${doctor.name}, Time: ${date} ${time}`
   )
   ```

---

## 📝 End of Document

**Document Information:**
- Document Version: v1.0
- Generation Date: 2025-11-16
- Based on Project: DentWise v1.0
- Total Word Count: Approximately 25,000 words
- Estimated Reading Time: 3-4 hours

**Next Steps:**
1. Read Chinese version specification: `PROJECT_SPEC_CN.md`
2. Learn teaching guide: `../teaching-guide/00-learning-overview.md`
3. View rebuild prompts: `../analysis/prompts-generated/`

**Feedback & Support:**
- If you find document errors or need additions, please submit an Issue
- Welcome contributions and improvement suggestions

**Happy Learning!** 🚀
