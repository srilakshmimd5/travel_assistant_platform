# FlightMate AI --- Product Requirements Document

**Document status:** Draft v1.0\
**Product:** FlightMate AI\
**Product type:** Global, multi-tenant SaaS\
**Initial target:** Approximately 1,000 registered users\
**Long-term ambition:** Scale progressively to millions and potentially
billions of registered accounts\
**Primary product principle:** Help travellers understand what is
happening with their flights and what actions they can take, using
verified data and clear explanations.

------------------------------------------------------------------------

## 1. Product overview

FlightMate AI is a multi-channel flight monitoring and travel assistance
platform. Users can register flights manually, send booking information
through supported channels, upload itinerary documents, or connect Gmail
with explicit consent. The platform monitors flight instances, detects
meaningful changes, sends notifications, and provides policy-based
guidance when disruption or a date change occurs.

Users interact through: - Web application. - WhatsApp Business
Platform. - Email. - Mobile application and push notifications.

All channels use the same identity, booking, flight intelligence, policy
and notification services. A user should not receive different business
decisions merely because they used a different channel.

### 1.1 Product goals

1.  Make flight information easy to access using natural language.
2.  Identify delays, cancellations, diversions and schedule changes
    using licensed, reliable data.
3.  Proactively notify users according to their preferences.
4.  Extract booking details from supported documents and email with
    consent.
5.  Explain potential refund and rescheduling options using current,
    traceable rules.
6.  Support individual and family accounts with strict data separation.
7.  Build a provider-independent foundation that can scale horizontally.
8.  Keep critical decisions auditable and independent of generative AI.

### 1.2 Non-goals for the first release

-   Operating as an airline, travel agency or ticket issuer.
-   Guaranteeing that every flight event is available in real time.
-   Guaranteeing refund or rescheduling eligibility without
    authoritative ticket and airline confirmation.
-   Automatically changing or cancelling bookings in the MVP.
-   Replacing airline, airport, immigration or government sources.
-   Building a globally distributed microservice platform before usage
    justifies it.

------------------------------------------------------------------------

## 2. Users, accounts and access model

### 2.1 User types

  -----------------------------------------------------------------------
  User type                           Description
  ----------------------------------- -----------------------------------
  Individual account owner            Manages their own flights and
                                      settings

  Family account owner                Creates and manages a shared family
                                      workspace

  Family member                       Has permissions to view or manage
                                      permitted shared trips

  Platform administrator              Manages platform operations and
                                      support under controlled access

  Support operator                    Handles authorised support tasks
                                      with audited, limited access
  -----------------------------------------------------------------------

### 2.2 Account model

Use a multi-tenant account/workspace model from the first release: - A
user authenticates with a personal identity. - A user belongs to one or
more accounts. - An account owns trips, preferences and shared
resources. - Account memberships define roles and permissions. -
Personal data must not become visible to another account merely because
users share a phone number, email address or flight.

Suggested roles: `owner`, `admin`, `member`, and optionally `viewer`.

### 2.3 Identity and channel linking

A user may authenticate using email, phone OTP or an approved identity
provider. WhatsApp numbers and Gmail accounts are separate verified
integrations linked to a user identity.

Requirements: - Verify control of a phone number before linking it. -
Verify OAuth ownership before linking Gmail. - Allow users to disconnect
a channel. - Provide a way to resolve duplicate accounts safely. - Never
treat an inbound WhatsApp number alone as sufficient proof to access
sensitive booking documents or perform a booking action. - Support
account recovery without exposing PNRs or ticket contents.

------------------------------------------------------------------------

## 3. Personas and primary user journeys

### Persona A --- Individual traveller

Wants to add a flight and receive alerts without repeatedly checking
airline websites.

### Persona B --- Family organiser

Wants to track flights for multiple family members and share selected
notifications.

### Persona C --- Frequent traveller

Wants several upcoming trips monitored, with concise alerts and
disruption options.

### Persona D --- Platform operator

Needs to monitor provider health, queues, data freshness, delivery
failures and policy versions.

### Journey 1 --- Manual flight registration

1.  User signs in.
2.  User selects an account.
3.  User enters airline/flight number, departure date and optional
    route.
4.  System resolves the flight instance using the flight-data provider.
5.  System displays candidate matches if the input is ambiguous.
6.  User confirms the correct flight.
7.  System creates a trip/flight subscription.
8.  User selects notification preferences.
9.  Monitoring begins according to provider capability and the
    monitoring policy.

**Acceptance criteria** - A flight cannot be created from an ambiguous
match without confirmation. - Dates are interpreted in the departure
airport's local time zone. - The application stores UTC instants and
IANA time-zone identifiers. - Duplicate subscriptions to the same flight
instance within the same account are handled without duplicate
notifications. - The UI shows when the data was last refreshed and the
source where appropriate.

### Journey 2 --- WhatsApp flight lookup

Example: "What time is my flight tomorrow?"

1.  Receive a WhatsApp webhook.
2.  Verify webhook authenticity and deduplicate the inbound message.
3.  Resolve the verified WhatsApp identity to a user and permitted
    account.
4.  Interpret the request and determine the date/time intent.
5.  Search upcoming trips visible to that user.
6.  If exactly one likely match exists, retrieve its latest status.
7.  If multiple matches exist, ask the user to choose.
8.  Respond with scheduled and estimated times, status, source freshness
    and time zone.
9.  Offer monitoring or preference changes where appropriate.

**Acceptance criteria** - The agent does not guess when multiple flights
match. - It does not reveal another account member's private booking
unless sharing permissions allow it. - It distinguishes scheduled,
estimated and actual times. - If status data is stale or unavailable, it
says so instead of presenting old data as current. - Every inbound
webhook is processed idempotently.

### Journey 3 --- PDF ticket upload

1.  User uploads a supported PDF.
2.  File is scanned and validated.
3.  Text and structured travel data are extracted using a parser
    pipeline.
4.  Extracted fields are presented for user confirmation.
5.  A flight instance and booking record are created or matched.
6.  Original file retention follows the user's privacy settings and
    retention policy.

**Acceptance criteria** - Extraction confidence is stored per field. -
Low-confidence or conflicting fields require confirmation. - Malicious,
oversized or unsupported files are rejected safely. - The original PDF
is not sent to an AI provider unless necessary and explicitly covered by
the product's privacy notice.

### Journey 4 --- Gmail booking discovery

1.  User chooses Connect Gmail.
2.  The application explains requested scopes and data use.
3.  User completes Google OAuth consent.
4.  The system searches only permitted booking-related messages.
5.  Relevant messages/attachments are parsed.
6.  Candidate bookings are shown for confirmation or processed under a
    clearly disclosed user preference.
7.  The application stores the minimum required booking data and message
    reference.
8.  The user can disconnect Gmail and request deletion of imported data.

**Acceptance criteria** - Gmail access is opt-in and revocable. -
Least-privilege scopes are used where possible. - Gmail push
notifications are renewed before expiration and backed by
reconciliation. - OAuth tokens are encrypted and never logged. - The
product accounts for Google verification and any required security
assessment before public launch.

### Journey 5 --- Flight disruption

1.  A provider update is received or polling detects a change.
2.  The observation is normalised and validated.
3.  The flight's current status projection is updated.
4.  A domain event is emitted only for a meaningful change.
5.  The notification engine evaluates user preferences and deduplication
    rules.
6.  The policy engine checks relevant disruption rules if booking data
    is available.
7.  The user receives a concise alert with source and timestamp.
8.  The dashboard records the event and subsequent updates.

### Journey 6 --- Rescheduling guidance

1.  User asks whether they can change the travel date.
2.  System identifies the relevant booking and verifies ticket data
    availability.
3.  Policy engine selects applicable policy versions and fare
    conditions.
4.  Eligibility result is `eligible`, `not_eligible`, `conditional`, or
    `unknown`.
5.  AI explains the result using the structured rule output and cited
    policy source.
6.  If supported, an alternative-flight provider is queried.
7.  User is directed to the airline or booking agent to complete the
    change in the initial release.

**Acceptance criteria** - No eligibility decision is made from flight
status alone. - The engine considers ticket fare rules, issuing/booking
channel, operating carrier, marketing carrier, itinerary, time limits
and relevant disruption waivers where available. - Unknown or incomplete
evidence produces `unknown` or `conditional`, not a fabricated yes/no. -
Policy source, effective dates, version and evaluation inputs are
recorded. - AI cannot alter the deterministic eligibility result.

------------------------------------------------------------------------

## 4. Functional requirements

Priority definitions: - **P0:** Required for a usable first public
MVP. - **P1:** Required for the next major release. - **P2:** Later
enhancement.

### 4.1 Identity and account management

  ID       Requirement                                              Priority
  -------- -------------------------------------------------------- ----------
  FR-001   Users can register and sign in securely                  P0
  FR-002   Users can create an individual or family account         P0
  FR-003   Account owners can invite and remove members             P1
  FR-004   Account roles control access to trips and settings       P0
  FR-005   Users can verify and link a phone number                 P0
  FR-006   Users can manage linked integrations and revoke access   P1
  FR-007   Users can request account export and deletion            P1

### 4.2 Flight and trip management

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-010                  Add a flight manually   P0
                          using airline, flight   
                          number and date         

  FR-011                  Resolve ambiguous       P0
                          flight matches using    
                          route and airport       
                          details                 

  FR-012                  Track multiple flights  P0
                          per account             

  FR-013                  Support trips           P1
                          containing connecting   
                          flight segments         

  FR-014                  Detect duplicate flight P0
                          subscriptions           

  FR-015                  Display source,         P0
                          last-updated time and   
                          data freshness          

  FR-016                  Allow users to stop     P0
                          monitoring or archive   
                          completed trips         
  -----------------------------------------------------------------------

### 4.3 Flight data and monitoring

  ------------------------------------------------------------------------
  ID                      Requirement              Priority
  ----------------------- ------------------------ -----------------------
  FR-020                  Retrieve schedules and   P0
                          flight status from an    
                          approved provider        

  FR-021                  Normalise                P0
                          provider-specific        
                          statuses into a common   
                          model                    

  FR-022                  Detect delay,            P0
                          cancellation, diversion  
                          and schedule changes     

  FR-023                  Store status history and P0
                          event timestamps         

  FR-024                  Support provider         P1
                          webhooks/streams where   
                          available                

  FR-025                  Poll adaptively when     P0
                          push updates are         
                          unavailable              

  FR-026                  Prevent stale or         P0
                          out-of-order updates     
                          from overwriting newer   
                          state                    

  FR-027                  Handle provider outages  P0
                          and rate limits          
                          gracefully               

  FR-028                  Show                     P1
                          gate/terminal/boarding   
                          details only when        
                          supplied reliably        
  ------------------------------------------------------------------------

### 4.4 Conversational assistant

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-030                  Answer flight questions P1
                          through a web chat      

  FR-031                  Answer WhatsApp         P0
                          messages linked to      
                          verified users          

  FR-032                  Resolve references such P1
                          as "it", "tomorrow" and 
                          "my flight" using       
                          conversation context    

  FR-033                  Ask clarifying          P0
                          questions when multiple 
                          flights match           

  FR-034                  Use tools for status    P0
                          and policy retrieval    
                          rather than inventing   
                          facts                   

  FR-035                  Show uncertainty and    P0
                          source freshness        

  FR-036                  Store only necessary    P1
                          conversation history    
                          under a retention       
                          policy                  
  -----------------------------------------------------------------------

### 4.5 Booking ingestion

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-040                  Upload PDF tickets and  P1
                          itineraries             

  FR-041                  Extract flight,         P1
                          passenger, booking      
                          reference and itinerary 
                          fields where present    

  FR-042                  Display extracted data  P1
                          for confirmation        

  FR-043                  Connect Gmail using     P1
                          OAuth consent           

  FR-044                  Discover relevant       P1
                          booking emails and      
                          attachments             

  FR-045                  Deduplicate imported    P1
                          messages and bookings   

  FR-046                  Disconnect Gmail and    P1
                          delete imported content 
                          on request              
  -----------------------------------------------------------------------

### 4.6 Notifications

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-050                  Support WhatsApp,       P0/P1
                          email, web and mobile   
                          push channels           

  FR-051                  Configure delay         P0
                          thresholds and event    
                          preferences             

  FR-052                  Deduplicate repeated    P0
                          notifications           

  FR-053                  Retry transient         P0
                          delivery failures       

  FR-054                  Track delivery status   P0
                          and provider message    
                          identifiers             

  FR-055                  Respect                 P0
                          channel-specific        
                          consent, templates and  
                          quiet hours             

  FR-056                  Allow users to mute or  P0
                          stop notifications      
  -----------------------------------------------------------------------

### 4.7 Policy and eligibility

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-060                  Store versioned airline P1
                          and fare policies       

  FR-061                  Store policy source,    P1
                          jurisdiction, effective 
                          dates and verification  
                          time                    

  FR-062                  Evaluate voluntary      P1
                          date-change eligibility 

  FR-063                  Evaluate                P1
                          disruption-related      
                          rebooking/refund        
                          conditions              

  FR-064                  Return explainable      P1
                          eligibility outcomes    
                          and missing evidence    

  FR-065                  Calculate charges only  P1
                          when fare/provider data 
                          supports the            
                          calculation             

  FR-066                  Require user            P2
                          confirmation and        
                          authorised booking      
                          integration for any     
                          future modification     
  -----------------------------------------------------------------------

### 4.8 Administration and operations

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  FR-070                  Monitor provider        P0
                          health, queue depth and 
                          job failures            

  FR-071                  Provide controlled      P1
                          administrative tools    
                          for provider            
                          configuration           

  FR-072                  Audit sensitive access  P0
                          and administrative      
                          changes                 

  FR-073                  Track API usage and     P0
                          cost by provider and    
                          tenant                  

  FR-074                  Support data export,    P1
                          deletion and retention  
                          jobs                    
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. User preferences

Preferences should be account- or user-scoped and should include: -
Preferred notification channels. - Delay threshold. - Event types to
notify. - Quiet hours and local time zone. - Preferred language. -
Preferred airline and cabin. - Acceptable date range for alternatives. -
Whether fare differences or change fees are acceptable. - Whether family
members can view/share selected trips.

Preferences guide recommendations; they do not override airline rules,
fare conditions or legal requirements.

------------------------------------------------------------------------

## 6. Non-functional requirements

### Availability and reliability

-   Define service-level objectives after provider selection and
    operational baseline.
-   Do not claim real-time status if provider data is delayed.
-   Retry transient failures with exponential backoff and jitter.
-   Use dead-letter handling for repeatedly failing jobs.
-   Maintain reconciliation jobs for missed webhooks/events.

### Performance

Initial planning targets (to be validated by load testing): - Common
application API requests: p95 under 500 ms, excluding external provider
latency. - Cached flight status reads: p95 under 300 ms. - Webhook
acknowledgement: respond quickly after durable enqueue; do not perform
long processing inline. - Notification delivery latency is measured
separately from provider event latency.

### Scalability

-   Support horizontal scaling of stateless web and worker processes.
-   Separate flight polling load from user-facing requests.
-   Deduplicate provider calls by flight instance.
-   Use queue partitioning/priorities and back-pressure.
-   Avoid promising a specific billions-of-users capacity until tested
    and funded.

### Security and privacy

-   Encrypt sensitive data in transit and at rest.
-   Encrypt OAuth tokens and sensitive booking references.
-   Apply account-level authorisation on every read/write.
-   Use least-privilege OAuth scopes.
-   Verify webhook signatures.
-   Keep secrets out of source control and logs.
-   Provide user consent, revocation and deletion workflows.
-   Define data residency and retention requirements before global
    expansion.

### Accessibility and internationalisation

-   Store UTC timestamps plus IANA time-zone identifiers.
-   Render local times with explicit airport/time-zone context.
-   Support localisation of dates, numbers, currencies and language.
-   Design for accessible keyboard and screen-reader interaction.

------------------------------------------------------------------------

## 7. Data quality and product trust

The platform must distinguish: - Scheduled time. - Estimated time. -
Actual time. - Provider-reported status. - Airline-confirmed
information. - User-provided information.

Every status view should expose `last_updated_at`, provider/source, and
freshness state. Conflicting sources should be recorded and reconciled
rather than silently overwritten.

The system must not infer a cancellation from missing tracking data.
Missing data is `unknown`, not a disruption event.

------------------------------------------------------------------------

## 8. Success metrics

Initial metrics to instrument: - Successful flight lookup rate. -
Percentage of flight subscriptions resolved to a unique flight
instance. - Status freshness distribution. - Delay/cancellation event
precision based on later confirmation. - Duplicate notification rate. -
Notification delivery success rate by channel. - WhatsApp intent
resolution and clarification rate. - PDF extraction field accuracy. -
Gmail booking discovery precision. - Eligibility result auditability and
correction rate. - Cost per monitored flight instance and per active
user. - API provider errors and rate-limit frequency. - Account security
incidents and data access violations.

------------------------------------------------------------------------

## 9. Release acceptance criteria

The MVP is ready for a limited release when: 1. Users can register,
create accounts and add flights. 2. Flight lookup handles ambiguous
matches safely. 3. A provider adapter returns normalised status. 4.
Monitoring is deduplicated by flight instance. 5. Status history and
meaningful events are stored. 6. Users receive configured alerts without
repeated duplicates. 7. WhatsApp identity is verified and linked to an
account. 8. "What time is my flight?" resolves one or asks for
clarification. 9. Provider failures and stale data are clearly
communicated. 10. Automated tests cover core workflows, tenant isolation
and failure cases. 11. Security review covers secrets, webhook
validation, authorisation and sensitive data. 12. Load tests validate
the first release target.

------------------------------------------------------------------------

## 10. Open decisions

These decisions must be resolved before the relevant implementation
phase: - Primary flight-data provider and commercial
redistribution/storage rights. - WhatsApp Cloud API onboarding model:
one platform number versus customer-owned numbers. - Gmail OAuth scope
and Google verification strategy. - Initial web/mobile delivery
choice. - Policy source ownership, update cadence and legal review. -
Whether family members can share booking documents or only flight
status. - Data retention and deletion periods. - Whether the first
release only guides users to the airline, or later integrates with
authorised booking systems. - Initial launch countries, languages and
regulatory requirements.
