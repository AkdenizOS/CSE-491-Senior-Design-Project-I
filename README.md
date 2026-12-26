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

The table is the official syllabus. In **Fall 2026-2027** the
[course syllabus](resources/2026-2027-fall/CSE491_Senior_Design_Project_I_Syllabus_Fall_2026-2027.pdf) splits
the grade as follows; the first three components are entered as the midterm grade:

| Component | Weight | When |
|-----------|--------|------|
| Project proposal, written with the supervisor | 20% | Week 5 — due Oct 18, 2026 |
| Supervisor meeting records: 5 signed forms, 4% each | 20% | Weeks 2–13 |
| Midterm report and presentation | 20% | Week 8 |
| Final report, presentation and prototype demo | 40% | Week 15 / final exam period |

- **Supervisor meetings.** Five are mandatory. Each counts only with a
  [Supervisor Meeting Form](resources/2026-2027-fall/CSE491_Supervisor_Meeting_Form.docx) signed by the
  supervisor and uploaded to Teams within one week of the meeting. Teams deadlines:
  Meeting 2 Oct 16, Meeting 3 Oct 30, Meeting 4 Nov 13, Meeting 5 Nov 27.
- **Deadlines are firm.** A few days' delay was tolerated once, for the first form; later
  delays lower the grade. Only the group leader has to submit.
- **Midterm report.** Its assignment and details are announced on Teams separately.
- **TÜBİTAK 2209-A.** Groups are encouraged to apply with the CSE 491 proposal adapted to
  TÜBİTAK's sections; the content is entered directly into the application system (TYBS),
  and the group leader applies. No part of the grade depends on it.
- **Contact:** Res. Asst. Berk Ercin, on MS Teams — immediately for any group, topic or
  supervisor change.
- AI assistants are permitted if declared in the report; every line must be explainable
  in the defence. Commit history counts as evidence of individual contribution.

## The plan

| # | Week | Deliverable |
|---|------|-------------|
| 1 | Course introduction | Every deadline written down |
| 2 | Project ideas | Three candidate problems |
| 3 | Scope and success criteria | Aim, scope, users, measurable criteria |
| 4 | Literature review | Comparison of five similar systems |
| 5 | Requirements analysis | 10 functional, 5 non-functional |
| 6 | System design | Architecture, ER diagram, wireframes |
| 7 | Technology selection | Decision table with reasons |
| 8 | **Interim report** | Report + presentation + work plan |
| 9 | Repository setup | Running skeleton, CI green |
| 10 | Core components | Data layer, API, tests |
| 11 | User interface | Main workflows clickable |
| 12 | Integration | First working version, deployed |
| 13 | Testing | Tested against the week-3 criteria |
| 14 | **Documentation** | Final report, repo, README, technical docs |
| 15 | **Demo** | Prototype presentation, Project II plan |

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

**4. Tick the deliverables** in the plan above as you go, and record advisor
meetings in `assignments/<term>-<you>/`.

**5. Test the README on a clean machine.** Someone must be able to clone and run
your project from it alone.

## Layout

```
README.md        This page
course-info.md   Glossary (Turkish ↔ English)
exams/           Past papers (none collected yet) and how to add one
resources/       The official syllabus PDF; 2026-2027-fall/ (that term's course syllabus and the blank supervisor meeting form)
```

Put the project itself in its own repository — this one is for planning,
documentation and notes.

## Taking notes

Keep your notes in `assignments/<term>-<you>/`, one file per week, and never edit
someone else's folder.

## Notes — <Name> (<term>)
### Lecture
### Worked out by hand
### Questions
### Exam-worthy
```

Add your heading below the existing ones and never edit someone else's section —
different sections merge in git without conflicts. Your section is **yours**. The
shared plan at the top of the file is not — if the course changed, fix it there so
the next person gets the corrected version.

## Who changes what

| What | Who edits it | When |
|------|-------------|------|
| `course-info.md`, `exams/README.md` | **anyone** | When you learn something durable: a new exam pattern, a better source. |
| `assignments/<term>-<you>/` | **only you** | Your assignments, reports, submissions. Use a lowercase, hyphenated name — `2026-2027-fall-efe-kurucay`, not `Efe Kuruçay`. Material whose author is not known goes in `assignments/<term>-unattributed/`. |
| `resources/<term>/` | **anyone in that term** | Slides, syllabus and lab sheets the instructor issued — the same for everyone taking the course that term. |
| `exams/` | **anyone** | When you get hold of a new paper — blank or answered. Exam papers never go under `assignments/`. |

Two students in different years never touch the same file except to improve the
shared pages — which is the point. Several students in the same term work side by
side without ever touching the same file.

## Terms

What a real project's scope, timeline and outcome actually looked like is the most
useful thing a future student can read. When you take the course, add a row naming
the instructor, the advisor, the team and the project, and link the project's own
repository from it. Future students benefit most from seeing what a real project's
scope and timeline actually looked like.

| Term | Instructor | Schedule | Midterm | Final | Advisor / team / project | Notes |
|------|-----------|----------|---------|-------|--------------------------|-------|
| Fall 2026-2027 | Course assistant: Res. Asst. Berk Ercin | TBD | Week 8: report and presentation | Week 15: report, presentation and demo | Dr. Taha Yiğit Alkan / GiraffeGraph | [Lab lessons](https://akdenizos.org/lab/cse-491/); project documents in [assignments/2026-2027-fall-efe-kurucay/giraffegraph/](assignments/2026-2027-fall-efe-kurucay/giraffegraph/) |
