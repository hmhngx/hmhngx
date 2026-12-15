<h1 align="center">Hi, I'm Harrison Nguyen 👋</h1>

<p align="center">
  <b>Software Engineer</b> · backend &amp; distributed systems · open source<br>
  B.S. Computer Science @ Dickinson College · expected May 2027
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/hmh-nguyen/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:nhminhhung05@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge" alt="Email"></a>
  <a href="https://personal-portfolio-harrison-nguyens-projects.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge" alt="Portfolio"></a>
</p>

I'm looking for **2027 new-grad software engineering roles**. I work on backend and distributed systems, and I contribute to open source: Kubernetes Prow, Maxun and Open Energy Dashboard.

Off the keyboard: soccer, basketball, and watching T1 (League of Legends).

## 💼 Experience

**VNPT SI** · Software Engineer Intern · Hanoi · May–Aug 2026  
Worked on the Python agent layer of an AI English-learning platform (FastAPI services over HTTP and Kafka, Redis, PostgreSQL + pgvector). Built the adaptive-testing service (Rasch model, EAP ability estimates, Fisher-information item selection) and learner-analytics jobs (CUSUM, PELT change-point detection, Kafka alerts).

**Open Energy Dashboard** · Software Engineer Intern · Sep–Dec 2025  
Contributed to the open-source energy dashboard (React/TypeScript, Node.js, PostgreSQL); two PRs merged upstream (listed below).

**FPT Software** · Software Engineer Intern · Richardson, TX · May–Aug 2025  
Backend services for self-service check-in kiosks at a government agency's service halls: ticket dispatch, AWS SES email notifications, and kiosk login hardened with daily-rotating keys and CAPTCHA v2.

**MSB** · Software Engineer Intern · Hanoi · Jun–Aug 2024  
Loan-approval simulation service with REST APIs (Spring Boot, Oracle).

## 🔧 Open Source

| Project | Contribution | Status |
|:--|:--|:--|
| **Kubernetes · Prow** | [#1121](https://github.com/kubernetes-sigs/prow/pull/1121): fix `/override` picking a job from the wrong branch when presubmits share a status context | [![Prow #1121 status](https://img.shields.io/github/pulls/detail/state/kubernetes-sigs/prow/1121?style=flat-square&label=PR)](https://github.com/kubernetes-sigs/prow/pull/1121) |
| | [#1098](https://github.com/kubernetes-sigs/prow/pull/1098): peribolos `--ignore-enterprise-team-members`, a default-off flag that lets an org manage a GitHub Enterprise team's repo access without removing its members | [![Prow #1098 status](https://img.shields.io/github/pulls/detail/state/kubernetes-sigs/prow/1098?style=flat-square&label=PR)](https://github.com/kubernetes-sigs/prow/pull/1098) |
| **Kubernetes · LWKD** | [#1071](https://github.com/kubernetes-sigs/lwkd/issues/1071): prototyped, with a teammate, a markdownlint rule that warns on bullet points in Developer News | [![LWKD #1071 status](https://img.shields.io/github/issues/detail/state/kubernetes-sigs/lwkd/1071?style=flat-square&label=issue)](https://github.com/kubernetes-sigs/lwkd/issues/1071) |
| **Maxun** · via CodeDay Labs | [#1138](https://github.com/getmaxun/maxun/pull/1138): incremental result persistence, so crawl and search runs save results after every page and interrupted runs are flagged `isPartial` | [![Maxun #1138 status](https://img.shields.io/github/pulls/detail/state/getmaxun/maxun/1138?style=flat-square&label=PR)](https://github.com/getmaxun/maxun/pull/1138) |
| | [#1189](https://github.com/getmaxun/maxun/pull/1189): replace free-text JSON parsing with forced tool calls at nine Anthropic call sites | [![Maxun #1189 status](https://img.shields.io/github/pulls/detail/state/getmaxun/maxun/1189?style=flat-square&label=PR)](https://github.com/getmaxun/maxun/pull/1189) |
| **Open Energy Dashboard** | [#1542](https://github.com/OpenEnergyDashboard/OED/pull/1542): run unit-deletion dependency checks before the confirmation dialog, with clearer, translatable messages | [![OED #1542 status](https://img.shields.io/github/pulls/detail/state/OpenEnergyDashboard/OED/1542?style=flat-square&label=PR)](https://github.com/OpenEnergyDashboard/OED/pull/1542) |
| | [#1540](https://github.com/OpenEnergyDashboard/OED/pull/1540): inline validation feedback on the admin create/edit user forms | [![OED #1540 status](https://img.shields.io/github/pulls/detail/state/OpenEnergyDashboard/OED/1540?style=flat-square&label=PR)](https://github.com/OpenEnergyDashboard/OED/pull/1540) |

## 🧩 Selected Projects

**[DistriSync](https://github.com/hmhngx/distrisync)**: a real-time collaborative whiteboard; a course team project I led. Java 21 NIO server with a custom length-prefixed binary protocol, a write-ahead log per board, per-client backpressure, and an optional Redis Pub/Sub backplane for running several server nodes.

**[Dson Study Spaces](https://github.com/hmhngx/dson-study-spaces)**: a Next.js + Mapbox map of campus study spaces with open/closed status, plus a faculty directory built from a Playwright crawler and a temporal PostgreSQL schema with full-text search and row-level security.

## 🔬 Research · Sep–Dec 2026

**Remembering and Forgetting in Micro-LLMs**: Student Researcher, [Deep Network Understanding Lab](https://dnulab.org/), advised by Prof. John MacCormick. How many random name→number pairs tiny transformers can memorize, and how training length and weight decay change that limit.

**Independent Research on Digital Twins**: Dickinson College, advised by Prof. Farhan Siddiqui. Streams a Raspberry Pi's measurements into an Eclipse Ditto twin and scores temperature forecasts offline against a hold-last baseline.

## 🛠️ Tech Stack

**Languages**  
![Python, Java, Go, TypeScript, JavaScript](https://skillicons.dev/icons?i=py,java,go,ts,js)

**Backend**  
![FastAPI, Spring Boot, Node.js, NestJS, Express](https://skillicons.dev/icons?i=fastapi,spring,nodejs,nestjs,express)

**Data & Messaging**  
![PostgreSQL, Redis, MongoDB, Supabase, Kafka](https://skillicons.dev/icons?i=postgres,redis,mongodb,supabase,kafka)

**Infra & Tools**  
![Docker, Kubernetes, AWS, GitHub Actions, Git](https://skillicons.dev/icons?i=docker,kubernetes,aws,githubactions,git)

**Frontend**  
![React, Next.js, Redux, Tailwind CSS](https://skillicons.dev/icons?i=react,nextjs,redux,tailwind)
