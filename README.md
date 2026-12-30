# Hi, I'm Ikrame Baskane 👋

**Software Engineer · Java & Spring Boot Backend Developer · Microservices · AI-Assisted Development**

I design and build backend services, secure REST APIs and modular applications. I am especially interested in payment systems, distributed architecture, software quality and practical AI integration.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ikrame%20Baskane-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ikrame-baskane-781629279/)
[![GitHub](https://img.shields.io/badge/GitHub-BSK--202-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/BSK-202)

## Public project portfolio

This page presents my projects, technologies, architecture and implementation scope without publishing their source code here. The payment project is presented as a standalone case study; links to the other public source repositories are included below.

## Featured project: Payment Integration System

**Java 17 · Spring Boot · REST APIs · Microservices · Spring Security · Stripe Checkout**

Practical software engineering training with Hulkhire Tech (weeks 1–8). The system separates merchant request authentication and business validation from payment-provider communication.

```mermaid
flowchart LR
    M[Merchant application] --> V[Payment Validation Service]
    V --> A[Authentication and business validation]
    V -. planned service integration .-> P[Stripe Provider Service]
    P --> S[Stripe Checkout API]
```

### Payment Validation Service

**Purpose:** Validate merchant payment requests and return consistent responses before payment-provider integration.

- Versioned REST API for payment requests.
- HMAC-SHA256 authentication and Spring Security.
- Configurable business-rule validators with centralized error codes and exception handling.
- Database integration, duplicate transaction checks and JPA persistence on a dedicated feature branch.

**Technologies:** Java 17, Spring Boot, Spring Security, HMAC-SHA256, Maven, JUnit, Spring Data JPA and MySQL (database feature branch).

### Stripe Provider Service

**Purpose:** Isolate provider-specific HTTP communication and initiate Stripe Checkout Sessions.

- REST request models and Checkout service orchestration.
- Form-encoded HTTP POST requests with provider authentication.
- Stripe-specific client and reusable HTTP integration layer using Spring RestClient.
- Separation of request preparation and HTTP execution.

**Technologies:** Java 17, Spring Boot, Spring RestClient, Stripe API, Maven, Lombok.

**Screenshot — Stripe Checkout (test environment)**

![Stripe-hosted Checkout page in test mode showing the currency options and payment form](assets/stripe-checkout-test.png)

*The screenshot demonstrates the hosted checkout interface in test mode, not a completed payment or a production transaction.*

**Implementation scope:** The provider's outgoing HTTP request is implemented in the integration branch. End-to-end integration with the validation service, webhook processing and production deployment are not demonstrated. The wider eight-week training scope also covers caching, Redis, inter-service communication, AWS, resilience and service discovery.

## Other projects

### [Bazart](https://github.com/BSK-202/bazart)

A team-built full-stack marketplace for rare and collectible objects, with catalogue, listings, auctions, user interactions and administrative moderation.

**Architecture:** Angular UI → Spring Boot REST API → PostgreSQL. A standalone Flask image-analysis prototype explores AI-generated-image detection.

**Technologies:** Java, Spring Boot, Spring Security, Spring Data JPA, Angular, TypeScript, PostgreSQL, Flask, JUnit.

### [SchoolTracker](https://github.com/BSK-202/schooltracker_BSK)

A school transport management platform combining an administration dashboard, parent/driver mobile interfaces and real-time bus tracking.

**Architecture:** Next.js admin dashboard and React Native mobile app → NestJS backend → PostgreSQL/PostGIS; Socket.IO for live updates.

**Technologies:** NestJS, Next.js, React Native, Expo, TypeScript, PostgreSQL/PostGIS, Socket.IO.

### [Projet Water](https://github.com/BSK-202/Projet_Water)

A mobile application encouraging responsible household water consumption through tracking, invoice analysis, challenges and gamification.

**Architecture:** Flutter mobile app → Flask API → PostgreSQL; Firebase authentication.

**Technologies:** Flutter, Dart, Python, Flask, PostgreSQL, Firebase.

### [SkillBridge](https://github.com/BSK-202/cours-platform)

A five-day full-stack technical-assessment prototype for teachers to manage courses and lessons and for students to consult published content and live sessions.

**Architecture:** Next.js UI and API routes → authentication, business services and role/ownership checks → Prisma/PostgreSQL.

**Technologies:** Next.js, React, TypeScript, Prisma, PostgreSQL, Zod, Vitest. The repository contains 104 unit test cases.

### [Intelligent Complaint Management](https://github.com/BSK-202/Syst-me-de-Gestion-Automatis-e-des-R-clamations-Clients)

A prototype that classifies customer complaints, retrieves similar cases and routes requests to automatic responses or human review.

**Architecture:** incoming message → n8n classification → PostgreSQL/pgvector retrieval → response or human escalation.

**Technologies:** n8n, Gemini, PostgreSQL/pgvector, Notion, Telegram.

### [Hotel Inventory App](https://github.com/BSK-202/hotel-management-system)

An Angular learning prototype for presenting room inventory, availability, filters and parent-child component interactions. Uses local sample data; no reservation backend is implemented.

**Technologies:** Angular, TypeScript, Bootstrap, RxJS, Vitest.

### More projects and experience

- **O-Tech GaugeCore™** — industrial tank monitoring and desktop supervision.
- **AI Interview Coach** — interview preparation and AI-assisted feedback.
- **SearchFast / GeekFact** — local document indexing and full-text search with Java, JavaFX, Apache Lucene and Apache Tika.

## Technical toolkit

| Area | Technologies |
| :--- | :--- |
| **Languages** | Java · Python · TypeScript · JavaScript · C# · C/C++ · Dart |
| **Backend & APIs** | Spring Boot · Spring Security · Spring Data JPA · REST APIs · NestJS · Flask · .NET · Express |
| **Web & mobile** | Angular · React · Next.js · React Native · Flutter |
| **Desktop** | JavaFX · PySide6 |
| **Data** | PostgreSQL · MySQL · SQLite · Firebase |
| **Engineering tools** | Git · GitHub · Maven · Docker · Postman · Jenkins |
| **AI & automation** | n8n · Gemini · Semantic search · pgvector |

## Engineering interests

- Software architecture, Clean Architecture, SOLID and design patterns
- Technical integration, REST APIs and real-time systems
- Testing, maintainability, security and deployment

## Let's connect

Open to internships, work-study and junior software engineering opportunities.

[Connect with me on LinkedIn](https://www.linkedin.com/in/ikrame-baskane-781629279/)
