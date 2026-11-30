# Syncro architecture

High-level description of how Syncro is put together. No implementation code is included in this repository.

## Design principles

- **Explainable end to end.** Every generated timetable can be traced: which constraints were active, why a session landed in a slot, and what a change would break.
- **Deterministic generation.** The same input data produces the same timetable on every run. This makes results reproducible and bugs debuggable.
- **Validation is independent of generation.** The validator does not trust the solver. Any timetable — generated, imported, or hand-edited — goes through the same checks.

## The four engines

### E1 — Generation

Builds the timetable. Sessions (lectures, labs) are modelled as variables over candidate time slots. Before solving, a domain pruner removes slots that can never work: faculty unavailable, room too small or wrong type, lab sessions that would straddle a break. The pruned problem is handed to an OR-Tools CP-SAT solver, which assigns every session a slot and room satisfying all hard constraints while optimising soft-constraint weights.

### E2 — Data & Configuration

Owns everything the solver needs to know: institutions (multi-tenant), departments, timing profiles (working days, slot durations, breaks), rooms and capacities, faculty, curriculum, and constraint definitions. Configuration is data, not code — a new university is onboarded by entering its structure, not by changing the solver.

### E3 — Validation & Quality

Checks timetables and scores them.

- Hard constraints: no faculty/room/section clashes, room capacity, faculty availability, lab contiguity (multi-slot labs must be consecutive), break rules.
- Soft constraints: student idle gaps, consecutive teaching hours, load balance. Each violation contributes to a numeric score, so two candidate timetables can be compared objectively and the solver can optimise against the same scoring.

### E4 — Interaction & Reporting

Everything users touch: role-based views (student, teacher, admin, coordinator, timetable designer), timetable exports, and an AI assistant powered by Gemini that accepts natural-language schedule commands ("move DBMS lab to Friday afternoon") and applies them through the same validation path as manual edits.

## Contracts between engines

| Contract | From → To | Carries |
| --- | --- | --- |
| C-A | E2 → E1 | The full scheduling problem: sessions, slots, rooms, faculty, constraints |
| C-B | E1 → E3 | A candidate timetable for validation and scoring |
| C-C | E3 → E4 | Validation report + quality scores for display and comparison |
| C-D | E4 → E2 | User edits and assistant commands, written back as configuration changes |

Because the contracts are fixed, each engine has its own test suite and can evolve without breaking the others. The backend test suite (210 tests) covers all four engines and the contract boundaries.

## Data model

85 tables in PostgreSQL, covering institutions, users and roles, curriculum, facilities, timing, constraints, solver runs, generated timetables, validation results, audit logs, and notifications.

## What is deliberately not here

- No source code, solver model details, or API schemas — those stay in the private repository.
- No performance claims beyond what has been measured.
