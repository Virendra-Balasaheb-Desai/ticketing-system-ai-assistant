### Project Idea & Overview

The **Ticketing System AI Assistant** is a modern, intelligent customer support and issue-tracking platform built on **Next.js** and **Inngest**. It bridges the gap between traditional ticketing workflows and modern generative AI by automating triage, notifications, and background processing using agentic workflows.

### The Real-World Problem It Solves

- **Support Overload**: Customer service teams are frequently overwhelmed with repetitive, low-tier support tickets. This system uses AI assistants (via `@inngest/agent-kit`) to automatically process and respond to incoming requests.
- **Slow Triage & Resolution**: Manual categorization and routing waste valuable hours. Automated background jobs powered by **Inngest** handle asynchronous tasks like ticket creation workflows (`/inngest/functions/on-ticket-create.js`) and user onboarding tasks without blocking the main request thread.
- **Fragmented Communications**: Keeping users and admins informed requires robust notification pipelines. The project integrates **Nodemailer** to trigger automated email updates based on system events.

### Core Architecture & Tech Stack

- **Frontend & Routing**: **Next.js App Router** with protected route groups (`app/(protected)`) and public authentication routes (`app/(public)`).
- **Database Layer**: **MongoDB** with **Mongoose**, utilizing connection caching (`db/index.js`) to ensure optimal performance in serverless environments.
- **Background Jobs & AI**: **Inngest** for reliable serverless queueing, event-driven task execution, and AI agent integration.
- **Security & State**: **JSON Web Tokens (JWT)** and **bcrypt** for secure authentication, complemented by **DaisyUI** and **Tailwind CSS** for the UI styling.


### Hard Engineering Problems Solved

Building a production-ready, AI-driven ticketing system involves tackling several complex distributed systems and architectural challenges. Here are the core hard problems this project solves:

- **Asynchronous AI Task Orchestration**: 
  - *The Problem*: Running generative AI prompts or LLM agents synchronously during an HTTP request can cause timeouts, terrible user experience, and rate-limiting issues.
  - *The Solution*: The codebase leverages **Inngest** (`inngest/functions/on-ticket-create.js`) to offload heavy AI triage and notification tasks into reliable background functions, ensuring that ticket submission APIs respond instantly while long-running agent workflows execute safely in the background.

- **Serverless Database Connection Management**:
  - *The Problem*: In serverless and edge environments (like Next.js API routes), frequent database calls can easily exhaust MongoDB connection pools and cause latency spikes.
  - *The Solution*: The database utility (`db/index.js`) implements a cached connection pattern to reuse existing database connections across warm lambda invocations.

- **State Synchronization & Route Protection**:
  - *The Problem*: Maintaining secure sessions across public and protected route groups (`app/(public)` vs `app/(protected)`) without leaking unauthorized data or hitting race conditions during authentication state hydration.
  - *The Solution*: Utilizes a centralized **AuthContext** combined with Next.js layout wrappers and middleware checks (`components/check-auth.jsx`) to enforce role-based access control (admin vs user views).

- **Event-Driven Notification Pipelines**:
  - *The Problem*: Decoupling core business logic (such as ticket creation or user signup) from side effects like sending welcome emails or alerts.
  - *The Solution*: Event triggers via Inngest delegate email dispatches to dedicated tasks (`utils/mailer.js`), ensuring that mail server failures do not roll back critical database transactions.



  Here is the architectural overview of the **ticketing-system-ai-assistant** repository, illustrating how the Next.js frontend, API routes, database models, and Inngest background workers interact.

```json
{
  "diagramType": "flowchart",
  "title": "Ticketing System Architecture",
  "payload": {
    "direction": "TD",
    "nodes": [
      { "id": "client", "label": "Client / UI (Next.js App)", "shape": "rounded" },
      { "id": "auth", "label": "Auth Context & Protected Routes", "shape": "rounded" },
      { "id": "api", "label": "Next.js API Routes", "shape": "rounded" },
      { "id": "db", "label": "MongoDB / Mongoose (db/index.js)", "shape": "cylinder" },
      { "id": "inngest", "label": "Inngest Event Engine", "shape": "rounded" },
      { "id": "ai", "label": "AI Agent & Mailer Tasks", "shape": "rounded" }
    ],
    "edges": [
      { "from": "client", "to": "auth", "label": "navigate" },
      { "from": "auth", "to": "api", "label": "requests" },
      { "from": "api", "to": "db", "label": "read/write" },
      { "from": "api", "to": "inngest", "label": "emit events" },
      { "from": "inngest", "to": "ai", "label": "execute jobs" }
    ]
  }
}
```

### Final Overview

The **Ticketing System AI Assistant** is a production-grade, full-stack customer support platform engineered to combine modern web technologies with autonomous AI background processing. 

### Core Pillars

- **Frontend & Navigation**: Built using the **Next.js App Router**, featuring strict separation between public authentication flows (`app/(public)`) and protected user/admin workspaces (`app/(protected)`).
- **Data & Persistence**: Powered by **MongoDB** and **Mongoose**, featuring an optimized connection caching layer (`db/index.js`) designed for serverless scalability.
- **Asynchronous Intelligence**: Leverages **Inngest** and `@inngest/agent-kit` to offload resource-intensive AI triage, ticket automation, and email notifications (`utils/mailer.js`) from the main request thread.
- **Security & Styling**: Implements secure session management using **JSON Web Tokens (JWT)** and **bcrypt**, styled dynamically via **Tailwind CSS** and **DaisyUI**.

### System Summary

| Layer | Technology | Key Responsibility |
| :--- | :--- | :--- |
| **Frontend** | Next.js (React 19), Tailwind CSS, DaisyUI | Responsive UI and client-side route protection |
| **API & Logic** | Next.js API Routes | REST endpoints for user and ticket management |
| **Database** | MongoDB, Mongoose | Persistent storage with connection pooling |
| **Background & AI** | Inngest, Agent Kit | Event-driven job queues and autonomous agent triage |