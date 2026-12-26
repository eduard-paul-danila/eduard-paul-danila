### Hi, I'm Eduard 👋

**Senior Node.js / Full-Stack Engineer** · 9+ years · Iași, Romania · open to remote roles

I build backends in **Node.js, TypeScript and NestJS**, especially for payments and event-driven systems, and the React and Next.js apps on top of them.

- **Skywind**, 5 years: services for a real-money gaming platform, with Kafka and NATS, and 5+ payment-provider integrations
- **Cognizant Softvision**, for a US mortgage lender: an AWS pipeline (EventBridge, SQS, Lambda) that replaced old batch jobs
- **WebBeds**: hotel booking APIs in PHP and Laravel, two brands on one codebase
- **RankPilot AI**, my own product, in beta: AI suggestions for online stores, with invented numbers flagged and nothing changed without approval. [Try the demo](https://rankpilot.eduarddanila.dev)

#### Tech I work with

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&logoColor=white)
![NATS](https://img.shields.io/badge/NATS-27AAE1?logo=natsdotio&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![PHP](https://img.shields.io/badge/PHP%20%2F%20Laravel-777BB4?logo=php&logoColor=white)

#### Featured

Live demos and the decisions behind them: **[eduarddanila.dev](https://eduarddanila.dev)**

| Project | What it shows |
|---|---|
| [**live-orders-kafka**](https://github.com/eduard-paul-danila/live-orders-kafka) | Orders moving live through three NestJS services over **Kafka**, on a Next.js board. Crash a service from the page and no order is lost: transactional outbox, deduplicated consumers and end-to-end crash tests |
| [**RankPilot AI**](https://eduarddanila.dev/work/rankpilot) · [demo](https://rankpilot.eduarddanila.dev) | My own SaaS for WooCommerce stores: rule-based audits, AI suggestions checked against the product data, conflict-safe writes and rollback. 157 integration tests. Commercial, so the **code is private** |
| [**payment-ops-agent**](https://github.com/eduard-paul-danila/payment-ops-agent) | An LLM agent for payment support: tools exposed through an **MCP** server, OpenAI tool calling, **human approval in code** before any state change, step and cost limits, tests with a fake model and evals with the real one |
| [**payment-webhooks**](https://github.com/eduard-paul-danila/payment-webhooks) | Idempotent payment webhooks in NestJS on Fastify: HMAC verification, one adapter per provider, forward-only state machine, transactional outbox with backoff and dead letters. On **PostgreSQL** it is safe with several instances: [tested with racing events](https://github.com/eduard-paul-danila/payment-webhooks/blob/main/docs/concurrency.md) and [load tested](https://github.com/eduard-paul-danila/payment-webhooks/blob/main/docs/load-test.md) |
| [**equipment-monitor**](https://github.com/eduard-paul-danila/equipment-monitor) | The same app built twice, in **Angular** (signals, zoneless, `httpResource`) and **Next.js** (Server Components, Server Actions), on one NestJS API with live readings over Server-Sent Events |
| [**SOLID**](https://github.com/eduard-paul-danila/SOLID) | All five SOLID principles as runnable bad → good pairs in JavaScript, with tests |
| [**kepler**](https://github.com/eduard-paul-danila/kepler) | Streaming ~9,600 NASA exoplanet records with `stream/promises` pipelines to find habitable planets |

Most of my production work lives in private company repositories; the projects here are small, focused examples of the same patterns.

#### Get in touch

[![LinkedIn](https://img.shields.io/badge/LinkedIn-edi--danila-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/edi-danila)
