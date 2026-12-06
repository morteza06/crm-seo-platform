# CRM & SEO Platform
## Product Strategy and Architecture

**Document Status:** Approved Baseline — Revised for PRD Alignment
**Version:** 1.1
**Date:** December 6, 2026
**Related Baseline:** CRM & SEO Platform PRD v1.0.1
**Document Type:** Product Strategy & Architecture
**Initial Target Market:** Small and Medium-Sized SEO and Digital Marketing Agencies
**Business Model:** Subscription-Based SaaS

---

# 1. Product Vision & Strategy

## 1.1 Product Vision

Build an international, multi-tenant SaaS platform that helps SEO and digital marketing agencies manage their customers, sales processes, SEO projects, team operations, and performance reporting in one integrated environment.

The platform aims to reduce operational fragmentation by connecting CRM workflows with SEO execution and reporting.

## 1.2 Product Mission

Help agencies manage their customer relationships and deliver SEO services more efficiently through a unified operational platform.

## 1.3 Strategic Positioning

The product is positioned as an integrated agency management platform rather than a direct competitor to specialized enterprise CRM systems or advanced SEO research platforms.

Its primary value comes from connecting:

- Customer relationship management.
- Sales and deal management.
- SEO project management.
- Website and keyword management.
- Team tasks and activities.
- SEO performance reporting.
- Google Search Console data.

## 1.4 Initial Product Strategy

The platform will follow a horizontal SaaS architecture while adopting a vertical go-to-market strategy.

- **Architecture:** Designed to support multiple business types in the future.
- **Initial market:** SEO and digital marketing agencies.
- **Initial use cases:** Agency customer management, sales, SEO project execution, and reporting.

## 1.5 Competitive Differentiation

The primary differentiation is the integration of CRM, SEO execution, and agency operations.

The product does not initially aim to replace specialized tools such as Ahrefs or Semrush. Instead, it focuses on managing the operational workflow surrounding SEO services.

---

# 2. Business Model & Target Market

## 2.1 Business Model

The platform will operate as a subscription-based SaaS product.

The subscription belongs to an Organization rather than an individual User.

## 2.2 Initial Target Market

Small and medium-sized SEO and digital marketing agencies.

These agencies commonly manage:

- Multiple clients.
- Multiple websites per client.
- Multiple SEO projects.
- Several team members.
- Recurring service contracts.
- Multiple operational tools.

## 2.3 Geographic Strategy

The product will be designed for international use from the beginning.

However, commercial expansion will be gradual rather than simultaneous across all countries.

The initial product architecture must support:

- Internationalization.
- Timezone management.
- Locale-aware date and number formatting.
- Multiple currencies.
- Secure authentication.
- Privacy requirements.
- Future localization.

Legal, tax, sanctions, and payment-provider restrictions must be evaluated before selecting specific launch markets.

## 2.4 Future Market Segments

Potential future customer segments include:

- Freelance SEO specialists.
- Small and medium-sized businesses.
- In-house marketing teams.
- E-commerce companies.
- SaaS companies.

These are expansion opportunities, not the initial target market.

## 2.5 Revenue Model

The future pricing model is expected to combine:

1. Base subscription per Organization.
2. Additional seats.
3. Usage-based limits.
4. Independently purchasable modules or add-ons.

CRM and SEO should be independently available as subscription entitlements.

A combined package may also be offered.

Exact prices, plan names, and usage limits remain subject to market validation.

## 2.6 Initial Commercial Operations

Automated billing is not required for the MVP.

During the pilot phase:

- Organizations may be invited manually.
- Platform Admin may activate subscriptions.
- Subscription and entitlement data must still be represented in the application.

Automated payment integration will be considered after initial product validation.

---

# 3. Ideal Customer Profile (ICP)

## 3.1 Primary ICP

The initial Ideal Customer Profile is an SEO or digital marketing agency that:

- Manages several client companies.
- Manages multiple websites and SEO projects.
- Has multiple team members.
- Provides recurring services.
- Needs structured customer and project workflows.
- Currently relies on multiple disconnected tools.

## 3.2 Initial Agency Segments

| Segment | Characteristics |
|---|---|
| Small Agency | Limited team, several clients, simple workflows |
| Growing Agency | Multiple specialists, recurring contracts, increasing operational complexity |
| Established Medium Agency | Multiple teams, structured processes, higher reporting requirements |

The preliminary assumption of approximately 2–30 users per agency is a hypothesis for validation, not an established market fact.

## 3.3 Buyer and User Personas

### Agency Owner / Founder
- Economic buyer.
- Interested in profitability, customer retention, and operational visibility.

### Operations / Project Manager
- Coordinates teams, projects, tasks, and deadlines.

### SEO Manager / Specialist
- Manages websites, keywords, SEO tasks, and performance.

### Account Manager
- Manages customer relationships, communication, and reporting.

## 3.4 Jobs to Be Done

The product should help agencies:

- Organize customer information.
- Manage leads and sales opportunities.
- Convert won deals into operational projects.
- Manage multiple websites per customer.
- Manage SEO projects and keywords.
- Track SEO tasks and activities.
- Monitor search performance.
- Generate customer reports.
- Improve customer retention and contract renewal.

## 3.5 Market Validation

Suggested initial validation activities:

- Conduct 10–15 interviews with potential customers.
- Recruit 2–3 pilot agencies.
- Observe existing agency workflows.
- Identify the most expensive operational problems.
- Validate willingness to pay.
- Prioritize features based on observed demand.

These numbers are proposed validation targets, not market research findings.

---

# 4. Value Proposition & Use Cases

## 4.1 Core Value Proposition

A unified platform for managing agency customers, sales, SEO projects, team workflows, and performance reporting.

## 4.2 Key Value Areas

### Customer Management
Centralized Company and Contact records.

### Sales Management
Structured Leads, Pipelines, Deals, and sales activities.

### SEO Operations
Website, SEO Project, Keyword, and SEO Task management.

### Team Coordination
Shared tasks, activities, and operational visibility.

### Performance Reporting
Integration with Google Search Console and SEO reporting capabilities.

## 4.3 Primary User Journeys

### Journey 1: Customer Acquisition and Operational Handover

1. Create a Lead.
2. Qualify the Lead.
3. Create a Deal.
4. Move the Deal through Pipeline Stages.
5. Mark the Deal as Won when the applicable sales transition is satisfied.
6. Initiate a structured Deal Handover for the eligible Won Deal.
7. Submit the customer, commercial, and service information required for operational review.
8. An authorized Operations team member reviews the Handover and may request clarification, reject it, or approve it.
9. The Handover initiator must not approve the same Handover.
10. If clarification or correction is requested, the initiator or another authorized user updates and resubmits the Handover.
11. Only after explicit approval by an authorized Operations team member may the Deal be considered operationally handed over.
12. Associate or create the required Company, Contacts, Website, and SEO Project records while preventing duplicate customer records.

### Journey 2: SEO Project Execution

1. Select a customer Company.
2. Select an associated Website.
3. Create an SEO Project.
4. Add Keywords.
5. Create SEO Tasks.
6. Assign tasks to team members.
7. Track project progress.
8. Review performance data.
9. Generate reports.

### Journey 3: Customer Reporting

1. Select a customer Website or SEO Project.
2. Retrieve available SEO performance data.
3. Review keyword and search performance.
4. Generate a report.
5. Share or export the report through supported functionality.

---

# 5. MVP Scope & Product Roadmap

## 5.1 MVP Objectives

The MVP must validate whether agencies receive meaningful value from managing CRM and SEO operations in one platform.

The MVP should prioritize complete, usable workflows over a large number of disconnected features.

## 5.2 Platform Core MVP

- Users
- Organizations
- Memberships
- Roles
- Permissions
- Plans
- Subscriptions
- Entitlements
- Usage tracking foundations
- Organization Settings
- Audit Logs

## 5.3 CRM MVP

- Contacts
- Companies
- Leads
- Pipelines
- Pipeline Stages
- Deals
- Tasks
- Activities

## 5.4 SEO MVP

- Websites
- SEO Projects
- Keywords
- Manual Rank Records
- SEO Tasks
- SEO Reports

## 5.5 Integration MVP

- Google OAuth Connections
- Secure OAuth Token Storage
- Google Search Console Properties
- Website-to-Property Mapping
- Background Sync Jobs
- Search Analytics Records

## 5.6 Shared Services

- Dashboard
- Notifications foundation
- Search foundation
- Files foundation
- Audit Logging
- Organization Settings
- Background Jobs
- Monitoring and Observability foundations

## 5.7 Explicitly Out of MVP

The following capabilities are deferred:

- Client Portal.
- AI Assistant.
- Advanced SEO automation.
- Full email marketing.
- Proprietary rank-tracking engine.
- Advanced backlink management.
- Advanced competitor analysis.
- Advanced report builder.
- Extensive third-party integrations.
- White-label functionality.
- Fully automated billing.

## 5.8 Suggested Product Roadmap

### Phase 1: Foundation
- Repository and architecture audit.
- Development environment.
- Database foundation.
- Authentication.
- Organization and membership model.
- Authorization foundation.

### Phase 2: CRM
- Companies and Contacts.
- Leads and Pipelines.
- Deals.
- Tasks and Activities.

### Phase 3: SEO
- Websites.
- SEO Projects.
- Keywords.
- Manual Rank Records.
- SEO Tasks.
- Basic Reports.

### Phase 4: Google Integration
- OAuth.
- Google Search Console connections.
- Property mapping.
- Background synchronization.
- Search Analytics.

### Phase 5: Pilot Readiness
- Unified Dashboard.
- Subscription and entitlement enforcement.
- Security review.
- Operational monitoring.
- Pilot onboarding.

### Phase 6: Commercial Validation
- Pilot feedback.
- Product improvements.
- Pricing validation.
- Automated billing evaluation.
- International market expansion planning.

The roadmap is an initial planning baseline and may change based on technical findings and customer validation.

---

# 6. Product Modules & Domain Boundaries

The application will use a Modular Monolith architecture.

The main modules are:

## 6.1 Platform Core

Responsible for shared platform capabilities:

- Users
- Organizations
- Memberships
- Roles
- Permissions
- Plans
- Subscriptions
- Entitlements
- Usage
- Billing foundations
- Organization Settings
- Audit Logs

## 6.2 CRM Module

Responsible for customer and sales workflows:

- Companies
- Contacts
- Leads
- Pipelines
- Pipeline Stages
- Deals
- Tasks
- Activities

## 6.3 SEO Module

Responsible for SEO service operations:

- Websites
- SEO Projects
- Keywords
- Manual Rank Records
- SEO Tasks
- SEO Reports

## 6.4 Integration Module

Responsible for external integrations:

- Google OAuth Connections
- Token Storage
- GSC Properties
- Website–Property Mapping
- Synchronization Jobs
- Search Analytics Records

## 6.5 Shared Services

Cross-module capabilities include:

- Dashboard
- Notifications
- Search
- Files
- Background Jobs
- Monitoring
- Observability

## 6.6 Domain Boundary Principles

- Each module owns its domain rules.
- Cross-module communication should use explicit interfaces.
- Modules should avoid direct dependencies on internal implementation details of other modules.
- Shared infrastructure must not become a repository for unrelated business logic.
- Module boundaries should remain suitable for future extraction if real scaling requirements justify it.

Microservices are not part of the initial architecture.

---

# 7. Multi-Tenant Architecture

## 7.1 Tenant Model

The Organization is the primary tenant boundary.

Each Organization has its own workspace and business data.

## 7.2 Users and Memberships

A User may belong to multiple Organizations.

The same User may have different roles and permissions in different Organizations.

Membership represents the relationship between a User and an Organization.

## 7.3 Customer Data Model

In the MVP, customers are represented as Company and Contact records within an agency Organization.

Each Company belongs to exactly one Organization. Each Contact also belongs to exactly one Organization and may be associated with at most one Company at a time in the MVP. Any Company–Contact association must remain within the same Organization. A Contact may exist without an associated Company where the CRM workflow permits it; this does not create a separate tenant.

A separate Workspace or Organization must not be created for every customer.

Client Portal functionality is deferred to a later product version.

## 7.4 Company and Website Relationships

- One Company may have multiple Websites.
- A Website belongs to exactly one Organization.
- A Website may optionally be associated with one Company.
- When a Website is associated with a Company, both records must belong to the same Organization.

This supports agency-level management of multiple customer websites.

## 7.5 Website and SEO Project Relationships

- Each SEO Project belongs to one Website.
- An SEO Project may also be associated with a Company.
- An SEO Project may reference relevant Contacts when required.

## 7.6 Tenant Isolation

Every tenant-owned resource must be protected by Organization boundaries.

Tenant isolation must be enforced at the application and data-access layers.

Authorization checks must not rely solely on frontend visibility.

The system must prevent cross-Organization data access through:

- API requests.
- Database queries.
- Background jobs.
- File access.
- Search operations.
- Reporting endpoints.

## 7.7 Platform Administration

Platform Admin is separate from Organization Owner.

Platform-level administrative access must not be confused with normal Organization membership or permissions.

Administrative operations should be auditable.

---

# 8. Subscription, Entitlements & Usage

## 8.1 Core Concepts

The platform must maintain clear separation between:

### Subscription
Defines the commercial subscription state of an Organization.

### Module Availability / Entitlements
Defines which modules, capabilities, and limits are available to an Organization.

### User Permissions
Defines which operations an individual member may perform.

### Resource Access
Defines which specific records or resources a member may access.

### Organization Settings
Defines configurable workspace behavior.

### Usage Tracking
Tracks consumption against applicable limits. The MVP must establish the data and service foundations needed to record relevant usage, even though commercial limits and pricing values remain configurable and are not finalized.

These concepts must remain independent.

## 8.2 Subscription Ownership

Subscriptions belong to Organizations, not individual Users.

## 8.3 Module Entitlements

CRM and SEO must be independently purchasable.

A combined package may provide both modules.

Entitlement checks must be enforced by the backend.

## 8.4 Usage Model

The architecture should support future limits such as:

- Number of seats.
- Number of Websites.
- Number of SEO Projects.
- Other resource or consumption limits.

Exact limits and pricing are not yet determined.

## 8.5 MVP Billing Strategy

The MVP must include the necessary subscription and entitlement data model.

However, automated payment processing is deferred.

During the private Pilot, authorized Platform Administrators may manually activate or update Organization subscriptions. Every such action must be auditable. This manual activation capability is a Must-have MVP requirement.

## 8.6 Enforcement Principle

A user must not gain access to a capability merely because:

- A UI element is visible.
- An Organization setting is enabled.
- A frontend route is accessible.
- A role contains a similarly named permission.

The backend must validate subscription status, entitlements, user permissions, and resource access as applicable.

---

# 9. CRM Domain Model

## 9.1 Core Entities

### Company
Represents a customer business managed by an agency.

### Contact
Represents an individual record owned by exactly one Organization. In the MVP, a Contact may be associated with at most one Company at a time. If associated, the Company must belong to the same Organization. A Contact does not represent an independent tenant.

### Lead
Represents a potential customer or sales opportunity before conversion.

### Pipeline
Represents a sales process.

### Pipeline Stage
Represents a stage within a Pipeline.

### Deal
Represents a commercial opportunity being managed through a Pipeline.

### Task
Represents an actionable item assigned to a user.

### Activity
Represents a recorded interaction or event associated with CRM entities.

## 9.2 CRM Relationships

- An Organization owns its CRM records.
- Every Company belongs to exactly one Organization.
- Every Contact belongs to exactly one Organization.
- A Contact may be associated with at most one Company at a time in the MVP; the Contact and Company must belong to the same Organization.
- A Company may have multiple Contacts.
- A Company may have multiple Websites.
- A Pipeline contains multiple Pipeline Stages.
- A Deal belongs to an Organization and a Pipeline.
- A Deal may be associated with a Company and relevant Contacts.
- Tasks and Activities may reference relevant CRM records.

## 9.3 Sales-to-Operations Handover

The MVP must support a structured Deal Handover from an eligible Won Deal to operational customer management. A Won Deal alone must not be treated as operational acceptance or completed handover.

The receiving Operations function must explicitly review and approve the Handover before it is considered operationally accepted. The Handover initiator must not approve the same Handover (separation of duties). Authorized Operations users must be able to request clarification or additional information, reject a submission, and approve a complete submission. The workflow must support correction and resubmission after rejection or a request for clarification.

Handover status changes, review outcomes, resubmissions, and approval decisions must be traceable. The process must avoid unnecessary duplication of Company, Contact, and Website records.

The exact required fields, status labels, notification details, and implementation mechanics may be refined during detailed design; the approval, separation-of-duties, and resubmission rules are approved MVP requirements and are not open product decisions.

## 9.4 CRM Design Principles

- Organization-scoped data.
- Clear ownership and assignment.
- Auditable business operations.
- Consistent status transitions.
- Extensible relationships.
- Separation of sales workflows from SEO execution workflows.

---

# 10. SEO Domain Model

## 10.1 Core Entities

### Website
Represents a website managed by an Organization.

### SEO Project
Represents an SEO engagement associated with a Website.

### Keyword
Represents a search query monitored or managed within an SEO context.

### Manual Rank Record
Represents a manually recorded ranking observation.

### SEO Task
Represents an SEO-related operational task.

### SEO Report
Represents a structured summary of SEO project performance.

## 10.2 Core Relationships

- An Organization may own multiple Websites.
- A Website may be associated with a Company.
- A Website may have multiple SEO Projects.
- An SEO Project belongs to one Website.
- An SEO Project may reference a Company or Contact.
- Keywords are managed within the relevant SEO context.
- Manual Rank Records are associated with relevant Keywords and Websites or SEO Projects.
- SEO Tasks belong to the appropriate Organization and SEO context.

## 10.3 Manual Rank Tracking

Manual Rank Records must remain separate from Google Search Console Average Position data.

A manually recorded ranking observation is not equivalent to GSC Average Position.

## 10.4 GSC Performance Data

Google Search Console provides aggregated search performance data.

The platform should preserve the distinction between:

- Impressions.
- Clicks.
- Click-through rate.
- Average position.

Average Position must not be treated as a fixed manually observed rank.

## 10.5 Reporting Principles

SEO Reports should clearly identify:

- Reporting period.
- Website.
- SEO Project, where applicable.
- Data source.
- Metrics included.
- Data freshness and synchronization status.

---

# 11. Google Integration Architecture

## 11.1 Integration Scope

The initial Google integration focuses on Google Search Console.

## 11.2 Google Connections

An Organization may have multiple Google Connections.

Each connection may provide access to multiple Google Search Console Properties, depending on the connected Google account's permissions.

## 11.3 Property Mapping

The system must support mapping an internal Website to the appropriate GSC Property.

A Website may only use a property that is accessible through a valid connection belonging to the same Organization. The mapping must be explicit and auditable.

In the MVP, a Website may have only one active GSC Property mapping at a time. Changing or replacing a mapping must not silently delete previously synchronized historical data. Historical data must retain sufficient provenance to identify its source Property and applicable mapping period.

## 11.4 OAuth Security

OAuth implementation must follow secure practices:

- Use secure OAuth flows.
- Validate authorization responses.
- Protect access and refresh tokens.
- Encrypt sensitive token data at rest.
- Avoid exposing tokens to frontend code.
- Handle token expiration and revocation.
- Support connection disconnection.

## 11.5 Historical Data Preservation

Disconnecting a Google Connection must not automatically delete historical synchronized data. Changing or replacing a Website-to-Property mapping must likewise preserve previously synchronized historical data unless a separately authorized retention or deletion policy requires otherwise.

Historical data retention and deletion must follow the platform's privacy and data-retention policies.

## 11.6 Background Synchronization

Data synchronization should run through background jobs.

The synchronization architecture should support:

- Retry mechanisms.
- Idempotency.
- Error tracking.
- Rate-limit handling.
- Incremental synchronization where supported.
- Synchronization status.
- Observability.

## 11.7 Data Model Separation

External Google data should remain distinguishable from manually entered SEO data.

Data provenance must be preserved to avoid mixing different measurement methodologies.

---

# 12. Internationalization & Security

## 12.1 Internationalization

International readiness is a foundational requirement.

The initial interface language is English.

The architecture should support additional locales without requiring major structural changes.

## 12.2 Localization Requirements

The system should support:

- Locale-aware date formatting.
- Timezone-aware timestamps.
- Number formatting.
- Currency representation.
- Translation management.
- Locale-specific UI behavior.

Currency representation and financial calculations must remain separate from display localization.

## 12.3 Timezone Strategy

Persist timestamps using a consistent timezone strategy, preferably UTC.

Display dates and times according to the relevant user's or Organization's configured timezone.

## 12.4 Security Principles

Security must be implemented across all modules.

Key requirements include:

- Secure authentication.
- Backend authorization.
- Organization-level isolation.
- Resource-level access control.
- Secure session management.
- Input validation.
- Protection of sensitive integration credentials.
- Audit logging.
- Secure file access.
- Rate limiting where appropriate.

## 12.5 Accessibility Baseline

The MVP must follow the basic accessibility principles of WCAG 2.2 from the beginning of product development. This includes, at minimum, semantic structure, keyboard operability for core workflows, visible focus, sufficient text and interface contrast, accessible names and labels for controls, and understandable validation and error feedback. Full WCAG 2.2 conformance is not claimed as an MVP release criterion and may be addressed incrementally after the baseline is established.

## 12.6 Privacy

The platform should be designed with privacy requirements in mind from the beginning.

Relevant considerations include:

- Data minimization.
- Data retention.
- User data export.
- Deletion workflows.
- Consent where applicable.
- Secure handling of third-party data.
- Applicable regional privacy regulations.

Specific legal obligations must be evaluated for each launch market.

---

# 13. Go-to-Market Strategy

## 13.1 Initial Positioning

Position the platform as an operational management solution for SEO and digital marketing agencies.

The initial message should emphasize the connection between customer management, SEO execution, team coordination, and reporting.

## 13.2 Initial Acquisition Strategy

Potential acquisition channels include:

- Direct outreach to agencies.
- Founder-led sales.
- SEO and digital marketing communities.
- Educational content.
- Industry partnerships.
- Product demonstrations.
- Pilot programs.

## 13.3 Pilot Strategy

Start with a small number of pilot agencies.

During the pilot:

- Observe real workflows.
- Measure activation.
- Identify usability problems.
- Track feature adoption.
- Collect structured feedback.
- Validate willingness to pay.

## 13.4 Pricing Validation

Do not finalize pricing solely through internal assumptions.

Validate:

- Per-Organization base pricing.
- Seat-based pricing.
- Usage limits.
- CRM and SEO module pricing.
- Combined package value.
- Add-on demand.

## 13.5 Geographic Expansion

International product architecture does not require simultaneous international commercial launch.

Market expansion should consider:

- Customer demand.
- Language requirements.
- Payment provider availability.
- Legal and tax requirements.
- Data protection requirements.
- Operational feasibility.

---

# 14. Market Validation Metrics

## 14.1 Activation

Measure how many newly created or invited Organizations complete meaningful setup and begin using the product.

## 14.2 Time to First Value

Measure the time required for an Organization to reach its first meaningful outcome.

Potential examples:

- Creating its first customer.
- Creating its first Website.
- Starting its first SEO Project.
- Connecting Google Search Console.
- Generating its first report.

## 14.3 Weekly Active Organizations

Measure the number of Organizations that perform meaningful product activities during a week.

## 14.4 Feature Adoption

Measure adoption across:

- CRM.
- SEO.
- Google Integration.
- Reporting.
- Team Operations.

## 14.5 Trial-to-Paid Conversion

Measure the percentage of eligible trial Organizations that become paying customers once commercial billing is introduced.

## 14.6 Churn and Retention

Track:

- Organization churn.
- Customer retention.
- Subscription retention.
- Feature-level engagement.
- Reasons for cancellation.

## 14.7 Qualitative Feedback

Quantitative metrics must be complemented by customer interviews and observed workflows.

Early success should be measured by whether the product solves a meaningful operational problem, not merely by the number of implemented features.

---

# 15. Future Expansion

Potential future capabilities include:

- Client Portal.
- AI Assistant.
- Advanced SEO automation.
- Advanced reporting.
- Advanced competitor analysis.
- Backlink management.
- Additional Google integrations.
- Other marketing platform integrations.
- Advanced analytics.
- White-label capabilities.
- Automated subscription billing.
- Additional industry-specific workflows.

These capabilities are not part of the initial MVP commitment.

Their priority must be determined by customer demand, product validation, and technical feasibility.

---

# 16. Cross-Cutting Architectural Decisions

## 16.1 Architectural Style

Use a Modular Monolith for the initial product.

Do not introduce Microservices without demonstrated operational or scaling requirements.

## 16.2 Tenant Ownership

Organization is the primary tenant boundary.

All tenant-owned data must be scoped accordingly.

## 16.3 Authorization Layers

Keep the following concepts separate:

1. Subscription.
2. Module Availability / Entitlements.
3. User Permissions.
4. Resource Access.
5. Organization Settings.
6. Usage Tracking.

## 16.4 Domain Ownership

Each module owns its business rules and data responsibilities.

Cross-module interactions should be explicit.

## 16.5 Background Processing

Long-running or retryable operations should use background processing.

This is particularly important for Google synchronization and report generation.

## 16.6 Integration Resilience

External integrations must tolerate:

- Network failures.
- API limits.
- Token expiration.
- Permission changes.
- Partial synchronization failures.

## 16.7 Auditability

Important administrative and business operations should be auditable.

Audit records should identify the Organization, actor, action, relevant resource, and timestamp where applicable.

## 16.8 Observability

The platform should establish foundations for:

- Structured logging.
- Error monitoring.
- Background job monitoring.
- Integration health.
- Performance monitoring.

## 16.9 Data Integrity

Relationships and constraints should prevent invalid cross-Organization references.

Business invariants must be enforced by the backend and, where appropriate, the database.

## 16.10 Technology Alignment

The project should build on the existing repository template and its established technology choices.

Architectural changes should be based on repository analysis and documented justification rather than introducing unnecessary technologies.

---

# 17. Open Architecture and Product Decisions

The following topics remain open and must be resolved through technical analysis, implementation requirements, or market validation. Approved product and architectural constraints documented elsewhere in this baseline are not reopened by this table.

| Topic | Current Direction | Status |
|---|---|---|
| Pricing | Base + seats + usage + modules | Requires validation |
| Plan names | Not finalized | Open |
| Usage limits | Not finalized | Open |
| Payment provider | Deferred until commercial validation | Open |
| Initial launch countries | International strategy, gradual launch | Open |
| Client Portal | Deferred beyond MVP | Approved |
| AI capabilities | Deferred | Approved |
| Advanced rank tracking | Deferred | Approved |
| Deal Handover implementation details | Approved workflow: Operations review and explicit approval, initiator cannot approve own Handover, reject/clarification and resubmission supported | Detailed fields, status labels, and implementation mechanics remain open |
| SEO reporting format | Basic reporting in MVP | Requires detailed design |
| Data retention policies | Privacy-oriented approach | Requires policy definition |
| Background job infrastructure | Required architectural capability | Implementation decision |
| Search infrastructure | Shared service foundation | Implementation decision |
| File storage strategy | Shared service foundation | Implementation decision |

Open decisions must not be treated as approved implementation requirements until explicitly resolved.

---

# 18. Document Governance

## 18.1 Purpose

This document defines the approved product strategy and high-level architectural baseline for the CRM & SEO Platform.

It serves as a reference for future product, architecture, implementation, and planning decisions.

## 18.2 Change Management

Changes to approved strategic or architectural decisions should be documented.

Significant changes should include:

- The decision being changed.
- The reason for the change.
- Expected product impact.
- Expected technical impact.
- Migration or compatibility considerations.
- Approval status.

## 18.3 Related Documentation

Future detailed documents may include:

- Product Requirements Document (PRD).
- Domain Model.
- Database Architecture.
- API Architecture.
- Authentication and Authorization Design.
- Subscription and Entitlement Design.
- CRM Module Specification.
- SEO Module Specification.
- Google Integration Specification.
- Security and Privacy Design.
- Development Roadmap.

These documents should remain consistent with this baseline.

## 18.4 Document Status

This document represents the approved initial product strategy and high-level architecture.

It does not replace detailed technical specifications or implementation-level decisions.

## 18.5 Additional MVP Alignment Notes

The following approved MVP constraints complement the domain and integration sections above:

- **Reporting export:** The MVP must support CSV export for the main supported reports. Export authorization and tenant scoping must be enforced. PDF, branded templates, scheduled delivery, and advanced report customization remain outside the MVP.
- **Pilot product analytics:** The Pilot must collect the data needed to measure Organization Activation, Time to First Value, Weekly Active Organizations, and Feature Adoption. The analytics provider/tool is an implementation decision; collection must comply with applicable privacy requirements and must not expose one Organization's business data to another.
- **Task domain boundaries:** CRM Tasks and SEO Tasks may share technical infrastructure, but their domain ownership, associations, business meanings, and applicable rules must remain separate.
- **Manual ranking vs GSC:** Manual Rank Records and GSC Average Position remain distinct measures and must not be conflated in reports.

These notes do not authorize advanced reporting, PDF export, automated billing, or additional Google integrations in the MVP.

---

**End of Document**
