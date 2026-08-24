


https://github.com/user-attachments/assets/e9a1b106-b4dd-490b-858c-5391a037e2d2



# SmartFin

SmartFin is a cutting-edge financial management application designed to help individuals and businesses manage their finances more effectively. With SmartFin, users can track their expenses, create budgets, and generate insightful financial reports. The application leverages advanced algorithms and data analytics to provide personalized financial advice and recommendations. Whether you are looking to save money, invest wisely, or simply keep better track of your financial health, SmartFin offers the tools and features you need to achieve your financial goals.


## Getting Started

First, clone the repository:


Then, install the dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

Next, run the development server:

```bash
npm run dev

```

# SmartFin - The Engineering Journey

![Next.js](https://img.shields.io/badge/Next.js-15-black)
![React](https://img.shields.io/badge/React-19-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-AWS-blue)
![Prisma](https://img.shields.io/badge/Prisma-ORM-teal)
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-green)

> **Note to Interviewers:** This document outlines the engineering decisions, architecture, and story behind building SmartFin—a full-stack financial management platform designed for production.

---

## The Vision
The goal of SmartFin was to build a comprehensive platform where users could manage multiple bank accounts, track multi-currency transactions, and monitor strict budgets without feeling overwhelmed. I wanted to move beyond a simple CRUD application and build a robust, event-driven system that actively worked for the user in the background.

## The Architecture Journey: Building the Foundation

When deciding on the technology stack, my primary focus was on developer velocity, type safety, and seamless cloud scalability. 

For the frontend, I chose **Next.js 15 (App Router)** paired with **React 19**. Next.js provided out-of-the-box Server-Side Rendering (SSR) which allowed the dashboard to load incredibly fast while keeping the architecture secure by utilizing Server Actions for data mutations. To ensure the UI felt premium and responsive, I utilized **Tailwind CSS** alongside **shadcn/ui** and Radix primitives. This combination allowed me to rapidly build accessible components without fighting complex CSS logic. Form handling—often the most brittle part of financial apps—was secured using **React Hook Form** and **Zod** to guarantee strict client and server-side data validation before anything touched the database.

For the backend, dealing with financial data means dealing with strict relational integrity. An account belongs to a user, and a transaction belongs to an account. Therefore, I chose **PostgreSQL** hosted on **AWS RDS**. To bridge the gap between my Next.js backend and the database, I implemented **Prisma ORM**. Prisma’s type-safe queries drastically reduced runtime errors and ensured my database schema perfectly matched my TypeScript/JavaScript types. 

To handle security and session management securely, I offloaded authentication to **Clerk**, allowing me to focus entirely on core business logic rather than building custom password hashing systems.

## Solving Complex Business Logic: The Budget Monitor

One of the most complex challenges in SmartFin was building the automated budget alerting system. I needed a way to constantly monitor a user's spending and alert them if they were nearing their limit, but I didn't want the user to have to actively open the app to find out.

Initially, I considered setting up AWS SQS queues and Lambda functions to handle cron jobs, but that would have introduced immense infrastructure overhead. Instead, I integrated **Inngest**. 

By using Inngest, I was able to write reliable background tasks directly within my Next.js API routes using serverless HTTP webhooks. I configured a cron job to run every six hours. When triggered, the system queries the PostgreSQL database for all active user budgets, aggregates their total expenses for the current month, and calculates their spending percentage. 

If a user has spent 80% or more of their allocated budget, the system checks if an alert has already been sent this month to prevent email spam. If they are eligible for an alert, the system securely dispatches a beautifully coded warning email via the **Resend** API and **React Email**. Finally, the database is updated with a `lastAlertSent` timestamp. This entire flow runs asynchronously in the background, entirely decoupled from the main user experience.

## The Path to Production: CI/CD and AWS Deployment

I wanted to treat this project like a real-world enterprise application, which meant standardizing the deployment pipeline. 

Rather than deploying manually and risking broken code in production, I architected a CI/CD pipeline using **GitHub Actions**. Now, whenever code is pushed to the `main` branch, the pipeline automatically intercepts it. It installs dependencies, verifies that the Next.js build compiles without errors, and enforces code formatting standards using **Prettier**. 

Only when all these automated checks pass is the code allowed to deploy to the production environment on **AWS**. By deploying the application and the PostgreSQL database to AWS, I ensured that SmartFin operates in a secure, highly available cloud environment, ready to scale alongside its users.

---

## 💻 Local Development Setup

If you would like to run this architecture locally:

**1. Clone the repository and install dependencies**
```bash
git clone https://github.com/yourusername/smartfin.git
cd smartfin
npm install
```

**2. Configure Environment Variables (`.env`)**
```env
DATABASE_URL="postgresql://user:password@localhost:5432/smartfin"
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="..."
CLERK_SECRET_KEY="..."
RESEND_API_KEY="..."
```

**3. Setup Database and Start Servers**
```bash
npx prisma db push
npm run dev
```

*Note: To test the background cron jobs locally, run `npx inngest-cli@latest dev` in a separate terminal.*

