# Technology Stack & Investigation Tracker — HEYUU

> **Status:** All technology decisions are **UNDECIDED — Pending Investigation**.  
> **Do not install packages, initialise frameworks, or write stack-specific code** until each required category has been researched using official documentation, reviewed, and explicitly approved by the developer.

---

## 1. Platform Direction Note

- **Proposed Direction (Not Yet Approved):** **Android-first** mobile development, primarily because of offline alarm reliability (`NFR-04`), exact alarm scheduling, background execution efficiency (`NFR-11`), and optional app usage tracking (`FR-15`).
- Confirmation of Android-first vs. cross-platform alternatives is tracked as `OQ-02` in [REQUIREMENTS.md](REQUIREMENTS.md) and `DEC-004` in [DECISIONS.md](DECISIONS.md).

## 2. Investigation Rules

When we reach **Milestone 2 — Technology Investigation**, for every major decision:

1. Compare **2 or 3 realistic alternatives** (no laundry lists).
2. Verify current versions, compatibility, free tiers, pricing, and platform limitations from **official documentation**.
3. Evaluate every candidate against all **8 criteria**:
   - **Project requirements fit** (FR/NFR alignment)
   - **Advantages and disadvantages**
   - **Development complexity** (learning curve for a 2nd-year B.Tech solo developer)
   - **Cost** (initial student budget + scaling to ~1,000 students)
   - **Compatibility** (platform OS versions, ecosystem interoperability)
   - **Deployment and maintenance**
   - **Limitations & lock-in risks**
   - **Future scalability**
4. Recommend the **simplest suitable option**.
5. **Wait for explicit user approval** before recording the decision as `Accepted` in [DECISIONS.md](DECISIONS.md).

## 3. Investigation Categories

| # | Category | Key Requirements Driving Choice | Status | Candidates to Compare *(To Be Researched)* | Approved Selection |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Client application** | `NFR-04`, `NFR-07`, `NFR-11`, `FR-05`, `FR-06`, `FR-07` | Undecided — Pending investigation | TBD (e.g., native vs. cross-platform options) | *None yet* |
| 2 | **Backend** | `FR-01`–`FR-19`, `NFR-02`, `NFR-08`, `NFR-09` | Undecided — Pending investigation | TBD (lightweight API server vs. managed BaaS) | *None yet* |
| 3 | **Database** | `NFR-01`, `NFR-02`, `NFR-05`, `NFR-08`, `NFR-09` | Undecided — Pending investigation | TBD (relational managed DB options + local client storage) | *None yet* |
| 4 | **Authentication** | `FR-01`, `NFR-05`, `NFR-08` | Undecided — Pending investigation | TBD (managed auth vs. simple standards-based auth) | *None yet* |
| 5 | **AI language model** | `FR-02`, `FR-11`–`FR-13`, `FR-17`–`FR-19`, `NFR-03`, `NFR-08` | Undecided — Pending investigation | TBD (low-latency, structured-output LLM APIs with free/low-cost tiers) | *None yet* |
| 6 | **Speech-to-text (STT)** | `FR-03`, `FR-11`, `NFR-03`, `NFR-08`, `OQ-08` | Undecided — Pending investigation | TBD (on-device vs. cloud STT options) | *None yet* |
| 7 | **Text-to-speech (TTS)** | `FR-14`, `NFR-03`, `NFR-04`, `NFR-08`, `OQ-08` | Undecided — Pending investigation | TBD (on-device vs. natural cloud TTS with audio caching) | *None yet* |
| 8 | **Alarm scheduling** | `FR-05`, `FR-14`, `NFR-04`, `NFR-11` | Undecided — Pending investigation | TBD (platform-native exact alarm APIs & reboot resilience) | *None yet* |
| 9 | **Background task execution** | `FR-07`, `FR-11`, `FR-15`, `NFR-10`, `NFR-11` | Undecided — Pending investigation | TBD (OS-sanctioned schedulers, foreground services, push triggers) | *None yet* |
| 10 | **Camera-based verification** | `FR-06`, `NFR-06`, `OQ-05` | Undecided — Pending investigation | TBD (on-device vision/face presence vs. simple selfie capture; deferred if post-V1) | *None yet* |
| 11 | **Testing** | Verification of `FR-01`–`FR-19`, `NFR-02`, `NFR-05`, `NFR-10` | Undecided — Pending investigation | TBD (unit, integration, and basic client/load testing tools matching approved stack) | *None yet* |
| 12 | **Deployment** | `NFR-01`, `NFR-08`, `NFR-09` | Undecided — Pending investigation | TBD (free/low-cost backend & DB hosting + mobile distribution method) | *None yet* |
| 13 | **Monitoring** | `FR-22` (future), `NFR-02`, `NFR-10` | Undecided — Pending investigation | TBD (structured logging, crash reporting, basic uptime checks) | *None yet* |

---

## 4. Comparison Template (Copy per Category in Milestone 2)

```markdown
### Category: <Name>
- **Status:** Pending investigation
- **Official Docs Checked:** <URLs and date checked>
- **Relevant Requirements:** <FR/NFR IDs>

| Criterion | Option A | Option B | Option C |
| :--- | :--- | :--- | :--- |
| Requirements Fit | | | |
| Advantages | | | |
| Disadvantages | | | |
| Development Complexity | | | |
| Cost (Free Tier & ~1,000 Users) | | | |
| Compatibility | | | |
| Deployment & Maintenance | | | |
| Limitations / Lock-in | | | |
| Future Scalability | | | |

- **Recommendation:** <Simplest suitable option and why>
- **Decision Reference:** <DEC-XXX in DECISIONS.md>
```
