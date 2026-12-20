# 🎓 TQRS — Taibah Quality and Reporting System

![Stack](https://img.shields.io/badge/stack-React%20%7C%20ASP.NET%20Core%20%7C%20PostgreSQL-blue?logo=react&logoColor=white)
![Status](https://img.shields.io/badge/status-completed-brightgreen)
![AI](https://img.shields.io/badge/AI-Claude%20API-8A2BE2?logo=anthropic&logoColor=white)
![Languages](https://img.shields.io/badge/UI-Arabic%20%7C%20English-success)

> A web-based platform that automates the full academic quality reporting cycle at Taibah University — from defining program outcomes to the signed-off final course report.

📅 **Completed:** December 2026
🎓 **Graduation Project (2)** — College of Computer Science and Engineering, Taibah University

---

## 📌 Overview

This repository documents the design and implementation of the **Taibah Quality and Reporting System (TQRS)** — a web-based platform built to replace the manual academic quality reporting process at Taibah University with one integrated system.

The existing process is handled through **OneDrive, email, and in some cases paper files**. A requirements survey sent to the College of Computer Science and Engineering (**22 responses**) identified the biggest pain points as **delayed review and feedback (16/22)** and **repeated data entry (12/22)**, followed by unclear submission requirements and lost files.

TQRS covers the whole cycle in one place: the Head of Department defines **Program Learning Outcomes (PLOs)**, the Course Manager defines **Course Learning Outcomes (CLOs)** and maps each CLO to its PLO, Faculty members enter or **scan** student marks and submit a section report, and the Course Coordinator approves or returns those reports before combining them into the final course report. **CLO attainment is calculated automatically**, and the system ships in **both Arabic and English**.

---

## 🏗️ Architecture Diagram

<img width="1195" height="681" alt="Three-Tier Architecture" src="screenshots/architecture-three-tier.png" />

The system follows a **three-tier architecture**, with an external AI service attached to the application tier only.

**Request flow**

- **Inbound:** Browser (React SPA) → HTTPS → ASP.NET Core Web API on Render → Entity Framework Core → PostgreSQL on Supabase
- **Authentication:** Employee ID → email lookup → Supabase Auth → access token → token validated by the API on every request
- **AI:** React → ASP.NET Core API → Claude API → API → React

The presentation tier **never contacts the database or the Claude API directly** — all traffic passes through the application tier, which keeps the API key on the server and the data layer hidden from the browser.

| Tier | Technology | Responsibility |
|---|---|---|
| Presentation | React + Vite, JSX, CSS, React Router | UI for all five roles, Arabic/English switching |
| Application | ASP.NET Core Web API (.NET 10, C#) on Render | Business logic, CLO calculation, review workflow, authorization |
| Data | PostgreSQL + Supabase Auth on Supabase Cloud | All system data and user login |
| External | Claude API (Haiku) by Anthropic | Cover-page scanning and report suggestions |

**Why three tiers:** the data layer is isolated from the browser, tiers scale and deploy independently, and the team could work on front end, back end, and database in parallel.

---

## 👥 Roles and Authorization

TQRS serves **five roles**, each with its own interface. Roles live in a separate `Roles` table linked to `Users`, so permissions change without touching the class hierarchy.

| Operation | Admin | HOD | Course Manager | Course Coordinator | Faculty |
|---|:---:|:---:|:---:|:---:|:---:|
| Manage user roles and teaching assignments | ✅ | | | | |
| Manage PLOs and PLO versions | | ✅ | | | |
| Manage CLOs, assessments and CLO–PLO mapping | | | ✅ | | |
| Enter student marks / scan exam cover pages | | | ✅ | ✅ | ✅ |
| Write the section report | | | ✅ | ✅ | ✅ |
| Approve or reject faculty reports | | | | ✅ | |
| Create the final course report | | | | ✅ | |
| View final reports | | ✅ | | ✅ | |

Higher academic roles inherit the Faculty interfaces on top of their own, since a Course Coordinator or Course Manager also teaches sections.

---

## ⚙️ System Components

| Layer | Component | Details |
|---|---|---|
| Front end | React SPA | All pages for the five roles; React Router for client-side navigation |
| Front end | Vite + npm | Dev server with instant reload, production build, front-to-back wiring |
| Back end | ASP.NET Core Web API | .NET 10 / C# — business rules, validation, workflow state |
| Back end | Entity Framework Core + Npgsql | Database access through C# classes instead of hand-written SQL |
| Back end | QuestPDF | Generates the faculty section reports and final course report as PDF |
| Data | PostgreSQL (Supabase) | 14 core tables plus 6 linking tables |
| Data | Supabase Auth | Email/password verification and access token issuing |
| AI | Claude API (Haiku) | Vision for cover-page scanning, text for report suggestions |
| Hosting | Render | Hosts both the React front end and the Web API; auto-deploys from GitHub |
| Tooling | VS Code, ClickUp, GitHub | Development, task tracking, version control |

---

## 🎯 Key Features

- ✅ **Automatic CLO attainment calculation** — faculty enter marks once, results are derived
- ✅ **AI exam cover-page scanning** — upload scanned pages, marks are extracted and filled in for review
- ✅ **AI report suggestions** — "Suggest with AI" drafts comments and recommendations from real CLO results
- ✅ **Full review workflow** — submit → pending review → approved/rejected with a mandatory rejection reason
- ✅ **CLO → PLO mapping** — every course outcome ties back to a program outcome
- ✅ **Versioned PLOs** — only one version active per program, with change reason, effective date, and history
- ✅ **Role-based access control** across five distinct interfaces
- ✅ **PDF export** of section reports and the final course report
- ✅ **Bilingual UI** — Arabic and English, switchable from the login page
- ✅ **Grade protection** — CLOs and assessment tools with recorded marks cannot be deleted or silently altered

---

## 🏗️ Build Phases

1. **Planning** — project goals set, tasks split across the six-member team and tracked in **ClickUp**
2. **Tool evaluation** — trialled candidate frameworks and services, selected React + ASP.NET Core + Supabase
3. **Front-end development** — built the interface pages for all five roles
4. **Database creation** — ER model converted to schema, tables and relationships created on Supabase
5. **Back-end development** — Web API with the business rules, workflow state machine, and CLO calculation
6. **Integration** — front end wired to the API, API wired to PostgreSQL and the Claude API
7. **Testing** — test cases per role, one end-to-end scenario, and a usability survey with faculty
8. **Documentation** — full project report with UML, data models, and results
9. **Poster & presentation** — project poster and slides prepared for the committee
10. **Discussion** — presented to the committee

Development followed the **Waterfall model**, with verification checkpoints between phases so issues were resolved before moving on.

---

## 🧮 Core Logic — CLO Attainment

The central calculation in the system. For each CLO in a section:

```
totalCloMark(clo)      = Σ cloMark of every assessment linked to that CLO

studentPercent(s, clo) = ( Σ marks of student s for that CLO / totalCloMark(clo) ) × 100

attainment(clo)        = average( studentPercent(s, clo) for all students in section )
                         rounded to 1 decimal place
```

If no marks are found for a CLO, attainment is returned as `0`. The result set handed to the report is a list of `{ sectionCode, cloCode, cloDescription, attainment }`.

**Design decision — precomputed marks:** the `StudentMark` table stores each student's mark per assessment *per CLO*. Strictly this is redundant, since CLO results could be recomputed from assessment data on demand. It was added deliberately to **trade storage for speed**, so opening a report reads results instead of recalculating them every time.

---

## 🗄️ Data Model

<img width="1195" height="681" alt="ER Diagram" src="screenshots/er-diagram.png" />

The academic hierarchy runs **Colleges → Departments → Programs → PLO Versions → PLOs**, and in parallel **Programs → Courses → CLOs → Sections → Assessments → Student Marks**. Reports attach to a Program, a Course, or a Section.

<img width="1195" height="681" alt="Schema Diagram" src="screenshots/schema-diagram.png" />

**ER → schema mapping rules applied:**

| Cardinality | Rule | Example |
|---|---|---|
| 1:N | Primary key of the "one" side becomes a foreign key on the "many" side | `DepartmentID` stored in `Users` |
| N:M | New linking table keyed on both primary keys; relationship attributes live there | `CLO_PLO`, `User_Role`, `Student_Section` — `CLO_Mark` stored in the link |
| 1:1 | Foreign key placed where it causes the least redundancy | `ReportID` stored in `Sections`, `Courses`, `Program` — *not* three mostly-null FKs in `Reports` |

**Linking tables:** `CLO_PLO`, `Assessment_CLO`, `Section_Assessment`, `User_Section`, `User_Role`, `Student_Section`.

---

## 📐 Design Models

**Use case diagram**

<img width="1195" height="681" alt="Use Case Diagram" src="screenshots/use-case-diagram.png" />

**Class diagram** — `User` inheritance into the five roles, aggregation and composition across the academic structure, and `AIService` attached by a dependency relationship.

<img width="1195" height="681" alt="Class Diagram" src="screenshots/class-diagram.png" />

The class diagram keeps the AI behind a dependency — `AIService.generateSuggestion()` takes a `Report` and returns text — so the AI provider can change without touching how reports are drafted, submitted, or reviewed.

**Activity diagrams**

| Faculty — create and submit a report | Coordinator — review a report |
|:---:|:---:|
| <img width="751" alt="Faculty Activity Diagram" src="screenshots/activity-faculty.png" /> | <img width="751" alt="Coordinator Activity Diagram" src="screenshots/activity-coordinator.png" /> |

Login → select course → enter marks → create report → optional AI suggestion → save & submit. On the review side: open report → review → approve, or reject with a mandatory comment.

**Sequence diagrams**

| CLO management — Course Manager | PLO versions — Head of Department |
|:---:|:---:|
| <img width="751" alt="CLO Sequence Diagram" src="screenshots/sequence-clo-management.png" /> | <img width="751" alt="PLO Sequence Diagram" src="screenshots/sequence-plo-version.png" /> |

The PLO sequence captures the guard clause: the HOD must supply a **reason for the change** before an edit is accepted — without one, the system refuses the update and says so.

---

## 🖥️ Interfaces

**Login — bilingual entry point**

<img width="1195" height="681" alt="Login Page" src="screenshots/login-page.png" />

Users sign in with their employee number and password, and switch between Arabic and English.

**Faculty**

| Home — courses and report counts | Course — assessments and live CLO attainment |
|:---:|:---:|
| <img width="751" alt="Faculty Home" src="screenshots/faculty-home.png" /> | <img width="751" alt="Course Page" src="screenshots/course-page.png" /> |

<img width="1195" height="681" alt="Student Marks Entry" src="screenshots/student-marks-entry.png" />

The marks entry page is where the scanning feature lives — the faculty member either types each student's mark per CLO, or drops the scanned cover pages into the **"Scan marks"** box and lets the AI fill the table.

**Course Coordinator**

| Faculty Reports — approve or reject | Create Final Report — with AI assist |
|:---:|:---:|
| <img width="751" alt="Faculty Reports" src="screenshots/faculty-reports.png" /> | <img width="751" alt="Create Final Report" src="screenshots/create-final-report.png" /> |

**Course Manager — five-step course setup**

| CLO Management | CLO → PLO Mapping |
|:---:|:---:|
| <img width="751" alt="CLO Management" src="screenshots/clo-management.png" /> | <img width="751" alt="CLO-PLO Mapping" src="screenshots/clo-plo-mapping.png" /> |

Select course → define CLOs → link them to PLOs → add assessment tools → review and save.

**Head of Department**

| PLO Management | PLO Versions |
|:---:|:---:|
| <img width="751" alt="PLO Management" src="screenshots/plo-management.png" /> | <img width="751" alt="PLO Versions" src="screenshots/plo-versions.png" /> |

The versions page separates the **active version**, versions **awaiting activation**, and the **version history**.

---

## 🤖 AI Features

TQRS uses the **Claude API with the Haiku model**, chosen as a smaller, lower-cost model that still reads images and PDFs and writes clear text in both Arabic and English. All calls are made **server-side from the ASP.NET Core API**, which keeps the API key off the client.

**1. Exam cover-page scanning**

1. Faculty opens an assessment and selects the scanned cover pages in the "Scan marks" box
2. Clicks **Scan** — the API forwards the pages to Claude
3. The model extracts the **student number** and the **mark per CLO** from each page
4. The system matches each student number against the section roster, **validates that CLO marks add up to the total**, and checks mark ranges
5. The table is filled in — **nothing is saved yet**
6. Faculty reviews, corrects any misread values, and clicks **Submit Assessment**

**2. Report suggestions**

A **"Suggest with AI"** button sits next to each comment field in the section report and the final course report. The system sends the report data (CLO results and context), the model drafts a comment, and the user clicks **"Use this suggestion"** to place it, then edits freely.

> In both features the human has the final decision. Marks are never written without review, and the user stays responsible for the report's content.

**Known limits:** scan accuracy depends on scan quality — unclear or handwritten marks can be misread; both features need an internet connection and an external service; suggestions must be reviewed before use.

---

## 🧪 How It Was Tested

Testing ran at three levels: **test cases** per role, **scenario testing** end to end, and **usability testing** with real faculty.

### 1. Test cases — all five roles

Each case documents precondition, input, steps, expected output, and actual result. **All actual results matched the expected output.**

| Role | Cases covered |
|---|---|
| Faculty | Login, enter assessment results, scan cover page, AI suggestion, save draft, edit before submission, submit, download PDF |
| Course Coordinator | Login, approve, reject with reason, AI suggestion, save final report, download PDF |
| Course Manager | Login, add CLO, CLO–PLO mapping, add assessment tool, save setup |
| Head of Department | Login, add PLO, save new version, edit version, activate version, view final reports |
| Admin | Login, assign Course Manager role, assign Course Coordinator, assign HOD |

### 2. Scenario testing — one course, start to finish

Six smaller scenarios were joined into a single end-to-end run: **the full journey of one course, from learning outcomes to final report.**

| # | Actor | Action | Result |
|---|---|---|---|
| 1 | HOD | Adds the program's PLOs, saves as a new version, activates it | Version became active |
| 2 | Course Manager | Adds CLOs, links them to PLOs, adds assessment tools with marks, saves setup | Setup saved; faculty could enter marks |
| 3 | Faculty | Scans or types marks, checks them, submits each assessment | Marks saved; "Create course report" became available |
| 4 | Faculty | Fills the Instructor Course Report (using AI suggestions), saves a draft, submits | Status → **Pending Review**, sent to coordinator |
| 5 | Course Coordinator | Views the report, approves it | Status → **Approved**; "Create Final Report" unlocked once all sections approved |
| 6 | Course Coordinator | Creates the final report with AI assistance, saves | Final report saved; HOD viewed and downloaded the PDF |

### 3. Usability testing — faculty survey

Sent to **8 faculty members** from the Computer Science Department, each assigned role-specific tasks.

| Measure | Rating (out of 5) |
|---|:---:|
| User interface clarity | **4.75** |
| Navigation between pages and functions | **4.75** |
| Task completion without assistance | **4.75** |
| Functionality for managing outcomes and reports | **3.75** |
| Overall satisfaction | **4.00** |

| Overall satisfaction | Most appreciated features |
|:---:|:---:|
| <img width="751" alt="Overall Rating" src="screenshots/usability-overall.png" /> | <img width="751" alt="Most Appreciated Features" src="screenshots/usability-features.png" /> |

**No task or feature was rated difficult or very difficult.** Most appreciated: ease of use, the overall concept and functionality, and the AI-generated suggestions that simplify report writing. Neutral ratings clustered on the **scan feature** and **AI suggestions** — both work, but both have room to become more intuitive.

---

## 🐞 Troubleshooting & Decisions Log — the real learning

**1. Usability testing came back incomplete — and we reported it anyway**

<img width="900" alt="Usability Testing Participation" src="screenshots/usability-participation.png" />

- **Symptom:** The survey went to 8 participants; only **4 responded**.
- **Diagnosis:** The non-respondents were precisely the faculty assigned the **Head of Department** and **Course Manager** roles, so two of the five interfaces came back with zero usability data.
- **Root cause:** Role coverage depended on specific individuals participating. With no redundancy in the assignment, two missing responses meant two untested roles.
- **Fix:** We reported the gap explicitly rather than presenting 4/8 as a clean result, and relied on test cases and scenario testing to cover those two roles functionally.
- **Lesson:** When each participant is the only person covering a role, response rate stops being a sample-size problem and becomes a coverage hole. Assign overlapping coverage and send reminders before the window closes.

**2. Arabic characters broke in the generated PDF reports**

- **Symptom:** A tester reported that a generated report could not be properly reviewed because of an **Arabic character encoding issue** in the PDF output.
- **Diagnosis:** The UI renders Arabic correctly, so the fault is isolated to the **QuestPDF generation path** — not the data and not the front end.
- **Root cause:** PDF generation needs a font with full Arabic glyph coverage and right-to-left shaping, which the browser supplies automatically and the PDF renderer does not.
- **Status:** Recorded as a **known limitation** from usability testing, with the fix scoped to the PDF font and RTL text-shaping configuration.
- **Lesson:** "The UI shows Arabic fine" does not mean the export does. A bilingual system needs its second language tested in **every output format**, not just on screen.

**3. Locking marks protected grades but frustrated a user**

<img width="900" alt="Challenges and Errors Encountered" src="screenshots/usability-challenges.png" />

- **Symptom:** A faculty tester flagged the **inability to modify student marks after they were recorded** as a real obstacle.
- **Diagnosis:** This is working as designed. The system deliberately blocks deleting any CLO or assessment tool that already has marks, and blocks edits to a marked CLO's code or description, or to a marked assessment's type, name, total mark, or CLO mark split.
- **Root cause:** Grade integrity was prioritised absolutely, with **no authorised correction path at all** — so an honest typo had no legitimate route to being fixed.
- **Fix:** The tester's own suggestion is the right shape: allow modifications inside a **predefined correction window aligned with the academic calendar**, instead of all-or-nothing locking.
- **Lesson:** Data-integrity rules need a legitimate escape hatch. "Nobody can ever change this" is not integrity — it is a defect waiting to be reported.

**4. One report, three possible parents — where does the foreign key go?**

- **Symptom:** A Report can belong to a Program, a Course, *or* a Section. Storing all three foreign keys in `Reports` meant **two columns would always be null** on every row.
- **Diagnosis:** The relationship is genuinely 1:1 on each side, so the standard 1:N rule did not apply and the FK direction was a free choice.
- **Fix:** Inverted it — `ReportID` lives in `Sections`, `Courses`, and `Program` instead. Each table carries one foreign key that is actually meaningful to it.
- **Lesson:** For 1:1 relationships, place the foreign key where it produces the fewest nulls. The ER diagram does not decide this for you — redundancy does.

**5. We stored data we could have calculated**

- **Symptom:** `StudentMark` holds a row per student, per assessment, per CLO — strictly redundant, since CLO results are derivable from the assessment data.
- **Diagnosis:** Recomputing attainment on every report open means re-reading and re-aggregating every assessment, every time.
- **Fix:** Kept the redundancy on purpose — **storage traded for speed**, so opening a report reads precomputed results rather than recalculating them.
- **Lesson:** Normalisation is a default, not a rule. Denormalise deliberately and document *why*, and the trade-off becomes a design decision instead of a mistake.

---

## 🔒 Security Considerations

- **Two-step authentication lookup:** login takes an **employee ID + password**. The system resolves the employee ID to the user's email, Supabase Auth verifies the credentials, and access is granted **only if the returned user ID also matches the system's own database record**.
- **Token on every request:** the access token is sent with each call and validated by the ASP.NET Core API **before any data is returned**.
- **Role-based access control:** each role sees and does only what its role permits — enforced server-side, not merely hidden in the UI.
- **Data tier isolated:** the browser never talks to PostgreSQL. All access goes through the application tier.
- **AI key never leaves the server:** the React app never calls the Claude API directly; requests are proxied through the back end.
- **Self-lockout prevention:** an administrator cannot remove their own admin role, and system-administrator accounts cannot be combined with academic roles on one account.
- **Referential safety on role removal:** the Coordinator role cannot be removed while the user still has course assignments, and Faculty cannot be removed while they are still assigned to teach sections or coordinate courses.
- **Transactional writes:** PLO activation and course setup run inside **database transactions** — they either fully succeed or fully roll back, so a partial PLO version or a half-saved course setup can never exist.
- **Single active PLO version:** activating a version deactivates the others inside the same transaction, so exactly one version is active per program at any time. Activation is also blocked before the version's effective date arrives.

---

## 📚 Related Systems Reviewed

Five existing platforms were analysed before design, to identify the gap TQRS fills.

| System | Academic quality reports | CLO / outcomes | Accreditation | Review workflow | AI assistance | Arabic support |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| [Watermark Insights](https://www.watermarkinsights.com) | ✅ | ✅ | ✅ | Not clear | ✅ | Not clear |
| [Nuventive](https://nuventive.com) | Partial | Partial | Partial | Not clear | ❌ | Not clear |
| [Anthology Blackboard](https://help.anthology.com/blackboard/) | Partial | ✅ | Partial | ❌ | ❌ | Partial |
| [Weave Education](https://weaveeducation.com/) | ✅ | ✅ | Partial | ✅ | ❌ | Not clear |
| [HelioCampus](https://www.heliocampus.com/products/assessment-management) | ✅ | ✅ | Partial | Partial | ✅ | Not clear |
| **TQRS** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

**The gap:** the reviewed platforms are capable, but they are **commercial systems with high licensing costs**, require significant training, need customisation to match Taibah University's internal workflow, and offer **no clear Arabic support**. TQRS targets that specific intersection — Taibah's own quality workflow, bilingual by default, with AI assistance and automatic CLO calculation built in.

---

## 🚧 Limitations and Future Work

**Current limitations**

- Runs as a standalone platform — **not integrated with university systems**, so courses, students, and staff must be added manually
- AI features require an internet connection and depend on an external service
- Arabic encoding in generated PDFs needs fixing
- Marks cannot be corrected after submission

**Planned work**

- Integration with the university **SIS and LMS** to import courses, students, and staff automatically
- **Notifications and reminders** for report deadlines — a top request in the requirements survey
- **Quality committee reports and the Annual Program Report (APR)** to complete the reporting chain
- **Statistical charts** comparing student performance across sections of the same course
- Full alignment of generated reports with **NCAAA templates**
- Support for courses and sections **taught by multiple faculty members**, with consolidated course reports
- **Analytical dashboards** for program coordinators and department heads to identify performance gaps

---

## 🧠 Skills Demonstrated

Requirements elicitation through survey design and analysis · UML modelling (use case, class, activity, sequence) · ER modelling and ER-to-schema conversion · Relational database design with deliberate denormalisation · Three-tier architecture · React SPA development · ASP.NET Core Web API development in C# · Entity Framework Core with PostgreSQL · Token-based authentication and role-based access control · Transactional integrity and business-rule enforcement · LLM integration (vision extraction and text generation) with server-side key handling · PDF generation · Bilingual Arabic/English interface development · Test case design, scenario testing, and usability testing · Waterfall SDLC and team task management

---

## 👥 Team

**Graduation Project (2)** — Bachelor of Science (Computer Science)
College of Computer Science and Engineering, Taibah University
1st Semester, Academic Year 1448 (2026)

| Name | ID |
|---|---|
| Abdulrahman Badr Alhomayeed | 4300620 |
| **Hamza Mohammed Alkthery** | **4300562** |
| Abdulaziz Ziad Aljarrah | 4302785 |
| Omar Mohammed Alarabi | 4303149 |
| Suhail Mohammed Albarqawi | 4303337 |
| Hussam Abdulrahman Alrashidi | 4203495 |

**Supervised by:** Dr. Mahmoud Abdulwahab Bokhari

---

## 👤 Author

**Hamza Al-Akhter**
Computer Science Student — Taibah University

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/hamza-alkthery-389614356/)
