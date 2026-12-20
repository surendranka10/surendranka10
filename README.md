<!-- Profile README. Goes in the repo named exactly like the username: github.com/surendranka10/surendranka10 -->

<div align="center">

<h1>Surendran K</h1>

<h3>Full Stack Developer · Angular · React · Next.js · Node.js</h3>

<p>
  <a href="mailto:surendranka2001@gmail.com"><img src="https://img.shields.io/badge/Email-surendranka2001%40gmail.com-2563eb?style=flat-square&logo=gmail&logoColor=white" alt="Email surendranka2001@gmail.com" /></a>
  <a href="https://www.linkedin.com/in/surendran-k-fullstack"><img src="https://img.shields.io/badge/LinkedIn-surendran--k--fullstack-0a66c2?style=flat-square" alt="LinkedIn profile" /></a>
  <img src="https://img.shields.io/badge/Open%20to-Remote%20%7C%20Chennai%20%7C%20Bangalore%20%7C%20Hyderabad-16a34a?style=flat-square" alt="Open to remote, Chennai, Bangalore and Hyderabad" />
</p>

**[Selected work](#selected-work) · [Tech stack](#tech-stack) · [Contact](#contact)**

</div>

I build SaaS and e-commerce web applications, from the interface through to the API, database and deployment. I have **4.5 years** of production experience with **Angular, React, Next.js, Node.js and TypeScript**, and I'm based in Puducherry, India (IST).

- **100+** enterprise client stores running on a commerce platform I built as sole developer
- **10K+** monthly active users on a SaaS product I built for Amazon sellers
- **25+** client applications delivered across banking, e-commerce, logistics and healthcare

## Selected work

This is private client work, so the code and client names aren't public. I'm happy to walk through the architecture and decisions on a call.

### 1. Multi-tenant B2B commerce platform

**Need:** give each enterprise client its own branded store where employees order uniforms within company rules.

**What I built, as sole developer:**
- Stores with allowances, allotments, approval workflows and admin ordering on an employee's behalf
- A custom business-rules service with 41 modules and 180+ REST APIs, exposed through a typed SDK
- Tenant isolation with AES-GCM encrypted sessions and Zod validation at every API boundary
- English/French support, a responsive mobile UI and consent-aware analytics

**Result:** powers 100+ enterprise client stores, backed by 860+ Jest test files. Built to performance budgets of sub-200 ms API responses and sub-1.5 s page loads.

```mermaid
flowchart LR
  A["Storefront<br/>Next.js 16, React 19"] --> B["Commerce backend<br/>Medusa v2"]
  B --> C["Business-rules service<br/>41 modules, 180+ APIs"]
  C --> D[("PostgreSQL")]
  C --> E[("Redis<br/>cache, events, workflows")]
```

`Next.js` `React` `Medusa v2` `Node.js` `TypeScript` `PostgreSQL` `Redis` `AWS` `GitHub Actions`

### 2. SaaS analytics for Amazon sellers

**Need:** help sellers research keywords, study competitors and find product opportunities.

**What I built:** the web app, a companion Chrome extension, keyword data collection, Razorpay subscription billing and an admin dashboard.

**Result:** 10K+ monthly active users, and API response times cut by about 30% through query optimization and Redis caching.

`Angular` `Node.js` `MongoDB` `Redis` `Chrome Extension` `Razorpay`

### 3. More client projects

| Project | What it does | Stack |
|---|---|---|
| **Loan management system** (banking) | Loan applications, approval workflows and real-time status tracking | Angular, Node.js, MongoDB |
| **Project management tool** | Task tracking, reporting, role-based access, live notifications and productivity dashboards | Angular, Node.js, MongoDB, Socket.io |
| **Laundry service platform** | Separate admin, vendor and customer apps with live order tracking and payments | React, Node.js, MongoDB, Socket.io |
| **Sales dashboard** | Sales reporting on top of the Magento REST API | Magento REST API |

## Tech stack

| Area | Tools |
|---|---|
| **Frontend** | Angular, RxJS, NgRx, React, Next.js (App Router, SSR, Server Components), Redux Toolkit, Tailwind CSS, Material UI |
| **Backend** | Node.js, Express, Medusa v2, REST APIs, Socket.io, Zod, MikroORM |
| **Data** | PostgreSQL, MongoDB, MySQL, Redis |
| **Cloud and DevOps** | AWS (EC2, S3, SSM), Docker, GitHub Actions, PM2, Nginx, Turborepo |
| **Security and quality** | Multi-tenancy, JWT, OAuth, RBAC, AES-GCM encryption, Jest |

**Education:** MCA, Alagappa University (2024–2026) · BCA, Saradha Gangadharan College (2019–2022)

## Contact

Have a project or a role in mind? Email **[surendranka2001@gmail.com](mailto:surendranka2001@gmail.com)** with a short description of what you need, or message me on [LinkedIn](https://www.linkedin.com/in/surendran-k-fullstack).
