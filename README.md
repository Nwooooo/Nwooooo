# John Price

**Remote Full-Stack Developer & Project Delivery Specialist**

Complex business systems | Java / Spring Boot / Vue / React / AI Agent

8 years of software development and project delivery experience. I build and
maintain non-medical complex business systems end to end: requirement
clarification, database design, front-end and back-end development,
third-party integration, deployment, and production troubleshooting.

我擅长把复杂业务闭环独立交付上线：订单、库存、会员、派单、审批、RBAC、
多租户、报表、Excel 导入导出，以及短信 / 地图 / 物流等第三方 API 对接。

## Featured work

### [Local Service Dispatch Platform](https://github.com/Nwooooo/Welocal-service-dispatch-platform)

A dispatch platform for local services (housekeeping, repair, cleaning):
orders, regional pricing with frozen snapshots, rule-based dispatch,
technician fulfilment, consumable inventory and merchant settlement.

- Explicit order **state machine** with audit logs; illegal transitions are
  rejected, not silently absorbed
- **Multi-tenant isolation at the SQL layer** plus ownership checks, five
  RBAC roles
- **Price snapshots** so historical orders and settlement survive price
  changes
- Idempotency keys, optimistic locking, inventory deduction exactly once
- Spring Boot 3 / Java 21 / MyBatis-Plus / Vue 3 / TypeScript / Element Plus
  / ECharts, Docker Compose, GitHub Actions, automated tests

### [Enterprise AI Knowledge Base & Ticket Assistant](https://github.com/Nwooooo/enterprise-ai-knowledge-assistant)

Permission-aware RAG Q&A with citations, explicit refusal without evidence,
ticket drafting with human confirmation, and built-in evaluation + cost
tracking.

- **Permission filtering at retrieval time**: restricted chunks are never
  scored, cited, logged, or sent to the model
- Fixed 30-question evaluation set with measured citation hit rate and
  refusal accuracy
- Configurable LLM adapter: zero-key Mock by default, OpenAI-compatible
  provider by config; PostgreSQL + pgvector in the Docker profile
- Spring Boot 3 / Java 21 / React / TypeScript, Docker Compose,
  GitHub Actions, automated tests

### [Manufacturing Work Order & Inventory System](https://github.com/Nwooooo/manufacturing-work-order-system)

Production work orders, multi-level BOM expansion, inventory reservation,
cost-threshold approvals and batch traceability for small/mid-size
manufacturers.

- Three-level BOM with loss rates, unit conversion, cycle interception and
  multi-path aggregation
- Approval + FIFO batch reservation in one transaction, conditional-update
  anti-oversell, shortage rollback with a shortage list
- Reproducible slow-SQL case: 300k-row ledger, batch traceability query
  44.4 ms → 0.6 ms median after a composite index, with execution plans
- Spring Boot 3 / Java 21 / React / TypeScript / ECharts, Docker Compose,
  GitHub Actions, automated tests

### [TokenRonin](https://github.com/Nwooooo/TokenRonin)

A lean-development Skill for AI coding agents: less noise, full proof.
Cuts redundant confirmation, blind file reading and process output without
cutting verification; large tool outputs are compressed into retrievable
views with originals preserved.

## What I can take on

- **Complex business systems** for e-commerce, education, local services,
  manufacturing, government/enterprise and game-related operations:
  orders, inventory, membership, reservations, dispatch, approvals,
  settlement reporting, CRM / ERP / OA style systems
- **Existing system enhancement and long-term maintenance** for
  Java / Vue / React codebases: new modules, bug fixing, third-party APIs,
  reporting, deployment and fault handling
- **Mini-programs and admin backends**: uni-app / WeChat mini-programs with
  a Spring Boot API and management console, delivered by one person
- **AI application delivery**: enterprise knowledge-base Q&A, document
  processing, intelligent customer service and Agent workflows embedded in
  existing systems, with permissions, citations and evaluation

## Stack

- **Backend:** Java 8/17/21, Spring Boot, Spring Cloud, MyBatis-Plus, JPA,
  RabbitMQ, RocketMQ, Elasticsearch, WebSocket
- **Frontend:** Vue 2/3, React, TypeScript, Element UI/Plus, Pinia/Vuex,
  uni-app, WeChat mini-programs
- **Data:** MySQL, PostgreSQL, Redis, MongoDB
- **Delivery:** Linux, Nginx, Docker, Kubernetes, CI/CD, cloud platforms,
  logging and monitoring — I deploy and troubleshoot what I build
- **Also:** Python (FastAPI / Django / Flask, crawling and automation),
  PHP (ThinkPHP), LLM / knowledge-base / Agent tooling used daily in
  development

## How I work

- Preferred collaboration: long-term part-time, project-based delivery, and
  existing-system maintenance
- Clear scope, acceptance criteria and time boundaries; I communicate
  directly with clients and handle occasional production incidents
- AI-assisted development with human ownership of requirement breakdown,
  architecture, code review, integration, deployment and acceptance
