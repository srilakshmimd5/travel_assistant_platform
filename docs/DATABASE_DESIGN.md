# FlightMate AI --- Database Design

**Document status:** Draft v1.0\
**Database:** PostgreSQL\
**Tenancy model:** Shared database and schema with account-scoped
ownership\
**Important distinction:** Flight operation data is shared; user booking
and account data is tenant-protected.

------------------------------------------------------------------------

## 1. Design principles

1.  Use UUID primary keys for externally referenced application records
    where appropriate.
2.  Use `account_id` on tenant-owned records and enforce account
    authorisation in every query.
3.  Keep shared flight instances separate from user subscriptions.
4.  Preserve provider observations and status history for audit and
    reconciliation.
5.  Store timestamps in UTC and airport time zones as IANA identifiers.
6.  Version airline policy records; never overwrite historical policy
    evidence.
7.  Store only the minimum personal and booking data required.
8.  Encrypt sensitive fields such as PNRs and OAuth tokens.
9.  Use database constraints and unique indexes for idempotency.
10. Keep provider-specific payloads in versioned JSONB or private object
    storage where licensing permits.

------------------------------------------------------------------------

## 2. Entity relationship overview

The following Mermaid ER diagram is a logical starting point. Exact
columns and cardinalities should be validated during implementation.

``` mermaid
erDiagram
    USERS ||--o{ ACCOUNT_MEMBERSHIPS : joins
    ACCOUNTS ||--o{ ACCOUNT_MEMBERSHIPS : has
    ACCOUNTS ||--o{ TRIPS : owns
    USERS ||--o{ TRIPS : creates
    TRIPS ||--o{ TRIP_SEGMENTS : contains
    FLIGHT_INSTANCES ||--o{ TRIP_SEGMENTS : represents
    ACCOUNTS ||--o{ BOOKINGS : owns
    TRIPS ||--o{ BOOKINGS : groups
    BOOKINGS ||--o{ BOOKING_PASSENGERS : includes
    BOOKINGS ||--o{ BOOKING_SEGMENTS : contains
    FLIGHT_INSTANCES ||--o{ BOOKING_SEGMENTS : references
    ACCOUNTS ||--o{ FLIGHT_SUBSCRIPTIONS : owns
    USERS ||--o{ FLIGHT_SUBSCRIPTIONS : requests
    FLIGHT_INSTANCES ||--o{ FLIGHT_SUBSCRIPTIONS : monitored_by
    FLIGHT_INSTANCES ||--o{ FLIGHT_OBSERVATIONS : has
    FLIGHT_INSTANCES ||--o{ FLIGHT_EVENTS : emits
    ACCOUNTS ||--o{ USER_PREFERENCES : configures
    USERS ||--o{ USER_PREFERENCES : owns
    ACCOUNTS ||--o{ NOTIFICATIONS : receives
    FLIGHT_EVENTS ||--o{ NOTIFICATIONS : triggers
    NOTIFICATIONS ||--o{ NOTIFICATION_DELIVERIES : delivered_via
    ACCOUNTS ||--o{ INTEGRATIONS : connects
    USERS ||--o{ INTEGRATIONS : authorises
    ACCOUNTS ||--o{ DOCUMENTS : uploads
    DOCUMENTS ||--o{ DOCUMENT_EXTRACTIONS : parsed_as
    ACCOUNTS ||--o{ CONVERSATIONS : owns
    USERS ||--o{ CONVERSATIONS : participates
    CONVERSATIONS ||--o{ MESSAGES : contains
    ACCOUNTS ||--o{ ELIGIBILITY_CHECKS : requests
    BOOKINGS ||--o{ ELIGIBILITY_CHECKS : evaluated_for
    AIRLINES ||--o{ AIRLINE_POLICIES : publishes
    AIRLINE_POLICIES ||--o{ POLICY_RULES : contains
    ELIGIBILITY_CHECKS ||--o{ POLICY_EVALUATIONS : evaluates
    ACCOUNTS ||--o{ AUDIT_EVENTS : generates

    USERS {
      uuid id PK
      string email
      string phone_e164
      datetime created_at
    }
    ACCOUNTS {
      uuid id PK
      string name
      string account_type
      string default_timezone
      datetime created_at
    }
    ACCOUNT_MEMBERSHIPS {
      uuid id PK
      uuid account_id FK
      uuid user_id FK
      string role
      string status
    }
    TRIPS {
      uuid id PK
      uuid account_id FK
      uuid created_by_user_id FK
      string name
      string status
    }
    TRIP_SEGMENTS {
      uuid id PK
      uuid trip_id FK
      uuid flight_instance_id FK
      integer sequence_number
    }
    FLIGHT_INSTANCES {
      uuid id PK
      string operating_carrier
      string marketing_carrier
      string flight_number
      date scheduled_departure_date
      string departure_airport
      string arrival_airport
      string provider_identity
    }
    FLIGHT_OBSERVATIONS {
      uuid id PK
      uuid flight_instance_id FK
      string provider
      string status
      datetime provider_observed_at
      datetime received_at
    }
    FLIGHT_EVENTS {
      uuid id PK
      uuid flight_instance_id FK
      string event_type
      datetime occurred_at
      string deduplication_key
    }
    BOOKINGS {
      uuid id PK
      uuid account_id FK
      uuid trip_id FK
      string booking_source
      string pnr_encrypted
      string status
    }
    FLIGHT_SUBSCRIPTIONS {
      uuid id PK
      uuid account_id FK
      uuid user_id FK
      uuid flight_instance_id FK
      string status
    }
    AIRLINE_POLICIES {
      uuid id PK
      uuid airline_id FK
      string policy_type
      date effective_from
      date effective_until
      string source_url
    }
    ELIGIBILITY_CHECKS {
      uuid id PK
      uuid account_id FK
      uuid booking_id FK
      string outcome
      uuid policy_version_id FK
      datetime evaluated_at
    }
    NOTIFICATIONS {
      uuid id PK
      uuid account_id FK
      uuid flight_event_id FK
      string notification_type
      string status
    }
```

------------------------------------------------------------------------

## 3. Core identity and tenancy tables

### 3.1 `users`

Represents a human identity, independent of any one account.

Suggested columns: - `id` UUID primary key - `email` (normalised;
nullable if phone-only registration is allowed) - `email_verified_at` -
`phone_e164` (nullable) - `phone_verified_at` - `password_digest` or
identity-provider linkage - `preferred_locale` - `status` -
`created_at`, `updated_at`

Constraints/indexes: - Unique normalised email where present. - Unique
verified phone number where product policy requires one-to-one
ownership. - Do not use phone number as the sole permanent identity key.

### 3.2 `accounts`

Represents an individual or family workspace.

Suggested columns: - `id` - `name` - `account_type` (`individual`,
`family`) - `default_timezone` - `default_locale` - `status` -
timestamps

### 3.3 `account_memberships`

Links users to accounts.

Columns: - `id` - `account_id` - `user_id` - `role` (`owner`, `admin`,
`member`, `viewer`) - `status` (`invited`, `active`, `suspended`,
`removed`) - `invited_by_user_id` - `joined_at` - timestamps

Constraints: - Unique `(account_id, user_id)`. - Index
`(user_id, status)`. - Enforce at least one active owner through
application/domain logic and appropriate transactional safeguards.

### 3.4 `integrations`

Stores linked external identities and encrypted credentials.

Columns: - `id` - `account_id` - `user_id` - `provider` (`whatsapp`,
`google_gmail`, etc.) - `external_subject_id` - `scopes` JSONB -
`access_token_encrypted` (if required) - `refresh_token_encrypted` (if
required) - `expires_at` - `status` - `connected_at`, `revoked_at` -
timestamps

Never log tokens. Prefer a secrets-management/encryption strategy with
key rotation. Consider storing only a credential reference if an
external vault is used.

------------------------------------------------------------------------

## 4. Trip and booking tables

### 4.1 `trips`

A user-visible itinerary grouping one or more flight segments.

Columns: - `id` - `account_id` - `created_by_user_id` - `name` -
`status` (`upcoming`, `in_progress`, `completed`, `cancelled`,
`archived`) - `starts_at`, `ends_at` (UTC) - timestamps

Index `(account_id, status, starts_at)`.

### 4.2 `trip_segments`

Ordered flight segments within a trip.

Columns: - `id` - `trip_id` - `flight_instance_id` - `sequence_number` -
optional `connection_airport` - timestamps

Unique `(trip_id, sequence_number)`.

### 4.3 `bookings`

Represents the booking/PNR record, not the flight operation.

Columns: - `id` - `account_id` - `trip_id` nullable - `booking_source`
(`manual`, `pdf`, `gmail`, `partner`) - `booking_reference_encrypted` -
`booking_reference_fingerprint` (keyed HMAC for safe matching, not plain
hash) - `issuing_airline` - `booking_agent` - `ticketing_status` -
`ticketed_at` - `currency` - `total_amount` nullable -
`source_document_id` nullable - timestamps

Do not store full payment card data. Avoid storing passenger identity
fields not needed for the feature.

### 4.4 `booking_passengers`

Columns: - `id` - `booking_id` - `display_name` (only if needed) -
`passenger_type` - optional encrypted ticket number/reference -
timestamps

Restrict access because passenger names and ticket references are
personal data.

### 4.5 `booking_segments`

Links a booking to one or more flight instances.

Columns: - `id` - `booking_id` - `flight_instance_id` -
`segment_order` - `fare_basis` (if needed and permitted) -
`ticket_condition_reference` - timestamps

A booking may contain multiple passengers and segments. A flight
instance may be referenced by many bookings.

------------------------------------------------------------------------

## 5. Shared flight intelligence tables

### 5.1 `airlines` and `airports`

Shared reference data.

`airlines` suggested columns: - `id` - `iata_code` - `icao_code` -
`name` - `active`

`airports` suggested columns: - `id` - `iata_code` - `icao_code` -
`name` - `city` - `country_code` - `latitude`, `longitude` - `timezone`
(IANA name)

### 5.2 `flight_instances`

Represents a single scheduled operation on a particular travel date.

Suggested columns: - `id` - `operating_airline_id` -
`marketing_airline_id` nullable - `flight_number` - `operational_suffix`
nullable - `scheduled_departure_date_local` - `departure_airport_id` -
`arrival_airport_id` - `scheduled_departure_at` UTC -
`scheduled_arrival_at` UTC - `departure_timezone` - `arrival_timezone` -
`provider_name` - `provider_flight_id` - `current_status` -
`estimated_departure_at` - `estimated_arrival_at` -
`actual_departure_at` - `actual_arrival_at` - `last_observed_at` -
`last_received_at` - `data_freshness` - `record_version` - timestamps

Indexes: - `(departure_airport_id, scheduled_departure_date_local)` -
`(operating_airline_id, flight_number, scheduled_departure_date_local)` -
`(provider_name, provider_flight_id)` unique where provider ID is
present - Index on active/near-term instances used by monitoring jobs.

Avoid assuming `(airline, flight_number, date)` is always globally
unique. Use provider identifiers and route/time details to resolve
ambiguity.

### 5.3 `flight_observations`

Append-only record of provider observations.

Columns: - `id` - `flight_instance_id` - `provider_name` -
`provider_event_id` nullable - `provider_observed_at` - `received_at` -
`normalised_status` - `raw_status` - `payload_version` - `payload` JSONB
(only if licence and retention terms permit) -
`payload_storage_reference` nullable - `deduplication_key` - timestamps

Unique index on `(provider_name, deduplication_key)`.

### 5.4 `flight_events`

Meaningful domain events derived from observations.

Examples: - `delay_detected` - `delay_increased` - `cancelled` -
`diverted` - `schedule_changed` - `gate_changed` - `boarding_started` -
`departed` - `landed`

Columns: - `id` - `flight_instance_id` - `event_type` - `occurred_at` -
`detected_at` - `previous_values` JSONB - `new_values` JSONB -
`source_observation_id` - `deduplication_key` - timestamps

Unique deduplication key. Preserve event history rather than only
updating current state.

### 5.5 `flight_subscriptions`

Links users/accounts to a shared flight instance.

Columns: - `id` - `account_id` - `user_id` - `flight_instance_id` -
`trip_id` nullable - `status` (`active`, `paused`, `completed`,
`cancelled`) - `monitoring_started_at` - `monitoring_ended_at` -
timestamps

Index active subscriptions by `flight_instance_id`; index tenant queries
by `(account_id, status)`. Decide whether duplicate subscriptions are
prohibited per account/user/flight or intentionally supported for
different trips.

------------------------------------------------------------------------

## 6. Preferences and notifications

### 6.1 `user_preferences`

Suggested columns: - `id` - `account_id` - `user_id` nullable (null can
represent account defaults) - `preferred_locale` - `timezone` -
`delay_threshold_minutes` - `quiet_hours` JSONB - `event_preferences`
JSONB - `preferred_channels` JSONB - `alternative_flight_preferences`
JSONB - timestamps

Validate JSON schema at application boundaries. For heavily queried
preferences, promote important fields to typed columns.

### 6.2 `notifications`

Represents the logical notification, independent of channel.

Columns: - `id` - `account_id` - `flight_event_id` nullable -
`user_id` - `notification_type` - `deduplication_key` -
`content_reference` or rendered content - `status` - `scheduled_at` -
`created_at`, `updated_at`

Unique `(account_id, user_id, deduplication_key)` where appropriate.

### 6.3 `notification_deliveries`

One row per channel attempt/delivery.

Columns: - `id` - `notification_id` - `channel` - `provider_name` -
`provider_message_id` - `status` (`queued`, `sent`, `delivered`,
`failed`, `read`, `unknown`) - `attempt_count` - `last_error_code` -
`last_attempted_at` - `delivered_at` - timestamps

Never assume an API accepted message means it was delivered/read. Track
provider delivery receipts where available.

------------------------------------------------------------------------

## 7. Documents, email and conversations

### 7.1 `documents`

Columns: - `id` - `account_id` - `uploaded_by_user_id` - `storage_key` -
`original_filename` (sanitised) - `content_type` - `byte_size` -
`checksum` - `scan_status` - `processing_status` -
`retention_expires_at` - timestamps

Store the file in private object storage, not in a public web directory.

### 7.2 `document_extractions`

Columns: - `id` - `document_id` - `parser_name` - `parser_version` -
`extracted_fields` JSONB - `field_confidence` JSONB - `review_status` -
`confirmed_by_user_id` - timestamps

Do not assume every parser returns every field. User confirmation is
required for low-confidence or conflicting data.

### 7.3 `email_imports`

Optional separate table to track imported Gmail message references: -
`id` - `account_id` - `integration_id` - `external_message_id` -
`external_thread_id` - `received_at` - `processing_status` -
`content_fingerprint` - timestamps

Unique `(integration_id, external_message_id)`. Store only necessary
metadata; avoid copying whole mailbox content.

### 7.4 `conversations` and `messages`

`conversations`: - `id` - `account_id` - `user_id` - `channel` -
`external_conversation_id` - `status` - `context_summary` JSONB -
timestamps

`messages`: - `id` - `conversation_id` - `direction` -
`external_message_id` - `message_type` - `content_redacted` -
`received_at` - `processed_at` - `processing_status` - timestamps

Unique external message ID per channel/provider where possible. Define
retention and redaction rules.

------------------------------------------------------------------------

## 8. Airline policies and eligibility

### 8.1 `airline_policies`

Versioned policy metadata.

Columns: - `id` - `airline_id` - `policy_type` (`voluntary_change`,
`delay`, `cancellation`, `refund`, `waiver`, etc.) - `jurisdiction` -
`source_url` - `source_document_reference` - `effective_from` -
`effective_until` - `verified_at` - `verification_status` - `version` -
`created_by` - timestamps

Do not update a policy version in place after it has been used for an
eligibility result. Create a new version.

### 8.2 `policy_rules`

Structured rules associated with a policy version.

Columns: - `id` - `airline_policy_id` - `rule_code` - `conditions`
JSONB - `outcome_definition` JSONB - `priority` - `active` - timestamps

Rule schemas need explicit versioning and validation. Avoid evaluating
arbitrary executable code stored in the database.

### 8.3 `eligibility_checks`

Columns: - `id` - `account_id` - `booking_id` - `requested_action` -
`outcome` (`eligible`, `not_eligible`, `conditional`, `unknown`) -
`reason_codes` JSONB - `missing_evidence` JSONB - `policy_version_ids`
JSONB - `input_snapshot` JSONB (redacted/minimised) - `evaluated_at` -
`expires_at` - timestamps

### 8.4 `policy_evaluations`

Optional detailed per-rule evaluation table: - `id` -
`eligibility_check_id` - `policy_rule_id` - `result` -
`explanation_code` - `evidence_reference` - timestamps

Store enough information to reproduce why a result was produced. Do not
store unnecessary personal data in the snapshot.

------------------------------------------------------------------------

## 9. Reliability and operations tables

### 9.1 `webhook_events`

For inbound webhook idempotency and processing: - `id` - `provider` -
`external_event_id` - `received_at` - `signature_valid` -
`payload_reference` or minimised payload - `processing_status` -
`processed_at` - `error_code`

Unique `(provider, external_event_id)` where provider IDs exist.

### 9.2 `outbox_events`

Transactional outbox: - `id` - `aggregate_type` - `aggregate_id` -
`event_type` - `payload` JSONB - `occurred_at` - `published_at` -
`attempt_count` - `last_error`

Index unpublished events for dispatch.

### 9.3 `audit_events`

For sensitive actions: - `id` - `account_id` - `actor_user_id` -
`action` - `resource_type` - `resource_id` - `occurred_at` -
`ip_address` (only if justified) - `metadata_redacted` JSONB

Do not log secrets, full PNRs, access tokens or entire ticket documents.

------------------------------------------------------------------------

## 10. Indexing, partitioning and constraints

Initial indexing should focus on measured query patterns: - Tenant-owned
tables: `(account_id, created_at)` and domain-specific tenant filters. -
Upcoming trips: `(account_id, status, starts_at)`. - Active
subscriptions: `(flight_instance_id, status)`. - Flight lookup: carrier,
flight number, local departure date, route. - Monitoring: status, next
check time and freshness. - Notifications:
`(account_id, user_id, created_at)`. - Provider idempotency: unique
provider + external event/deduplication key. - Gmail deduplication:
integration + external message ID.

Partition high-volume append-only tables such as observations, messages
or audit events only after measuring volume and retention needs.
Partitioning adds operational complexity and should not be a day-one
requirement.

Use foreign keys and unique constraints for integrity. Use database
transactions for account membership, event/outbox writes and booking
imports.

------------------------------------------------------------------------

## 11. Data retention and privacy

Define retention schedules before public launch: - Flight status
history: product and provider licence dependent. - Booking references:
retain only while needed by the user. - Original PDFs: user-configurable
or short default retention. - Gmail message content: minimise; retain
message IDs and extracted fields where possible. - OAuth credentials:
until revoked, then securely delete. - Conversation messages: defined
retention and deletion controls. - Audit logs: retain according to
security/legal needs, with sensitive values redacted.

Support account export and deletion. Deletion should cascade or
anonymise data according to legal obligations and shared-flight-data
rules. Deleting a user's booking must not delete shared flight
observations used by other subscribers.

------------------------------------------------------------------------

## 12. Database design decisions to validate

Before migrations are generated, confirm: 1. Whether account-level or
user-level ownership is canonical for every entity. 2. Whether users can
belong to multiple accounts. 3. Whether family members can share
bookings or only flight status. 4. Whether booking passengers are
required in MVP. 5. Whether provider payload storage is contractually
permitted. 6. Which fields require application-level encryption. 7.
Whether PostgreSQL Row-Level Security is adopted. 8. Which tables
require retention/partitioning. 9. How flight instances are merged when
providers identify the same operation differently. 10. Whether a trip
can contain non-flight segments in future.
