## Complete 2027 Full-Stack Syllabus (Click to Expand)

<details open>
<summary><strong>Full Stack — Complete 2027 Master Curriculum (Zero to Production)</strong></summary>
<br>

> **Overview:** A complete end-to-end engineering roadmap starting from browser fundamentals, editor setup, and account onboarding—progressing through MERN + TypeScript, relational/NoSQL databases, system design, Docker, Nginx, GitHub Actions CI/CD, and live cloud deployment.

---

<details>
<summary><strong>0. Overview, 2027 Roadmap, Environment Setup & Essential Accounts</strong></summary>

- **2027 Full-Stack Roadmap & Architecture Overview**
  - How the Web Works (Client-Server Model, DNS Resolution, HTTP/1.1 vs HTTP/2 vs HTTP/3, TLS/HTTPS)
  - Monolith vs Modular Monolith vs Microservices
  - CSR (Client-Side Rendering) vs SSR (Server-Side Rendering) vs SSG vs ISR
  - How Frontend, Backend APIs, Async Workers, Databases, and Reverse Proxies Communicate
- **Editor & Local Machine Environment Setup**
  - **OS & Terminal Mastery**
    - Shell Basics (`zsh` / `bash` / PowerShell), File Navigation, Permissions (`chmod`, `chown`), Environment Variables (`PATH`, `.env`)
    - SSH Key Generation (`ed25519`), `ssh-agent`, and Remote Server Login
  - **VS Code Setup & Productivity**
    - Essential Extensions: ESLint, Prettier, Tailwind CSS IntelliSense, GitLens, Thunder Client / REST Client, Docker, Error Lens
    - Workspace Settings (`formatOnSave`, `defaultFormatter`, `autoImports`), Keyboard Shortcuts, and Multi-Cursor Workflows
  - **Runtime & Package Managers**
    - Node.js LTS Installation via `nvm` / `fnm`
    - `npm` vs `pnpm` vs `yarn` (`package.json`, `package-lock.json`, semantic versioning `^` and `~`)
  - **Essential Packages Installation**
    - Frontend Core: `react`, `react-dom`, `react-router-dom`, `tailwindcss`, `@tanstack/react-query`, `zustand`, `zod`, `axios`, `lucide-react`
    - Backend Core: `express`, `cors`, `helmet`, `dotenv`, `mongoose`, `pg` / `prisma`, `jsonwebtoken`, `bcryptjs`, `cookie-parser`, `express-rate-limit`, `multer`, `zod`, `pino`
    - Dev & Tooling: `typescript`, `@types/node`, `@types/express`, `tsx` / `nodemon`, `eslint`, `prettier`, `vitest` / `supertest`
- **Essential Developer Accounts & Day-One Security Setup**
  - **GitHub Account:** SSH key linking, 2FA setup, personal access tokens, profile & repository hygiene
  - **MongoDB Atlas Account:** Free M0 cluster creation, database user roles, IP network access allowlist, connection string setup
  - **Cloud Hosting & Edge Accounts:** Vercel / Netlify (Frontend previews), Render / Railway (Quick staging), Cloudinary / AWS S3 (Media storage)
  - **AWS Account Setup (Credit-Based Free Tier Model)**
    - Account signup (Free Plan vs Paid Plan), enabling Root MFA immediately, and creating a dedicated IAM Admin user (never use Root for daily work)
    - Unlocking the $200 AWS Free Tier credits ($100 at signup + $100 via console tasks like setting up billing budgets, launching EC2, Lambda, and RDS)
    - Setting up AWS Budgets & zero-spend/threshold billing alerts on Day 1

</details>

---

<details>
<summary><strong>1. Frontend Engineering</strong></summary>

- **HTML (Semantic Structure & Accessibility)**
  - Document Anatomy (`<!DOCTYPE html>`, `<html>`, `<head>`, meta tags, OpenGraph SEO tags, `<body>`)
  - Elements & Attributes (Block vs Inline, Global Attributes, `data-*` custom attributes, ARIA attributes)
  - Typography & Text (`<h1>`–`<h6>`, `<p>`, `<span>`, `<strong>`, `<em>`, `<blockquote>`, `<code>`)
  - Links, Media & Embeds (`<a>`, `<img>` with `loading="lazy"` & `srcset`, `<picture>`, `<video>`, `<audio>`, `<svg>`, `<iframe>`)
  - Lists & Tables (`<ul>`, `<ol>`, `<dl>`, `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`)
  - Semantic HTML5 Landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`)
  - Forms & Native Validation (`<form>`, `<input>` types, `<label>`, `<select>`, `<textarea>`, `required`, `pattern`, accessibility)
- **CSS (Modern Styling, Layouts & Responsive Design)**
  - Selectors, Specificity, Cascade, Inheritance, and Custom Properties (CSS Variables `--var`)
  - The Box Model (`content`, `padding`, `border`, `margin`, `box-sizing: border-box`)
  - Units & Sizing (`px`, `rem`, `em`, `%`, `vh`/`vw`, `dvh`, `clamp()`, `min()`, `max()`)
  - Positioning & Stacking (`static`, `relative`, `absolute`, `fixed`, `sticky`, `z-index` stacking contexts)
  - **Flexbox Layout:** Main vs cross axis, `justify-content`, `align-items`, `flex-wrap`, `gap`, `flex-grow`/`shrink`/`basis`
  - **CSS Grid Layout:** `grid-template-columns`, `fr` units, `repeat(auto-fit, minmax())`, `grid-area`, alignment
  - Responsive Design: Mobile-first workflow, media queries, container queries
  - Transitions, Keyframe Animations, Transforms, and Modern CSS (`:has()`, nesting)
  - **Tailwind CSS:** Utility-first workflow, responsive prefixes (`sm:`, `md:`, `lg:`), dark mode, custom theme tokens
- **JavaScript (Core Language to Advanced Internals)**
  - Fundamentals: `let` vs `const`, primitive vs reference types, type coercion, `==` vs `===`, operators, control flow
  - Functions & Scope: Declarations, arrow functions, lexical scope, hoisting, Temporal Dead Zone (TDZ), **Closures**
  - Objects & Arrays: Destructuring, spread/rest (`...`), optional chaining (`?.`), nullish coalescing (`??`), `map`, `filter`, `reduce`, `find`, `some`, `every`
  - `this` Keyword, Prototypes, ES6 Classes, and ES Modules (`import` / `export`)
  - DOM Manipulation & Events: `querySelector`, event listeners, event bubbling/capturing, **Event Delegation**, `localStorage` / `sessionStorage` / Cookies
  - **Asynchronous JavaScript:** Call stack, Web APIs, Callback Queue, Microtask Queue, **The Event Loop**, Promises, `async`/`await`, `Promise.all` / `Promise.allSettled`
  - Network Requests: `fetch` API, headers, JSON parsing, `AbortController`, handling HTTP status codes & CORS
- **TypeScript (End-to-End Type Safety)**
  - Basic Types, Unions, Intersections, Literal Types, Type Narrowing & Type Guards
  - `interface` vs `type`, Generics (`<T>`), Utility Types (`Partial`, `Pick`, `Omit`, `Record`, `ReturnType`)
  - Strict `tsconfig.json` setup and sharing types between Frontend and Backend
- **React & Modern Meta-Frameworks (Next.js)**
  - Component Architecture, JSX, Props, Conditional Rendering, Lists & `key` reconciliation
  - Core Hooks: `useState`, `useEffect` (cleanup & dependency traps), `useRef`, `useMemo`, `useCallback`, `useContext`, Custom Hooks
  - Forms & Validation: Controlled vs uncontrolled components, React Hook Form + Zod
  - Routing: React Router (nested routes, dynamic params, protected route guards, lazy code-splitting)
  - State & Data Fetching: Zustand / Redux Toolkit, **TanStack Query** (caching, optimistic updates, pagination, invalidation)
  - Performance & Security: Preventing unnecessary re-renders, bundle splitting, XSS prevention, Lighthouse & Core Web Vitals
  - **Next.js (Full-Stack React):** App Router, Server Components vs Client Components, Server Actions, SSR/SSG/ISR, Metadata SEO

</details>

---

<details>
<summary><strong>2. Backend Engineering (Node.js & Express)</strong></summary>

- **Node.js Runtime Internals**
  - V8 Engine, Libuv, Single-Threaded Non-Blocking I/O, Worker Threads, Child Processes
  - Built-in Modules: `fs/promises`, `path`, `crypto`, `events` (`EventEmitter`), `stream` (Readable, Writable, Pipe, Backpressure), `http`
- **Express.js & API Architecture**
  - Request/Response lifecycle, Routing, Route Params, Query Strings, Middleware execution pipeline (`next()`)
  - Clean Architecture: Separating Routes, Controllers, Services, Repositories, and Middlewares
  - Centralized Error Handling (`AppError` class, async error wrapper, standardized JSON error responses)
  - Input Validation & Sanitization with **Zod**
  - File Uploads: `multer` memory/disk storage, streaming direct-to-cloud uploads (S3 / Cloudinary)
- **REST API Design & GraphQL**
  - RESTful Resource Naming, HTTP Methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), Idempotency (`Idempotency-Key` headers)
  - Status Codes (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`, `502`, `503`)
  - Cursor-based vs Offset Pagination, Filtering, Sorting, API Versioning (`/api/v1`)
  - GraphQL Basics: Schemas, Queries, Mutations, Resolvers, solving N+1 with DataLoader
- **Authentication, Authorization & Web Security**
  - Password Hashing (`bcrypt` / `argon2` with salts)
  - Session-based Auth vs Stateless JWT Auth
  - Access Tokens + Refresh Token Rotation, `HttpOnly` + `Secure` + `SameSite` Cookies
  - OAuth 2.0 / OpenID Connect ("Login with Google / GitHub")
  - RBAC (Role-Based Access Control) & ABAC (Attribute-Based Access Control)
  - OWASP Top 10 Defenses: CORS configuration, CSRF protection, XSS sanitization, NoSQL/SQL Injection prevention, Rate Limiting, `helmet` security headers
- **Realtime, Queues & AI Integration**
  - WebSockets (`Socket.io` / `ws`) vs Server-Sent Events (SSE) for live feeds & notifications
  - Background Job Queues (BullMQ + Redis): Delayed jobs, exponential backoff retries, Dead-Letter Queues (DLQ)
  - Payment Gateways & Webhooks: Stripe / Razorpay checkout, webhook signature verification, handling duplicate events safely
  - Production AI Integration: OpenAI / Gemini SDK streaming responses, structured JSON outputs, tool calling, token & rate guardrails

</details>

---

<details>
<summary><strong>3. Databases, Caching & Data Modeling</strong></summary>

- **NoSQL — MongoDB & Mongoose**
  - BSON Documents, Collections, Schema Design (Embedding vs Referencing, 1:1, 1:Few, 1:Many, Many:Many)
  - CRUD Operations, Query Operators, Projection, Cursor Pagination
  - **Aggregation Pipeline:** `$match`, `$group`, `$lookup`, `$unwind`, `$project`, `$facet`
  - **Indexing & Performance:** Single-field, Compound (ESR Rule: Equality, Sort, Range), Text & TTL indexes, reading `.explain("executionStats")`
  - Multi-Document ACID Transactions (Replica Sets)
- **Relational SQL — PostgreSQL & Prisma / Drizzle**
  - Relational Modeling, Primary/Foreign Keys, Constraints, Normalization (1NF–3NF)
  - Core SQL: `SELECT`, `INNER`/`LEFT`/`RIGHT` Joins, `GROUP BY`, `HAVING`, Subqueries, CTEs (`WITH`), Window Functions
  - ACID Properties, Isolation Levels, Locks, Connection Pooling (`PgBouncer`), Safe Schema Migrations
- **In-Memory Caching — Redis**
  - Data Structures: Strings, Hashes, Lists, Sets, Sorted Sets
  - Cache-Aside Pattern, TTL Expiration, Cache Invalidation Strategies, Distributed Rate Limiting

</details>

---

<details>
<summary><strong>4. Git, Testing, DevOps, CI/CD & Cloud Deployment</strong></summary>

- **Git & Collaborative GitHub Workflows**
  - `init`, `clone`, `status`, `add`, `commit`, `diff`, `log`, `.gitignore`
  - Branching & Merging: `switch`, `merge` (fast-forward vs 3-way), `rebase`, interactive rebase, `cherry-pick`, `stash`
  - Undoing Mistakes Safely: `git restore`, `git reset` (`--soft`, `--mixed`, `--hard`), `git revert`
  - Pull Requests, Code Reviews, Merge Conflict Resolution, Semantic Release Tags (`v01`, `v02`)
- **Automated Testing**
  - Unit Testing (Vitest / Jest), API Integration Testing (Supertest + test database), End-to-End Browser Testing (Playwright)
- **Linux Server Administration**
  - Provisioning an Ubuntu VPS (AWS EC2), `ufw` Firewall configuration (`22`, `80`, `443`), non-root `sudo` user setup, `htop`, `df -h`, `journalctl` logs
- **Docker & Containerization**
  - Images vs Containers, writing optimized multi-stage `Dockerfile`s, `.dockerignore`
  - `docker-compose.yml` for orchestrating Frontend, Backend API, Worker, Redis, and Database locally & in production
  - Docker Volumes (persistent data) and Bridge Networks
- **Nginx Reverse Proxy, SSL & Process Management**
  - PM2 Process Manager: Cluster mode, zero-downtime `reload`, startup scripts, log rotation
  - **Nginx Configuration:** Reverse proxy (`proxy_pass`), serving static React builds, Gzip/Brotli compression, rate limiting, WebSocket upgrade headers
  - Free HTTPS/SSL Certificates with **Certbot (Let's Encrypt)** & auto-renewal
- **CI/CD Pipelines (GitHub Actions)**
  - Workflow YAML syntax (`on: push`, `pull_request`, `jobs`, `steps`, `secrets`)
  - Automated Pipeline: Lint $\rightarrow$ Typecheck $\rightarrow$ Test $\rightarrow$ Build Docker Image $\rightarrow$ SSH Deploy & Zero-Downtime Restart on EC2
- **Observability & Production Operations**
  - Structured JSON Logging, Request Correlation IDs, Health Check Endpoints (`/health`, `/ready`), Uptime Monitoring, Automated Database Backups & Disaster Recovery Drills

</details>

</details>
