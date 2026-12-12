# ✈️ FlightMate AI

### AI-Powered Flight Tracking & Travel Assistance Platform

FlightMate AI is a global, AI-powered flight monitoring and travel assistance platform designed to help travellers track flights, monitor delays, receive real-time notifications, and understand their options when flight disruptions occur.

The platform enables users to interact with their personal flight assistant through WhatsApp, Web, Email, and Mobile applications.

Beyond conventional flight tracking, FlightMate AI aims to provide intelligent travel assistance by evaluating airline policies, checking rescheduling eligibility, identifying alternative flights, and guiding users through booking-related decisions.

---

## 🚀 Project Vision

To build a globally accessible, intelligent flight assistant that simplifies air travel by providing proactive flight monitoring, personalized notifications, and AI-powered travel assistance.

The platform will initially target 1,000 users while maintaining an architecture that supports progressive scaling to millions and, ultimately, billions of registered users.

**Core Principle:** Track flights proactively, identify disruptions intelligently, and help travelers make informed decisions.

---

## 🎯 Key Objectives

- Provide real-time flight status monitoring.
- Automatically identify flight delays, cancellations, diversions, and schedule changes.
- Enable conversational flight tracking through WhatsApp.
- Identify flight bookings from uploaded tickets and email confirmations.
- Provide personalized flight notifications.
- Evaluate airline policies and passenger rescheduling eligibility.
- Recommend alternative flights based on user preferences.
- Support multiple users and simultaneous access.
- Build an extensible, scalable, multi-tenant SaaS architecture.
- Leverage open-source technologies wherever practical.

---

## ✨ Key Features

### 1. Flight Management

Users can register and manage multiple flight bookings.

Supported booking identification methods:

- Manual flight number and travel date entry.
- WhatsApp conversational interaction.
- Flight ticket PDF uploads.
- Gmail integration for automatic booking identification.

### 2. Flight Status Monitoring

Automatically monitor registered flights and identify:

- Scheduled departure and arrival.
- Actual departure and arrival.
- Estimated departure and arrival.
- Flight delays.
- Flight cancellations.
- Flight diversions.
- Schedule changes.
- Gate and terminal changes, where available.
- Boarding and landing status, where available.

### 3. WhatsApp AI Assistant

Interact with FlightMate AI using natural language.

Example conversations:

**User:** What time is my flight tomorrow?

**FlightMate AI:** Your flight 6E123 from Bengaluru to Mumbai is scheduled to depart at 10:30 AM tomorrow. The latest available status indicates that it is on time.

**User:** Is there any delay?

**FlightMate AI:** Your flight is currently scheduled on time. I will notify you if there are any significant changes.

**User:** Can I change my travel date?

**FlightMate AI:** I can check your ticket conditions and the applicable airline policies to determine whether you are eligible for rescheduling.

### 4. Intelligent Notification System

Support multiple notification channels:

- WhatsApp notifications.
- Email notifications.
- Mobile push notifications.
- Web application notifications.

Configurable notification preferences:

- Delay threshold.
- Flight cancellation alerts.
- Departure schedule changes.
- Gate and terminal changes.
- Boarding notifications.
- Arrival notifications.

### 5. Rescheduling Eligibility Engine

Evaluate whether a passenger may qualify for:

- Complimentary flight rescheduling.
- Refunds due to qualifying disruptions.
- Alternative flight arrangements.
- Voluntary date changes.
- Reduced or waived change fees.

Eligibility will be determined using:

- Airline policies.
- Ticket fare conditions.
- Booking channel.
- Flight disruption information.
- Applicable policy effective dates.
- User preferences.

AI will explain the eligibility results, while deterministic business rules will handle the actual evaluation.

### 6. Alternative Flight Recommendations

Identify alternative flights based on:

- Preferred travel date.
- Preferred airline.
- Departure and arrival airports.
- Travel class.
- Additional charges.
- Fare difference.
- User preferences.

### 7. Family Flight Management

Allow users to:

- Manage multiple bookings.
- Track family members' flights.
- Receive shared flight notifications.
- Configure individual notification preferences.

### 8. Gmail and Document Integration

Automatically identify booking information from:

- Airline booking confirmations.
- E-ticket PDFs.
- Travel itinerary emails.
- Booking attachments.

Extract relevant information and create flight records after validation.

---

## 🏗️ System Architecture

FlightMate AI will initially follow a **Modular Monolithic Architecture**, with clearly separated business domains.

This approach simplifies initial development while keeping the system ready for future service extraction and horizontal scaling.

### High-Level Architecture

```text
                   USERS
                     |
        +------------+------------+
        |            |            |
     WhatsApp       Web         Mobile
        |            |            |
        +------------+------------+
                     |
                API Gateway
                     |
              Authentication
                     |
             Application Layer
                     |
          +----------+----------+
          |          |          |
       Flight     Booking     User
       Module     Module     Module
          |          |          |
          +----------+----------+
                     |
             Intelligence Layer
                     |
          +----------+----------+
          |          |          |
       Flight     Eligibility   AI
       Engine      Engine      Agent
          |          |          |
          +----------+----------+
                     |
             Notification Engine
                     |
          +----------+----------+
          |          |          |
       WhatsApp    Email       Push
```

### Architectural Principles

- Multi-tenant application design.
- Separation of business logic and external integrations.
- API-first development.
- Horizontal scalability.
- Asynchronous background processing.
- Event-driven flight status updates.
- Secure storage of passenger information.
- Fault-tolerant external API integrations.
- Centralised monitoring and logging.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Backend | Ruby on Rails 8 |
| Database | PostgreSQL |
| Cache | Redis |
| Background Jobs | Sidekiq |
| Frontend | React / Hotwire |
| Mobile Application | React Native |
| AI Integration | OpenAI API |
| Flight Information | FlightAware / Amadeus or equivalent |
| WhatsApp | Meta WhatsApp Business Cloud API |
| Email Integration | Gmail API |
| Document Extraction | KDE Itinerary |
| Object Storage | MinIO |
| Containerisation | Docker |
| Automated Testing | RSpec |
| Browser Testing | Playwright |
| Load Testing | k6 |
| API Documentation | OpenAPI / Swagger |
| Monitoring | Prometheus + Grafana |
| Error Tracking | GlitchTip / Sentry |
| CI/CD | GitHub Actions |

Technology selections may evolve based on performance, licensing, API availability, and operational costs.

---

## 🌐 Open-Source Integrations

The project aims to maximize the use of established open-source solutions.

| Project | Purpose |
|---|---|
| [KDE Itinerary](https://github.com/KDE/itinerary) | Travel document and booking information extraction |
| [Evolution API](https://github.com/EvolutionAPI/evolution-api) | WhatsApp integration evaluation |
| [OpenSky Network API](https://github.com/openskynetwork/opensky-api) | Aircraft tracking data |
| [PostgreSQL](https://github.com/postgres/postgres) | Database |
| [Redis](https://github.com/redis/redis) | Caching |
| [Sidekiq](https://github.com/sidekiq/sidekiq) | Background processing |
| [Prometheus](https://github.com/prometheus/prometheus) | Infrastructure monitoring |
| [Grafana](https://github.com/grafana/grafana) | Monitoring dashboards |
| [Playwright](https://github.com/microsoft/playwright) | Browser automation and testing |
| [k6](https://github.com/grafana/k6) | Performance and load testing |

**Note:** Open-source flight-tracking projects do not necessarily provide commercial flight schedules, delay information, or cancellation data. A suitable flight-data provider will be required for reliable flight-status monitoring.

All third-party integrations must comply with their respective licensing, API terms, and commercial usage conditions.

---

## 📁 Project Structure

Proposed Rails application structure:

```text
flightmate-ai/
│
├── app/
│   ├── controllers/
│   ├── models/
│   ├── services/
│   │   ├── flight_tracking/
│   │   ├── booking_management/
│   │   ├── eligibility/
│   │   ├── notifications/
│   │   ├── integrations/
│   │   └── document_processing/
│   │
│   ├── agents/
│   └── jobs/
│
├── config/
│
├── db/
│   ├── migrate/
│   └── seeds.rb
│
├── spec/
│   ├── models/
│   ├── services/
│   ├── requests/
│   ├── jobs/
│   └── factories/
│
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE_DESIGN.md
│   ├── API_INTEGRATIONS.md
│   └── DEVELOPMENT_ROADMAP.md
│
├── docker/
│
├── .github/
│   └── workflows/
│
├── Dockerfile
├── docker-compose.yml
├── Gemfile
├── Gemfile.lock
└── README.md
```

---

## 🗄️ Initial Database Modules

The following database entities are proposed for the initial implementation.

| Table | Description |
|---|---|
| users | Registered users |
| accounts | Individual and family accounts |
| account_memberships | Account membership and permissions |
| flights | Flight information |
| bookings | Passenger booking information |
| flight_events | Flight disruptions and operational events |
| flight_status_histories | Historical flight status |
| airline_policies | Airline-specific policies |
| eligibility_checks | Rescheduling and refund eligibility results |
| user_preferences | Monitoring and notification settings |
| notifications | Notification history |
| alternative_flights | Alternative flight recommendations |
| integrations | External integration configurations |
| conversations | AI assistant conversations |

The final schema will be documented separately in `docs/DATABASE_DESIGN.md`.

---

## 🔄 Development Roadmap

Development will be divided into incremental milestones.

| Phase | Development Area | Status |
|---|---|---|
| Phase 1 | Product Requirements and Architecture | Planned |
| Phase 2 | Rails Setup and Authentication | Planned |
| Phase 3 | User and Family Management | Planned |
| Phase 4 | Manual Flight Registration | Planned |
| Phase 5 | Flight API Integration | Planned |
| Phase 6 | Automatic Flight Monitoring | Planned |
| Phase 7 | Delay and Cancellation Detection | Planned |
| Phase 8 | WhatsApp Integration | Planned |
| Phase 9 | Notification Engine | Planned |
| Phase 10 | PDF Ticket Processing | Planned |
| Phase 11 | Gmail Integration | Planned |
| Phase 12 | Airline Policy Engine | Planned |
| Phase 13 | Rescheduling Eligibility | Planned |
| Phase 14 | AI Travel Assistant | Planned |
| Phase 15 | Alternative Flight Recommendations | Planned |
| Phase 16 | Performance and Load Testing | Planned |
| Phase 17 | Production Deployment | Planned |

---

## 🧪 Testing Strategy

Automated testing is a key development requirement.

The application will support:

### Unit Testing
- Model validations.
- Service object behaviour.
- Eligibility calculations.
- Policy evaluation.

### Integration Testing
- Flight API integrations.
- WhatsApp webhooks.
- Gmail integration.
- Notification delivery.
- Document extraction.

### Scenario Testing

Simulate different flight scenarios:

- Flight on time.
- Flight delayed by 30 minutes.
- Flight delayed by 2 hours.
- Flight cancelled.
- Flight diverted.
- Departure time changed.
- Gate changed.
- Flight landed.

### Performance Testing

Use k6 to evaluate:

- Concurrent user access.
- API response times.
- Background job processing.
- Flight status update distribution.
- Notification throughput.

Mock external API responses wherever possible to keep automated testing independent of paid API services.

---

## 📈 Scalability Strategy

The application will follow a progressive scalability approach.

| Stage | Objective |
|---|---|
| Initial | Support approximately 1,000 registered users |
| Growth | Scale application servers and background workers independently |
| Expansion | Introduce event streaming and database partitioning where required |
| Global | Introduce regional infrastructure and distributed data processing |
| Long-term | Support billions of registered users through globally distributed architecture |

Key scalability considerations:

1. Horizontal application scaling.
2. Database indexing and query optimisation.
3. Shared flight-status caching.
4. Asynchronous background processing.
5. Event-driven notifications.
6. API rate-limit management.
7. Regional deployment strategies.
8. Fault tolerance and disaster recovery.

A shared flight-monitoring mechanism will ensure that multiple users tracking the same flight do not generate unnecessary duplicate requests to external flight-data providers.

---

## 🔐 Security and Privacy

Security will be considered throughout the development lifecycle.

- Secure authentication and authorisation.
- Multi-tenant data isolation.
- Encrypted sensitive booking information.
- Secure API credential management.
- Webhook signature verification.
- Protection against unauthorised booking access.
- Secure document storage.
- User-controlled Gmail permissions.
- Explicit consent before accessing personal booking information.
- Audit logs for sensitive operations.
- Explicit user confirmation before booking modifications.

The application will follow applicable privacy and data protection requirements in the regions where it operates.

---

## ⚙️ Local Development Setup

Prerequisites:

- Ruby (compatible with the selected Rails version).
- Ruby on Rails.
- PostgreSQL.
- Redis.
- Node.js.
- Docker and Docker Compose.

### 1. Clone the repository

```bash
git clone <repository-url>

cd flightmate-ai
```

### 2. Install dependencies

```bash
bundle install
```

### 3. Configure environment variables

Create a local environment configuration file.

```bash
cp .env.example .env
```

Configure the required credentials:

```env
DATABASE_URL=
REDIS_URL=

OPENAI_API_KEY=

FLIGHT_API_KEY=
FLIGHT_API_PROVIDER=

WHATSAPP_ACCESS_TOKEN=
WHATSAPP_PHONE_NUMBER_ID=
WHATSAPP_VERIFY_TOKEN=

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

SECRET_KEY_BASE=
```

Never commit actual API keys, passwords, tokens, or other secrets to GitHub.

### 4. Start PostgreSQL and Redis

```bash
docker compose up -d postgres redis
```

### 5. Create and migrate the database

```bash
bin/rails db:create

bin/rails db:migrate
```

### 6. Start the application

```bash
bin/dev
```

The application should be accessible through the configured local development URL.

*Note: Setup commands and environment configuration will be updated as the initial Rails application is implemented.*

---

## 🤖 AI Development Guidelines

AI-assisted development using Cursor and GitHub Copilot will be encouraged.

Development guidelines:

- Follow Rails conventions.
- Use service objects for complex business logic.
- Keep controllers thin.
- Maintain clear separation between AI and business rules.
- Use API adapters for external integrations.
- Write automated tests for all critical workflows.
- Document API contracts.
- Avoid unnecessary dependencies.
- Prioritise maintainability and security.

AI-generated code must undergo code review and automated testing before merging.

---

## 🤝 Contribution Guidelines

Contributions are welcome.

Development workflow:

1. Create or select a GitHub issue.
2. Create a feature branch.
3. Implement the functionality.
4. Add appropriate automated tests.
5. Run the test suite.
6. Submit a pull request.
7. Complete code review.
8. Merge after approval.

Suggested branch naming:

```text
feature/flight-registration
feature/whatsapp-integration
feature/flight-monitoring
feature/eligibility-engine
bugfix/duplicate-notifications
```

---

## 📌 Project Status

**Current Stage:** Initial Product Planning

**Development Approach:** Incremental implementation using open-source technologies.

**Initial User Target:** 1,000 users.

**Long-Term Vision:** Global AI-powered travel assistance platform.

---

## 📜 License

The project license will be finalised before public distribution.

Third-party libraries and integrations will retain their respective licensing requirements.

---

## 💡 Future Vision

FlightMate AI aims to evolve beyond flight tracking into a comprehensive AI-powered travel companion.

Potential future capabilities include:

- Connecting flight monitoring.
- Airport disruption alerts.
- Weather-based travel alerts.
- Online check-in reminders.
- Baggage information.
- Visa and travel document reminders.
- Fare monitoring.
- Travel expense management.
- Multi-airline comparisons.
- Personalised travel recommendations.

---

**FlightMate AI – Your Intelligent Travel Companion.** ✈️
