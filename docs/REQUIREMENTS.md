# Software Requirements Specification — HEYUU

> **Status:** Draft Baseline (Documentation Milestone)  
> Requirement IDs (`FR-01`–`FR-23`, `NFR-01`–`NFR-12`) are preserved verbatim from the project brief.  
> All **acceptance criteria**, **MoSCoW priorities**, **business rules**, and **numerical NFR targets** are marked as **Proposed** until explicitly reviewed and approved.

---

## 1. Problem Statement

College students frequently create daily schedules but fail to follow them. Existing tools such as calendars, alarms, to-do lists, and habit trackers focus mainly on planning and reminders rather than execution and personalised accountability.

- **Working Hypothesis (Requires Validation):** Unrealistic planning is one of the major reasons students fail to maintain consistency.
- **Proposed Solution:** HEYUU bridges the gap between planning and execution through intelligent scheduling, proactive communication, session tracking, and adaptive accountability.

## 2. Project Objectives

1. **Confirmed:** Help college students overcome unrealistic planning, improve discipline, manage time, and stay consistent with daily goals.
2. **Confirmed:** Act as a friendly, proactive, voice-first companion that adapts based on observed user behaviour.
3. **Confirmed:** Validate the unrealistic-planning problem hypothesis through future user feedback rather than assuming it as proven fact.
4. **Confirmed:** Deliver an initial version (V1) maintainable and understandable by a solo second-year B.Tech developer on a limited budget.

## 3. Target Users

- **Primary Target Users (Confirmed — V1):** College students who struggle with discipline, create unrealistic schedules, struggle with time management, frequently miss planned activities, or need personalised accountability.
- **Future Potential Users (Out of Scope for V1):** Working professionals, developers, fitness enthusiasts, defence aspirants, and entrepreneurs.

## 4. Actor Definitions

| Actor | Type | Status | Description |
| :--- | :--- | :--- | :--- |
| **Student** | Primary external actor | Confirmed | College student who plans days, receives proactive reminders/alarms, runs study sessions, provides feedback, and manages privacy preferences. |
| **AI Assistant** | Internal system component | Confirmed | Proactive orchestration and intelligence component inside HEYUU. Listed separately to clarify automated responsibilities; not a human external actor. |
| **Administrator** | Supporting external actor | Proposed (unconfirmed for V1) | Future operational role for managing accounts, reviewing reported issues, monitoring availability, and managing app configuration. |

---

## 5. Functional Requirements

> **Legend:**  
> - Requirement text and IDs (`FR-01`–`FR-23`): **Confirmed** (except `FR-20`–`FR-23` which are **Proposed** pending V1 confirmation).  
> - **Priority (MoSCoW)** and **Acceptance Criteria**: **Proposed** — require review and approval.

### 5.1 Student Requirements (`FR-01`–`FR-10`)

| ID | Requirement | Status | Proposed Priority | Proposed Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Register and log in. | Confirmed | Must | Student can create an account, sign in, sign out, and recover/maintain an authenticated session; private data is inaccessible to other accounts (`NFR-05`). |
| **FR-02** | Complete an initial conversational assessment of lifestyle, habits and goals. | Confirmed | Must | New student completes a friendly assessment capturing routine, sleep schedule, college timings, goals, study habits, commitments, challenges, and communication style. Assessment can be skipped/resumed and edited later. |
| **FR-03** | Create daily schedules using voice or text. | Confirmed | Must | Student can submit next-day or same-day plans via text (and voice once STT/TTS stack is approved). System extracts intended activities, rough durations, and desired wake-up time. |
| **FR-04** | View, modify and approve suggested schedules. | Confirmed | Must | Student can inspect a proposed schedule, edit/add/remove/reorder blocks, accept or reject suggestions, and explicitly approve the final schedule before it becomes active. |
| **FR-05** | Set personalised wake-up alarms. | Confirmed | Must | Student can create, edit, enable, and disable alarms with personalised messages/settings, an accessible dismissal method, and reliable offline ringing (`NFR-04`). |
| **FR-06** | Verify wake-up activity through optional live selfie detection. | Confirmed (feature is optional) | Could | Disabled unless explicitly enabled with camera consent (`NFR-06`). When enabled, prompts a live selfie check with an accessible fallback/dismissal path. Not treated as proof the user stayed awake. |
| **FR-07** | Start, pause, resume and complete study sessions. | Confirmed | Must | Student can transition a session cleanly across `planned → active → paused → active → completed` (or missed/cancelled) and log breaks; progress persists across network/app restarts (`NFR-10`). |
| **FR-08** | View daily and weekly productivity reports. | Confirmed | Should | Report displays planned, completed, and missed activities, recorded study duration, break duration, schedule adherence, observed patterns, and improvement suggestions. |
| **FR-09** | Provide feedback on completed and missed sessions. | Confirmed | Must | After a completed or missed session, student can record brief structured or voice/text feedback (e.g., reason missed, perceived focus/difficulty) that feeds into future planning. |
| **FR-10** | Manage privacy permissions and reminder preferences. | Confirmed | Must | Student can toggle camera, microphone, and optional app usage tracking independently; set quiet hours, preferred planning time, reminder frequency, and communication tone; withdraw consent at any time. |

### 5.2 AI Assistant Responsibilities (`FR-11`–`FR-19`)

| ID | Requirement | Status | Proposed Priority | Proposed Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **FR-11** | Initiate conversations for next-day planning at the preferred time. | Confirmed | Must | At the student's configured planning time (respecting quiet hours), HEYUU initiates a planning prompt (e.g., *"Hey! What are your plans for tomorrow? When should I wake you up?"*) without spamming if ignored. |
| **FR-12** | Identify unrealistic schedules and suggest achievable alternatives. | Confirmed | Must | Given past behaviour, existing commitments, sleep schedule, and total available hours, flags overbooked or unrealistic blocks and proposes concrete, achievable alternatives for user negotiation. |
| **FR-13** | Learn user habits and productivity patterns during the initial seven-day observation period. | Confirmed | Should | Tracks planned vs. completed tasks, actual study duration, missed sessions, break patterns, adherence, reminder responses, and feedback using transparent, rule-based/statistical logic (no ML model training required). |
| **FR-14** | Deliver personalised voice alarms and interactive reminders. | Confirmed | Should | Delivers personalised audio messages and upcoming-task prompts (with interactive responses like ready / need more time / reschedule) while respecting quiet hours and consent settings. |
| **FR-15** | Track session duration, breaks and task completion. | Confirmed | Must | Accurately records session timestamps, pauses, breaks, and completion status (with optional permission-based app usage context where approved). Does not equate duration alone with productivity. |
| **FR-16** | Adapt reminders based on the student's past behaviour. | Confirmed | Should | Reduces nagging when ignored/dismissed repeatedly, adjusts lead times or phrasing based on past responses, and stays within user-defined frequency caps and quiet hours. |
| **FR-17** | Suggest schedule adjustments for missed or incomplete tasks. | Confirmed | Should | When a task is missed or runs long, offers realistic reschedule/trim/skip options; never applies major schedule changes without student approval. |
| **FR-18** | Generate daily and weekly productivity summaries. | Confirmed | Should | Compiles accurate metrics from recorded schedule/session data and adds grounded, supportive observations without fabricating stats. |
| **FR-19** | Personalise future schedules based on historical performance. | Confirmed | Could | Uses accumulated patterns (e.g., stronger evening coding completion, realistic session lengths) to tailor proposed time slots and buffer recommendations during planning. |

### 5.3 Administrator Requirements (`FR-20`–`FR-23`)

> **Pending Confirmation:** Inclusion of the Administrator role in V1 is **not approved**. Given the 1-month solo timeline, deferring these to post-V1 is an open question (`OQ-01`).

| ID | Requirement | Status | Proposed Priority | Proposed Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **FR-20** | Manage user accounts. | Proposed | Won't (for V1) | Admin can view account status and deactivate/manage accounts with strict auditability and without exposing unnecessary private content. |
| **FR-21** | Review reported technical issues. | Proposed | Won't (for V1) | Admin can view, triage, and track bug/issue reports submitted by students. |
| **FR-22** | Monitor system performance and service availability. | Proposed | Won't (for V1) | Basic uptime, error rate, and latency visibility are accessible to operators (may be satisfied initially via standard hosting/logging dashboards rather than a custom admin UI). |
| **FR-23** | Manage application configurations. | Proposed | Won't (for V1) | Admin can update approved non-secret operational settings (e.g., feature flags, reminder defaults) without redeploying client apps. |

---

## 6. Non-Functional Requirements

> All **numerical targets** below are **proposed benchmarks**, not validated production requirements.

| ID | Requirement | Category | Notes / Status |
| :--- | :--- | :--- | :--- |
| **NFR-01** | Support an initial population of approximately 1,000 registered students. | Scalability | Proposed benchmark |
| **NFR-02** | Target a response time below 500 ms for 95% of schedule and session-history requests under a test load of 50 concurrent users. | Performance | Proposed benchmark |
| **NFR-03** | Target an initial AI voice response within three seconds under normal network conditions. | Performance | Proposed benchmark; depends heavily on chosen STT/LLM/TTS providers |
| **NFR-04** | Scheduled alarms should function without an active internet connection, subject to device permissions and platform capabilities. | Reliability | Key driver behind proposed Android-first investigation |
| **NFR-05** | Users must not be able to access another user's private information. | Security / Privacy | Non-negotiable requirement |
| **NFR-06** | Camera, microphone and application usage tracking must require explicit user consent. | Privacy / Consent | Non-negotiable requirement |
| **NFR-07** | Provide a simple, intuitive, mobile-friendly and voice-first user experience. | Usability | Core product goal |
| **NFR-08** | Maintain a low initial hosting and operational cost. | Cost | Hard constraint for student developer |
| **NFR-09** | Support future functionality without unnecessary architectural changes. | Maintainability | Avoid overengineering while preserving clean boundaries |
| **NFR-10** | Application or network failures should not cause the loss of recorded session progress. | Reliability | Implies local persistence / sync safety during active sessions |
| **NFR-11** | Minimise battery consumption from background activities. | Efficiency | Critical for mobile alarms, reminders, and session timers |
| **NFR-12** | Respect quiet hours and user-defined communication preferences. | Usability / Ethics | Core product philosophy |

---

## 7. Proposed Business Rules

> All business rules below are **Proposed** until approved.

- **BR-01 (Explicit Approval for Major Changes):** The AI assistant must never silently delete, shift, or drastically restructure approved schedule items without explicit student confirmation.
- **BR-02 (Honest Reality Check):** If planned activities conflict with sleep, college timings, existing commitments, or exceed available awake hours (plus basic transition buffers), the assistant must flag the plan as unrealistic and offer achievable options.
- **BR-03 (No Proof Claims):** Live selfie verification (`FR-06`) only records that a check occurred—it must not be treated as proof the student stayed awake. Session duration (`FR-07`, `FR-15`) alone must not be treated as proof of productivity.
- **BR-04 (Accessible Alarm Dismissal):** Every alarm—even if optional selfie verification or a wake-up activity is enabled—must have an accessible fallback dismissal path.
- **BR-05 (Quiet Hours Precedence):** Non-alarm proactive reminders and planning prompts must never fire during user-configured quiet hours.
- **BR-06 (Anti-Intrusion Limit):** Proactive reminders must enforce a cap on consecutive unanswered reminders so HEYUU behaves like a supportive friend, not spam.
- **BR-07 (Rule-Based Learning):** The seven-day learning period uses transparent heuristics and historical aggregates, not trained machine learning models.
- **BR-08 (Graceful Offline Alarms):** If a personalised voice audio clip is unavailable offline, the alarm must fall back to a reliable local tone/message rather than failing to ring.
- **BR-09 (Revocable Consent):** Disabling a permission (camera, microphone, or app usage tracking) immediately stops new collection for that capability without blocking core scheduling and session timers.

---

## 8. Assumptions

- Students have a smartphone (likely Android) capable of running alarms, notifications, and microphone access.
- Students have intermittent or typical mobile internet access for AI conversations, syncing, and reports, though not guaranteed at alarm time.
- Most target students are comfortable speaking or typing in English (multi-language support is out of scope for V1 unless requested).
- The 7-day observation period starts once a student completes onboarding and begins approving daily schedules.
- Third-party AI/voice APIs (with free/low-cost tiers) will be evaluated rather than hosting custom AI models locally.

## 9. Constraints

- Solo second-year B.Tech student developer.
- Approximately **1 month** to develop the initial version (V1).
- Limited hosting and API budget.
- Codebase must remain understandable and explainable by the developer.
- Intended to continue evolving beyond V1.
- Technology stack is **not finalised**; Android-first is a *proposed* direction pending investigation.

## 10. Proposed V1 Scope vs. Out of Scope

> **Proposed — Not Yet Approved.** Realistic scoping is essential for a solo 1-month build.

### Proposed V1 Scope (Core Accountability Loop)
- Authentication (`FR-01`)
- Initial conversational assessment (`FR-02`) — text-first with optional voice if stack permits
- Daily schedule creation, review, negotiation, and approval (`FR-03`, `FR-04`, `FR-11`, `FR-12`)
- Basic personalised wake-up alarms working offline (`FR-05`, `FR-14` with cached/fallback audio)
- Study session tracking with local resilience and post-session feedback (`FR-07`, `FR-09`, `FR-15`)
- Privacy & reminder preference management (`FR-10`, `NFR-06`, `NFR-12`)
- Rule-based 7-day observation groundwork + simple daily/weekly summary (`FR-08`, `FR-13`, `FR-18` — lightweight version)
- Basic missed-task adjustment suggestions (`FR-17`)

### Proposed Deferred / Post-V1 Scope
- Live selfie wake-up verification (`FR-06`) — *could be included in V1 only if timeline allows*
- Permission-based application usage tracking (part of `FR-15`)
- Advanced adaptive reminder tuning & rich historical schedule personalisation (`FR-16`, `FR-19`)
- Administrator portal/features (`FR-20`–`FR-23`)
- Multi-language support, iOS parity, web dashboard, social/peer accountability, custom ML model training
- Non-student user segments (working professionals, developers, fitness enthusiasts, defence aspirants, entrepreneurs)

## 11. Out-of-Scope (Explicitly Excluded)

- Replacing medical, mental health, or counselling advice.
- Spyware-like background surveillance or blocking apps without explicit consent.
- Guaranteeing that a user remains awake or genuinely focused.
- Custom ML model training during V1.

---

## 12. Open Questions

| ID | Question | Impact | Status |
| :--- | :--- | :--- | :--- |
| **OQ-01** | Should the **Administrator role** (`FR-20`–`FR-23`) be deferred past V1? | Reduces V1 complexity and keeps focus on the student experience. | Open |
| **OQ-02** | Is **Android-first** formally approved as the platform direction for technology investigation? | Shapes client, alarm, background task, and camera investigations. | Open |
| **OQ-03** | Do you approve the **proposed V1 MoSCoW cut** (especially deferring app usage tracking and optionally live selfie verification)? | Determines feasibility within the ~1-month solo timeline. | Open |
| **OQ-04** | Must **every** voice-first flow support a **text fallback** in V1 (for quiet rooms, accessibility, and network issues)? | Affects UX design, testing, and AI interaction flows. | Open |
| **OQ-05** | If live selfie verification (`FR-06`) is built, should images be processed transiently on-device and discarded immediately, or uploaded to a server? | Major impact on privacy, security, storage cost, and latency. | Open |
| **OQ-06** | How long should raw voice audio (if stored) and conversation transcripts be retained? | Impacts privacy compliance, storage costs, and user trust. | Open |
| **OQ-07** | What counts as a valid observation day in the **7-day learning period** (e.g., 7 calendar days vs. 7 active days with a schedule)? | Needed before designing observation and report logic. | Open |
| **OQ-08** | What languages/accents should V1 target for voice input/output (English only, or Indian English / Hindi / Hinglish)? | Directly affects STT/TTS provider selection and accuracy. | Open |
| **OQ-09** | How will you run early validation interviews/tests for the *unrealistic planning* hypothesis? | Keeps product decisions grounded in real student behaviour. | Open |
