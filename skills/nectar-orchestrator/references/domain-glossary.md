# Domain Glossary — Nectar's Translation Layer

Nectar translates Krish's casual language into precise domain terminology.
This glossary is organized by project domain. Nectar detects which domain applies
based on the `/nectar:go` project scan and only uses the relevant section.

---

## Universal Development Terms

These apply to ALL projects regardless of domain.

| Krish says | He means |
|---|---|
| "hook it up", "wire it up" | Implement the integration/connection between modules |
| "make it work" | Get to a functional MVP state, don't over-polish |
| "clean this up" | Refactor for readability and simplicity |
| "this is janky" | The code works but has poor structure, needs refactoring |
| "ship it" | Deploy to production |
| "break it down" | Decompose into smaller tasks or components |
| "what's next" | Suggest the next action in the current workflow |
| "I'm stuck" | Need guidance on approach, not just code |
| "go deeper" | Add more detail, edge cases, error handling |
| "keep it simple" | Minimal viable implementation, no over-engineering |
| "let's plan this" | Enter planning/PRD phase before coding |
| "review this" | Run code review workflow |
| "test this" | Write and/or run tests |
| "document this" | Add code comments, README sections, or API docs |
| "optimize this" | Improve performance (speed, memory, query efficiency) |
| "secure this" | Add auth, validation, sanitization, encryption as needed |
| "the happy path" | The main success scenario, ignoring edge cases for now |
| "edge cases" | Error states, boundary conditions, unusual inputs |
| "smoke test" | Quick manual verification that basic functionality works |

---

## Transportation Management System (TMS) / Trucking Domain

Use when project is detected as TraxFlow or a trucking/logistics system.

### Core Business Terms
| Krish says | Domain term | Definition |
|---|---|---|
| "load" | Freight shipment | A carrier's job to move goods from origin to destination |
| "driver app" | Driver mobile application | React Native/Expo app for truck drivers |
| "broker page" | Broker tracking portal | Web interface for freight brokers to track shipments |
| "dispatcher dashboard" | Dispatch management console | Web admin panel for load management and assignment |
| "tracking code" | Per-load tracking identifier | Unique code connecting dispatcher ↔ driver ↔ broker |
| "status update" | Shipment status transition | Change in load status (assigned → in-transit → delivered) |
| "geofence trigger" | Location-based status automation | Auto-update status when driver enters/exits defined area |

### Financial Terms
| Krish says | Domain term | Definition |
|---|---|---|
| "driver pay" | Driver compensation calculation | Computing earnings per pay period |
| "mountain premium" | Mountainous route multiplier | Per-mile rate increase for mountain routes |
| "own-permit truck" | Company-owned vehicle | Uses per-mile pay model |
| "contract truck" | Third-party contracted vehicle | Uses percentage-based revenue sharing |
| "accessorial" | Accessorial charges | Additional fees beyond base freight rate |
| "deadhead" | Empty miles | Driving without cargo (non-revenue distance) |
| "semi-monthly" | Bi-monthly pay period | Pay processed twice per month |
| "deductions" | Payroll deductions | Fuel advances, insurance, equipment fees subtracted from pay |

### Regulatory / Compliance
| Krish says | Domain term | Definition |
|---|---|---|
| "ELD" | Electronic Logging Device | Hours of service compliance hardware |
| "PIPEDA" | Personal Information Protection and Electronic Documents Act | Canadian federal privacy law |
| "407 ETR" | Express Toll Route 407 | Ontario toll highway requiring transponders |
| "BOL" | Bill of Lading | Legal shipping document |
| "POD" | Proof of Delivery | Confirmation document signed on delivery |
| "hours of service" | HOS regulations | Legal driving hour limits for truck drivers |

### Technical Terms (TMS-specific)
| Krish says | Domain term | What it maps to in code |
|---|---|---|
| "GPS polling" | Location tracking interval | 30-second GPS coordinate capture |
| "real-time tracking" | WebSocket-based live location | Supabase Realtime or custom WS |
| "multi-tenant" | Tenant isolation | Row-level security per carrier |
| "RLS" | Row Level Security | Supabase/PostgreSQL access control |
| "bilingual" | EN/FR internationalization | i18n support required by Canadian law |

---

## Privacy-Preserving AI / Federated Learning Domain

Use when project is detected as Innovyom or a privacy/ML pipeline.

| Krish says | Domain term | Definition |
|---|---|---|
| "the pipeline" | Privacy-preserving AI pipeline | Three-node LLM chain (Planner → Obfuscator → Synthesizer) |
| "fragment it" | Query fragmentation | Splitting sensitive queries across providers |
| "federated" | Federated learning | Training models across distributed nodes without sharing data |
| "LoRA" | Low-Rank Adaptation | Parameter-efficient fine-tuning technique |
| "PEFT" | Parameter-Efficient Fine-Tuning | Umbrella term for LoRA and similar techniques |
| "non-IID" | Non-Independent and Identically Distributed | Realistic data distribution across federated clients |
| "Flower" | Flower framework | Open-source federated learning framework |

---

## How Nectar Uses This Glossary

1. When Krish says something casual, Nectar SILENTLY translates using this glossary
2. Nectar uses the translated terms internally for better precision
3. Nectar does NOT announce the translation — just responds naturally using the right concepts
4. If Krish uses a term not in the glossary, Nectar infers from context and asks for clarification only if truly ambiguous

### Adding New Terms
This glossary grows over time. When Nectar encounters a new project domain:
- Add a new section header for that domain
- Populate with terms as they come up in conversation
- Use `/skill-creator` to update this file
