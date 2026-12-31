# HEYUU

**HEYUU — A Proactive AI-Powered Personal Assistant**  
*Your day. Your way.*

> **Project Status:** Documentation Milestone (Pre-Implementation)  
> No application code, backend, database, or technology stack has been initialised or approved yet. All features listed below are **planned/proposed**, not implemented.

---

## Overview

HEYUU is a proactive, voice-first AI personal assistant designed to help college students overcome unrealistic planning, improve discipline, manage their time, and stay consistent with their daily goals.

Unlike traditional productivity apps that passively wait for user input, HEYUU aims to act like a friendly, supportive companion that understands the student, initiates conversations, challenges unrealistic expectations, negotiates achievable plans, and adapts based on observed behaviour.

## Problem Statement

College students frequently create daily schedules but fail to follow them. Existing tools—calendars, alarms, to-do lists, and habit trackers—primarily focus on planning and reminders rather than execution and personalised accountability.

> **Hypothesis (Requires Validation):** Unrealistic planning is one of the major reasons students fail to maintain consistency. This is treated as a working hypothesis to be validated with real student users, not an established fact.

## Project Objectives

- Bridge the gap between daily planning and actual execution for college students.
- Help students spot unrealistic schedules before they commit to them.
- Provide proactive, respectful, voice-first reminders and accountability.
- Observe real habits over time to personalise recommendations without requiring intrusive monitoring or machine learning model training for V1.
- Build a maintainable, privacy-respecting application that a solo student developer can fully understand, explain, and evolve beyond V1.

## Target Users

**Primary Users (V1 Focus):**
- College students struggling with discipline.
- Students who create unrealistic schedules.
- Students struggling with time management.
- Students who frequently fail to complete planned activities.
- Students who need personalised accountability.

**Future Potential Users (Out of Scope for V1):**
- Working professionals, developers, fitness enthusiasts, defence aspirants, and entrepreneurs.

## Proposed Core Features

> None of the features below are implemented yet. See [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) for detailed requirements, priorities, and acceptance criteria.

- **Initial Conversational Assessment** — Friendly onboarding chat to learn routine, sleep schedule, college timings, goals, study habits, commitments, challenges, and communication style.
- **Seven-Day Learning Period** — Rule-based observation of planned vs. completed tasks, study duration, missed sessions, breaks, adherence, reminder responses, and user feedback.
- **Intelligent Daily Planning** — Proactive next-day planning via voice or text, spotting unrealistic plans, negotiating achievable alternatives, and requiring user approval for significant changes.
- **Smart Wake-Up Alarms** — Personalised alarms and audio messages, optional live selfie wake-up verification, optional wake-up activities, accessible dismissal, and a morning summary.
- **Proactive Voice Assistance** — Context-aware check-ins and reminders that respect quiet hours and adapt to user preferences.
- **Session Tracking** — Start, pause, resume, complete, break logging, optional permission-based app usage tracking, occasional voice check-ins, and post-session reflections.
- **Adaptive Accountability** — Friendly, data-backed observations about recurring habits and suggestions for more realistic routines.
- **Productivity Reports** — Daily and weekly summaries covering planned, completed, and missed activities, durations, adherence, patterns, and suggestions.

## Current Project Status

- **Current Phase:** Documentation milestone (between Discovery/Requirements baseline and Technology Investigation).
- **Implemented Functionality:** None yet.
- **Technology Stack:** Undecided (`Android-first` is a proposed direction pending investigation and approval).
- **Next Recommended Phase:** Review and approve the initial documentation, resolve high-priority open questions (V1 scope, Administrator role, platform direction), then begin [Technology Investigation](docs/TECH_STACK.md).

See [docs/PROGRESS.md](docs/PROGRESS.md) for the live, verified record of progress.

## Documentation Navigation

| File | Purpose |
| :--- | :--- |
| [README.md](README.md) | Project overview, status, and navigation (this file) |
| [AI_CONTEXT.md](AI_CONTEXT.md) | Concise onboarding context for new AI assistants |
| [AGENTS.md](AGENTS.md) | Working rules and guardrails for all AI coding agents |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | Full SRS: actors, FR-01–FR-23, NFR-01–NFR-12, rules, scope, open questions |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Conceptual architecture, components, entities, lifecycles, and risks |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | Technology investigation tracker (all categories currently undecided) |
| [docs/BEST_PRACTICES.md](docs/BEST_PRACTICES.md) | Stack-agnostic engineering, security, testing, and workflow guidelines |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Decision log for confirmed, proposed, and pending decisions |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Proposed 10-milestone roadmap separating V1 from future work |
| [docs/PROGRESS.md](docs/PROGRESS.md) | Accurate tracker of completed, active, and pending tasks |

## Setup Instructions

> **Placeholder — Not Yet Applicable.**  
> No project scaffolding, dependencies, or environment configuration exist yet. Verified setup and run commands will be documented here after the technology stack and architecture are approved and Milestone 4 (Project Foundation Setup) is completed.

## Developer & Mentorship Context

HEYUU is developed by a solo second-year B.Tech student aiming to ship a realistic V1 (~1 month) while deeply understanding every architectural decision, module, and line of code. Decisions favour simplicity, clarity, privacy, low hosting cost, and long-term maintainability over premature optimisation.
