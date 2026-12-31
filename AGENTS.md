# AGENTS.md — Rules for AI Coding Agents

Every AI assistant or coding agent working on **HEYUU** must follow these rules without exception.

---

## 1. Before You Act

1. **Read project documentation first.** Before modifying any file, read [AI_CONTEXT.md](AI_CONTEXT.md), [docs/PROGRESS.md](docs/PROGRESS.md), [docs/DECISIONS.md](docs/DECISIONS.md), and the doc relevant to your task.
2. **Inspect existing code and repo state.** Always inspect the actual files and repository structure before proposing changes or reporting status. Never assume what exists.
3. **Respect the current phase.** Do not jump ahead into implementation, scaffolding, database schemas, or deployment before the prerequisite phase and user approval are complete.

## 2. Engineering & Architectural Discipline

4. **Follow approved decisions only.** Treat entries marked `Accepted` in [docs/DECISIONS.md](docs/DECISIONS.md) as binding. Do not treat `Proposed` or `Pending investigation` options as approved.
5. **Do not silently change the technology stack.** Never introduce, swap, or lock in frameworks, languages, databases, AI/voice providers, or hosting services without explicit user approval.
6. **Do not implement unrelated features.** Stay strictly within the scope of the approved task or requirement ID.
7. **Prefer simple, readable code.** This project is also a learning vehicle for a second-year B.Tech student. Avoid clever abstractions, premature optimisation, and overengineering.
8. **Avoid unnecessary dependencies.** Justify every new library or package (purpose, maintenance health, alternatives, risks) and get approval before adding it.
9. **Protect privacy and secrets.** Never hardcode, log, print, commit, or expose API keys, tokens, passwords, credentials, or private user data (audio, selfies, schedules, app usage). Use environment variables and least-privilege permissions.

## 3. Communication & Approval Gates

10. **Explain changes before implementation.** Clearly state what will change, why, which files are affected, and any trade-offs or risks.
11. **Ask for approval before major changes.** Always pause for explicit approval before changing architecture, adding dependencies, running scaffolding commands, creating schemas, modifying multiple unrelated modules, or resolving conflicts between requirements.
12. **Label certainty honestly.** Always distinguish between *confirmed*, *proposed*, *assumption*, *open question*, *approved decision*, *future improvement*, and *implemented functionality*.
13. **Do not commit or push without permission.** Never run `git commit`, `git push`, or destructive Git commands unless the user explicitly asks.

## 4. Verification & Documentation Hygiene

14. **Test what you implement.** Run relevant checks/tests for every approved code change.
15. **Report actual verification results.** State exactly what commands or checks were run and what passed, failed, or could not be executed. Never claim unverified functionality is working.
16. **Update documentation after approved changes.** Keep [docs/PROGRESS.md](docs/PROGRESS.md), [docs/DECISIONS.md](docs/DECISIONS.md), and any affected docs aligned with the real repository state.

---

## 5. Protocol for Implementing Any Functional Requirement

When implementing a requirement (after foundation setup is approved):

1. Read the relevant project documentation.
2. Identify the exact requirement ID (e.g., `FR-03`).
3. Review its acceptance criteria and business rules in [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).
4. Explain the proposed approach in plain language.
5. List the files and modules that will be created or modified.
6. Explain potential risks, edge cases, and security/privacy considerations.
7. **Wait for explicit user approval.**
8. Implement only the approved requirement.
9. Test and verify the implementation against the acceptance criteria.
10. Update relevant documentation (including [docs/PROGRESS.md](docs/PROGRESS.md)).

## 6. Protocol for Debugging

When investigating any bug or failure:

1. **Do not modify files before explaining the investigation.**
2. Explain what the error message or symptom means in clear terms.
3. Identify the most likely root cause.
4. Provide supporting evidence (logs, code path, reproduction steps).
5. List alternative possible causes worth ruling out.
6. Recommend the smallest appropriate fix.
7. Explain how to verify the fix.
8. Explain how to prevent the issue from recurring.
