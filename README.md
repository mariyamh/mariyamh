# Hi, I'm Maryam Saleem 👋

### Senior Software Engineer · Full-Stack & AI Engineering

I build web applications, backend systems and AI-powered products that run in production.

I'm a software engineer with 8+ years of experience building web applications, backend systems, and AI-powered products.

I've worked across telecom, fintech, SaaS, eCommerce, and healthcare. My work has involved everything from real-time communication and third-party integrations to database optimization, production troubleshooting, and AI agents.

I enjoy working on the parts of engineering that require more than just writing code: making unreliable integrations resilient, keeping distributed workflows consistent, improving slow systems, and making AI-driven features safe enough to use in real products.

![8+ Years](https://img.shields.io/badge/8%2B_Years-21262d?style=flat-square&logo=codeforces&logoColor=white)
![Full-Stack](https://img.shields.io/badge/Full--Stack-21262d?style=flat-square&logo=stackblitz&logoColor=white)
![AI & RAG](https://img.shields.io/badge/AI_%26_RAG-21262d?style=flat-square&logo=langchain&logoColor=white)
![Real-time Systems](https://img.shields.io/badge/Real--time_Systems-21262d?style=flat-square&logo=socketdotio&logoColor=white)
![Team Lead](https://img.shields.io/badge/Team_Lead-21262d?style=flat-square&logo=github&logoColor=white)
![Open to senior roles](https://img.shields.io/badge/Open_to-senior_roles-2ea043?style=flat-square)

---

## A Few Things I've Worked On

- Real-time systems with WebSockets, Redis and third-party carrier integrations.
- AI agents with RAG, tool calling and merchant-specific data access.
- Database performance improvements involving indexing, query tuning and N+1 query reduction.
- Payment and financial-data integrations, including Stripe and Plaid.
- Production deployments and CI/CD across AWS and Azure.
- Reliable workflows with idempotency, validation, audit trails and failure recovery.

## Impact

| | |
| --- | --- |
| **8+ years** | building web, backend and AI products |
| **10,000+** | telecom transactions a day on a platform I worked on |
| **100+** | customer and reseller domains running real-time chat I built |
| **134/134** | browser checks passing on my lead intelligence console |

## Professional Experience

#### Tensorark — Remi, AI-Powered Shopify Support Platform
<sub>**Senior Full-Stack & AI Engineer** · Jul 2026 – Present</sub>

An AI support platform for Shopify merchants, built to handle customer conversations and store operations.

- Built an AI support agent using LangGraph.js, OpenAI and tool calling.
- Developed merchant-specific RAG workflows using PostgreSQL and pgvector.
- Integrated Shopify operations for order tracking, returns, cancellations, address updates and product discovery.
- Added safeguards around sensitive actions, including authorization checks, merchant-level data isolation and recovery from partial failures.
- Fixed production issues involving Shopify GraphQL queries and Redis outages.
- Integrated LangSmith for tracing and debugging.

<sub>**Stack:** Node.js · TypeScript · LangGraph.js · OpenAI · PostgreSQL · pgvector · Shopify GraphQL · Redis · BullMQ · LangSmith</sub>

#### Holisto Systems — Holisto, Operations & Compliance SaaS
<sub>**Senior Full-Stack Engineer** · Dec 2025 – Jul 2026</sub>

Worked on a multi-tenant platform for food-safety, compliance and operational management.

- Developed backend services and REST APIs using Node.js, MySQL and Prisma.
- Worked on digital checklists, audits, task management and equipment tracking.
- Integrated live temperature readings from connected equipment into operational workflows.
- Built KPI reporting, compliance insights and PDF/Excel exports across outlets.

<sub>**Stack:** React · React Router · Node.js · MySQL · Prisma · AWS · CloudWatch</sub>

#### Cinnova LLC — LOOPSTART, Enterprise Telecom Platform
<sub>**Team Lead / Senior Software Engineer** · Jan 2022 – Dec 2025</sub>

Worked on a telecom platform handling 10,000+ transactions per day.

- Integrated Bandwidth and NetSapiens carrier APIs for number availability, ordering, inventory and porting.
- Built real-time embedded chat across 100+ customer and reseller domains.
- Worked on WebSocket communication and Redis-backed session management.
- Improved disconnect cleanup and reconnect handling to resolve inconsistent chat sessions.
- Implemented rate limiting, user blocking and other chat-abuse protections.
- Built a Python/FastAPI service-health layer using SIP checks.

<sub>**Stack:** Node.js · TypeScript · React · Next.js · Python · FastAPI · WebSockets · Redis · PostgreSQL · AWS · Azure</sub>

| Company | Role | Period |
| --- | --- | --- |
| Tensorark | Senior Full-Stack & AI Engineer | Jul 2026 – Present |
| Holisto Systems | Senior Full-Stack Engineer | Dec 2025 – Jul 2026 |
| Cinnova LLC | Team Lead / Senior Software Engineer | Jan 2022 – Dec 2025 |
| InvoZone | Senior Software Engineer | Mar 2021 – Dec 2021 |
| Softech Systems | Software Engineer | Jan 2020 – Feb 2021 |
| The Hexaa | Software Engineer | Jun 2018 – Dec 2019 |

Across these roles, I've worked on blockchain applications, fintech integrations, eCommerce platforms, healthcare products, enterprise telecom systems and multi-tenant SaaS applications. I've also led engineering teams, reviewed code, made technical decisions and supported products in production.

## Selected Projects

| Project | Summary |
| --- | --- |
| **Remi** | AI support platform for Shopify merchants — LangGraph.js, RAG, pgvector, Shopify operations. |
| **LOOPSTART** | Enterprise telecom platform — carrier APIs, number ordering and porting, real-time chat. |
| **Holisto** | Operations & compliance SaaS — multi-tenant, live equipment readings, KPI reporting. |
| **AI Lead Qualification** | n8n lead scoring and outreach automation with human approval. |
| **Off-Market Sourcing** | Lead intelligence console with an explainable scoring engine. |

#### AI Lead Qualification & Outreach Automation
<sub>**Independent Project**</sub>

Built an n8n workflow that processes incoming leads, evaluates their fit and prepares outreach while keeping important decisions under human control.

- Automated lead validation, spam filtering, duplicate detection and scoring.
- Used AI for recommendations while deterministic rules controlled HOT/WARM/COLD classification.
- Added Slack approval workflows for high-value leads and sensitive enquiries.
- Implemented idempotent processing, delivery-state tracking and safeguards against unsafe email retries.
- Added prompt-injection protection, structured output validation and an audit trail.
- Deployed with Docker Compose and Caddy, with a restricted Slack operations agent.

<sub>**Stack:** n8n · Supabase · PostgreSQL · OpenRouter · Slack · Gmail · Docker · Caddy</sub>

#### Off-Market Sourcing — Lead Intelligence Console
<sub>**Independent Project**</sub>

Built a lead intelligence dashboard that turns raw company and contact lists into prioritized acquisition targets.

- Developed an explainable scoring engine based on six weighted factors, including industry fit, decision-maker information, revenue, contactability and data completeness.
- Added HOT/WARM/COLD/LOW FIT classifications and recommended next actions.
- Implemented CSV import preview, normalization, validation, deduplication and export.
- Used SHA-256 domain-based company identification and email-based contact deduplication.
- Added optional Claude Haiku intelligence without allowing AI to change company scores.
- Validated the application with 134/134 browser checks, passing TypeScript checks and a successful production build.

<sub>**Stack:** Next.js · TypeScript · Tailwind CSS · Claude Haiku</sub>

## What I Work With

- **Backend:** Node.js · TypeScript · Express.js · Python · FastAPI · Laravel
- **Frontend:** React · Next.js · React Router · Redux · Tailwind CSS
- **AI Engineering:** LangGraph · LangChain · RAG · embeddings · vector search · tool calling · LangSmith
- **Databases:** PostgreSQL · MySQL · MongoDB · Redis · pgvector · Prisma
- **Real-Time Systems:** WebSockets · Socket.io · Redis-backed sessions
- **Cloud & DevOps:** AWS · Azure · Docker · GitHub Actions · CI/CD
- **Integrations:** Shopify · Plaid · Stripe · Bandwidth · NetSapiens

[![Skills](https://skillicons.dev/icons?i=ts,js,py,nodejs,react,nextjs,express,fastapi,laravel,tailwind,postgres,mysql,mongodb,redis,prisma,aws,azure,docker,githubactions)](https://skillicons.dev)

## Education

- **B.Sc. (Hons.) Information Technology** · University of Education, Lahore · 2014–2018 · CGPA 3.24 / 4.00
- **Blockchain Specialization** · University at Buffalo · Coursera

## Let's Connect

Based in Lahore, Pakistan. Open to Senior Software Engineering, Backend Engineering, Full-Stack Engineering and AI Engineering opportunities.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maryam-saleem-5258a9124/)
[![Email](https://img.shields.io/badge/maryamsaleem874%40gmail.com-21262d?style=flat-square&logo=gmail&logoColor=white)](mailto:maryamsaleem874@gmail.com)
[![Website](https://img.shields.io/badge/maryamsaleem.com-21262d?style=flat-square&logo=googlechrome&logoColor=white)](https://maryamsaleem.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/mariyamh)
