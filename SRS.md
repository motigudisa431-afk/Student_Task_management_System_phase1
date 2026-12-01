# Software Requirements Specification (SRS)
## Student Management System (SMS)

| Field | Detail |
|---|---|
| **Document version** | 0.1 (Draft) |
| **Date** | 2026-11-15 |
| **Team** | _Team name here_ |
| **Team Leader** | _Name_ |
| **Status** | Draft, pending team review |

### Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | 2026-11-15 | Team | First draft |

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [System Models](#5-system-models)
6. [External Interface Requirements](#6-external-interface-requirements)
7. [User Stories and Priorities](#7-user-stories-and-priorities)
8. [Appendices](#8-appendices)

---

## 1. Introduction

### 1.1 Purpose
This document specifies the requirements of the **Student Management System (SMS)**. It describes what the system must do, who will use it, and the constraints it must respect. It is intended for the development team, the project supervisor, and future testers.

### 1.2 Problem Statement
Many schools and colleges still manage student records on paper or in separate spreadsheets. This causes lost records, duplicate data, slow grade and attendance reporting, and difficulty for students and parents in getting information.

### 1.3 Project Goal and Objectives
**Goal:** Build a web-based system that stores and manages student information in one secure place.

**Objectives:**
- Digitize student registration and records.
- Simplify attendance and grade recording.
- Give students and teachers quick access to the information they need.
- Produce reports automatically.

### 1.4 Scope
**In scope:**
- User login and role-based access
- Student registration and records
- Course/subject and class management
- Teacher assignment to courses
- Attendance tracking
- Grade/result management
- Report generation
- Announcements

**Out of scope (first version):**
- Online payment of fees
- Online exams
- Mobile native application
- Library and hostel management

### 1.5 Definitions, Acronyms, Abbreviations

| Term | Meaning |
|---|---|
| SMS | Student Management System |
| SRS | Software Requirements Specification |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| CRUD | Create, Read, Update, Delete |
| GPA | Grade Point Average |
| UI | User Interface |

### 1.6 References
- IEEE Std 830-1998, Recommended Practice for Software Requirements Specifications
- IEEE/ISO/IEC 29148, Requirements Engineering

---

## 2. Overall Description

### 2.1 Product Perspective
The SMS is a new, self-contained web application. It uses a central database and is accessed through a web browser.

### 2.2 Product Functions (summary)
- Manage users and roles
- Manage students, teachers, courses, and classes
- Record attendance
- Enter and view grades
- Generate reports and transcripts
- Post and view announcements

### 2.3 User Classes and Characteristics

| User | Description | Technical Skill |
|---|---|---|
| **Administrator** | Manages users, system settings, backups | Medium to high |
| **Registrar** | Registers students, manages enrollment and records | Medium |
| **Teacher** | Records attendance and grades for assigned courses | Basic |
| **Student** | Views own profile, courses, attendance, grades | Basic |
| **Parent/Guardian** _(optional)_ | Views child's progress | Basic |

### 2.4 Operating Environment
- Works in modern browsers (Chrome, Firefox, Edge).
- Server runs on Linux or Windows with a relational database (e.g., MySQL or PostgreSQL).
- Accessible on desktop, tablet, and phone screens (responsive design).

### 2.5 Design and Implementation Constraints
- Must be completed within the course/project timeline.
- Developed using Git and GitHub for version control.
- Must use free or open-source tools where possible.
- Must protect personal student data.

### 2.6 Assumptions and Dependencies
- Users have internet or local network access.
- The institution provides the initial student and course data.
- A server or hosting service is available for deployment.

---

## 3. Functional Requirements

> Priority: **H** = High (Must), **M** = Medium (Should), **L** = Low (Could)

### 3.1 Authentication and Authorization

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall allow users to log in with a username and password. | H |
| FR-02 | The system shall allow users to log out. | H |
| FR-03 | The system shall restrict features according to the user's role. | H |
| FR-04 | The system shall allow users to change their own password. | H |
| FR-05 | The system shall allow the administrator to reset a user's password. | H |
| FR-06 | The system shall lock an account for 15 minutes after 5 failed login attempts. | M |

### 3.2 User Management (Administrator)

| ID | Requirement | Priority |
|---|---|---|
| FR-07 | The system shall allow the administrator to create, view, edit, and deactivate user accounts. | H |
| FR-08 | The system shall allow the administrator to assign a role to each user. | H |
| FR-09 | The system shall record important actions in an activity log. | M |

### 3.3 Student Management

| ID | Requirement | Priority |
|---|---|---|
| FR-10 | The system shall allow the registrar to register a new student with personal details (name, gender, date of birth, address, phone, guardian information). | H |
| FR-11 | The system shall generate a unique student ID for each student. | H |
| FR-12 | The system shall allow the registrar to edit student information. | H |
| FR-13 | The system shall allow the registrar to deactivate or archive a student record. | H |
| FR-14 | The system shall allow searching for students by name, ID, class, or status. | H |
| FR-15 | The system shall allow uploading a student photo. | L |
| FR-16 | The system shall prevent duplicate student registration. | M |

### 3.4 Course and Class Management

| ID | Requirement | Priority |
|---|---|---|
| FR-17 | The system shall allow adding, editing, and removing courses/subjects. | H |
| FR-18 | The system shall allow creating classes/sections and academic terms. | H |
| FR-19 | The system shall allow enrolling students in classes and courses. | H |
| FR-20 | The system shall allow assigning teachers to courses. | H |
| FR-21 | The system shall allow viewing the class timetable. | M |

### 3.5 Teacher Management

| ID | Requirement | Priority |
|---|---|---|
| FR-22 | The system shall allow the administrator to add and edit teacher records. | H |
| FR-23 | The system shall allow a teacher to view the list of courses and students assigned to them. | H |

### 3.6 Attendance Management

| ID | Requirement | Priority |
|---|---|---|
| FR-24 | The system shall allow a teacher to record daily attendance (present, absent, late, excused) for a class. | H |
| FR-25 | The system shall allow a teacher to correct attendance within an allowed period. | M |
| FR-26 | The system shall allow students to view their own attendance. | H |
| FR-27 | The system shall calculate attendance percentage per student. | M |
| FR-28 | The system shall highlight students whose attendance is below a set threshold. | L |

### 3.7 Grade and Result Management

| ID | Requirement | Priority |
|---|---|---|
| FR-29 | The system shall allow a teacher to enter marks/grades for students in their own courses. | H |
| FR-30 | The system shall calculate totals, averages, letter grades, and GPA automatically. | H |
| FR-31 | The system shall allow students to view their own results. | H |
| FR-32 | The system shall allow a teacher to edit grades before the results are published. | M |
| FR-33 | The system shall allow the registrar/administrator to publish results. | M |
| FR-34 | The system shall generate a student transcript/report card that can be printed or exported to PDF. | H |

### 3.8 Reports

| ID | Requirement | Priority |
|---|---|---|
| FR-35 | The system shall generate student lists by class, course, or term. | H |
| FR-36 | The system shall generate attendance reports by student, class, or date range. | M |
| FR-37 | The system shall generate grade/result reports by class or course. | H |
| FR-38 | The system shall allow exporting reports to PDF and Excel/CSV. | M |

### 3.9 Announcements and Notifications

| ID | Requirement | Priority |
|---|---|---|
| FR-39 | The system shall allow the administrator or teachers to post announcements for selected groups. | L |
| FR-40 | The system shall display new announcements to users after login. | L |

### 3.10 Data Backup

| ID | Requirement | Priority |
|---|---|---|
| FR-41 | The system shall allow the administrator to back up and restore the database. | M |

---

## 4. Non-Functional Requirements

### 4.1 Performance
- **NFR-01:** Pages shall load within 3 seconds under normal load.
- **NFR-02:** The system shall support at least 200 concurrent users.
- **NFR-03:** Search results shall be returned within 2 seconds for up to 10,000 student records.

### 4.2 Security
- **NFR-04:** Passwords shall be stored hashed (e.g., bcrypt), never in plain text.
- **NFR-05:** All communication shall use HTTPS in production.
- **NFR-06:** Users shall access only the data allowed by their role.
- **NFR-07:** The system shall protect against common attacks (SQL injection, XSS, CSRF).
- **NFR-08:** User sessions shall expire after 30 minutes of inactivity.

### 4.3 Usability
- **NFR-09:** A new user shall be able to complete basic tasks after 30 minutes of training.
- **NFR-10:** The interface shall be consistent and use clear labels and error messages.
- **NFR-11:** The interface shall be responsive on desktop, tablet, and mobile screens.

### 4.4 Reliability and Availability
- **NFR-12:** The system shall be available at least 95% of the time during school hours.
- **NFR-13:** The system shall keep daily automatic backups.

### 4.5 Maintainability
- **NFR-14:** The code shall be modular, commented, and kept in a Git repository.
- **NFR-15:** Documentation shall be updated with each release.

### 4.6 Portability and Compatibility
- **NFR-16:** The system shall run on the latest two versions of Chrome, Firefox, and Edge.

### 4.7 Data Integrity and Privacy
- **NFR-17:** The system shall validate all input data (e.g., required fields, date formats).
- **NFR-18:** Student personal data shall be used only for educational administration.

---

## 5. System Models

### 5.1 Actors and Use Cases

| Use Case ID | Use Case | Actor(s) |
|---|---|---|
| UC-01 | Log in / Log out | All users |
| UC-02 | Manage users | Administrator |
| UC-03 | Register student | Registrar |
| UC-04 | Update student record | Registrar |
| UC-05 | Manage courses and classes | Registrar, Administrator |
| UC-06 | Enroll student in course | Registrar |
| UC-07 | Record attendance | Teacher |
| UC-08 | Enter grades | Teacher |
| UC-09 | View own grades and attendance | Student |
| UC-10 | Generate reports / transcript | Registrar, Teacher, Administrator |
| UC-11 | Post announcement | Administrator, Teacher |
| UC-12 | Back up data | Administrator |

### 5.2 Use Case Diagram

```mermaid
flowchart LR
    Admin([Administrator])
    Reg([Registrar])
    Teach([Teacher])
    Stud([Student])

    subgraph SMS[Student Management System]
        UC1(Login / Logout)
        UC2(Manage users)
        UC3(Register / update student)
        UC4(Manage courses and classes)
        UC5(Record attendance)
        UC6(Enter grades)
        UC7(View grades and attendance)
        UC8(Generate reports)
        UC9(Post announcements)
        UC10(Backup data)
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC9
    Admin --> UC10
    Reg --> UC1
    Reg --> UC3
    Reg --> UC4
    Reg --> UC8
    Teach --> UC1
    Teach --> UC5
    Teach --> UC6
    Teach --> UC8
    Teach --> UC9
    Stud --> UC1
    Stud --> UC7
```

### 5.3 Use Case Description (example: UC-03 Register Student)

| Item | Description |
|---|---|
| **Use case** | Register Student |
| **Actor** | Registrar |
| **Precondition** | Registrar is logged in |
| **Main flow** | 1. Registrar selects "Add Student". 2. System shows the registration form. 3. Registrar enters student details. 4. System validates the data. 5. System generates a student ID and saves the record. 6. System shows a success message. |
| **Alternative flow** | 4a. Data is invalid or duplicated: system shows an error and asks for correction. |
| **Postcondition** | A new student record exists in the database |

> **TODO (team):** Write descriptions for the other main use cases (UC-07 Record attendance, UC-08 Enter grades, UC-01 Login).

### 5.4 Context Diagram

```mermaid
flowchart LR
    A[Administrator] <--> S((Student Management System))
    R[Registrar] <--> S
    T[Teacher] <--> S
    ST[Student] <--> S
    S <--> DB[(Database)]
```

### 5.5 Main Data Entities (basic ERD)

```mermaid
erDiagram
    USER ||--o| STUDENT : "may be"
    USER ||--o| TEACHER : "may be"
    STUDENT ||--o{ ENROLLMENT : has
    COURSE ||--o{ ENROLLMENT : includes
    TEACHER ||--o{ COURSE : teaches
    STUDENT ||--o{ ATTENDANCE : has
    ENROLLMENT ||--o{ GRADE : receives
    CLASS ||--o{ STUDENT : contains

    USER { int id string username string password_hash string role }
    STUDENT { int id string student_code string full_name date birth_date string guardian_phone }
    TEACHER { int id string full_name string department }
    COURSE { int id string code string title int credit_hours }
    CLASS { int id string name string term }
    ENROLLMENT { int id int student_id int course_id string term }
    ATTENDANCE { int id int student_id date date string status }
    GRADE { int id int enrollment_id float score string letter_grade }
```

### 5.6 Activity Flow: Recording Grades

```mermaid
flowchart TD
    A([Start]) --> B[Teacher logs in]
    B --> C[Select course and class]
    C --> D[Enter marks for each student]
    D --> E{Marks valid?}
    E -- No --> D
    E -- Yes --> F[System calculates totals and grades]
    F --> G[Save as draft]
    G --> H[Registrar publishes results]
    H --> I[Students can view results]
    I --> J([End])
```

---

## 6. External Interface Requirements

### 6.1 User Interface
- **UI-01:** A login page shall be the entry point for all users.
- **UI-02:** Each role shall see its own dashboard with a navigation menu.
- **UI-03:** Forms shall show clear validation messages.
- **UI-04:** Tables shall support searching, sorting, and pagination.
- **UI-05:** The layout shall be responsive.

### 6.2 Hardware Interfaces
- Standard computers, tablets, or phones with a web browser.
- Optional: printer for transcripts and reports.

### 6.3 Software Interfaces
- Relational database management system (MySQL or PostgreSQL).
- Web server and chosen backend framework.
- PDF/Excel export libraries.

### 6.4 Communication Interfaces
- HTTP/HTTPS between browser and server.
- Optional: email service (SMTP) for password reset and notifications.

---

## 7. User Stories and Priorities

| ID | As a... | I want to... | So that... | Priority |
|---|---|---|---|---|
| US-01 | Registrar | register a new student | the student's record is stored digitally | Must |
| US-02 | Registrar | search for a student by name or ID | I can find records quickly | Must |
| US-03 | Teacher | record daily attendance | absences are tracked accurately | Must |
| US-04 | Teacher | enter student marks | grades are calculated automatically | Must |
| US-05 | Student | view my grades | I know my academic progress | Must |
| US-06 | Student | view my attendance | I know if I am at risk | Should |
| US-07 | Administrator | manage user accounts and roles | only authorized people access the system | Must |
| US-08 | Registrar | print a transcript | I can give an official document | Must |
| US-09 | Administrator | back up the database | data is not lost | Should |
| US-10 | Teacher | post an announcement | students receive important notices | Could |
| US-11 | Parent | view my child's results | I can follow their progress | Could |
| US-12 | Administrator | export reports to Excel | I can analyze data elsewhere | Should |

**MoSCoW summary:** Must = login, student records, courses, attendance, grades, transcripts. Should = reports export, backup, attendance alerts. Could = announcements, parent portal, student photos. Won't (this version) = online payment, online exams, mobile app.

---

## 8. Appendices

### Appendix A: Glossary

| Term | Definition |
|---|---|
| Enrollment | Registration of a student in a course for a term |
| Transcript | Official record of a student's courses and grades |
| Role | A set of permissions given to a user type |
| Term/Semester | A period of the academic year |

### Appendix B: Open Questions
1. Will parents have their own login in the first version?
2. What grading scale does the institution use (percentage, GPA 4.0, letter grades)?
3. How many students and teachers must the system support?
4. Will the system be hosted on a school server or in the cloud?
5. Should the system support more than one language (e.g., English and Amharic/Afaan Oromoo)?

### Appendix C: Requirements Traceability (starter)

| Requirement | Use Case | User Story |
|---|---|---|
| FR-10 to FR-16 | UC-03, UC-04 | US-01, US-02 |
| FR-24 to FR-28 | UC-07 | US-03, US-06 |
| FR-29 to FR-34 | UC-08, UC-10 | US-04, US-05, US-08 |
| FR-07 to FR-09 | UC-02 | US-07 |
| FR-41 | UC-12 | US-09 |

### Appendix D: Approval

| Name | Role | Signature | Date |
|---|---|---|---|
| | Team Leader | | |
| | Supervisor | | |
