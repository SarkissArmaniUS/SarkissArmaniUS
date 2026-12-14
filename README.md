# Arman Sarkisian

**Full-Stack Software Engineer (Next.js · TypeScript · Node.js · AI Systems)**

I build full-stack web applications and production-ready AI features using Next.js, TypeScript, and Node.js. My focus is on clean architecture, reliable backend logic (atomic transactions, secure payments, rate limiting), and fast, responsive interfaces. I cover critical user flows with end-to-end tests to ensure production stability.

📍 Poltava, Ukraine · Open to: Remote (US/EU) · Relocation

[LinkedIn](https://www.linkedin.com/in/armanius) · [Email](mailto:sarkissarm@gmail.com)

---

## How I work with AI

I own the architecture, data modeling, and final code. I use AI tools (Cursor, Claude) to accelerate boilerplate, explore edge cases, and draft tests.

I verify every output myself: I read the code, run automated tests, understand the underlying mechanics, and rewrite anything that conflicts with the system design. When building AI features into products, I treat them with strict engineering discipline—using structured schemas, deterministic routing, and evaluation harnesses to prevent hallucinations.

---

## Core Tech Stack
 
<div align="center">
 
**Frontend**
 
<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React%20Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Framer%20Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white" />
  <img src="https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=black" />
</p>
 
**Backend & DB**
 
<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Upstash%20Redis-00E9A3?style=for-the-badge&logo=redis&logoColor=black" />
  <img src="https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white" />
</p>
 
**AI & Testing**
 
<p>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel%20AI%20SDK-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemini%20%2F%20OpenAI%20API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" />
</p>
 
</div>

---

## Featured Projects

| Preview | Project | Architecture & Key Features | Stack | Links |
| :--- | :--- | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/SarkissArmaniUS/northline/main/docs/screenshots/home.png" width="100"> | **[Northline](https://github.com/SarkissArmaniUS/northline)**<br>*Full-Stack E-Commerce* | Production-grade store with **Stripe Checkout**, verified idempotent webhooks, atomic stock reservation via MongoDB transactions, and a role-protected admin panel. Covered by **16 Playwright E2E tests** (webhook security, race conditions, rate limiting) running in CI. | Next.js, TypeScript, MongoDB, Stripe, Better Auth, Playwright, Vitest | [Live Demo](https://northline-store-ai.vercel.app)<br>[Source Code](https://github.com/SarkissArmaniUS/northline) |
| | **[Dental Clinic AI Assistant](https://github.com/SarkissArmaniUS/clinic-rag)**<br>*RAG + LangGraph Agent* | Domain-grounded assistant answering strictly from clinic documents (**pgvector** retrieval, similarity threshold, source citations). Uses **LangGraph** tool calling and an **atomic SQL function** to prevent double bookings, with deterministic emergency routing before the LLM and per-key rate limiting. | Next.js, TypeScript, LangGraph, LangChain, Vercel AI SDK, Supabase, Upstash | [Live Demo](https://clinic-rag-theta.vercel.app/)<br>[Source Code](https://github.com/SarkissArmaniUS/clinic-rag) |
| | **[DocParse AI](https://github.com/SarkissArmaniUS/doc-parse-ai)**<br>*AI Document Parser* | Extracts structured JSON/CSV from invoice and résumé PDFs. Enforces typed outputs via **Zod**, runs **arithmetic validation** to catch LLM math errors, includes an **eval harness** for per-field accuracy, and handles model fallback on overload. | Next.js, TypeScript, Vercel AI SDK, Zod, Gemini API, Upstash | [Live Demo](https://doc-parse-ai.vercel.app/)<br>[Source Code](https://github.com/SarkissArmaniUS/doc-parse-ai) |
| | **[Travel Agency](https://github.com/SarkissArmaniUS/Travel-Agency)**<br>*Motion & Performance UI* | High-performance landing page featuring a **GSAP ScrollTrigger** horizontal gallery, **Lenis** smooth scroll, parallax reveals, and a working contact API route (Resend) with full `prefers-reduced-motion` support. | Next.js, TypeScript, Tailwind, GSAP, Framer Motion, Lenis | [Live Demo](https://next-js-travel-agency.vercel.app)<br>[Source Code](https://github.com/SarkissArmaniUS/Travel-Agency) |

> *Note: Commercial client projects are under NDA; the repositories above demonstrate my architecture, testing, and code standards.*

---

## Contact

Have a role or project in mind? Reach out via **[Email](mailto:sarkissarm@gmail.com)** or connect on **[LinkedIn](https://www.linkedin.com/in/armanius)**.

---

## 📊 Stats

<div align="center">

<img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=SarkissArmaniUS&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" />
<img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SarkissArmaniUS&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" />

<br>

<img alt="GitHub streak" src="https://streak-stats.demolab.com/?user=SarkissArmaniUS&theme=tokyonight&hide_border=true" />

<br>

<img alt="Activity graph" src="https://github-readme-activity-graph.vercel.app/graph?username=SarkissArmaniUS&theme=react-dark&hide_border=true&area=true" />

<br>

<img alt="GitHub trophies" src="https://github-profile-trophy.vercel.app/?username=SarkissArmaniUS&theme=onedark&no-frame=true&column=7" />

</div>



### second one
# Arman Sarkisian

**Full-Stack Software Engineer (Next.js · TypeScript · Node.js · AI Systems)**

I build full-stack web applications and production-ready AI features using Next.js, TypeScript, and Node.js. My focus is on clean architecture, reliable backend logic (atomic transactions, secure payments, rate limiting), and fast, responsive interfaces. I cover critical user flows with end-to-end tests to ensure production stability.

📍 Poltava, Ukraine · Open to: Remote (US/EU) · Relocation

[LinkedIn](https://www.linkedin.com/in/armanius) · [Email](mailto:sarkissarm@gmail.com)

---

## How I work with AI

I own the architecture, data modeling, and final code. I use AI tools (Cursor, Claude) to accelerate boilerplate, explore edge cases, and draft tests.

I verify every output myself: I read the code, run automated tests, understand the underlying mechanics, and rewrite anything that conflicts with the system design. When building AI features into products, I treat them with strict engineering discipline—using structured schemas, deterministic routing, and evaluation harnesses to prevent hallucinations.

---

## Core Tech Stack

<div align="center">

**Frontend**

<img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,tailwind,redux&theme=dark&perline=12" alt="Frontend" />

**Backend**

<img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,python,java,php,laravel,spring&theme=dark&perline=12" alt="Backend" />

**Database**

<img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,firebase&theme=dark&perline=12" alt="Database" />

**Cloud Servers**

<img src="https://skillicons.dev/icons?i=aws,azure,gcp,firebase,cloudflare&theme=dark&perline=12" alt="Cloud" />

**Tools**

<img src="https://skillicons.dev/icons?i=git,github,docker,figma,postman,vscode,intellij,linux&theme=dark&perline=12" alt="Tools" />

</div>

**AI & Testing:** LangGraph, LangChain, Vercel AI SDK, Gemini / OpenAI API, Zod, Playwright, Vitest

---

## Featured Projects

| Preview | Project | Architecture & Key Features | Stack | Links |
| :--- | :--- | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/SarkissArmaniUS/northline/main/docs/screenshots/home.png" width="100"> | **[Northline](https://github.com/SarkissArmaniUS/northline)**<br>*Full-Stack E-Commerce* | Production-grade store with **Stripe Checkout**, verified idempotent webhooks, atomic stock reservation via MongoDB transactions, and a role-protected admin panel. Covered by **16 Playwright E2E tests** (webhook security, race conditions, rate limiting) running in CI. | Next.js, TypeScript, MongoDB, Stripe, Better Auth, Playwright, Vitest | [Live Demo](https://northline-store-ai.vercel.app)<br>[Source Code](https://github.com/SarkissArmaniUS/northline) |
| | **[Dental Clinic AI Assistant](https://github.com/SarkissArmaniUS/clinic-rag)**<br>*RAG + LangGraph Agent* | Domain-grounded assistant answering strictly from clinic documents (**pgvector** retrieval, similarity threshold, source citations). Uses **LangGraph** tool calling and an **atomic SQL function** to prevent double bookings, with deterministic emergency routing before the LLM and per-key rate limiting. | Next.js, TypeScript, LangGraph, LangChain, Vercel AI SDK, Supabase, Upstash | [Live Demo](https://clinic-rag-theta.vercel.app/)<br>[Source Code](https://github.com/SarkissArmaniUS/clinic-rag) |
| | **[DocParse AI](https://github.com/SarkissArmaniUS/doc-parse-ai)**<br>*AI Document Parser* | Extracts structured JSON/CSV from invoice and résumé PDFs. Enforces typed outputs via **Zod**, runs **arithmetic validation** to catch LLM math errors, includes an **eval harness** for per-field accuracy, and handles model fallback on overload. | Next.js, TypeScript, Vercel AI SDK, Zod, Gemini API, Upstash | [Live Demo](https://doc-parse-ai.vercel.app/)<br>[Source Code](https://github.com/SarkissArmaniUS/doc-parse-ai) |
| | **[Travel Agency](https://github.com/SarkissArmaniUS/Travel-Agency)**<br>*Motion & Performance UI* | High-performance landing page featuring a **GSAP ScrollTrigger** horizontal gallery, **Lenis** smooth scroll, parallax reveals, and a working contact API route (Resend) with full `prefers-reduced-motion` support. | Next.js, TypeScript, Tailwind, GSAP, Framer Motion, Lenis | [Live Demo](https://next-js-travel-agency.vercel.app)<br>[Source Code](https://github.com/SarkissArmaniUS/Travel-Agency) |

> *Note: Commercial client projects are under NDA; the repositories above demonstrate my architecture, testing, and code standards.*

---

## Contact

Have a role or project in mind? Reach out via **[Email](mailto:sarkissarm@gmail.com)** or connect on **[LinkedIn](https://www.linkedin.com/in/armanius)**.

---

## 📊 Stats

<div align="center">

<img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=SarkissArmaniUS&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" />
<img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SarkissArmaniUS&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" />

<br>

<img alt="GitHub streak" src="https://streak-stats.demolab.com/?user=SarkissArmaniUS&theme=tokyonight&hide_border=true" />

<br>

<img alt="Activity graph" src="https://github-readme-activity-graph.vercel.app/graph?username=SarkissArmaniUS&theme=react-dark&hide_border=true&area=true" />

<br>

<img alt="GitHub trophies" src="https://github-profile-trophy.vercel.app/?username=SarkissArmaniUS&theme=onedark&no-frame=true&column=7" />

</div>
