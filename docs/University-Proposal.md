# UniSphere

**An Integrated Smart University Management & Virtual Classroom System**

UniSphere is a single web and mobile platform that brings university administration and online teaching together. Academic management (admission, registration, attendance, exams, fees) and a Google Classroom-style virtual classroom share **one database, one login and one notification system**, so classroom grades flow straight into official results and marks are never entered twice.

> This document summarizes the **original university project proposal** (submitted 04 December 2026). Technology choices below are the ones proposed at that stage. For the current implementation, setup instructions and the actual stack, see the main [`README.md`](../README.md).

---

## Table of Contents

- [Why UniSphere](#why-unisphere)
- [Objectives](#objectives)
- [Features](#features)
- [User Roles](#user-roles)
- [Proposed Tech Stack](#proposed-tech-stack)
- [System Architecture](#system-architecture)
- [Database Overview](#database-overview)
- [Project Timeline](#project-timeline)
- [Scope and Limitations](#scope-and-limitations)
- [Academic Information](#academic-information)
- [Author](#author)

---

## Why UniSphere

Most universities in Bangladesh split their work across paper forms, separate portals, Facebook groups and third-party tools such as Google Classroom. This causes six concrete problems:

1. **Scattered systems:** students and staff juggle 4–5 tools, each with its own login.
2. **Missed communication:** urgent notices sit on boards or social media groups.
3. **Duplicate grading work:** teachers grade in Classroom, then re-type marks into the result system.
4. **Manual attendance and records:** paper sheets are slow, easy to lose, and cannot warn students falling below the attendance requirement.
5. **Slow administrative services:** registration, fees, transcripts and complaints need physical visits and queues.
6. **No data for decisions:** department heads have no live view of attendance, performance or at-risk students.

## Objectives

- Build a centralized student information system (admission, profiles, course registration, academic history).
- Build a virtual classroom with class streams, materials, assignments, quizzes and online grading.
- Send classroom grades automatically into the official result and transcript system.
- Digitize attendance (QR code or manual list) with automatic low-attendance alerts.
- Manage fees, notices and complaints online.
- Give department heads and administrators analytics dashboards, including early warnings for at-risk students.
- Deliver a responsive web app plus an installable Progressive Web App (PWA).
- Secure the system with role-based access control, encrypted passwords and audit logs.

## Features

### A. Virtual Classroom (Google Classroom-style)

| Feature | Description |
| --- | --- |
| Class creation and join code | A class is created automatically for every registered course section; students are enrolled at registration or join with a code |
| Class stream | Announcements, comments and pinned posts |
| Classwork and materials | PDFs, slides, videos and links organized by topic or week |
| Assignments | Due dates, file submissions, late flags, resubmission, teacher feedback thread |
| Quizzes | MCQ and short-answer quizzes with a timer, auto-grading for MCQs, randomized questions |
| Rubric grading and gradebook | Weighted categories (class tests, assignments, midterm, final) that sync to official results |
| Live class link | Scheduled sessions through embedded Jitsi Meet or Google Meet, with join-time attendance |
| To-do and calendar | Pending work and deadlines across all courses |

### B. University Management

| Module | Key features |
| --- | --- |
| Admission & Student Information | Online application, admission approval, student ID generation, profiles, documents |
| Academic Management | Faculties, departments, programs, curriculum, semesters, course offerings, class routine |
| Course Registration | Prerequisite and credit-limit checks, advisor approval, add/drop |
| Attendance | QR-code or list-based attendance, low-attendance alerts (below 75%), reports |
| Exams & Results | Exam schedule, seat plan, mark entry or Classroom sync, GPA/CGPA calculation, transcripts |
| Fees & Accounts | Fee structure, invoices, waivers, payment sandbox, dues tracking |
| Library *(stretch)* | Catalogue, issue/return, fines, e-book links |
| Transport *(stretch)* | Routes, bus schedules, live GPS tracking |
| HR & Faculty *(stretch)* | Faculty profiles, course assignment, leave requests |

### C. Communication and Services

| Module | Key features |
| --- | --- |
| Notice Board & Notifications | Notices targeted by department or batch; push, email and in-app alerts |
| Complaint & Help Desk | Tickets moving from Pending to In Progress to Resolved, assigned to the right office |
| Analytics Dashboard | Enrollment, attendance and result trends; at-risk student list |

## User Roles

| Role | Main permissions |
| --- | --- |
| Super Admin | Manage the whole system, users, roles, settings and audit logs |
| Registrar / Admin Office | Admissions, student records, semesters, course offerings, transcripts |
| Department Head | Approve course assignments and results; view department analytics |
| Teacher | Run classrooms, post materials and assignments, grade, take attendance, submit results |
| Accounts Officer | Fee structures, invoices, payment verification, waivers |
| Student | Register for courses, join classes, submit work, view results and attendance, pay fees, file complaints |

## Proposed Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React.js, Tailwind CSS, React Query |
| Mobile | Progressive Web App (service worker) |
| Backend | Laravel 11 (PHP 8.3), Laravel Sanctum |
| Database | MySQL 8 |
| Real-time | Laravel Reverb (WebSocket), Firebase Cloud Messaging |
| Cache and queue | Redis |
| Integrations | bKash/SSLCommerz sandbox, Jitsi Meet, SMS gateway, QR codes |
| DevOps | Git/GitHub, Docker, GitHub Actions, Ubuntu VPS + Nginx |
| Design and testing | Figma, Postman, PHPUnit, Jest |

## System Architecture

UniSphere uses a three-tier client–server architecture: React clients call one Laravel REST API, and that API owns the MySQL database and all external services.

```mermaid
flowchart TB
    subgraph P["Presentation layer"]
        W["Web app (React.js)"]
        M["Mobile PWA"]
        A["Admin dashboards"]
    end

    subgraph L["Application layer: Laravel REST API"]
        VC["Virtual Classroom<br/>streams, materials, quizzes,<br/>assignments, gradebook"]
        AM["Academic Management<br/>registration, attendance,<br/>exams, results, transcripts"]
        FS["Finance and Services<br/>fees, notices, complaints,<br/>library, transport"]
        SH["Shared: Auth and RBAC (Sanctum), notifications, queues, audit log"]
        VC -- "grades sync" --> AM
    end

    subgraph D["Data and external services"]
        DB[("MySQL database")]
        RC["Redis cache and queue"]
        FL["File storage"]
        FCM["Firebase push (FCM)"]
        PAY["bKash / SSLCommerz"]
        JT["Jitsi Meet (live class)"]
    end

    P -- "HTTPS REST (JSON) + WebSocket" --> L
    L -- "Queries, files, API calls" --> D
```

## Database Overview

A normalized relational MySQL schema of about 30 tables. Core entities:

| Entity | Key fields | Relationships |
| --- | --- | --- |
| users | id, name, email, password_hash, role_id | One user maps to one student or faculty profile |
| students | id, user_id, student_id, program_id, batch, cgpa | Has many registrations, submissions, attendance records and invoices |
| faculty | id, user_id, department_id, designation | Teaches many course sections |
| departments / programs | id, name, faculty_id | A program has many courses |
| courses | id, code, title, credit, prerequisite_id | Has many sections per semester |
| course_sections | id, course_id, semester_id, teacher_id, join_code | Is one virtual classroom |
| registrations | id, student_id, section_id, status | Links students to sections |
| posts / materials | id, section_id, author_id, type, body, file_url | Make up the classroom stream |
| assignments / quizzes | id, section_id, title, due_at, max_marks, category | Have many submissions |
| submissions | id, assignment_id, student_id, file_url, marks, feedback | Feed the gradebook |
| attendance | id, section_id, student_id, date, status | One row per class per student |
| results | id, registration_id, total, grade, grade_point | Are published to the transcript |
| invoices / payments | id, student_id, amount, status, trx_id | Hold fee records |
| notices / complaints | id, audience, title, status | Communication |

The full ER diagram and data dictionary will be added in the design phase (weeks 3–4).

## Project Timeline

The project runs for **16 weeks** in eight two-week Agile (Scrum) sprints, with a mid-term demo in week 8 and the final defense in week 16.

| Weeks | Work |
| --- | --- |
| 1–2 | Requirement analysis and SRS |
| 3–4 | System design (UML, ERD, Figma) |
| 5–6 | Core setup: authentication, RBAC, academic modules |
| 7–9 | Virtual Classroom module |
| 8–10 | Registration, attendance, results |
| 8 | **Mid-term demo** |
| 11–12 | Fees, notices, dashboards |
| 12–13 | Stretch features |
| 13–14 | Testing and UAT pilot |
| 15–16 | Deployment, documentation, final report |
| 16 | **Final demo and defense** |

The core system is planned to be complete by week 12, leaving four weeks for testing and delivery.

## Scope and Limitations

The work is split into a **core release**, delivered within the semester, and **stretch goals** added only if time allows.

- **Core:** authentication and roles, student information, course registration, the virtual classroom (streams, materials, assignments, quizzes, grading), attendance, exams and results, notice board with push notifications, fee records with an invoice/payment sandbox, the complaint system and admin dashboards.
- **Stretch:** live bus tracking, library management, HR and payroll module, an AI FAQ chatbot, plagiarism checks on submissions, and built-in video classes (Jitsi integration).

**Limitations**

- Payments use a bKash/SSLCommerz sandbox, not real transactions.
- The system is tested with sample data and a pilot group in one department, not rolled out university-wide.
- Live video classes use an embedded third-party service rather than a custom video server.
- Mobile delivery is a PWA; native Android/iOS apps are future work.

## Academic Information

| | |
| --- | --- |
| **University** | Northern University of Business and Technology, Khulna |
| **Department** | Computer Science and Engineering |
| **Course** | CSE 4204: Mobile Computing Lab |
| **Focus area** | AI-Based Software Project Development |
| **Project type** | Practical Project (7th Semester) |
| **Duration** | 16 weeks (one semester) |
| **Supervisor** | Md. Riaz Mahmud, Assistant Professor |
| **Proposal submitted** | 04 December 2026 |

## Author

**Nayan Kumar Ray**
Department of Computer Science and Engineering, Northern University of Business and Technology, Khulna

- GitHub: [dev-nayanray](https://github.com/dev-nayanray)
- Portfolio: [dev-nayanray.github.io](https://dev-nayanray.github.io/)

## Future Work

- Native Android and iOS apps (Flutter)
- AI features: student-question chatbot, dropout-risk prediction, plagiarism detection
- Alumni portal, research and thesis management, hostel management
- Integration with the UGC and national education data systems
