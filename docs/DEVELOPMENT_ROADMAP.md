# FlightMate AI --- Development Roadmap

**Document status:** Draft v1.0\
**Approach:** Milestone-based, test-first, open-source-first\
**Scope:** Build the product incrementally; this document does not
create the application.

------------------------------------------------------------------------

## 1. Delivery principles

-   Build a working vertical slice before expanding feature breadth.
-   Do not build microservices for the initial 1,000-user target.
-   Use provider adapters and deterministic fake providers from day one.
-   Make tenant isolation and security part of the first implementation.
-   Validate flight-data licensing and coverage before depending on a
    provider.
-   Treat Gmail and WhatsApp onboarding as external project
    dependencies.
-   Keep AI optional for core flight status and policy calculations.
-   Make every milestone demonstrable and testable.

## 2. Milestones

### M0 --- Product and technical discovery

**Goal:** Remove major unknowns before implementation.

Tasks: - Confirm first launch countries and target airlines. - Compare
flight providers on coverage, status freshness, schedule data, webhooks,
rate limits, price and commercial rights. - Confirm whether provider
permits storing and redistributing status/derived data. - Decide
WhatsApp model: one platform-owned number for MVP or customer-owned
numbers later. - Review Gmail OAuth scope and verification
requirements. - Prototype PDF parsing with Kitinerary and sample
tickets. - Confirm individual/family account and sharing rules. - Define
data retention, privacy notice and consent model. - Create provider cost
model per monitored flight instance.

**Exit criteria** - Written provider evaluation. - Confirmed licensing
path for commercial use. - Documented integration risks. - MVP scope and
launch geography agreed.

### M1 --- Repository and development foundation

**Goal:** Establish a maintainable, reproducible Rails project.

Tasks: - Create Git repository and branch protection. - Select supported
Ruby and Rails 8.x versions. - Configure PostgreSQL and Redis. -
Configure background job processing. - Add Docker-based local
development. - Add environment variable example and secret handling. -
Configure RSpec, RuboCop and Brakeman. - Add GitHub Actions CI. - Add
structured logging and error reporting. - Add README and technical
documents.

**Exit criteria** - A developer can run the project locally from
documented steps. - CI runs lint, security checks and tests. - No
secrets are committed. - Health endpoint and basic observability are
present.

### M2 --- Identity, accounts and tenant isolation

**Goal:** Establish safe multi-user foundations.

Tasks: - User registration and authentication. - Individual and family
account creation. - Account memberships and roles. - Verified
email/phone identity. - Account-scoped authorisation layer. - Audit
events for sensitive access. - Tenant isolation tests, including
cross-account access attempts. - Account preferences and
locale/time-zone settings.

**Exit criteria** - Users can belong to permitted accounts. - Every
tenant-owned endpoint is account-scoped. - Cross-tenant tests fail
safely. - Sensitive actions are auditable.

### M3 --- Flight registration and flight provider abstraction

**Goal:** Resolve and save a real flight instance.

Tasks: - Define canonical flight instance schema. - Define provider
adapter interface. - Implement fake provider with fixtures. - Implement
one selected real provider adapter. - Search by airline/flight
number/date and optional route. - Handle codeshares and ambiguous
results. - Confirm flight selection with user. - Create flight
subscriptions. - Add provider timeout, retry and rate-limit handling.

**Exit criteria** - Manual flight registration works. - Ambiguous flight
selection is handled safely. - Provider adapter contract tests pass. -
No provider-specific response leaks into domain models/controllers.

### M4 --- Flight monitoring and event history

**Goal:** Detect and persist meaningful flight changes.

Tasks: - Store flight observations. - Normalise provider status
values. - Implement flight identity matching. - Build monitoring
scheduler. - Implement adaptive polling or provider alerts. - Add
observation ordering/version checks. - Create flight events. - Add
transactional outbox. - Deduplicate shared flight monitoring. - Add
reconciliation and stale-data handling.

**Exit criteria** - Multiple subscribers share one monitored flight
instance. - Status history is preserved. - Out-of-order events do not
overwrite newer status. - Repeated observations do not create duplicate
domain events. - Provider outage does not create false cancellation
events.

### M5 --- Web dashboard and notification preferences

**Goal:** Give users a usable flight tracking experience.

Tasks: - Upcoming flights dashboard. - Flight detail and history. -
Last-updated/source indicators. - Notification preferences. - Delay
thresholds and event selection. - Notification records and delivery
abstraction. - Fake email/WhatsApp/push providers for tests. - Email
integration for basic notifications. - Web notifications.

**Exit criteria** - User can view, pause and archive flights. -
Preference changes are enforced. - Notification deduplication works. -
Failed delivery can be retried without duplicate messages.

### M6 --- WhatsApp conversational channel

**Goal:** Enable flight lookup through WhatsApp.

Tasks: - Create Meta Business/WhatsApp Cloud API setup. - Configure
webhook endpoint and verification. - Verify inbound webhook
authenticity. - Link verified phone numbers to user accounts. - Build
channel adapter and message deduplication. - Implement intents: upcoming
flight, flight time, status, delay, cancellation, monitor flight. - Ask
clarifying questions for multiple matches. - Add template management and
opt-in/out. - Add delivery receipts and provider error handling. - Test
customer-service-window and template rules.

**Exit criteria** - "What time is my flight tomorrow?" works for one
matching booking. - Ambiguous matches trigger clarification. - Unlinked
phone numbers cannot access private trips. - Inbound duplicate webhook
does not duplicate work. - Production outbound notifications use
compliant templates when required.

### M7 --- PDF ticket ingestion

**Goal:** Convert user-uploaded itinerary documents into confirmed
bookings.

Tasks: - Private object storage. - Upload size/type validation. -
Malware scanning. - Prototype Kitinerary/Kitinerary extractor
integration. - Add OCR fallback if needed. - Normalise extraction
output. - Confidence scoring and review UI. - Booking/flight matching
and deduplication. - Retention and deletion controls.

**Exit criteria** - Supported sample documents produce structured
candidates. - Low-confidence data requires user confirmation. -
Malicious/invalid uploads are rejected. - Parser failure does not create
incorrect bookings.

### M8 --- Gmail booking discovery

**Goal:** Import flight bookings from Gmail with user consent.

Tasks: - Google Cloud OAuth consent configuration. - Least-privilege
scope review. - Google verification/security assessment planning. -
OAuth token encryption and revocation. - Gmail search and message
parsing. - Attachment processing through document pipeline. - Gmail
`users.watch` + Pub/Sub integration if selected. - Watch renewal and
reconciliation jobs. - Message deduplication. - Disconnect and deletion
workflows.

**Exit criteria** - User explicitly consents and can revoke access. -
Only relevant booking messages are processed. - Missed push events are
recovered by reconciliation. - Tokens and message content are not leaked
in logs. - Public launch requirements from Google are satisfied.

### M9 --- Airline policy and eligibility engine

**Goal:** Provide explainable rescheduling/refund guidance.

Tasks: - Define policy schema and versioning. - Identify official
airline policy sources and applicable jurisdictions. - Store source,
effective dates and verification timestamps. - Model voluntary change,
delay, cancellation and waiver conditions separately. - Import ticket
fare conditions where available. - Implement deterministic rule
evaluation. - Return eligible/not eligible/conditional/unknown. - Store
evaluation evidence and missing information. - Build admin policy review
and expiry workflow. - Add policy regression tests.

**Exit criteria** - Each result can be traced to policy version and
evidence. - Missing evidence returns unknown/conditional. - AI cannot
override the rules engine. - Expired/unverified policies are not
presented as authoritative.

### M10 --- AI travel assistant

**Goal:** Add natural-language access to verified product capabilities.

Tasks: - Define model provider abstraction. - Implement tool schemas and
permission checks. - Add conversation context and retention. - Add
intent routing and clarification. - Connect flight status and booking
tools. - Connect eligibility tool. - Add prompt/version management. -
Add prompt injection and data exfiltration tests. - Add cost and latency
metrics. - Provide graceful fallback when AI is unavailable.

**Exit criteria** - Agent uses tools for live facts. - Agent never
retrieves another tenant's data. - Unsupported questions are handled
honestly. - Eligibility explanations match structured engine results. -
Core status UI works without AI availability.

### M11 --- Alternative flight search and assisted changes

**Goal:** Help users evaluate options without taking unauthorised
action.

Tasks: - Evaluate schedule/availability provider. - Search alternatives
by date, route and preference. - Distinguish schedule data from live
seat availability and bookable inventory. - Compare fare and change-fee
information only when sourced. - Provide deep links to airline/booking
provider. - Design authorised booking integration only after commercial
access and legal review. - Require explicit confirmation for any future
booking mutation.

**Exit criteria** - Recommendations disclose data freshness and
limitations. - The system does not claim a flight is bookable based on
schedule data alone. - No booking change occurs without explicit user
approval and an authorised provider.

### M12 --- Production readiness and launch

**Goal:** Launch safely to the first user cohort.

Tasks: - Threat model and security review. - Privacy and terms review
for launch jurisdictions. - Load tests with realistic flight/subscriber
distribution. - Provider quota and cost tests. - Queue saturation and
recovery tests. - Backup/restore exercise. - Disaster recovery plan. -
Monitoring dashboards and alerts. - Support and incident runbooks. -
Canary rollout and feature flags. - User feedback and error triage.

**Exit criteria** - Critical security issues resolved. - Performance
targets validated. - Provider commercial rights confirmed. - Operational
alerts and rollback process tested. - Data export/deletion process
tested.

------------------------------------------------------------------------

## 3. Suggested MVP scope

Keep the first public MVP narrow.

### Include

-   Registration and individual/family account foundation.
-   Manual flight entry.
-   One commercially approved flight-data provider.
-   Shared flight-instance monitoring.
-   Flight status dashboard and history.
-   Delay/cancellation/schedule-change notifications.
-   WhatsApp lookup for verified users.
-   Notification preferences.
-   Fake providers and automated tests.
-   Basic monitoring, logging and error tracking.

### Defer

-   Gmail ingestion.
-   PDF ingestion if parser prototype is not ready.
-   Full airline policy automation.
-   Alternative flight fare comparison.
-   Actual booking modification.
-   Native mobile applications if responsive web/PWA is sufficient
    initially.
-   Kafka/microservices/multi-region database deployment.

This sequencing gives users useful value before taking on the most
legally and operationally complex integrations.

------------------------------------------------------------------------

## 4. GitHub issue and branch strategy

Suggested labels: - `type:feature` - `type:bug` -
`type:technical-debt` - `type:security` - `type:documentation` -
`area:identity` - `area:flight-data` - `area:monitoring` -
`area:whatsapp` - `area:notifications` - `area:booking` -
`area:policy` - `area:ai` - `area:infrastructure`

Suggested branch names: - `feature/account-memberships` -
`feature/flight-provider-adapter` - `feature/flight-subscriptions` -
`feature/flight-events` - `feature/whatsapp-webhook` -
`feature/policy-engine` - `bugfix/stale-flight-observation`

Pull request requirements: - Link issue and acceptance criteria. -
Add/update automated tests. - Include migration safety considerations. -
Include security/privacy impact. - Include operational metrics/logging
where relevant. - Pass CI and code review.

------------------------------------------------------------------------

## 5. Testing and quality gates

  Area                                Suggested tool/approach
  ----------------------------------- ----------------------------
  Ruby/Rails unit and request tests   RSpec
  HTTP provider stubs                 WebMock and/or VCR
  Browser end-to-end tests            Playwright
  Load testing                        k6
  Static analysis                     RuboCop
  Rails security scan                 Brakeman
  Dependency vulnerabilities          Bundler Audit / Dependabot
  API contract                        OpenAPI
  Metrics                             Prometheus
  Dashboards                          Grafana
  Error tracking                      GlitchTip or Sentry

Required automated scenarios: - One flight with multiple account
subscribers. - Two tenants cannot see each other's bookings. - Provider
returns stale/out-of-order update. - Provider rate-limits or times
out. - Duplicate webhook arrives. - Notification provider accepts but
delivery fails. - User disconnects WhatsApp/Gmail. - PDF parser returns
conflicting flight dates. - Policy is expired or evidence is
incomplete. - AI provider is unavailable. - Queue is delayed or
saturated.

------------------------------------------------------------------------

## 6. Load and capacity testing

Do not use registered-user count alone as the load model. Define: -
Daily active users. - Concurrent web sessions. - Active flight
instances. - Average subscribers per flight. - Provider calls per flight
instance per hour. - Webhook events per second. - Notification fan-out
per event. - WhatsApp messages per second. - Gmail integrations and
watch renewals. - Peak periods around major travel holidays.

Initial load-test profiles should model 1,000 registered users and
realistic active-flight distributions. Increase load gradually and
measure: - API p50/p95/p99. - Database CPU/connections/locks. - Redis
latency and memory. - Queue depth and oldest job age. - Provider request
rate and quota. - Event-to-notification latency. - Error and retry
rates.

Do not claim readiness for millions or billions until these profiles,
infrastructure budgets and failure tests are demonstrated.

------------------------------------------------------------------------

## 7. Main implementation bottlenecks

  -----------------------------------------------------------------------
  Bottleneck              Why it matters          Recommended action
  ----------------------- ----------------------- -----------------------
  Commercial flight data  Accurate status data is Resolve licensing and
                          not generally available cost before choosing
                          as a complete           the provider
                          unrestricted open       
                          dataset                 

  Polling cost            Per-user polling        Deduplicate by flight
                          multiplies cost and     instance; use push
                          rate-limit pressure     where available

  Flight identity         Codeshare and schedule  Resolve via provider
                          ambiguity can select    ID, route, carrier and
                          the wrong operation     local date

  Gmail verification      Restricted scopes may   Start OAuth review
                          require Google          early; keep manual/PDF
                          verification/security   workflows
                          assessment              

  WhatsApp policy         Templates,              Use official Cloud API
                          customer-service        and design channel
                          windows, opt-in and     fallbacks
                          fees affect alerts      

  Airline policy          Rules differ by fare,   Version policies and
  complexity              market, carrier and     return unknown when
                          booking channel         evidence is incomplete

  PDF variability         Ticket formats and      Prototype with real
                          scans vary              samples and human
                          significantly           confirmation

  AI reliability          LLMs can invent status  Tools + deterministic
                          or eligibility          rules +
                                                  source/freshness
                                                  display

  Global expansion        Time zones, languages,  Launch in selected
                          privacy and regional    markets and expand
                          availability vary       deliberately
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 8. Immediate next actions

Recommended order: 1. Confirm launch geography and first target
airlines. 2. Request trial access and evaluate FlightAware AeroAPI and
Cirium; compare against Amadeus where the exact endpoint meets the use
case. 3. Obtain written commercial licensing and data
storage/redistribution terms. 4. Prototype flight lookup and status
normalisation with a fake provider. 5. Finalise account and
flight-instance database design. 6. Create the Rails repository and CI
foundation. 7. Implement identity, account membership and tenant
isolation. 8. Implement manual flight registration and one real
provider. 9. Add shared monitoring, events and notifications. 10. Start
WhatsApp onboarding in parallel because approval/configuration may take
time.

------------------------------------------------------------------------

## 9. Definition of done

A feature is not complete merely because the happy path works. It must
include: - Acceptance criteria. - Automated tests. - Authorisation and
tenant-isolation checks. - Input validation and failure handling. -
Logging/metrics without sensitive data leakage. - Documentation. -
Migration and rollback considerations. - Provider cost/licensing
implications where applicable. - User-visible handling of uncertainty
and stale information.
