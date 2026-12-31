# Proposed Roadmap — HEYUU

> **Status:** Proposed — Pending Scope & Timeline Review  
> **Important Reality Check:** Not every proposed feature can realistically be completed within **one month** by a solo developer. This roadmap separates the **Proposed V1 (~1 Month)** from **Post-V1 Evolution** so the core product loop ships cleanly and reliably.

---

## Milestone Overview

| Milestone | Name | Target Window | Mapped FR IDs | Proposed Release Scope |
| :--- | :--- | :--- | :--- | :--- |
| **M1** | Project discovery and requirements | Week 1 (early) | `FR-01`–`FR-23` (definition only) | V1 Foundation |
| **M2** | Technology investigation | Week 1 | *(Enables all FRs & NFRs)* | V1 Foundation |
| **M3** | Architecture design and review | Week 1 | *(Enables all FRs & NFRs)* | V1 Foundation |
| **M4** | Project foundation setup | Week 1–2 | `FR-01` *(prep / health check)* | V1 Foundation |
| **M5** | User onboarding and assessment | Week 2 | `FR-01`, `FR-02`, `FR-10` | **V1 Core** |
| **M6** | Intelligent daily planning | Week 2–3 | `FR-03`, `FR-04`, `FR-11`, `FR-12`, `FR-17` *(basic)* | **V1 Core** |
| **M7** | Alarms and proactive reminders | Week 3 | `FR-05`, `FR-14` *(basic + fallback)*; `FR-06` *(optional / stretch)* | **V1 Core** *(selfie stretch)* |
| **M8** | Session tracking | Week 3–4 | `FR-07`, `FR-09`, `FR-15` *(timers/breaks; app usage post-V1)* | **V1 Core** *(app usage post-V1)* |
| **M9** | Adaptive accountability & reports | Week 4 (MVP) + Post-V1 | `FR-08`, `FR-13`, `FR-18` *(lightweight V1)*; `FR-16`, `FR-19` *(full post-V1)* | **Split: Lite V1 / Full Post-V1** |
| **M10** | Testing, verification and deployment | End of Week 4 + Ongoing | All active V1 FRs/NFRs; `FR-20`–`FR-23` *(proposed post-V1)* | **V1 Launch** *(admin post-V1)* |

---

## Detailed Milestone Breakdown

### Milestone 1 — Project Discovery and Requirements *(Current — Wrapping Up Documentation)*
- Confirm problem hypothesis, target users, actors, `FR-01`–`FR-23`, `NFR-01`–`NFR-12`.
- Create initial 10-file documentation baseline.
- Resolve high-priority open questions (`OQ-01`–`OQ-04`) before stack investigation.

### Milestone 2 — Technology Investigation
- Compare 2–3 realistic options per category in [TECH_STACK.md](TECH_STACK.md) using official docs.
- Confirm client platform direction (`DEC-004`).
- Approve final stack and record `Accepted` entries in [DECISIONS.md](DECISIONS.md).

### Milestone 3 — Architecture Design and Review
- Finalise conceptual boundaries in [ARCHITECTURE.md](ARCHITECTURE.md) into concrete, stack-aligned architecture.
- Design data model / schema, API contracts, AI guardrails, offline alarm & session strategy, and privacy lifecycle (`OQ-05`, `OQ-06`).
- Developer reviews and explicitly approves before setup begins.

### Milestone 4 — Project Foundation Setup
- Create approved folder structure, initialise client & backend, configure minimal dependencies, `.env.example`, `.gitignore`, lint/format, basic test setup, and a health-check endpoint.
- Verify both apps start cleanly and document verified commands in `README.md`.

### Milestone 5 — User Onboarding and Assessment (`FR-01`, `FR-02`, `FR-10`)
- Account registration, login, and user data isolation (`NFR-05`).
- Initial conversational assessment (routine, sleep, college timings, goals, challenges, communication style).
- Privacy consent toggles, quiet hours, preferred planning time, and reminder preferences.

### Milestone 6 — Intelligent Daily Planning (`FR-03`, `FR-04`, `FR-11`, `FR-12`, `FR-17`)
- Proactive planning prompt at preferred time (respecting quiet hours).
- Voice/text plan entry (text guaranteed; voice wired once STT/TTS approved).
- Deterministic + AI realism check proposing achievable alternatives.
- Student review, editing, negotiation, and explicit approval before schedule activation.
- Basic missed-task adjustment prompts (`FR-17`).

### Milestone 7 — Alarms and Proactive Reminders (`FR-05`, `FR-14`, stretch `FR-06`)
- Offline-capable wake-up alarms (`NFR-04`) with fallback local sound (`BR-08`) and accessible dismissal (`BR-04`).
- Personalised wake-up audio/text message and morning summary.
- Quiet-hours-aware interactive reminders with frequency caps.
- *Stretch / Likely Post-V1:* Optional live selfie wake-up verification (`FR-06`).

### Milestone 8 — Session Tracking (`FR-07`, `FR-09`, `FR-15`)
- Start, pause, resume, complete sessions and log breaks with local failure resilience (`NFR-10`).
- Post-session feedback for completed and missed sessions.
- *Likely Post-V1:* Optional permission-based application usage tracking and rich voice check-ins.

### Milestone 9 — Adaptive Accountability & Reports (`FR-08`, `FR-13`, `FR-18`, post-V1 `FR-16`, `FR-19`)
- **V1 Lightweight Slice:** Capture 7-day observation metrics (rule-based, no ML) and generate accurate daily/weekly summaries of planned vs. completed vs. missed activities, study/break duration, and simple suggestions.
- **Post-V1 Expansion:** Rich adaptive reminder tuning (`FR-16`), stronger historical schedule personalisation (`FR-19`), and deeper pattern insights.

### Milestone 10 — Testing, Verification and Deployment *(V1 Launch Gate + Ongoing)*
- Run core functional, security/isolation (`NFR-05`), offline alarm (`NFR-04`), session durability (`NFR-10`), and light performance (`NFR-02`) checks.
- Deploy backend/DB on low-cost hosting (`NFR-08`) and distribute client to pilot student testers to validate the *unrealistic planning* hypothesis.
- Update documentation with real verified results.

---

## Post-V1 Future Development (Not Committed to Month 1)

- Live selfie wake-up verification (`FR-06`, if deferred from M7).
- Permission-based app usage tracking (`FR-15` enhancement).
- Full adaptive reminders & historical schedule personalisation (`FR-16`, `FR-19`).
- Administrator panel and operational tooling (`FR-20`–`FR-23`, pending `OQ-01`).
- Multi-language support, iOS support, advanced analytics, and additional user segments beyond college students.
