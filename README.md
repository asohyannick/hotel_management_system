# 🏨 Hotel Management System (HMS)

> A modern, secure and AI-assisted **Hotel Management Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Reserve, check in, serve, bill, clean and delight your guests, all in one place. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [🔐 Security & Data Privacy](#-security--data-privacy)
10. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
11. [📚 API Documentation](#-api-documentation)
12. [🧪 Testing](#-testing)
13. [🐳 Docker](#-docker)
14. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
15. [🩹 Troubleshooting](#-troubleshooting)
16. [🗺️ Roadmap](#️-roadmap)
17. [👨‍💻 Author](#-author)
18. [📄 License](#-license)

---

## 📖 Overview

HMS centralises everything a hotel needs to run its operations: room inventory, reservations, front desk, housekeeping, billing, restaurant and services, maintenance, staff and guest experience. It replaces spreadsheets, paper registers and disconnected tools with a single, auditable and secure platform, for a single hotel or a group of properties.

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, manages hotels/properties, roles and settings |
| 🏨 **Hotel Manager** | Oversees operations, rates, staff, reports and revenue |
| 🛎️ **Front Desk Agent** | Handles reservations, check-in / check-out, walk-ins and guest requests |
| 🧹 **Housekeeping Staff** | Sees assigned rooms, updates cleaning status, reports issues |
| 🍽️ **Restaurant / Service Staff** | Posts room charges for food, spa, laundry and other services |
| 💰 **Accountant** *(optional)* | Reviews invoices, payments, refunds and financial reports |
| 🧳 **Guest** | Searches rooms, books online, manages bookings, requests services, leaves reviews |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵
- [ ] Guest registration with email verification, plus forgot / reset password flow (email via Resend) 📧
- [ ] First-login password change for staff accounts
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `HOTEL_MANAGER`, `FRONT_DESK`, `HOUSEKEEPING`, `SERVICE_STAFF`, `ACCOUNTANT`, `GUEST`
- [ ] Method-level security (`@PreAuthorize`) and data-scope rules (staff see **only their hotel**, a guest sees **only their own bookings**)
- [ ] Account lock after repeated failed logins, logout and token revocation
- [ ] Optional 2FA (future)

### 🛏️ 2. Hotels, Rooms & Inventory
- [ ] Multi-property support (hotels / branches) with address, amenities, check-in and check-out times
- [ ] Room types (single, double, suite, family…) with capacity, bed configuration and amenities
- [ ] Individual rooms with floor, number, view and status (`AVAILABLE`, `OCCUPIED`, `CLEANING`, `MAINTENANCE`, `OUT_OF_ORDER`)
- [ ] Photo gallery for hotels and room types (MinIO) 🖼️
- [ ] Real-time room availability by date range and guest count
- [ ] Room blocking for maintenance or events

### 💲 3. Rates & Pricing
- [ ] Base rates per room type and per night
- [ ] Seasonal rates, weekend rates and special-event rates
- [ ] Rate plans (room only, bed & breakfast, half board, full board, non-refundable)
- [ ] Discounts, promo codes and corporate rates
- [ ] Taxes, city taxes and service charges (configurable per country)
- [ ] Cancellation policies per rate plan
- [ ] Multi-currency display

### 📅 4. Reservations & Booking
- [ ] Search and filter available rooms (dates, guests, price, amenities) 🔍
- [ ] Online booking by guests and manual booking by staff (phone, walk-in)
- [ ] **Double-booking prevention** (database-level overlap constraint plus transactional checks)
- [ ] Reservation lifecycle: `PENDING → CONFIRMED → CHECKED_IN → CHECKED_OUT / CANCELLED / NO_SHOW`
- [ ] Modify or cancel a booking with policy-based fees and refunds
- [ ] Booking confirmation by email with a unique reference code ✉️
- [ ] Group bookings and multi-room reservations
- [ ] Waiting list and overbooking rules (configurable)
- [ ] Booking calendar and **tape chart** (room-by-date grid) 🗓️

### 🛎️ 5. Front Desk: Check-in & Check-out
- [ ] Guest check-in with ID verification and document capture (MinIO)
- [ ] Room assignment and upgrade / downgrade
- [ ] Early check-in and late check-out requests
- [ ] Digital registration card and signature ✍️
- [ ] Check-out with final bill, deposit settlement and room release
- [ ] Walk-in handling and room moves during a stay
- [ ] Day-end (night audit) report

### 🧳 6. Guest Management (CRM)
- [ ] Guest profiles: contact details, nationality, ID/passport, preferences, special requests
- [ ] Stay history and spending summary
- [ ] Guest notes, tags and VIP / blacklist flags
- [ ] Companions and additional guests per reservation
- [ ] Merge duplicate guest profiles
- [ ] GDPR-style data export and erasure 🗑️

### 🧹 7. Housekeeping
- [ ] Room status board (`CLEAN`, `DIRTY`, `INSPECTED`, `DO_NOT_DISTURB`)
- [ ] Automatic cleaning tasks after check-out and on stay-over schedules
- [ ] Task assignment to housekeepers with priority and deadline
- [ ] Mobile-friendly status updates
- [ ] Lost & found register
- [ ] Minibar and amenity restocking records
- [ ] Inspection checklist by supervisors ✅

### 🔧 8. Maintenance & Facilities
- [ ] Maintenance requests with priority and photos
- [ ] Assignment to technicians and status tracking
- [ ] Automatic room blocking while a room is under repair
- [ ] Preventive maintenance schedules (lifts, HVAC, pool…)
- [ ] Maintenance cost tracking per room and per asset

### 💳 9. Billing, Invoicing & Payments
- [ ] Guest folio per reservation (room charges, taxes, extras, discounts)
- [ ] Post charges from restaurant, spa, laundry, minibar and other services
- [ ] Split bills and transfer charges between folios
- [ ] Deposits and advance payments
- [ ] Online payments via a payment gateway (e.g. **Stripe**) and cash / card / bank transfer at the desk 💵
- [ ] Refunds and credit notes
- [ ] Automatic **invoice generation (PDF)** stored in MinIO 🧾
- [ ] Idempotent payment handling and payment webhooks
- [ ] Outstanding balance and city-ledger (corporate account) tracking

### 🍽️ 10. Restaurant, Bar & Services
- [ ] Menu management with categories, prices and availability
- [ ] Table or room-service orders with kitchen status
- [ ] Charge to room or pay on the spot
- [ ] Extra services catalogue: spa, laundry, airport transfer, tours, parking
- [ ] Service requests from guests (extra towels, wake-up call, late dinner…) with tracking

### 📦 11. Inventory & Procurement
- [ ] Stock items (linen, toiletries, food, beverages, cleaning supplies)
- [ ] Stock in / out movements with history
- [ ] Low-stock alerts ⏰
- [ ] Suppliers and purchase orders
- [ ] Consumption reports per department

### 👥 12. Staff & Shifts
- [ ] Staff profiles linked to roles and departments (front desk, housekeeping, F&B, maintenance)
- [ ] Shift schedules and rosters
- [ ] Staff clock-in / clock-out
- [ ] Task and workload overview per department
- [ ] Staff performance notes

### 🎉 13. Events, Packages & Loyalty
- [ ] Meeting rooms, banquet halls and event bookings
- [ ] Packages (romantic getaway, family holiday, business stay)
- [ ] Loyalty programme with points, tiers and rewards 🎁
- [ ] Gift vouchers and promo campaigns
- [ ] Birthday and returning-guest offers 🎂

### ⭐ 14. Guest Experience & Reviews
- [ ] Guest self-service portal: view bookings, pre-check-in, request services
- [ ] Digital key / room info (future)
- [ ] Post-stay feedback and star ratings
- [ ] Review moderation and public responses
- [ ] Complaint tracking with resolution status

### 📣 15. Notifications & Communication
- [ ] Transactional emails via **Resend** (booking confirmation, reminder, invoice ready, cancellation, review request)
- [ ] In-app notifications for staff (new booking, room ready, maintenance alert)
- [ ] Pre-arrival and post-stay messages
- [ ] SMS / WhatsApp notifications (future)

### 🤖 16. AI-Powered Features (Spring AI)
- [ ] Guest concierge chatbot: answers questions about the hotel, facilities, policies and local tips 💬
- [ ] Room and hotel description generator ✍️
- [ ] Review sentiment analysis and summaries
- [ ] Suggested replies to guest reviews and emails
- [ ] Dynamic pricing and occupancy forecast suggestions (future)
- [ ] Personalised upsell recommendations (future)

### 📊 17. Reporting & Analytics
- [ ] Occupancy rate, **ADR** (average daily rate) and **RevPAR**
- [ ] Revenue by room type, channel, service and period
- [ ] Arrivals, departures and in-house guest lists
- [ ] Cancellation and no-show analysis
- [ ] Housekeeping and maintenance performance
- [ ] Guest demographics and repeat-guest dashboards
- [ ] Export to CSV / Excel / PDF

### 🛠️ 18. System Administration
- [ ] Manage roles, permissions and system settings
- [ ] Configurable currencies, taxes, check-in/out times and cancellation rules
- [ ] **Audit logs** of every sensitive action (who changed what, and when) 📜
- [ ] Data backup and retention policies
- [ ] Channel manager / OTA integration settings (future)

### 🧱 19. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Privacy**: encryption of sensitive fields, least-privilege access, GDPR-style export/erasure
- [ ] **Performance**: Redis caching, pagination, indexed queries, fast availability search
- [ ] **Reliability**: transactional bookings and payments, no double bookings, idempotent operations
- [ ] **Observability**: structured logging, Actuator health and metrics
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker

### ➕ 20. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 Social login | **Firebase** | Google authentication (optional) |
| 🐘 Database | **PostgreSQL** | Primary datastore |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching & rate-limit counters |
| 🗂️ Storage | **MinIO** (S3-compatible) | Room photos, guest IDs, invoices, documents |
| 💳 Payments | **Stripe** (optional) | Online card payments and refunds |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Concierge assistant & smart features |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Staff dashboard and guest portal |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌─────────────────────────┐
                    │      Angular 22 SPA     │
                    │ (Staff Dashboard / Guest)│
                    └────────────┬────────────┘
                                 │ HTTPS + JWT
                    ┌────────────▼────────────┐
                    │  Spring Boot 4.2 API    │
                    │ Controller → Service →  │
                    │ Repository  (+ DTO/Mapper)
                    └───┬─────┬─────┬─────┬───┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │   MinIO    │   │ External APIs  │
 │  + Flyway  │  │   (cache)   │ │  (files)   │   │ Resend·Firebase│
 └────────────┘  └─────────────┘ └────────────┘   │ Stripe·AI LLM  │
                                                  └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

---

## 📂 Project Structure

```
hotel-management-system/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohComplex/hms/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, MinIO, OpenAPI, Stripe, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, room/reservation status, etc.)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, date, file, pricing & tax calculators…)
│   │   │   └── 📄 HmsApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email & invoice templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-local.yaml     # Developer machine
│   │       ├── 📄 application-dev.yaml       # Shared dev server
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `hms-ui/`) and talks to this API over REST.
> 📌 Adjust the base package (`com.asohComplex.hms`) and application class name to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd hotel-management-system

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO)
docker compose up -d postgres redis minio

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "local" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| MinIO Console | http://localhost:9001 |

### 🅰️ Run the Frontend

```bash
cd hms-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → your Spring Boot application**
2. Set **Active profiles** to `local`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `local` | Your laptop with Docker services |
| `dev` | Shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `local`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=hms
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=hms-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key for sensitive data (ID/passport numbers, card references)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 💳 Stripe (optional)
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (optional, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_rooms_and_reservations.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below also shows how PostgreSQL can **prevent double bookings** at the database level with an exclusion constraint:

```sql
-- V1__create_rooms_and_reservations.sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE rooms (
    id           BIGSERIAL PRIMARY KEY,
    hotel_id     BIGINT       NOT NULL,
    room_type_id BIGINT       NOT NULL,
    room_number  VARCHAR(20)  NOT NULL,
    floor        INT,
    status       VARCHAR(30)  NOT NULL DEFAULT 'AVAILABLE',
    created_at   TIMESTAMP    NOT NULL DEFAULT NOW(),
    UNIQUE (hotel_id, room_number)
);

CREATE TABLE reservations (
    id             BIGSERIAL PRIMARY KEY,
    reference      VARCHAR(20)   NOT NULL UNIQUE,
    guest_id       BIGINT        NOT NULL,
    room_id        BIGINT        NOT NULL REFERENCES rooms(id),
    check_in_date  DATE          NOT NULL,
    check_out_date DATE          NOT NULL,
    status         VARCHAR(30)   NOT NULL DEFAULT 'PENDING',
    total_amount   NUMERIC(12,2) NOT NULL,
    created_at     TIMESTAMP     NOT NULL DEFAULT NOW(),
    CHECK (check_out_date > check_in_date),
    -- a room cannot have two active reservations with overlapping dates
    EXCLUDE USING gist (
        room_id WITH =,
        daterange(check_in_date, check_out_date, '[)') WITH &&
    ) WHERE (status NOT IN ('CANCELLED', 'NO_SHOW'))
);
```

---

## 🔐 Security & Data Privacy

Guest data and payment information are highly sensitive. 🛡️ Treat them accordingly.

- 🔑 **JWT**: short-lived access token + refresh token; stateless sessions
- 🛡️ **RBAC + data scoping**: roles enforced with `@PreAuthorize`, plus ownership/hotel checks in services
- 🔒 **Encryption**: ID/passport numbers and other sensitive identifiers encrypted at rest (field-level)
- 💳 **Card data**: never store raw card numbers or CVV; use the payment gateway's tokens and stay out of PCI scope
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins
- ✅ Bean Validation on every request DTO
- 📜 **Audit trail** for every create/update/delete on reservations, folios, payments and guest data
- 🚫 Never log tokens, passwords, card references or personal identifiers
- 🧯 Rate limiting on login, password-reset and public booking endpoints (Redis counters)
- 🪝 Verify payment webhook signatures and process them idempotently
- 🗑️ Support data export and erasure requests in line with privacy regulations
- 🔗 Private documents (guest IDs, invoices) are served via **short-lived pre-signed URLs**

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ⚠️ **Never send passport/ID numbers, payment details or other sensitive guest data to an external model** unless it is anonymised and approved
- AI suggestions (review replies, descriptions, pricing hints) are **assistive only**: a human always makes the final decision
- The concierge chatbot answers only from approved hotel information and hands over to staff when unsure
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block bookings, check-in or billing

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=ReservationServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldRejectReservation_whenRoomIsAlreadyBooked()`
- 📐 Follow **Arrange → Act → Assert**
- 🧮 Test pricing, tax and cancellation-fee calculations with many edge cases (same-day stays, seasonal boundaries, leap years, partial refunds)
- 🔁 Test concurrent booking attempts for the same room and dates
- 🚫 No real network calls (Resend, Firebase, Stripe and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: hms
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

volumes:
  pgdata:
  miniodata:
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t hms-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Stripe test key, Firebase service account, AI key…)
- [ ] ▶️ Run the app with the `local` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and this guide
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/HMS-21-room-availability` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(reservation): add overlap check when booking a room
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(billing): cover tax and cancellation-fee calculation
refactor(room): extract availability search query
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals**, resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on service methods that modify data
- 🧮 Use `BigDecimal` for prices, taxes and payments, never `double`
- 🌍 Store timestamps in UTC; stay dates (check-in, check-out) as `LocalDate`, and convert using the **hotel's time zone**
- 🔎 Check **who is asking** in every service method that returns guest or hotel data (data scoping)
- 🛏️ Treat reservation and payment state changes as explicit transitions; reject invalid ones (e.g. `CHECKED_OUT → CONFIRMED`)
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/rooms`, `/api/v1/reservations/{id}`
- Correct HTTP verbs and status codes (`201` on create, `204` on delete, `404`, `409` for booking conflicts, `422`)
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-08T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Room 204 is not available from 2026-12-20 to 2026-12-24",
  "path": "/api/v1/reservations"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (room types, rate plans, amenities, hotel details, service catalogue)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- Never cache live availability for long: keep TTLs very short or evict on every booking change
- Never cache guest or payment data without a user-scoped key

### 🗂️ File Upload Rules (MinIO)

- Validate content type and size before upload
- Store files under structured keys: `guests/{guestId}/ids/{uuid}.jpg`, `hotels/{hotelId}/rooms/{roomTypeId}/{uuid}.webp`
- Save only the object key in the database
- Serve private documents (IDs, invoices) through **pre-signed URLs** with short expiry; room photos may use public or longer-lived URLs

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules (roles and data scope) reviewed for new endpoints
- [ ] Booking and payment flows checked for concurrency and idempotency
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs
- 🔐 Report security issues **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=local` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| `type "daterange" / gist operator class` error in migration | Enable the extension first: `CREATE EXTENSION IF NOT EXISTS btree_gist;` |
| `409 Conflict` when creating a reservation | The room is already booked for those dates; pick another room or date range |
| Stripe webhook returns 400 | Check `STRIPE_WEBHOOK_SECRET` and that the raw request body is used for signature verification |
| Port 5432/6379/9000 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, global error handling, audit logs
- [ ] 🛏️ Hotels, rooms, room types and rates
- [ ] 📅 Reservations, availability search and 🛎️ front desk (check-in / check-out)
- [ ] 💳 Billing, invoices and online payments
- [ ] 🧹 Housekeeping and 🔧 maintenance
- [ ] 🍽️ Restaurant, services and 📦 inventory
- [ ] 🧳 Guest portal, loyalty and ⭐ reviews
- [ ] 🤖 AI concierge and smart suggestions
- [ ] 📊 Analytics & reporting (occupancy, ADR, RevPAR)
- [ ] 🔌 Channel manager / OTA integrations
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy coding! 🚀</p>