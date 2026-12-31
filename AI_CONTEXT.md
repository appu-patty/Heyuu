# AI Context — HEYUU

> Read this file first when joining the project as an AI assistant or coding agent. Then read [AGENTS.md](AGENTS.md) before proposing changes or touching files.  
> For detailed specs, follow the links below—do not rely on memory or duplicate requirements here.

---

## 1. Project Vision

**HEYUU** (*Your day. Your way.*) is a proactive, voice-first AI personal assistant built as a supportive companion for college students. It helps them plan realistically, wake up consistently, execute study sessions, and reflect on their habits—bridging the gap between *planning* and *execution*.

## 2. Problem Being Solved

Students regularly create schedules they fail to follow. Calendars, alarms, to-do lists, and habit trackers handle storage and alerts well, but rarely challenge unrealistic plans or adapt accountability to actual behaviour.

**Important:** The hypothesis that *unrealistic planning is a major driver of inconsistency* is **unvalidated** and requires future testing with student users.

## 3. Target Users

- **V1 Scope (Confirmed):** College students only (struggling with discipline, unrealistic schedules, time management, incomplete plans, or accountability).
- **Future Segments (Out of Scope for V1):** Working professionals, developers, fitness enthusiasts, defence aspirants, entrepreneurs.

## 4. Core Product Philosophy

1. **Supportive companion, not controlling monitor:** Encourage reflection and adaptation rather than guilt or rigid enforcement.
2. **Negotiate, never blindly accept or override:** Challenge unrealistic plans and suggest alternatives, but require user approval for significant schedule changes.
3. **Privacy and consent first:** Camera, microphone, and app usage tracking require explicit opt-in. Selfie verification is optional and never proof that the user stayed awake; session duration alone is never proof of productivity.
4. **Respect user boundaries:** Honour quiet hours, reminder preferences, and accessible alarm dismissal.
5. **Simple, non-ML V1 learning:** The seven-day learning period observes user behaviour to personalise recommendations—do **not** assume ML model training is required.

## 5. Confirmed Scope Summary

Detailed IDs, acceptance criteria, and priorities live in [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).

- **Confirmed primary external actor:** Student (`FR-01`–`FR-10`).
- **Confirmed internal system component:** AI Assistant (`FR-11`–`FR-19`).
- **Proposed supporting actor (unconfirmed for V1):** Administrator (`FR-20`–`FR-23`).
- **Core functional areas:** Conversational onboarding, 7-day observation period, intelligent daily planning, smart wake-up alarms (with optional selfie check), proactive voice assistance, session tracking, adaptive accountability, daily/weekly productivity reports.
- **Proposed NFR benchmarks (not yet validated):** `NFR-01`–`NFR-12` (including ~1,000 students, `<500 ms` p95 for schedule/history at 50 concurrent users, `<3 s` initial voice response, offline alarms, strict privacy/isolation, low battery/cost).

## 6. Key Constraints

- Solo **second-year B.Tech student** developer.
- Goal is **deep understanding**, not just generated code—explain reasoning, trade-offs, and architecture clearly.
- Approximately **1 month** for V1; limited hosting budget; intended to evolve post-V1.
- Prefer simple, readable, maintainable solutions; avoid premature optimisation, unnecessary dependencies, and overengineering.
- Technology stack is **undecided**. **Android-first** is a *proposed* direction pending investigation and approval.

## 7. Development Approach & Current Phase

We follow these 10 phases strictly in order, without skipping or making major decisions without user approval:

1. Project discovery
2. Requirements engineering
3. Technology investigation
4. Architecture review
5. **Project documentation** *(current active milestone)*
6. Project foundation setup
7. Requirement-specific planning
8. Focused implementation
9. Testing and verification
10. Documentation updates

- **Current State:** Initial documentation created in an otherwise empty repository. **Zero application code exists. Zero technical stack choices are approved.**
- **Role Expected of AI:** Senior product engineer, software architect, and technical mentor. Always distinguish between *confirmed requirements*, *proposed requirements*, *assumptions*, *open questions*, *approved technical decisions*, *future improvements*, and *implemented functionality*.

## 8. Documentation Map

- Overview & status: [README.md](README.md)
- Agent rules & protocols: [AGENTS.md](AGENTS.md)
- Full requirements (`FR-01`–`FR-23`, `NFR-01`–`NFR-12`): [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)
- Conceptual architecture & risks: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- Technology investigation (all undecided): [docs/TECH_STACK.md](docs/TECH_STACK.md)
- Stack-agnostic coding & workflow standards: [docs/BEST_PRACTICES.md](docs/BEST_PRACTICES.md)
- Decision log: [docs/DECISIONS.md](docs/DECISIONS.md)
- Proposed milestone roadmap: [docs/ROADMAP.md](docs/ROADMAP.md)
- Verified progress tracker: [docs/PROGRESS.md](docs/PROGRESS.md)

## 9. Key Unresolved Questions (Summary)

Full list with IDs lives in [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md#12-open-questions).

- Should **Administrator** (`FR-20`–`FR-23`) be deferred past V1?
- Is **Android-first** approved as the client platform direction for investigation?
- Which features form the realistic **1-month V1 cut** vs. post-V1?
- Must every voice flow also include a **text fallback** in V1?
- Should optional **app usage tracking** and **live selfie verification** stay in V1 or move to V1.1+?
- How should voice audio, transcripts, and optional selfies be stored or discarded?
- What constitutes a valid observation day during the **7-day learning period**?
