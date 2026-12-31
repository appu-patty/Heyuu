# Engineering Best Practices — HEYUU

> **Status:** Stack-Agnostic Baseline  
> Framework- or language-specific conventions will be added only after the technology stack is approved in [TECH_STACK.md](TECH_STACK.md).

---

## 1. Code Readability
- Optimise for clarity over cleverness—you should be able to read and explain every module months later.
- Keep functions small, focused on a single job, and easy to follow from top to bottom.
- Comment *why* a non-obvious decision or trade-off exists, not *what* the code literally does.

## 2. Naming Conventions
- Use descriptive, domain-accurate names (e.g., `approveDailySchedule`, `quietHoursWindow`, `sessionBreak`).
- Avoid vague abbreviations, single-letter names (outside trivial loop counters), or misleading names.
- Stay consistent with terminology defined in [REQUIREMENTS.md](REQUIREMENTS.md) and [ARCHITECTURE.md](ARCHITECTURE.md).

## 3. Separation of Concerns
- Keep UI/presentation logic separate from business rules, data storage, and external API clients.
- Enforce deterministic business rules (time conflicts, quiet hours, user ownership, metric calculations) in dedicated application logic—never rely solely on UI checks or LLM prompts.

## 4. Modular Development
- Group code by clear feature or responsibility boundaries (matching the conceptual modules in [ARCHITECTURE.md](ARCHITECTURE.md)).
- Avoid giant "god files" and avoid premature micro-packages or unnecessary abstraction layers.
- Build thin adapters around external services (LLM, STT, TTS, push notifications) so providers can be swapped cleanly.

## 5. Error Handling
- Never swallow errors silently or show raw stack traces to students.
- Use clear, recoverable user messages (especially for voice/network/AI timeouts) with safe fallbacks (text mode, local alarm tone, cached state).
- Handle failure paths explicitly: timeouts, missing permissions, offline state, malformed AI responses, and duplicate sync requests.

## 6. Input Validation
- Validate all external inputs at system boundaries (user forms, voice transcripts, API payloads, **and AI model outputs**).
- Enforce sane limits (lengths, time ranges, durations, schedule bounds) and reject invalid state transitions (e.g., pausing a completed session).

## 7. Privacy and Security
- Enforce per-user access control on every backend read and write (`NFR-05`); never trust client-supplied user IDs as proof of identity.
- Request permissions (camera, microphone, app usage) only when needed, with clear explanations of why (`NFR-06`).
- Practise data minimisation: collect only what serves a clear feature, and avoid storing raw selfies or voice audio unnecessarily.
- Never treat optional verification signals (selfies, session duration) as infallible proof.

## 8. Environment Variable Management
- Keep all secrets, API keys, and environment-specific URLs out of source code and version control.
- Maintain a committed example file (with placeholder names only, never real values) once Milestone 4 begins.
- Fail fast on startup if required configuration is missing.

## 9. Logging
- Use structured, readable logs with clear severity levels (`debug`, `info`, `warn`, `error`).
- Include useful context (operation name, request/correlation ID, error category) without logging secrets, passwords, tokens, raw audio, selfies, or full private journal entries.

## 10. Testing
- Prioritise high-value tests for core logic first: schedule realism checks, quiet-hours logic, reminder caps, session state transitions, metric calculations, and user data isolation (`NFR-05`).
- Test offline and failure edge cases for alarms and active session recovery (`NFR-04`, `NFR-10`).
- Report real test commands and actual results—never assume code works without running it.

## 11. Documentation
- Keep documentation close to reality: update [PROGRESS.md](PROGRESS.md), [DECISIONS.md](DECISIONS.md), and relevant specs right after approved changes.
- Avoid duplicating the same detailed spec in multiple files—link to the single source of truth instead.
- Label drafts, proposals, and unvalidated assumptions clearly.

## 12. Git Workflow
- Initialise and commit only when explicitly approved (see [AGENTS.md](../AGENTS.md)).
- Keep commits small, focused, and paired with clear messages stating *what* changed and *why*.
- Never commit secrets, local caches, build artefacts, or temporary test dumps.

## 13. Dependency Management
- Every dependency adds maintenance, security, and learning overhead—keep the list small.
- Before adding a package, verify it is actively maintained, compatible with the approved stack, properly licensed, and not easily replaced by simple built-in code.

## 14. AI-Assisted Development
- Understand every change before approving it; ask for explanations whenever code feels unfamiliar.
- Provide focused, requirement-scoped prompts (referencing `FR-XX` and acceptance criteria) instead of asking an AI to build the whole app at once.
- Review generated code carefully for hidden assumptions, unhandled errors, security gaps, hallucinated APIs, and unnecessary complexity.
- Always treat AI suggestions as drafts to be verified, tested, and understood.
