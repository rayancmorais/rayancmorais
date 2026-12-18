# Hey there, I'm Rayan 👋

Full-stack developer from Juiz de Fora, Brazil. I came into software from an unusual direction — I worked in healthcare before this, and the habits stuck: rigid protocols, zero tolerance for error, and a reflex for edge cases nobody thought to check. That's the lens I bring to code.

I build things that run in production, not just in localhost. Right now I build for **[Vasc-Review](https://vascreview.com.br)**, a continuing medical education platform used by vascular surgeons — live on the web, the [App Store](https://apps.apple.com/br/app/vasc-review/id6797013708) and [Google Play](https://play.google.com/store/apps/details?id=com.vascreview) — while shipping my own projects on the side.

## 🛠️ What I work with

* **Languages:** TypeScript, JavaScript, Go, SQL, Python
* **Backend & AI:** Node.js, Fastify, NestJS, Express, Go/Gin, Prisma ORM, BullMQ, RabbitMQ, Redis, Stripe, Anthropic Claude API
* **Databases:** PostgreSQL, MongoDB, MySQL, Supabase, Meilisearch
* **Cloud & DevOps:** AWS Lambda, AWS SAM, AWS Secrets Manager, Docker, Kong API Gateway, GitHub Actions, CI/CD (web and mobile / Google Play), Vercel, Railway, New Relic
* **Frontend & Mobile:** Next.js, React, React Native, Redux Toolkit / RTK Query, Reanimated, Skia, Tailwind CSS, Framer Motion, Radix UI
* **Architecture & Quality:** SOLID, Domain-Driven Design (DDD), Clean Architecture, Atomic Design, Microservices, Serverless, TDD, Vitest, Jest, React Testing Library, MSW, Playwright, mutation testing
* **Product Design:** user research, flows and information architecture, Figma prototypes, usability and A/B tests
* **AI-Assisted Development:** Claude Code, Claude Design, architecture guardrails for agents, phased planning

## 🚀 Things I've built

**[Vasc-Review](https://vascreview.com.br)** — *in production · [App Store](https://apps.apple.com/br/app/vasc-review/id6797013708) · [Google Play](https://play.google.com/store/apps/details?id=com.vascreview) · [Web](https://quest.vascreview.com.br)*  
Continuing medical education platform for vascular surgery specialists: video lessons, a question bank, mock exams, flash cards and clinical cases, on web and mobile. I work across the full stack and lead the product design — user research with students, flows, Figma prototypes and usability tests — so a feature goes from interview to production with the same person accountable for both. Now designing and building two AI features end to end: a smart study planner that builds and adapts each student's schedule around exam date, shifts and weak topics, and an AI tutor powered by Anthropic Claude that explains questions grounded in the platform's own lessons. The code is private; the product is public.  
`React Native` `Next.js` `TypeScript` `Node.js` `PostgreSQL` `Anthropic Claude API` `CI/CD (Google Play)`

**[CupomManiac](https://cupommaniac.com.br)** — *live in production*  
Affiliate coupon platform for the Brazilian market, built from scratch to its own domain. Syncs thousands of coupons from 5 affiliate networks (Lomadee, Admitad, Awin, Amazon, Mercado Livre) through a common adapter interface, with real-time search via Meilisearch and async processing via BullMQ. Notable work: refactored an N+1 that was locking the database under load into batched upserts, and solved cross-origin cookie blocking between Railway and Vercel with server-side proxy routes.  
`Next.js 15` `TypeScript` `Fastify` `Prisma` `PostgreSQL` `Redis` `BullMQ`

**[Penca Store](https://chicoreistore.vercel.app)** — *technical challenge (Chico Rei, 2026)*  
Full-stack monorepo where a scraper, an Express 5 API and a Vue 2.7 storefront share the same Zod schemas, so the data contract is checked from the source page all the way to the UI. The scraper is built to be a good citizen: it reads the store's embedded JSON instead of the layout, validates everything with Zod, respects the `Crawl-delay` in `robots.txt` and retries with exponential backoff. Covered by 245 tests, with a Figma design system behind the UI.  
`Vue 2.7` `TypeScript` `Pinia` `Express 5` `Zod` `Tailwind CSS` `Vitest` `MSW` `Supertest` `Figma`

**[Crash Game](https://github.com/rayancmorais/fullstack-challengeRayancm)** — *technical challenge*  
Real-time multiplayer crash game where services communicate exclusively over RabbitMQ — no direct HTTP between them, so the Wallet stays the single source of truth for balances. Domain layer is pure TypeScript (zero framework), covered by 91 unit tests and 11 E2E scenarios. Money handled as BigInt cents to eliminate floating-point drift, and crash points are provably fair via HMAC-SHA256.  
`NestJS` `Bun` `DDD` `RabbitMQ` `Kong` `Keycloak` `WebSocket` `Docker`

**Lux Lab** — [live site (BR)](https://luxlabbr.vercel.app) · [code (EU version)](https://github.com/rayancmorais/luxeLab)  
Multi-market e-commerce platform for Brazil and the EU. A single `Supplier` interface implemented by BR and EU providers routes orders by delivery country, so adding a supplier or a market never touches the order flow. Region-aware pricing computes local currency, margin, and destination-country tax in isolated stages, and an AI shopping assistant streams over SSE within Lambda's 29-second connection ceiling. The live site is the Brazilian version; the public code is the European one it was adapted from.  
`Go` `Gin` `MongoDB` `Next.js 15` `AWS Lambda` `MercadoPago` `Stripe` `OAuth2/OIDC`

## 🔭 Currently building

**NexusAI** — a distributed e-commerce platform with semantic search and real-time AI chat, built across Go, Node.js/Bun, Python and Next.js, with gRPC contracts managed by Buf and an OpenAPI-first workflow. I'm documenting the build publicly, phase by phase.

> 🔒 Most of my day-to-day work lives in private client repositories, so my contribution graph shows only part of it. The products above are the best place to see what I ship.

## 📬 Let's talk

I'm open to full-stack opportunities — remote friendly, and I work in English (C1).

* **Portfolio** — [rayancmorais.com.br](https://rayancmorais.com.br)
* **LinkedIn** — [linkedin.com/in/rayancmorais](https://linkedin.com/in/rayancmorais)
* **Email** — [rayan_cm2021@icloud.com](mailto:rayan_cm2021@icloud.com)
