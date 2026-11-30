# Syncro

Multi-university academic timetable scheduling engine. Generates conflict-free timetables with a constraint solver, validates them against hard and soft constraints, and lets users adjust schedules through an AI assistant.

> This is a showcase repository. It contains documentation only — no source code. The implementation lives in a private repository.

## The problem

Building a university timetable by hand means juggling faculty availability, room capacity, lab contiguity, section batches, and break timings across departments. A single change can break dozens of slots, and manual verification misses clashes until classes collide.

## Approach

Syncro models the timetable as a constraint satisfaction problem and solves it with OR-Tools CP-SAT:

- **Solver (E1 Generation)** — CP-SAT model with domain pruning: each session's candidate slots are filtered before solving (faculty availability, room type/capacity, lab contiguity rules), so the solver searches a much smaller space. Generation is deterministic — the same input produces the same timetable.
- **Data & Configuration (E2)** — institutions define their own timing profiles, departments, rooms, faculty, and constraints. Multi-tenant: one deployment serves multiple universities.
- **Validation & Quality (E3)** — an independent validator checks any timetable (generated or hand-edited) against hard constraints (clashes, capacity, availability) and scores soft constraints (student gaps, consecutive teaching hours) so variants can be compared numerically.
- **Interaction & Reporting (E4)** — role-based views for students, teachers, admins, coordinators, and timetable designers, plus exports and an AI assistant (Gemini) that turns natural-language commands into schedule changes.

The four engines communicate through fixed contracts (C-A to C-D), so each can be tested and replaced independently. See [docs/architecture.md](docs/architecture.md).

## Architecture

```mermaid
flowchart LR
    subgraph E2["E2 Data & Configuration"]
        CFG[Institutions, timing profiles,<br/>rooms, faculty, constraints]
    end
    subgraph E1["E1 Generation"]
        PRUNE[Domain pruner] --> CPSAT[CP-SAT solver]
    end
    subgraph E3["E3 Validation & Quality"]
        VAL[Hard-constraint validator]
        SCORE[Soft-constraint scoring]
    end
    subgraph E4["E4 Interaction & Reporting"]
        UI[Role-based UI]
        AI[AI assistant - Gemini]
        EXP[Exports]
    end
    CFG -- C-A --> PRUNE
    CPSAT -- C-B --> VAL
    VAL --> SCORE
    SCORE -- C-C --> UI
    AI --> UI
    UI -- C-D --> CFG
```

## Stack

Python · FastAPI · OR-Tools CP-SAT · PostgreSQL · React · TypeScript · Gemini API

## Verified facts

- 210 backend tests passing (54 test files), run in CI on every push
- 85-table PostgreSQL schema
- CI pipeline: lint & typecheck, backend tests, frontend build & unit tests (93 tests), security scans (secret scan, dependency audits)
- 5 user roles: student, teacher, admin, coordinator, timetable designer

## Screenshots

[Screenshots to be added — see screenshots/]

## Status

Private implementation under active development. Built as a sellable multi-university product from an academic scheduling engine project at KLE Technological University.

## License

All Rights Reserved. See [LICENSE](LICENSE). This repository contains documentation and diagrams only; no source code is included or licensed for reuse.

## Contact

Yash Raj Srivastava · yashrajsrivas@gmail.com · Hubballi, India
