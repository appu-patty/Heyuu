# Conceptual Architecture — HEYUU

> **Status:** Conceptual Draft — **Not Finalised**  
> No technology stack, frameworks, cloud providers, database schemas, or API contracts have been chosen yet. Architecture will be reviewed and finalised only after [Technology Investigation](TECH_STACK.md) is approved.

---

## 1. Architectural Objectives

1. **Reliability First for Core Moments:** Alarms (`NFR-04`) and active study session state (`NFR-10`) must survive poor internet or app restarts.
2. **Clear Separation of Concerns:** Isolate client UI/device capabilities, backend orchestration, AI/voice integrations, and persistence so providers can be swapped without rewriting core product logic.
3. **Privacy by Design:** Enforce per-user data isolation (`NFR-05`), explicit permission gating (`NFR-06`), and minimal retention of sensitive media (selfies/audio).
4. **Simplicity & Explainability:** A modular monolith or similarly simple layout is preferred over microservices for a solo student developer on a tight 1-month timeline and low budget (`NFR-08`).
5. **Battery & Cost Consciousness:** Avoid constant polling, unnecessary background services, and redundant LLM/voice API calls (`NFR-08`, `NFR-11`).
6. **Extensibility:** Keep clean module boundaries so post-V1 features (admin tooling, richer analytics, other platforms, non-student segments) can be added cleanly (`NFR-09`).

## 2. Proposed System Component Responsibilities

| Component | Layer | Primary Responsibilities |
| :--- | :--- | :--- |
| **Mobile Client Application** | Client (Proposed Android-first) | Onboarding/planning UI, voice capture & audio playback, local alarm scheduling, local session timer & offline state buffer, permission prompts, optional selfie capture, morning summary & reports UI. |
| **Local On-Device Storage** | Client | Caches upcoming alarms, pre-generated/fallback wake-up audio, active session progress (`NFR-10`), quiet hours/reminder preferences, and pending sync actions. |
| **Application API / Backend** | Server | Authentication/authorisation, user isolation enforcement, schedule CRUD & approval workflow, session persistence, feedback capture, rule-based observation analytics, report aggregation, and quiet-hours enforcement. |
| **AI & Proactive Assistant Service** | Server (Internal module) | Builds structured context for conversational onboarding, next-day planning, realism checks, schedule negotiation, missed-task recovery suggestions, and supportive summaries. Validates structured AI outputs before presenting them. |
| **Voice Processing Integration** | External / Hybrid | Converts student speech to text (STT) and assistant responses/alarm messages to speech (TTS), targeting responsive latency (`NFR-03`) with text fallback. |
| **Notification & Scheduling Layer** | Client + Server | Triggers planning prompts at the student's preferred time, schedules local alarms independently of the internet, and delivers proactive reminders within frequency caps and quiet hours. |
| **Primary Data Store** | Server | Persists user accounts, preferences, assessments, schedules, sessions, breaks, feedback, and derived behavioural summaries. |
| **Optional Admin & Ops Layer** *(Proposed post-V1)* | Server / Ops | Basic health checks, structured error logs, uptime monitoring, and—if confirmed later—account/issue/config management (`FR-20`–`FR-23`). |

## 3. Conceptual Architecture Diagram

> This diagram shows **logical responsibilities**, not specific technologies or deployment services.

```mermaid
flowchart TD
    Student["Student (Primary User)"]

    subgraph Client["Mobile Client (Platform TBD)"]
        UI["Voice & Text UI"]
        AlarmMgr["Local Alarm & Reminder Scheduler"]
        SessionMgr["Session Timer & Break Tracker"]
        ConsentMgr["Permissions & Privacy Gate"]
        LocalStore["Local Storage (Alarms, Audio Cache, Active Session)"]
        OptCam["Optional Selfie Capture"]
        OptUsage["Optional App Usage Reader"]
    end

    subgraph Backend["Backend Application (Logical Monolith — TBD)"]
        Auth["Auth & User Isolation"]
        PlanSvc["Planning & Schedule Engine"]
        SessionSvc["Session & Feedback Service"]
        ObsSvc["Observation & Report Engine (Rule-Based)"]
        AssistSvc["AI Assistant Orchestrator"]
        PrefSvc["Preferences & Quiet Hours Service"]
    end

    subgraph External["External Services (TBD)"]
        LLM["AI Language Model API"]
        STT["Speech-to-Text Service"]
        TTS["Text-to-Speech Service"]
        Push["Push Notification Channel"]
    end

    DB[("Primary Data Store (TBD)")]

    Student <--> UI
    Student <--> AlarmMgr
    UI --> ConsentMgr
    ConsentMgr -.-> OptCam
    ConsentMgr -.-> OptUsage
    AlarmMgr <--> LocalStore
    SessionMgr <--> LocalStore

    UI <--> Auth
    SessionMgr <--> Auth
    OptUsage -.-> SessionSvc
    Auth --> PlanSvc
    Auth --> SessionSvc
    Auth --> ObsSvc
    Auth --> PrefSvc
    Auth --> AssistSvc

    AssistSvc <--> LLM
    AssistSvc <--> STT
    AssistSvc <--> TTS
    AssistSvc --> PlanSvc
    AssistSvc --> ObsSvc
    PrefSvc --> Push
    Push -.-> Client

    PlanSvc <--> DB
    SessionSvc <--> DB
    ObsSvc <--> DB
    PrefSvc <--> DB
```

## 4. Potential Module Boundaries

Organising the backend and client into clear feature-based modules prevents spaghetti code while keeping a single deployable backend:

- **Identity & Consent** — Authentication, session handling, permission states, quiet hours, communication preferences.
- **Onboarding & Profile** — Initial conversational assessment, goals, sleep schedule, college timings, fixed commitments.
- **Planning & Negotiation** — Daily schedules, schedule items, realism validation rules, AI negotiation proposals, explicit user approval flow.
- **Alarms & Reminders** — Wake-up alarm definitions, personalised audio metadata, fallback tones, reminder scheduling and anti-intrusion caps.
- **Sessions & Feedback** — Start/pause/resume/complete lifecycle, break records, optional app usage summary, post-session reflections.
- **Observation & Reports** — 7-day learning period metrics, rule-based pattern detection, daily/weekly productivity summaries.
- **AI Gateway** — Thin adapter wrapping external LLM/STT/TTS providers with timeouts, retries, cost limits, prompt templates, and strict output validation.

## 5. Conceptual Data Entities & Relationships

> **Not a database schema.** No tables, columns, data types, or SQL are defined here. This maps the domain concepts so future schema design stays aligned with requirements.

```mermaid
erDiagram
    STUDENT ||--o| USER_PREFERENCES : configures
    STUDENT ||--o| ASSESSMENT_PROFILE : completes
    STUDENT ||--o{ DAILY_SCHEDULE : owns
    DAILY_SCHEDULE ||--o{ SCHEDULE_ITEM : contains
    STUDENT ||--o{ WAKE_UP_ALARM : sets
    SCHEDULE_ITEM ||--o{ STUDY_SESSION : tracks
    STUDY_SESSION ||--o{ SESSION_BREAK : includes
    STUDY_SESSION ||--o| SESSION_FEEDBACK : receives
    STUDENT ||--o{ REMINDER_EVENT : receives
    STUDENT ||--o{ CONVERSATION_TURN : participates_in
    STUDENT ||--o{ OBSERVED_PATTERN : generates
    STUDENT ||--o{ PRODUCTIVITY_REPORT : views
```

- **Student** — Account identity and authentication reference.
- **User Preferences** — Quiet hours, preferred planning time, reminder caps, communication style, consent toggles.
- **Assessment Profile** — Routine, sleep window, college timings, goals, challenges, recurring commitments.
- **Daily Schedule** — A day's plan lifecycle (draft, proposed, approved, completed).
- **Schedule Item** — Planned activity, time window, duration, priority, status (planned, completed, missed, rescheduled).
- **Wake-Up Alarm** — Alarm time, recurrence, personalised message reference, cached audio status, optional selfie check flag.
- **Study Session** — Execution record tied to a schedule item or ad-hoc activity (timestamps, state, duration).
- **Session Break** — Start/end and optional reason for breaks taken inside a session.
- **Session Feedback** — Student's reflection or reason for missing/completing an activity.
- **Reminder Event** — Proactive nudge metadata and student response (accepted, snoozed, dismissed, ignored) to feed `FR-16`.
- **Conversation Turn** — Relevant onboarding/planning/check-in exchange (subject to retention policy `OQ-06`).
- **Observed Pattern** — Rule-based insights derived from historical execution (e.g., evening completion tendency, average overrun).
- **Productivity Report** — Daily or weekly roll-up of planned vs. completed vs. missed metrics and suggestions.

## 6. Expected Request Lifecycles

### 6.1 Next-Day Intelligent Planning (`FR-03`, `FR-04`, `FR-11`, `FR-12`)
1. Client or push trigger opens a planning prompt at the student's preferred time (checked against quiet hours).
2. Student replies via voice or text. If voice, audio is transcribed (STT) into text.
3. Backend loads student profile, existing commitments, quiet hours, recent execution metrics, and schedule history.
4. AI Assistant extracts intended tasks and wake-up time; deterministic validation checks basic constraints (sleep overlap, college timings, total hours > available hours).
5. Backend returns a draft proposed schedule plus friendly alternatives for any unrealistic items.
6. Student edits, negotiates, and explicitly approves the final schedule.
7. Approved schedule is persisted, next-day reminders are scheduled, and the wake-up alarm (plus cached audio if supported) is queued onto the client.

### 6.2 Offline-Resilient Wake-Up Alarm (`FR-05`, `FR-06`, `FR-14`, `NFR-04`)
1. Before bedtime (while online), the client stores the scheduled alarm time and any pre-generated personalised audio clip locally.
2. At alarm time, the device's local alarm scheduler rings even with no internet connection.
3. If personalised audio is missing/corrupt, the client falls back to a bundled alarm sound (`BR-08`).
4. Optional wake-up selfie verification (only if enabled with consent) runs with an accessible fallback dismissal button.
5. After dismissal, the client shows the morning summary (cached locally if offline, refreshed when online).

### 6.3 Resilient Study Session Tracking (`FR-07`, `FR-09`, `FR-15`, `NFR-10`)
1. Student starts a session; client immediately writes the session start state locally and notifies the backend.
2. Pauses, breaks, and resumes update local state immediately so app crashes or network drops never lose progress.
3. Pending updates sync idempotently to the backend when connectivity is available.
4. On completion (or if marked missed), HEYUU prompts for brief post-session feedback.
5. Backend updates historical stats used by the 7-day learning period and daily/weekly reports.

## 7. Potential Failure Scenarios

- **LLM timeout, rate limit, or malformed output:** Must degrade gracefully (clear retry prompt or manual text schedule editing) and never corrupt an approved schedule.
- **STT/TTS outage or slow mobile network (`NFR-03`):** Fall back to text input/output; never block core planning or session tracking.
- **Alarm silenced by OS battery optimisation or reboot:** Requires exact alarm handling, boot-reschedule receiver, and clear user onboarding guidance.
- **Network drop mid-session (`NFR-10`):** Local state remains authoritative for active timers and syncs later without duplicating records.
- **Unintended permission revocation:** App continues functioning smoothly for scheduling, basic alarms, and manual session timers when camera, mic, or app usage access is denied.
- **Unauthorised data access attempt:** Backend enforces ownership checks on every read/write (`NFR-05`) rather than trusting client-supplied user IDs.

## 8. Architectural Risks

1. **AI Cost & Latency Spikes:** Voice-first loops (STT → LLM → TTS) can easily exceed `<3 s` or exhaust a student budget if prompts are bloated or called unnecessarily.
2. **Hallucinated Schedule Changes or Metrics:** LLMs must never invent productivity statistics or silently modify approved schedules—deterministic backend logic should compute metrics and enforce hard time-conflict checks.
3. **Scope Creep Across Client & Backend:** Building custom offline sync engines, selfie CV pipelines, and app usage monitors in 1 month risks shipping nothing polished.
4. **Over-coupling to One AI/Voice Provider:** Direct SDK calls scattered across business logic make swapping providers painful.
5. **Privacy Exposure:** Storing raw selfies or continuous voice recordings creates unnecessary security and trust liability.

## 9. Platform-Specific Challenges (Pending Platform Approval)

If **Android-first** is approved during technology investigation, key challenges include:
- Exact alarm permissions and Android version differences (e.g., Doze mode, OEM aggressive battery killers).
- Rescheduling alarms after device reboot.
- Microphone/foreground service restrictions for voice capture and timers.
- Strict permissions and privacy expectations for optional app usage tracking (e.g., usage access settings flow).
- Keeping background work minimal to preserve battery (`NFR-11`).

## 10. Unresolved Architectural Decisions

- Platform choice: Native Android vs. cross-platform mobile framework vs. staged approach (`OQ-02`).
- Monolithic backend vs. managed backend-as-a-service (BaaS) to save solo dev time and budget.
- On-device vs. cloud STT/TTS and how to achieve `<3 s` voice latency (`NFR-03`) cheaply.
- Pre-generated cached wake-up audio vs. on-device TTS for offline personalised alarms (`NFR-04`).
- On-device transient processing vs. server processing for optional selfie verification (`OQ-05`).
- Offline-first sync complexity (simple local queue vs. full sync framework).
- Data retention and deletion policies for voice audio and conversation history (`OQ-06`).
