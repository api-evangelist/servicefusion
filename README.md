# Service Fusion

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Service Fusion is field service management (FSM) software for home-service contractors - HVAC, plumbing, electrical, appliance repair, and similar trades. It covers customer management, estimates, scheduling and dispatch, work orders/jobs, invoicing, payments, inventory, and a technician mobile app, with flat-rate pricing and unlimited users on every plan. Service Fusion exposes an Open API - a REST/JSON interface secured with OAuth 2.0 (base https://api.servicefusion.com/v1, token endpoint https://api.servicefusion.com/oauth/access_token) - that lets developers read and create records for customers, jobs, estimates, invoices, technicians, and related resources. API access is available on the Pro plan; the API is rate limited to roughly 60 requests per minute.

**Areas:** Field Service Management · Home Services · Contractors · Scheduling · Dispatch · Invoicing

## Service Fusion on APIs.io

Everything profiled for Service Fusion is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/servicefusion/](https://apis.io/providers/servicefusion/)** — or go straight to one of the APIs or properties below.

### APIs (9)

- [Service Fusion Calendar Tasks API](https://apis.io/apis/servicefusion/servicefusion-calendar-tasks-api/) — Non-job scheduled calendar items and reminders.
- [Service Fusion Contacts API](https://apis.io/apis/servicefusion/servicefusion-contacts-api/) — Individual contacts and service locations on a customer account.
- [Service Fusion Customers API](https://apis.io/apis/servicefusion/servicefusion-customers-api/) — Customer accounts served by the contractor.
- [Service Fusion Estimates API](https://apis.io/apis/servicefusion/servicefusion-estimates-api/) — Estimates (quotes) presented to customers before work begins.
- [Service Fusion Invoices API](https://apis.io/apis/servicefusion/servicefusion-invoices-api/) — Invoices billed to customers for completed work.
- [Service Fusion Jobs API](https://apis.io/apis/servicefusion/servicefusion-jobs-api/) — Jobs (work orders) scheduled and dispatched to technicians.
- [Service Fusion Payments API](https://apis.io/apis/servicefusion/servicefusion-payments-api/) — Payments applied against invoices.
- [Service Fusion Products and Services API](https://apis.io/apis/servicefusion/servicefusion-products-and-services-api/) — Catalog of products (parts/inventory) and services (labor/tasks).
- [Service Fusion Techs and Users API](https://apis.io/apis/servicefusion/servicefusion-techs-and-users-api/) — Technicians and users the work is assigned to.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Service Fusion Agentic Access](https://apis.io/agentic-access/servicefusion/servicefusion-agentic-access/)

#### JSON Schema (26)

The data models the API reads and writes.

- [CalendarTask](https://apis.io/schemas/servicefusion/servicefusion-calendar-task/)
- [CalendarTaskInput](https://apis.io/schemas/servicefusion/servicefusion-calendar-task-input/)
- [CalendarTaskList](https://apis.io/schemas/servicefusion/servicefusion-calendar-task-list/)
- [CatalogItem](https://apis.io/schemas/servicefusion/servicefusion-catalog-item/)
- [CatalogItemInput](https://apis.io/schemas/servicefusion/servicefusion-catalog-item-input/)
- [CatalogItemList](https://apis.io/schemas/servicefusion/servicefusion-catalog-item-list/)
- [Contact](https://apis.io/schemas/servicefusion/servicefusion-contact/)
- [ContactInput](https://apis.io/schemas/servicefusion/servicefusion-contact-input/)
- [ContactList](https://apis.io/schemas/servicefusion/servicefusion-contact-list/)
- [Customer](https://apis.io/schemas/servicefusion/servicefusion-customer/)
- [CustomerInput](https://apis.io/schemas/servicefusion/servicefusion-customer-input/)
- [CustomerList](https://apis.io/schemas/servicefusion/servicefusion-customer-list/)
- [Estimate](https://apis.io/schemas/servicefusion/servicefusion-estimate/)
- [EstimateInput](https://apis.io/schemas/servicefusion/servicefusion-estimate-input/)
- [EstimateList](https://apis.io/schemas/servicefusion/servicefusion-estimate-list/)
- [Invoice](https://apis.io/schemas/servicefusion/servicefusion-invoice/)
- [InvoiceInput](https://apis.io/schemas/servicefusion/servicefusion-invoice-input/)
- [InvoiceList](https://apis.io/schemas/servicefusion/servicefusion-invoice-list/)
- [Job](https://apis.io/schemas/servicefusion/servicefusion-job/)
- [JobInput](https://apis.io/schemas/servicefusion/servicefusion-job-input/)
- [JobList](https://apis.io/schemas/servicefusion/servicefusion-job-list/)
- [Payment](https://apis.io/schemas/servicefusion/servicefusion-payment/)
- [PaymentInput](https://apis.io/schemas/servicefusion/servicefusion-payment-input/)
- [PaymentList](https://apis.io/schemas/servicefusion/servicefusion-payment-list/)
- [Tech](https://apis.io/schemas/servicefusion/servicefusion-tech/)
- …and 1 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Servicefusion Context](https://apis.io/jsonld/servicefusion/servicefusion-context/)

#### Collections (10)

Postman and Open Collection request collections.

- [Service Fusion Open API](https://apis.io/collections/servicefusion/open-servicefusion/)
- [Service Fusion Open Calendar Tasks API](https://apis.io/collections/servicefusion/open-servicefusion-calendar-tasks-api/)
- [Service Fusion Open Calendar Tasks Contacts API](https://apis.io/collections/servicefusion/open-servicefusion-contacts-api/)
- [Service Fusion Open Calendar Tasks Customers API](https://apis.io/collections/servicefusion/open-servicefusion-customers-api/)
- [Service Fusion Open Calendar Tasks Estimates API](https://apis.io/collections/servicefusion/open-servicefusion-estimates-api/)
- [Service Fusion Open Calendar Tasks Invoices API](https://apis.io/collections/servicefusion/open-servicefusion-invoices-api/)
- [Service Fusion Open Calendar Tasks Jobs API](https://apis.io/collections/servicefusion/open-servicefusion-jobs-api/)
- [Service Fusion Open Calendar Tasks Payments API](https://apis.io/collections/servicefusion/open-servicefusion-payments-api/)
- [Service Fusion Open Calendar Tasks Products and Services API](https://apis.io/collections/servicefusion/open-servicefusion-products-and-services-api/)
- [Service Fusion Open Calendar Tasks Techs and Users API](https://apis.io/collections/servicefusion/open-servicefusion-techs-and-users-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Service Fusion API Rules](https://apis.io/rules/servicefusion/servicefusion-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Service Fusion Authentication](https://apis.io/security/servicefusion/servicefusion-authentication/)
- [Service Fusion Domain Security](https://apis.io/security/servicefusion/servicefusion-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Service Fusion Scopes](https://apis.io/scopes/servicefusion/servicefusion-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Service Fusion Plans Pricing](https://apis.io/plans/servicefusion/servicefusion-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Service Fusion Rate Limits](https://apis.io/rate-limits/servicefusion/servicefusion-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Service Fusion Finops](https://apis.io/finops/servicefusion/servicefusion-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.servicefusion.com)
- [Documentation](https://docs.servicefusion.com/)
- [Pricing](https://www.servicefusion.com/pricing)
- [Sign up](https://referrals.servicefusion.com/v2/2/register)
- [Support](https://www.servicefusion.com/support)
- [Changelog](https://www.servicefusion.com/whats-new)
- [Blog](https://www.servicefusion.com/blog/feed/)
- [Privacy policy](https://www.servicefusion.com/privacy-policy)
- [Status](https://status.servicefusion.com)

## API Evangelist rating

**Kin Score 30.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 53.8 |
| Contract governance | 13.6 |
| Operational transparency | 7.1 |
| Developer ergonomics | 32.1 |
| Access clarity | 6.4 |

**Agent readiness 31.9** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | negotiable (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | documented (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 15.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/servicefusion/](https://apis.io/providers/servicefusion/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Service Fusion: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/servicefusion/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
