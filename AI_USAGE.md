# AI_USAGE — Engineering diary

> How AI agents were used in this project. Updated **during** the work, session by session — not reconstructed at the end.
> Exported sessions live in [`docs/ai-sessions/`](docs/ai-sessions/).

---

## 1. Setup

| Item | Value |
|---|---|
| Implementation agent | Claude Code — version: _TODO_ |
| Model(s) in Claude Code | _TODO_ |
| Analysis and planning support | Claude (app), model Claude Opus 5.5 |
| Agent configuration | `CLAUDE.md`, `.claude/settings.json` (permissions and hooks), `.claude/skills/` — _to be created_ |
| Build | Gradle |
| Repository | Ruleset `protect-main`: pull request required on `main`, no bypass, merge commits only, no force push, no deletion. Secret scanning with push protection enabled |

## 2. Division of work

| Step | Agent | Me | Session |
|---|---|---|---|
| Reading the brief: requirements, gaps and differentiators | Claude (app) summarized the brief and listed gaps and differentiators | Reviewed the reading and set the scope | 01 |
| Repository setup | Claude (app) suggested the name and protections; changed the ruleset's merge methods in the browser after I signed in | Created the repository and the ruleset; approved each change | 01 |
| Decisions | Claude (app) asked structured questions with a recommended option for each | Made every decision (see section 3) | 01 |
| PRD and ADRs 0001–0006 | Claude (app) drafted them from my decisions | _TODO: review, edit and record what I changed_ | 01 |
| Spec | Claude (app) drafted it from the PRD and ADRs | _TODO: review, edit and record what I changed_ | 01 |

## 3. Decisions

| # | Agent suggestion | My decision | Reason | Reference |
|---|---|---|---|---|
| D-01 | Repository name `people-management-service` | `employee-management-service` | _TODO_ | — |
| D-02 | Protect `main` with a ruleset, 0 approvals, merge commits only | Accepted | The brief requires commit and PR history; working alone, nobody else can approve | Ruleset `protect-main` |
| D-03 | Spring Boot 4.2 with Java 21 | Accepted (Java 21 was my requirement) | _TODO_ | ADR-0002 |
| D-04 | One Gradle module per layer | Accepted | _TODO_ | ADR-0001 |
| D-05 | H2 by default, PostgreSQL in Docker | Accepted | _TODO_ | ADR-0003 |
| D-06 | Spring Events behind a port; Kafka later, if time allows | **Rejected:** Kafka from the start. The agent then suggested an in-process transport for the no-container profile; accepted | _TODO_ | ADR-0004 |
| D-07 | Outbox later, as a differentiator | **Rejected:** outbox from the start | _TODO_ | ADR-0004 |
| D-08 | `DELETE` deactivates (soft delete), idempotent; statuses `ACTIVE`/`INACTIVE`; search by department name; four uniqueness rules; paginated listing of active employees | Accepted | _TODO_ | ADR-0005, ADR-0006 |
| D-09 | Documentation in Portuguese | **Rejected:** English | _TODO_ | — |
| D-10 | Defaults the agent assumed without asking: UUID ids, Flyway, Problem Details, `/api/v1` | _TODO: accept or change_ | | ADR-0003, ADR-0006 |
| D-11 | Choices the agent made while drafting, without asking: `bootstrap` module; `application` may use `spring-tx`; `PLENO` instead of a translated level; `422` for missing references; `GET` by id for the three resources (beyond the brief) | `bootstrap`, `PLENO`, `422` and `GET` by id accepted. **`spring-tx` rejected:** the application layer stays framework-free; the agent then proposed an explicit `TransactionRunner` port, accepted | _TODO_ | ADR-0001, ADR-0006 |
| D-12 | Choices still pending my review: Kotlin DSL + version catalog; no Lombok or MapStruct; no personal data in logs; spec defaults (base package, events carrying ids only, field limits, outbox relay settings, separate `integrationTest` task, default sort) | _TODO: review each one_ | | ADR-0002, spec |

## 4. Interventions (at least 5)

<!-- Template — one per intervention:
### I-0X — short title
- **What the agent did:**
- **How I detected it:**
- **Fix:**
- **Prevention (what changed in the kit or guardrails):**
- **Evidence:** PR / commit / session
-->

## 5. Skill evolution

| Skill | Version | What changed | Why | Evidence |
|---|---|---|---|---|

## 6. Prompts and skills

### 6.1 Worked — _title_
<!-- prompt or skill quoted in full + why it worked -->

### 6.2 Worked — _title_

### 6.3 Failed — _title_
<!-- original version, what went wrong, rewritten version -->

## 7. Verification beyond agent-generated tests

## 8. What I did not delegate, and why

## 9. Numbers

| Metric | Value | How it was measured |
|---|---|---|
| Total time | _TODO_ | |
| % of code written by agents | _TODO_ | |
| Estimated cost | _TODO_ | |

## 10. What I would do differently

---

## Session timeline

| Session | Date | Goal | File |
|---|---|---|---|
| 01 | 2026-12-08 | Understanding the brief, gaps, plan, repository setup, decisions, PRD, ADRs and spec | `docs/ai-sessions/2026-12-08-01-understanding.md` |
