# FlightMate AI --- Technical Architecture

**Document status:** Draft v1.0\
**Architecture style:** Modular monolith initially; event-driven
boundaries; services extracted only when justified.

------------------------------------------------------------------------

## 1. Architecture goals

1.  Deliver a reliable multi-tenant SaaS product for the first 1,000
    users.
2.  Preserve clear domain boundaries so modules can scale or be
    extracted later.
3.  Avoid tying business logic to one flight, AI, messaging or email
    provider.
4.  Keep critical flight and eligibility decisions deterministic and
    auditable.
5.  Support multiple interaction channels through one application API.
6.  Minimise flight-data API cost by tracking unique flight instances
    once.
7.  Make local development and automated testing possible without paid
    API calls.
8.  Treat global-scale capacity as an engineering evolution, not an
    untested claim.

## 2. Recommended architecture decisions

### 2.1 Start with a modular Rails application

Use a currently supported Rails 8.x release, selecting the exact minor
version after checking Ruby, gems, deployment platform and security
support. Rails 8.1 is documented in the official guides; do not pin to
an old minor release simply because an early draft mentioned Rails 8.0.

A modular monolith is recommended over microservices for the initial
team and traffic: - One deployable Rails application. - Explicit
domain/service boundaries. - Background workers can scale
independently. - External integrations behind adapters. - A shared
relational database initially. - Domain events/outbox for reliable
asynchronous work.

### 2.2 Keep channels thin

WhatsApp, web, email and mobile are adapters. They should
authenticate/identify the sender, validate the request, translate it
into an application command, and render the response. They must not
contain separate flight business logic.

### 2.3 Separate flight instances from user subscriptions

A flight instance represents one real scheduled operation on a
particular date. Multiple users/accounts can subscribe to the same
instance.

``` text
Flight provider
      |
Flight provider adapter
      |
Normalisation + identity resolution
      |
Flight instance (one shared record)
      |
Flight observations / events
      |
Subscriptions (many users/accounts)
      |
Notification preferences + delivery
```

This is the most important cost and scaling optimisation. Do not poll
the provider once per user.

### 2.4 AI is an orchestrator, not the source of truth

AI may: - Interpret natural-language questions. - Choose among approved
tools. - Ask clarification questions. - Summarise verified results. -
Explain a deterministic eligibility result.

AI must not: - Invent a flight status. - Decide ticket eligibility
without the policy engine. - Calculate fees from unsupported
assumptions. - silently change a booking. - bypass user/account
authorisation.

------------------------------------------------------------------------

## 3. Logical component architecture

``` text
Web / Mobile / WhatsApp / Email
              |
       Channel Adapters
              |
     Authentication & Identity
              |
       Application API Layer
              |
   +----------+-----------+----------------+
   |          |           |                |
Accounts   Trips &      Conversations   Integrations
& Access   Bookings       / AI Tools       Registry
   |          |           |                |
   +----------+-----------+----------------+
              |
        Domain Services
              |
   +----------+-------------+-------------------+
   |                        |                   |
Flight Intelligence   Policy & Eligibility   Notification
   |                        |                   |
   +------------------------+-------------------+
                            |
                 Domain Events / Outbox
                            |
                  Background Job Queues
                            |
     +----------------------+----------------------+
     |                      |                      |
Flight Provider       Messaging Providers      Email/Gmail
Adapters              WhatsApp/Push            Adapters
     |
Licensed aviation data providers
```

## 4. Suggested domain modules

  -----------------------------------------------------------------------
  Module                              Responsibilities
  ----------------------------------- -----------------------------------
  Identity & Accounts                 Users, accounts, memberships,
                                      authentication and authorisation

  Trips & Bookings                    Trips, segments, booking records,
                                      passenger references

  Flight Intelligence                 Flight resolution, provider status,
                                      observations, normalisation

  Monitoring                          Polling schedules, subscriptions,
                                      freshness and reconciliation

  Conversations                       Channel-independent messages,
                                      context and tool orchestration

  Document Ingestion                  PDF upload, malware checks, parsing
                                      and field confidence

  Email Integration                   Gmail OAuth, message discovery,
                                      attachment processing

  Policy & Eligibility                Versioned rules, fare conditions,
                                      disruption evaluation

  Notifications                       Preferences, templates, routing,
                                      retries and delivery status

  Administration                      Provider configuration, usage,
                                      audits and support tools
  -----------------------------------------------------------------------

Avoid creating a Rails engine for every module at the beginning. Use
namespaces and clear interfaces first; extract engines only if
independent development or packaging becomes valuable.

------------------------------------------------------------------------

## 5. External provider adapter design

### 5.1 Flight data

Create a provider interface with operations such as: -
`search_flights(criteria)` -
`fetch_flight_status(provider_flight_id or resolved identity)` -
`subscribe_to_alerts(flight_instance)` where supported -
`cancel_alert(subscription)` where supported - `health_check`

Normalise results into an internal schema. Store the provider name,
provider identifier, observation timestamp, received timestamp, raw
response reference where permitted, and normalised payload.

Evaluate at least: - FlightAware AeroAPI. - Cirium Sky APIs/Stream. -
Amadeus flight schedule/status capabilities. - Other providers only
after checking actual endpoint availability, coverage, latency,
commercial use rights, storage rights and total cost.

Do not assume that a provider's free/personal tier permits a commercial
SaaS product or redistribution of derived data. FlightAware explicitly
distinguishes personal, standard and premium usage rights and pricing.
Obtain written confirmation for the intended product.

### 5.2 Push versus polling

Preferred order: 1. Provider push stream/webhook if commercially
available. 2. Provider alert subscription. 3. Adaptive polling as
fallback.

Polling policy should depend on: - Time remaining until departure. -
Current status. - Provider limits and pricing. - Whether a flight is
actively subscribed to. - Last successful update. - Provider freshness
guarantees.

Do not poll all flights at a fixed high frequency. Use backoff for
future flights, increased frequency near departure, and stop or reduce
polling after landing/cancellation according to provider semantics.

### 5.3 Flight identity

Flight number plus date alone may be ambiguous because of: -
Codeshares. - Operating versus marketing carrier. - Multiple legs. -
Schedule changes. - Airport changes. - Operational suffixes. -
Time-zone/date boundaries.

Store both marketing and operating carrier where available, provider
flight ID, departure/arrival airport codes, scheduled departure
date/time, and provider identity. Require user confirmation for
ambiguous matches.

### 5.4 Data freshness and conflict handling

Every observation should include: - `source_provider` -
`provider_observed_at` - `received_at` - `effective_at` if available -
`normalised_status` - `raw_status` - `payload_version` -
`confidence/freshness` where meaningful

Reject older updates from overwriting newer state. Preserve conflicting
observations for reconciliation. A missing position or missing update is
not proof of cancellation.

------------------------------------------------------------------------

## 6. Monitoring and event processing

### 6.1 Recommended flow

1.  User subscribes to a resolved flight instance.
2.  Monitoring scheduler determines whether provider push or polling is
    needed.
3.  Provider update is received.
4.  Webhook signature is validated or polling job is executed.
5.  Raw response is persisted or safely referenced.
6.  Adapter normalises the observation.
7.  Flight projection is updated using ordering/version checks.
8.  A domain event is written to an outbox in the same database
    transaction.
9.  Event dispatcher publishes/enqueues work.
10. Notification rules find active subscriptions and preferences.
11. Delivery jobs are queued per channel.
12. Delivery result is recorded.

### 6.2 Idempotency

Use provider event IDs where available. Otherwise compute a stable
deduplication key from provider, flight instance, event type, event time
and material fields.

Webhook processing must be idempotent. Notification delivery should have
a unique key so retries do not create duplicate user-visible messages.

### 6.3 Outbox pattern

Write domain changes and outbox events in the same database transaction.
A dispatcher later publishes the event to background jobs or a broker.
This prevents the database update succeeding while event publication
silently fails.

For the MVP, PostgreSQL outbox + Sidekiq is sufficient. Introduce a
broker such as Kafka or Redpanda only when throughput, replay, fan-out
or independent consumer needs justify the operational cost.

------------------------------------------------------------------------

## 7. AI and conversation architecture

### 7.1 Tool-based agent

Expose narrow, authorised tools: - `list_upcoming_trips` -
`find_flight_instance` - `get_flight_status` -
`get_flight_status_history` - `get_booking_summary` -
`get_policy_summary` - `check_change_eligibility` -
`search_alternative_flights` - `update_notification_preferences`

Every tool must independently check account permissions. Do not rely on
the LLM prompt to enforce access control.

### 7.2 Conversation context

Store channel-neutral conversation records with: - User/account
context. - Channel and external conversation identifier. - Message
timestamps. - Relevant selected trip/flight reference. - Minimal
summary/context required for continuity.

Avoid storing entire conversations indefinitely. Provide retention
controls and redact sensitive booking data from logs.

### 7.3 AI provider abstraction

Use a provider interface for model calls. Keep prompts, tool schemas,
model selection and safety rules versioned. Make it possible to use a
different hosted model or self-hosted model later.

Do not assume an open-source model is automatically cheaper or easier.
Self-hosting introduces GPU capacity, inference latency, model updates,
safety evaluation and operations costs. Start with a hosted model
abstraction and evaluate local models for specific tasks such as
extraction/classification when accuracy and economics justify it.

### 7.4 Deterministic eligibility

The policy engine returns structured data: - Outcome: eligible /
not_eligible / conditional / unknown. - Rules evaluated. - Evidence
present/missing. - Policy version and source. - Effective dates. - Fare
rule reference. - Calculation details and assumptions.

The LLM receives this result and explains it. It cannot change the
outcome.

------------------------------------------------------------------------

## 8. Document and Gmail ingestion

### 8.1 PDF processing

Recommended pipeline: 1. Upload to private object storage. 2. Validate
file type using content inspection, not filename only. 3. Enforce file
size and page limits. 4. Malware scan. 5. Extract text and embedded
structured data. 6. Run parsers such as KDE Itinerary/Kitinerary where
format support fits. 7. Apply fallback OCR only when needed. 8.
Normalise fields and assign confidence. 9. Ask user to confirm uncertain
fields. 10. Delete or retain the original according to policy.

KDE Itinerary is an application and its Kitinerary extractor engine is a
more direct component to evaluate for server-side integration. Validate
library language/runtime compatibility, build/deployment complexity,
supported document formats and licence obligations before adoption. Do
not assume the entire desktop application is a drop-in Rails library.

### 8.2 Gmail

Use Google OAuth and the Gmail API. Request the minimum scopes needed.
Gmail read-only scopes are classified as restricted; a public
application may require Google verification and, depending on data
handling, a security assessment. This can materially affect launch
timing.

Prefer Gmail push notifications via `users.watch` and Google Pub/Sub
over frequent mailbox polling. Watches expire and must be renewed.
Implement periodic reconciliation in case a notification is missed.

Do not request broad mailbox access without clear consent. Use targeted
searches/labels where possible, minimise stored email content and
attachments, encrypt refresh tokens, and provide disconnect/deletion
controls.

------------------------------------------------------------------------

## 9. WhatsApp architecture and constraints

Use the official Meta WhatsApp Business Platform Cloud API for
production. Avoid unofficial WhatsApp Web automation libraries for a
commercial SaaS foundation.

Inbound flow: 1. Receive webhook. 2. Verify webhook challenge/signature
according to Meta's current requirements. 3. Persist/deduplicate inbound
event. 4. Resolve verified phone number. 5. Authorise account access. 6.
Process asynchronously. 7. Send response via messaging adapter. 8.
Record provider message ID and delivery status.

Important product constraints: - WhatsApp business onboarding, number
ownership and platform policies apply. - Business-initiated messages
outside the customer-service window generally require approved
templates. - Template approval, category and per-message pricing affect
operating cost. - The product must support opt-in, opt-out and message
preference controls. - A single platform-owned number is simpler
initially; a multi-tenant embedded-signup/customer-owned number model
adds onboarding and support complexity.

Treat WhatsApp as a channel adapter, not the identity database. A phone
number must be verified and linked to a FlightMate account.

------------------------------------------------------------------------

## 10. Data architecture

### 10.1 Initial infrastructure

Recommended initial deployment: - Rails web/API processes. - Sidekiq
worker processes. - PostgreSQL managed database. - Redis managed
cache/queue backend. - Private S3-compatible object storage (MinIO for
local development; managed object storage for production). - Reverse
proxy/load balancer. - Centralised logs, metrics and error tracking.

Use separate web and worker process types from the start. They can run
on the same small infrastructure initially but should be independently
scalable.

### 10.2 Multi-tenancy

Use shared database/shared schema with `account_id` on tenant-owned rows
for the first release.

Controls: - All tenant queries are scoped through an authorised account
context. - Add composite indexes including `account_id` for common
lookups. - Add tests that attempt cross-tenant reads and writes. -
Consider PostgreSQL Row-Level Security as defence in depth after
validating connection-pool/session handling. - Never treat a
client-supplied account ID as authorisation. - Global reference data
(airports, airlines, provider mappings) may be shared.

Do not introduce schema-per-tenant or database-per-tenant at 1,000 users
unless a regulatory or isolation requirement demands it.

### 10.3 Shared flight data

Flight instances and provider observations are shared platform data.
User-specific booking references, passenger data, preferences and
subscriptions remain tenant-protected.

A subscription links an account/user to a shared flight instance.
Notification fan-out is based on active subscriptions and permissions.

### 10.4 Time and geography

Store instants in UTC. Also store the IANA time-zone identifiers for
departure and arrival airports. Preserve local scheduled dates because
airline schedules are published in local airport time. Do not rely on a
fixed UTC offset.

------------------------------------------------------------------------

## 11. Scalability evolution

### Stage 1 --- Initial users

-   Modular Rails monolith.
-   PostgreSQL and Redis.
-   Sidekiq workers.
-   Shared flight-instance polling.
-   Outbox pattern.
-   Basic metrics and load testing.

### Stage 2 --- Growth

-   Independently scale web and workers.
-   Add read replicas if measured read pressure requires them.
-   Partition high-volume event/history tables if justified.
-   Introduce dedicated notification queues and provider-specific
    concurrency limits.
-   Add a durable event broker only when needed.

### Stage 3 --- Large multi-region platform

-   Extract high-volume domains only where independent scaling or team
    ownership requires it.
-   Regional API deployments and data placement.
-   Global routing and regional failover.
-   Event streaming and replay.
-   Database sharding/partitioning based on measured tenant and query
    patterns.
-   Formal SLOs, disaster recovery and capacity planning.

"Billions of users" is a long-term ambition, not a capacity guarantee.
Billions of registered accounts, millions of daily active users and
billions of concurrent users require very different architectures and
costs. Validate each stage with workload models and load tests.

------------------------------------------------------------------------

## 12. Reliability and fault tolerance

-   Timeouts on every external request.
-   Retries only for retryable errors, with exponential backoff and
    jitter.
-   Circuit breakers or provider health gates for sustained failures.
-   Per-provider rate limits and concurrency caps.
-   Dead-letter queues and replay tooling.
-   Idempotency keys for webhooks and user actions.
-   Reconciliation jobs for missed provider/Gmail events.
-   Graceful degradation when AI is unavailable: show verified flight
    status without AI explanation.
-   Graceful degradation when flight data is unavailable: show last
    update and stale/unknown state.
-   Backups and tested restore procedures.

------------------------------------------------------------------------

## 13. Security architecture

-   TLS everywhere.
-   Secure password/OTP authentication and session management.
-   Role-based account authorisation.
-   Encrypt PNRs, OAuth tokens and sensitive identifiers where
    appropriate.
-   Keep secrets in a secrets manager or deployment secret store.
-   Redact PII and tokens from logs/traces.
-   Validate webhook signatures and replay windows.
-   Apply upload limits, malware scanning and private object storage.
-   Use least-privilege Google OAuth scopes.
-   Audit privileged access and booking-related actions.
-   Define incident response and data deletion procedures.
-   Conduct threat modelling before public launch.

------------------------------------------------------------------------

## 14. Observability

Metrics: - Flight provider latency, error rate and quota usage. - Flight
observation age/freshness. - Number of active monitored flight
instances. - Polling jobs due/late/failed. - Queue depth and oldest job
age. - Event-to-notification latency. - Notification delivery success by
channel. - Gmail watch renewal failures. - Document extraction
confidence/error rate. - AI tool-call failure rate and cost. -
Tenant-scoped request volume and errors.

Use structured logs and correlation IDs across webhook, job, provider
request, domain event and notification delivery.

------------------------------------------------------------------------

## 15. Testing architecture

### Test layers

-   Unit tests: models, normalisers, policy rules, services.
-   Contract tests: provider adapter request/response fixtures.
-   Request tests: API endpoints and authorisation.
-   Integration tests: webhook ingestion and notification delivery.
-   System tests: end-to-end user workflows.
-   Load tests: API concurrency, monitoring fan-out and queues.
-   Security tests: tenant isolation, webhook spoofing, IDOR, upload
    validation and token leakage.

### Local development

Provide deterministic fake providers: - `FakeFlightProvider` -
`FakeWhatsAppProvider` - `FakeEmailProvider` - `FakeGmailProvider` -
`FakeAIProvider`

Use recorded, sanitised fixtures. Tests must not depend on live airline
APIs or send real messages by default.

### Tools to evaluate

-   RSpec and WebMock/VCR for Rails tests.
-   Playwright for browser tests.
-   k6 for load tests.
-   RuboCop and Brakeman for code quality/security.
-   Prometheus and Grafana for metrics.
-   GlitchTip or Sentry for error tracking (check licensing/hosting
    terms).

------------------------------------------------------------------------

## 16. Key architecture risks and mitigations

  -----------------------------------------------------------------------
  Risk                    Impact                  Mitigation
  ----------------------- ----------------------- -----------------------
  Flight data licence     Critical                Obtain commercial
  does not permit SaaS                            rights before launch
  redistribution                                  

  Provider lacks          High                    Run coverage tests for
  route/airline coverage                          target airlines/regions

  Excessive polling costs High                    Shared flight
                                                  instances, push feeds,
                                                  adaptive polling

  Flight identity         High                    Provider IDs,
  ambiguity                                       carrier/route/date
                                                  resolution, user
                                                  confirmation

  Gmail restricted-scope  High                    Start verification work
  review                                          early; provide
                                                  manual/PDF alternative

  WhatsApp template and   Medium/High             Official Cloud API,
  pricing rules                                   template lifecycle and
                                                  channel fallback

  Airline policies change High                    Versioned rules, source
  frequently                                      verification and policy
                                                  expiry

  AI hallucinates         Critical                Deterministic policy
  eligibility                                     engine and constrained
                                                  tools

  Tenant data leakage     Critical                Account scoping, RLS
                                                  consideration and
                                                  adversarial tests

  Open-source parser      Medium                  Prototype Kitinerary
  incompatibility                                 engine before
                                                  committing

  Global-scale premature  Medium                  Modular monolith and
  complexity                                      measured evolution
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 17. Reference documentation

-   [Ruby on Rails Guides](https://guides.rubyonrails.org/)
-   [Rails API-only
    applications](https://guides.rubyonrails.org/api_app.html)
-   [PostgreSQL documentation](https://www.postgresql.org/docs/)
-   [Sidekiq documentation](https://sidekiq.org/)
-   [Redis documentation](https://redis.io/docs/)
-   [Meta WhatsApp Business
    Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/overview/)
-   [Gmail API](https://developers.google.com/workspace/gmail/api)
-   [Gmail push
    notifications](https://developers.google.com/workspace/gmail/api/guides/push)
-   [FlightAware
    AeroAPI](https://www.flightaware.com/commercial/aeroapi/)
-   [Cirium aviation APIs](https://www.cirium.com/data/aviation-api/)
-   [KDE Itinerary](https://github.com/KDE/itinerary)
-   [k6](https://grafana.com/docs/k6/latest/)
-   [Playwright](https://playwright.dev/)
