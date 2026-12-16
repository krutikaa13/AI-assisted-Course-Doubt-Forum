# BCSE301P Software Engineering Lab — Experiment 1
## Analysis and Identification of Suitable Process Models

> **Complete the highlighted placeholders before submission.** Do not claim a GitHub board, screenshot, tag, or file has been created until you have actually created and uploaded it.

| Item | Details |
|---|---|
| Name | [YOUR NAME] |
| Register number | [YOUR REGISTRATION NUMBER] |
| Project | AI-assisted Course Doubt Forum (Project 12) |
| Faculty | Prof. Anil Kumar K, SCOPE, VIT Vellore |
| Date of experiment | [DATE OF LAB] |
| Repository | [PASTE YOUR GITHUB REPOSITORY URL] |
| Experiment tag | `exp1-final` (create this tag after final upload) |

## Aim

To study the characteristics of the AI-assisted Course Doubt Forum and select, with written justification, the most suitable software process model for developing it.

## Tools used

- Microsoft Word / LibreOffice Writer: report preparation [add version].
- Microsoft Excel / LibreOffice Calc: weighted decision matrix [add version].
- Git and GitHub: repository and project board [add version if known].
- diagrams.net (draw.io): planned wireframes for Sprint 0, if created.

## Brief theory

A software process model describes the activities, their order and the outputs followed by a team while developing software. No single model is best for every project. The choice depends on requirement stability, technical risk, delivery needs and the availability of users for feedback.

Classical models such as Waterfall and V-Model use more sequential phases and are suitable when requirements are stable. Evolutionary models such as Incremental, Prototyping and Spiral develop the system in stages; Spiral gives special attention to risk analysis. Agile approaches such as Scrum and Extreme Programming (XP) use short development cycles, feedback and frequent improvement. A weighted decision matrix helps compare models against project-specific criteria rather than selecting one based only on preference.

## 1. Project title, team members and roles

**Project title:** AI-assisted Course Doubt Forum (Project 12).

| Name | Registration number | Role |
|---|---|---|
| [YOUR NAME] | [YOUR REGISTRATION NUMBER] | Solo project: product owner, architect, quality lead, Scrum master and repository owner |

As this is being prepared as an individual project, I will perform the responsibilities of the four roles at different stages. For example, I will review diagrams separately after completing them and compare them with the project scope and earlier experiment outputs.

**Note:** The lab manual describes team-based work. Confirm with the faculty that an individual/solo submission is permitted. If this is actually a team project, replace this section with all team members and their agreed roles.

## 2. Project description

The AI-assisted Course Doubt Forum is a web application where students post doubts under a course and topic and receive answers from faculty members, teaching assistants (TAs), or an external AI service. The AI service prepares a draft answer, but the draft is not shown to students immediately. A TA or faculty member first reviews it by approving, editing or rejecting it. Faculty and TAs can also answer doubts directly and mark the best answer.

The system aims to prevent questions from getting lost in class group chats and to reduce the risk of publishing incorrect AI-generated answers without human review.

### Actors

| Actor | Responsibilities |
|---|---|
| Student | Posts doubts, searches earlier doubts, reads approved answers, upvotes answers and marks a doubt as resolved |
| Faculty | Answers doubts, moderates AI replies, creates courses and topics, and marks the best answer |
| Teaching assistant (TA) | Answers doubts, reviews the moderation queue, and flags unclear or duplicate doubts |
| AI service (external system) | Receives a doubt and returns a draft answer |

**Feature adding design depth:** Human moderation before an AI-generated answer is shown to students.

**Scope for the semester:** Posting doubts, AI draft generation, moderation queue (approve/edit/reject), publishing answers, search and notifications.

**Out of scope:** Video lectures, grading, attendance and live chat.

## 3. Project characteristics

Each factor is rated from 1 (low) to 5 (high).

| Factor | Rating | Reason |
|---|---:|---|
| Requirement clarity | 3 | The basic forum functions are clear, but moderation rules and review time still need clarification. |
| Expected requirement change | 4 | Students and TAs may request changes such as tags, anonymous posting or a different moderation flow after trying the system. |
| Technical risk | 4 | The project depends on an external AI service that may return incorrect answers, respond slowly or enforce rate limits. |
| Need for early delivery | 4 | A usable doubt forum would be valuable before examinations, even if advanced features are added later. |
| Availability of users for feedback | 4 | Classmates and a TA may be available to review the interface and provide feedback. |
| Need for formal documentation or compliance | 3 | There are no stated formal regulatory requirements, but student data and consistency across later models need attention. |

## 4. Models considered

1. **Waterfall:** Development phases are completed in sequence. It is suitable when requirements are stable, but changes later can be expensive.
2. **Incremental:** The system is delivered in planned parts, such as doubt posting first, AI drafts next and moderation after that. The architecture needs early planning.
3. **Prototyping:** A quick prototype helps clarify unclear requirements, especially interface requirements. A throwaway prototype should not be mistaken for the final product.
4. **Spiral:** Development proceeds through repeated cycles of planning, risk analysis, engineering and evaluation. It is useful for high-risk projects but can be heavy for a small individual project.
5. **Scrum (Agile):** Work is organised into fixed-length sprints with a backlog, review and retrospective. It supports changing requirements and feedback, but needs tailoring for an individual project.
6. **Extreme Programming (XP):** Agile engineering practices include test-first development, continuous integration, refactoring and small releases. Pair programming is not practical for an individual developer.

The V-Model was not shortlisted because this project is not described as safety-critical. RUP was not shortlisted because its process may be too heavy for this small project. Kanban was not shortlisted because the work is being planned around fixed lab deliverables and experiment deadlines.

## 5. Weighted decision matrix and calculation

Weights total 100. Scores range from 1 (poor fit) to 5 (very good fit), based on this project.

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | Scrum | XP |
|---|---:|---:|---:|---:|---:|---:|---:|
| Handles changing requirements | 20 | 1 | 3 | 4 | 4 | 5 | 5 |
| Early working release | 15 | 1 | 4 | 2 | 2 | 5 | 4 |
| Frequent user feedback | 15 | 1 | 3 | 5 | 3 | 5 | 4 |
| Risk control (AI service, wrong answers) | 20 | 2 | 3 | 3 | 5 | 4 | 4 |
| Fits a solo developer | 15 | 3 | 4 | 3 | 1 | 3 | 2 |
| Documentation and traceability | 15 | 5 | 3 | 2 | 4 | 2 | 2 |
| **Weighted score (out of 5)** | **100** | **2.10** | **3.30** | **3.20** | **3.30** | **4.05** | **3.60** |

Formula:

`Weighted score = SUM(weight × model score) / 100`

Example for Scrum:

`(20×5 + 15×5 + 15×5 + 20×4 + 15×3 + 15×2) / 100 = 405 / 100 = 4.05`

The accompanying workbook `exp1-decision-matrix.xlsx` contains the same scores and formula-based weighted totals.

## 6. Selected model and justification

**Decision:** Scrum, tailored for one developer, with a one-week prototyping sprint (Sprint 0) at the start and an early risk check for the AI service. I will also borrow suitable XP practices such as writing tests first where practical and committing small changes frequently.

Scrum received the highest weighted score (4.05/5), followed by XP (3.60/5).

Reasons related to this project:

1. **Requirements may change:** The moderation workflow is not fully known. TA and faculty feedback may lead to changes in how drafts are reviewed. Scrum allows backlog items to be revised between sprints.
2. **Early delivery matters:** A basic version that supports doubt posting and human answers can be delivered before adding AI drafts and moderation features.
3. **Users can provide feedback:** Classmates and a TA can review sprint outputs, and their feedback can become backlog items.
4. **Technical risk can be checked early:** The external AI service is a major technical risk. A small technical investigation (spike) in an early sprint can test its response quality, latency and rate limits.

Scrum scored lower for solo fit and documentation. The tailoring below addresses these limitations. Prototyping scored well for user feedback, so a short prototype sprint is included at the beginning.

## 7. Tailoring: iteration length, ceremonies, artefacts and tools

| Item | Decision |
|---|---|
| Iteration length | Two-week sprints; Sprint 0 is one week. |
| Sprint 0 | Prepare low-fidelity wireframes for the ask-a-doubt screen, answer list and moderation queue. Show them to a few classmates and a TA if available. The prototype is for requirement clarification and will be discarded rather than treated as production code. |
| Sprint planning | At the start of each sprint, select backlog items and write a sprint goal. |
| Daily check | Since this is an individual project, keep a short daily note: work completed, next task and blockers. |
| Sprint review | Demonstrate the result to classmates or a TA if available. Record feedback as backlog items. |
| Retrospective | At the end of each sprint, record one thing to continue and one thing to improve in `docs/retro.md`. |
| Definition of done | Work is saved in the repository; relevant tests and diagrams are updated; outputs are exported; and changes are checked against the agreed project scope. |
| Board | GitHub Projects with Backlog, Sprint, In progress, Review and Done columns. |
| Tools | GitHub, diagrams.net (draw.io), ProjectLibre, Excel/Calc and MySQL Workbench where required by later experiments. |

### Artefacts planned for Experiments 2–10

| Experiment | Planned artefact |
|---:|---|
| 2 | Work breakdown structure, ProjectLibre plan and Gantt chart |
| 3 | ER diagram and `schema.sql` |
| 4 | Data flow diagrams and data dictionary |
| 5 | State and activity diagrams, including moderation flow |
| 6 | Use case diagram and class diagram |
| 7 | Sequence and collaboration diagrams |
| 8 | Architecture diagram |
| 9 | Test plan and test cases |
| 10 | User interface design |

## 8. Risks of the chosen model and mitigation

| Risk | Mitigation |
|---|---|
| Scrum is designed for teams, while this is an individual project | Ask a classmate or faculty member for occasional review and use a review checklist. |
| Ceremonies may be skipped | Schedule planning, review and retrospective activities and keep brief notes. |
| Scope creep from additional ideas | Add new ideas to the backlog first. Do not add them to a sprint without considering the time and scope impact. |
| Documentation may fall behind implementation | Include updates to relevant diagrams and documents in the definition of done. |
| AI service may return poor answers, be slow or reach rate limits | Test the service early. Keep AI drafts hidden until human approval and define a fallback when the service is unavailable. |
| Sprint 0 prototype may be reused as production software | Label it as a prototype and discard it after it has served its requirement-clarification purpose. |

## Procedure followed

1. Described the project and listed its actors.
2. Rated the six project factors from 1 to 5.
3. Shortlisted six process models from the lab manual.
4. Selected weights for six decision criteria, adding up to 100.
5. Scored each model from 1 to 5 against each criterion.
6. Calculated weighted scores using the formula in the lab manual.
7. Selected the highest-scoring model and described how it would be tailored.
8. Identified risks and mitigation steps.

**Deviation:** The report is prepared as an individual-project version. Therefore, the criteria weights were selected individually rather than agreed by a team, and Scrum roles and events have been adapted. Confirm that this deviation is accepted by the faculty.

## Consistency check against earlier experiments

This is Experiment 1, so there are no earlier experiment outputs to compare. The project scope, actors and human-moderation feature defined here will be used as the baseline for Experiments 2–10. Later diagrams should remain consistent with this section.

## Result

The AI-assisted Course Doubt Forum was assessed using six project characteristics and six candidate process models. Scrum received the highest weighted score of 4.05 out of 5. The project will therefore use Scrum adapted for individual work, with a one-week prototyping Sprint 0, two-week iterations, early testing of the AI service and regular updates to relevant documentation.

## Repository links and supporting files

- GitHub repository: [PASTE REPOSITORY URL]
- GitHub Projects board: [PASTE BOARD URL]
- Experiment 1 tag/release: [PASTE TAG OR RELEASE URL AFTER CREATING IT]
- Decision matrix: [Open `exp1-decision-matrix.xlsx`](exp1-decision-matrix.xlsx)
- Product backlog: [Open `product-backlog.md`](product-backlog.md)
- Board screenshot: [Open board screenshot](exp1-evidence/exp1-github-board.png) — add after capturing and uploading it.
- Prototype source and export: add links only if you actually create and upload the prototype.

## Deliverables checklist

| Deliverable | Status | Repository location |
|---|---|---|
| Process-model report | To upload | `docs/exp1-process-model.md` |
| Decision matrix spreadsheet | To upload | `docs/exp1-decision-matrix.xlsx` |
| Product backlog | To upload | `docs/product-backlog.md` |
| GitHub Projects board with at least 10 user stories | To create | GitHub Projects board URL |
| Board screenshot | To capture and upload | `docs/exp1-evidence/exp1-github-board.png` |
| Final tag | To create | `exp1-final` |

## AI-use declaration

Complete this declaration truthfully before submission:

I used [NAME OF AI TOOL(S), IF ANY] for [DESCRIBE THE HELP RECEIVED, such as explaining process models, reviewing wording or checking calculations]. I personally reviewed the suggestions and changed [DESCRIBE YOUR ACTUAL CHANGES]. I checked the decision-matrix scores and can explain the criteria, ratings and final selection. The project models and submitted work have been reviewed by me, and I can explain them during the viva.

## Appendix A: Initial product backlog

The following twelve user stories are proposed as the initial backlog. Add them to the GitHub Projects board and update their status according to actual progress.

| ID | User story | Actor | Priority | Acceptance criteria |
|---|---|---|---|---|
| US-01 | As a student, I want to post a doubt under a course and topic so someone can answer it. | Student | High | Doubt title, description and topic are saved and listed. |
| US-02 | As a student, I want to search earlier doubts so I do not repeat an already answered question. | Student | High | Keyword or topic search shows matching doubts and their status. |
| US-03 | As a faculty member, I want to create a course and its topics so doubts are organised. | Faculty | High | Course and topics can be created and made available to students. |
| US-04 | As a TA, I want to answer a doubt directly so students get help quickly. | TA | High | Answer is saved and displayed with the TA's name. |
| US-05 | As the system, I want to send a new doubt to the AI service so a draft answer is prepared. | AI service | High | Draft is saved as pending moderation; timeout is handled. |
| US-06 | As a TA, I want a moderation queue of AI drafts so I can review them before students see them. | TA | High | Drafts remain hidden from students until approved. |
| US-07 | As a TA or faculty member, I want to approve, edit or reject an AI draft so only reviewed answers are published. | TA / Faculty | High | Approval publishes; edit saves changes; rejection records a reason. |
| US-08 | As a student, I want a notification when my doubt is answered so I do not keep checking. | Student | Medium | Email or app notification is sent when an answer is published. |
| US-09 | As a student, I want to mark a doubt resolved and upvote helpful answers. | Student | Medium | Resolved status is recorded and answers can be sorted by upvotes. |
| US-10 | As a faculty member, I want to mark one answer as best so students can identify the accepted answer. | Faculty | Medium | One best answer per doubt is highlighted. |
| US-11 | As a TA, I want to flag an unclear or duplicate doubt so the student can improve it. | TA | Low | Flag displays a message or link to the duplicate. |
| US-12 | As a faculty member, I want simple statistics so I can see how the forum and AI are performing. | Faculty | Low | Counts per course and the share of AI drafts approved, edited and rejected are shown. |

## Appendix B: Viva preparation

1. **Why is Waterfall a poor fit for many web applications?** Requirements often change as users try the application. Waterfall makes late changes costly and users may not see working software until late.
2. **How does the V-Model link development and testing?** Each development level has a corresponding test level: requirements with acceptance testing, system design with system testing, architecture with integration testing and detailed design with unit testing.
3. **Incremental versus iterative development?** Incremental development adds features in pieces. Iterative development improves an existing solution through repeated cycles and feedback. A project can use both.
4. **Why is risk analysis central to Spiral?** Each cycle identifies and evaluates risks before major effort is spent, making it useful for high-risk projects.
5. **When should a prototype be discarded?** When it was built quickly to clarify requirements and has shortcuts or poor structure that should not become production software.
6. **Name the Scrum roles, events and artefacts.** Roles: Product Owner, Scrum Master and Developers. Events: Sprint, Sprint Planning, Daily Scrum, Sprint Review and Sprint Retrospective. Artefacts: Product Backlog, Sprint Backlog and Increment.
7. **Which XP practices support quality?** Test-first development, pair programming, continuous integration, refactoring, simple design, small releases and coding standards.
8. **Can process models be combined?** Yes. This project combines Scrum with a prototyping Sprint 0 and borrows early risk checking from Spiral and test-first practices from XP.
