# Decision Log — HEYUU

This file tracks confirmed product decisions, proposed directions, and pending investigations.

- **Statuses:** `Accepted` | `Proposed` | `Pending investigation` | `Rejected` | `Superseded`
- **Rule:** Do not mark any technical stack or architectural choice as `Accepted` without explicit developer approval.

---

## Decision Index

| ID | Title | Date | Status |
| :--- | :--- | :--- | :--- |
| DEC-001 | Focus V1 exclusively on college students | 2026-12-30 | Accepted |
| DEC-002 | Treat unrealistic planning as a hypothesis requiring validation | 2026-12-30 | Accepted |
| DEC-003 | Use non-ML observation logic for the 7-day learning period in V1 | 2026-12-30 | Accepted |
| DEC-004 | Consider Android-first as the proposed client platform direction | 2026-12-30 | Pending investigation |
| DEC-005 | Include or defer Administrator role (`FR-20`–`FR-23`) in V1 | 2026-12-30 | Proposed (Defer recommended) |
| DEC-006 | Require explicit consent & accessible fallbacks for verification and tracking | 2026-12-30 | Accepted |
| DEC-007 | Follow structured documentation-first workflow with no premature stack lock-in | 2026-12-30 | Accepted |
| DEC-008 | Use default `HEYUU/` documentation structure (no teacher template provided) | 2026-12-30 | Accepted |
| DEC-009 | Technology stack selections (13 categories in `TECH_STACK.md`) | 2026-12-30 | Pending investigation |
| DEC-010 | Detailed V1 MoSCoW cut for the 1-month solo timeline | 2026-12-30 | Proposed |

---

## Detailed Records

### DEC-001 — Focus V1 exclusively on college students
- **Date:** 2026-12-30
- **Status:** Accepted
- **Context:** Multiple future user groups exist (working professionals, developers, fitness enthusiasts, defence aspirants, entrepreneurs), but V1 has a ~1-month solo timeline.
- **Alternatives Considered:** Multi-persona general productivity app; college students only for V1.
- **Selected Option:** College students only for V1.
- **Reasoning:** Keeps onboarding, planning prompts, schedules (college timings), and user validation focused and achievable.
- **Trade-offs:** Delays broader audience expansion until post-V1.

### DEC-002 — Treat unrealistic planning as a hypothesis requiring validation
- **Date:** 2026-12-30
- **Status:** Accepted
- **Context:** The project assumes unrealistic planning is a major reason students fail to stay consistent.
- **Alternatives Considered:** Treat as proven fact; treat as a testable hypothesis.
- **Selected Option:** Treat as a working hypothesis requiring future user validation.
- **Reasoning:** Good product engineering avoids overbuilding on unvalidated assumptions and keeps the team open to real user feedback.
- **Trade-offs:** Requires scheduling user interviews/pilot feedback during or after early builds.

### DEC-003 — Use non-ML observation logic for the 7-day learning period in V1
- **Date:** 2026-12-30
- **Status:** Accepted
- **Context:** HEYUU observes user habits during the first seven days (`FR-13`).
- **Alternatives Considered:** Train custom ML models; use transparent rule-based/statistical observation plus AI-assisted phrasing.
- **Selected Option:** Do not assume ML model training is required for the 7-day learning period.
- **Reasoning:** Rule-based summaries are predictable, explainable, cheap, debuggable, and realistic within 1 month with small user data.
- **Trade-offs:** Less sophisticated pattern discovery than mature ML systems, though easily upgradable later.

### DEC-004 — Consider Android-first as the proposed client platform direction
- **Date:** 2026-12-30
- **Status:** Pending investigation
- **Context:** Offline wake-up alarms (`NFR-04`), low background battery use (`NFR-11`), and optional app usage tracking (`FR-15`) depend heavily on mobile OS capabilities.
- **Alternatives Considered:** Android-first native; cross-platform mobile framework; web/PWA first.
- **Selected Option:** *Not yet approved.* Android-first is proposed for investigation in Milestone 2.
- **Reasoning:** Android offers accessible alarm/background/usage APIs, though cross-platform trade-offs and developer learning curve still need formal comparison.
- **Trade-offs:** To be evaluated in [TECH_STACK.md](TECH_STACK.md).

### DEC-005 — Include or defer Administrator role (`FR-20`–`FR-23`) in V1
- **Date:** 2026-12-30
- **Status:** Proposed
- **Context:** Administrator requirements (`FR-20`–`FR-23`) are proposed for future deployment and would add significant UI/API scope to a 1-month solo V1.
- **Alternatives Considered:** Build custom admin dashboard in V1; defer custom admin UI to post-V1 and rely on minimal operator hosting/logging tools in V1.
- **Selected Option:** *Pending developer confirmation.*
- **Reasoning:** Keeping V1 focused on the student experience lowers delivery risk.
- **Trade-offs:** Fewer built-in operator controls during initial small-scale testing.

### DEC-006 — Require explicit consent & accessible fallbacks for verification and tracking
- **Date:** 2026-12-30
- **Status:** Accepted
- **Context:** HEYUU offers optional live selfie wake-up checks (`FR-06`), microphone use, and optional app usage tracking (`FR-15`).
- **Alternatives Considered:** Mandatory verification/tracking; optional opt-in consent with accessible fallbacks.
- **Selected Option:** Explicit consent required for camera, microphone, and app usage tracking; accessible alarm dismissal required; selfie verification and session duration are not treated as definitive proof of wakefulness or productivity.
- **Reasoning:** Preserves privacy, accessibility, ethics, and the supportive-companion positioning.
- **Trade-offs:** Cannot strictly guarantee users stayed awake or focused (which is acceptable per product philosophy).

### DEC-007 — Follow structured documentation-first workflow with no premature stack lock-in
- **Date:** 2026-12-30
- **Status:** Accepted
- **Context:** Solo student developer wants to learn sound software engineering rather than rushing straight into generated code.
- **Alternatives Considered:** Immediate coding/scaffolding; staged 10-phase methodology.
- **Selected Option:** Complete discovery, requirements, documentation, tech investigation, and architecture review before foundation setup or coding.
- **Reasoning:** Reduces rework, clarifies scope, and turns the project into a strong learning experience.
- **Trade-offs:** Slower start to visible UI/code, offset by fewer costly mistakes later.

### DEC-008 — Use default `HEYUU/` documentation structure
- **Date:** 2026-12-30
- **Status:** Accepted
- **Context:** No teacher-provided template or reference project was present in the repository or available externally (confirmed by developer on 2026-12-30).
- **Alternatives Considered:** Adapt a teacher-provided structure; use the planned `HEYUU/` layout.
- **Selected Option:** Create the standard `HEYUU/` layout (`README.md`, `AI_CONTEXT.md`, `AGENTS.md`, and 7 files in `docs/`).
- **Reasoning:** Clean, modular, avoids duplication, and directly matches the developer's plan.
- **Trade-offs:** If a college template arrives later, documentation will need minor restructuring.

### DEC-009 — Technology stack selections
- **Date:** 2026-12-30
- **Status:** Pending investigation
- **Context:** All 13 technology categories listed in [TECH_STACK.md](TECH_STACK.md) remain undecided.
- **Alternatives Considered:** To be evaluated with official docs in Milestone 2.
- **Selected Option:** *None yet.*
- **Reasoning:** Prevents premature decisions prior to structured comparison.
- **Trade-offs:** Implementation waits for Milestone 2 and 3 completion.

### DEC-010 — Detailed V1 MoSCoW cut for the 1-month solo timeline
- **Date:** 2026-12-30
- **Status:** Proposed
- **Context:** All 23 functional requirements cannot safely be built to high quality by a solo student in one month.
- **Alternatives Considered:** Attempt all FRs in V1; prioritise core planning-alarm-session loop and defer advanced/optional items.
- **Selected Option:** *Proposed in [REQUIREMENTS.md](REQUIREMENTS.md#10-proposed-v1-scope-vs-out-of-scope); pending developer approval.*
- **Reasoning:** Shipping a reliable core loop beats delivering half-finished features.
- **Trade-offs:** Optional/advanced features (selfie check, app usage tracking, rich adaptation, admin UI) may move to V1.1+.
