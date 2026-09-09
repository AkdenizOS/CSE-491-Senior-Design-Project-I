# CSE 491 — Senior Design Project I

Akdeniz University · Computer Engineering (English) · Semester 7

**A week-by-week plan for getting a senior design project done**, built from the
official syllabus. Fifteen weeks, each with concrete deliverables.

Project I ends with a **working prototype**, not a finished product. Project II
completes it.

## Grading

| Component | Count | Weight |
|-----------|-------|--------|
| Assignment / seminar | 1 | 40% |
| Final | 1 | 60% |

## The plan

| # | Week | Deliverable | Note |
|---|------|-------------|------|
| 1 | Course introduction | Every deadline written down | [weeks/01](weeks/01-course-introduction.md) |
| 2 | Project ideas | Three candidate problems | [weeks/02](weeks/02-idea-generation.md) |
| 3 | Scope and success criteria | Aim, scope, users, measurable criteria | [weeks/03](weeks/03-scope-definition.md) |
| 4 | Literature review | Comparison of five similar systems | [weeks/04](weeks/04-literature-review.md) |
| 5 | Requirements analysis | 10 functional, 5 non-functional | [weeks/05](weeks/05-requirements-analysis.md) |
| 6 | System design | Architecture, ER diagram, wireframes | [weeks/06](weeks/06-system-design.md) |
| 7 | Technology selection | Decision table with reasons | [weeks/07](weeks/07-technology-selection.md) |
| 8 | **Interim report** | Report + presentation + work plan | [weeks/08](weeks/08-interim-report.md) |
| 9 | Repository setup | Running skeleton, CI green | [weeks/09](weeks/09-repository-setup.md) |
| 10 | Core components | Data layer, API, tests | [weeks/10](weeks/10-core-development.md) |
| 11 | User interface | Main workflows clickable | [weeks/11](weeks/11-ui-development.md) |
| 12 | Integration | First working version, deployed | [weeks/12](weeks/12-integration.md) |
| 13 | Testing | Tested against the week-3 criteria | [weeks/13](weeks/13-testing-and-fixes.md) |
| 14 | **Documentation** | Final report, repo, README, technical docs | [weeks/14](weeks/14-documentation.md) |
| 15 | **Demo** | Prototype presentation, Project II plan | [weeks/15](weeks/15-final-presentation.md) |

## How to use this repository

**1. Week 3 decides the grade.** Write measurable success criteria — 'response
under 200 ms', not 'fast'. Week 13 tests against exactly those, and the final
report is graded on whether you met them. Vague criteria in week 3 mean nothing to
show in week 15.

**2. Keep the out-of-scope list.** Writing down what the project is *not* doing is
what stops it from growing until it cannot be finished.

**3. Set up the repository in week 9, not week 14.** The GitHub repository, the
README and the technical documentation are graded deliverables. A clean history
built over six weeks looks nothing like one assembled the night before.

**4. Tick the deliverables** at the bottom of each week note as you go, and record
advisor meetings under `## My notes`.

**5. Test the README on a clean machine.** Someone must be able to clone and run
your project from it alone.

## Layout

| Path | What it holds |
|------|---------------|
| [`weeks/`](weeks/) | The 15-week plan with deliverables |
| [`docs/`](docs/) | Glossary |
| [`terms/`](terms/) | One folder per cohort |
| [`resources/syllabus/`](resources/syllabus/) | The official syllabus |

Put the project itself in its own repository — this one is for planning,
documentation and notes.

## Who changes what

| File | Who edits it | When |
|------|-------------|------|
| `weeks/NN-*.md` | **anyone** | Only when the course itself changes — a new topic, a better reading, a correction. Never for personal notes. |
| `docs/*.md` | **anyone** | When you learn something durable: a new exam pattern, a better source. |
| `terms/<your-term>/people/<you>/notes/week-NN.md` | **only you** | Every week. This is your notebook. |
| `terms/<your-term>/people/<you>/` | **only you** | Your assignments, projects, submissions. |
| `terms/<your-term>/course/` | **anyone in that term** | Slides, syllabus and lab sheets the instructor issued. |
| `exams/past/<term>/` | **anyone** | When you get hold of a new paper — blank or answered. Exam papers never go under `terms/`. |

Two students in different years never touch the same file except to improve the
shared plan — which is the point.

## Contributing

Create `terms/<YYYY>-<YYYY>-<term>/` with a `README.md` naming the advisor, the
team and the project, and link the project's own repository from it. Future
students benefit most from seeing what a real project's scope and timeline
actually looked like.
