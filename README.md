# Govee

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

Govee builds smart lighting and smart-home devices - RGBIC LED strips, light bars, floor and table lamps, string and permanent outdoor lights, plus sensors, humidifiers, heaters, and other connected appliances. The Govee Developer API (v1, hosted at https://openapi.api.govee.com/router/api/v1) is a free, cloud REST API authenticated with a Govee-API-Key header that lets developers enumerate a user's devices and their capabilities, query live device state, and send control commands - power, brightness, RGB and color-temperature, dynamic light scenes, DIY scenes, and per-segment color and brightness. Device events (for capabilities that support them) are delivered over MQTT, and a separate local LAN API allows direct UDP control on the local network.

**Areas:** Smart Home · Smart Lighting · IoT · LED · Home Automation · Device Control

## Govee on APIs.io

Everything profiled for Govee is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/govee/](https://apis.io/providers/govee/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [Govee Device Control API](https://apis.io/apis/govee/govee-device-control-api/) — Send capability commands to a device.
- [Govee Device State API](https://apis.io/apis/govee/govee-device-state-api/) — Query the live state of a device.
- [Govee Devices API](https://apis.io/apis/govee/govee-devices-api/) — Enumerate account devices and their capabilities.
- [Govee Scenes API](https://apis.io/apis/govee/govee-scenes-api/) — Dynamic light scenes and DIY scenes.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Govee Webhooks](https://apis.io/asyncapis/govee/govee-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Govee Agentic Access](https://apis.io/agentic-access/govee/govee-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [CommandResponse](https://apis.io/schemas/govee/govee-command-response/)
- [DeviceControlRequest](https://apis.io/schemas/govee/govee-device-control-request/)
- [DeviceListResponse](https://apis.io/schemas/govee/govee-device-list-response/)
- [DeviceStateRequest](https://apis.io/schemas/govee/govee-device-state-request/)
- [DeviceStateResponse](https://apis.io/schemas/govee/govee-device-state-response/)
- [ScenesResponse](https://apis.io/schemas/govee/govee-scenes-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Govee Context](https://apis.io/jsonld/govee/govee-context/)

#### Collections (5)

Postman and Open Collection request collections.

- [Govee Developer API](https://apis.io/collections/govee/open-govee/)
- [Govee Developer Device Control API](https://apis.io/collections/govee/open-govee-device-control-api/)
- [Govee Developer Device Control Device State API](https://apis.io/collections/govee/open-govee-device-state-api/)
- [Govee Developer Device Control Devices API](https://apis.io/collections/govee/open-govee-devices-api/)
- [Govee Developer Device Control Scenes API](https://apis.io/collections/govee/open-govee-scenes-api/)

#### Overlays (4)

OpenAPI overlays, including conversational phrasing for each operation.

- [Govee Device Control Api Phrasing Overlay](https://apis.io/overlays/govee/govee-device-control-api-phrasing-overlay/)
- [Govee Device State Api Phrasing Overlay](https://apis.io/overlays/govee/govee-device-state-api-phrasing-overlay/)
- [Govee Devices Api Phrasing Overlay](https://apis.io/overlays/govee/govee-devices-api-phrasing-overlay/)
- [Govee Scenes Api Phrasing Overlay](https://apis.io/overlays/govee/govee-scenes-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Govee API Rules](https://apis.io/rules/govee/govee-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Govee Authentication](https://apis.io/security/govee/govee-authentication/)
- [Govee Domain Security](https://apis.io/security/govee/govee-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Govee Plans Pricing](https://apis.io/plans/govee/govee-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Govee Rate Limits](https://apis.io/rate-limits/govee/govee-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Govee Finops](https://apis.io/finops/govee/govee-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://us.govee.com)
- [Documentation](https://developer.govee.com/)
- [API reference](https://developer.govee.com/reference)
- [Support](https://us.govee.com/contact)
- [Blog](https://us.govee.com/blogs)
- [Security](https://security.govee.com/security/policy)
- [Terms of service](https://us.govee.com/policies/terms-of-service)
- [Privacy policy](https://us.govee.com/policies/privacy-policy)
- [GitHub](https://github.com/Govee-API)

## API Evangelist rating

**Kin Score 30.3** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 61.2 |
| Contract governance | 13.6 |
| Operational transparency | 11.9 |
| Developer ergonomics | 32.1 |
| Access clarity | 4.3 |

**Agent readiness 28.6** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/govee/](https://apis.io/providers/govee/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Govee: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/govee/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
