# Software Requirements Specification (SRS)
## For Student Task Management System (Phase 1)

**Prepared by:** [Bereket Michael]

Software Requirements Specification (SRS)
 For Student Task Management System 

Problem :  student facing challenges  on they daily tasks

1. **Task Forgetfulness:** Students frequently forget daily assignments, study sessions, and personal responsibilities when relying solely on memory.
2. **High Friction in Manual Planning:** Writing daily plans using physical paper and pen is tedious and inconvenient, causing users to skip planning altogether.
3. **Lack of Automated Reminders:** Without timely notifications or alerts, critical deadlines and daily tasks are easily overlooked.
4. **Prioritization Difficulty:** When multiple tasks pile up, users struggle to identify which tasks are urgent and important versus low priority.

stakeholders and target users 

### Primary Target Users (Phase 1 Focus)
 **Students:   University and college students managing daily coursework, assignment deadlines, exam preparation, and personal daily tasks. They need fast task entry, priority tagging, and deadline reminders.

### Secondary / Potential Users (Future Expansion)
 **Teachers & Instructors:** Educators organizing lecture preparation, grading schedules, and academic deadlines.
**General Individuals & Organizations:** Any individual or team member seeking a lightweight tool to organize and prioritize daily responsibilities.

Requirement:


Functional requirement:
 FR-1: User Account & Authentication *
      -- FR-1.1 (Registration): The system shall allow new students to create an account by providing their full name, institutional or personal email address, and a password. 
-- FR-1.2 (Login):** The system shall authenticate registered users via email and password before 
                     granting access to their personal task workspace. 
                  -- **FR-1.3 (Logout):** The system shall allow authenticated users to securely log out and      terminate their active session. *
                **FR-1.4 (Profile Management):** The system shall allow students to view and update their basic   profile information (name, department/year, or password). 

### FR-2: Task Creation & Management (CRUD):
             **FR-2.1 (Create Task):** The system shall allow students to create a new task with a required title, optional description, associated course/subject name, due date/time, and priority level (`High`, `Medium`, `Low`). *        **FR-2.2 (View Tasks):** The system shall display all tasks belonging to the logged-in student in an organized dashboard view. *
        **FR-2.3 (Edit Task):** The system shall allow students to modify any details of an existing task (title, description, course, due date, or priority). *
 **FR-2.4 (Update Task Status):** The system shall allow students to update the progress state of a task between `Pending`, `In Progress`, and `Completed`. *
       **FR-2.5 (Delete Task):** The system shall allow students to delete tasks they no longer need, displaying a confirmation prompt before permanent removal.

 ### FR-3: Organization, Filtering & Search :
       **FR-3.1 (Filter Tasks):** The system shall allow students to filter their task list by completion status, priority level, course/subject, or due date. * 
      **FR-3.2 (Sort Tasks):** The system shall allow students to sort tasks chronologically by upcoming deadline or by priority level. * 
      **FR-3.3 (Search Tasks):** The system shall provide a search bar allowing students to find specific tasks by typing keywords from the task title or course name.
 ### FR-4: Deadline Tracking & Progress Overview *
          **FR-4.1 (Overdue Highlighting):** The system shall automatically identify and visually highlight tasks whose due date and time have passed without being marked `Completed`. *
          **FR-4.2 (Progress Summary):** The system shall display a summary overview showing the count or percentage of total, pending, and completed tasks. 






Non Functional Requirement:
### 4.1 Performance Requirements :
 **NFR-1.1 (Response Time):** All standard user actions—including logging in, loading the task dashboard, creating a task, and applying filters—shall complete within **2 seconds** under normal network conditions. *
 **NFR-1.2 (Concurrency):** The system shall support multiple students accessing and updating their tasks simultaneously without noticeable lag or data conflicts. ### 4.2 Security Requirements *
 **NFR-2.1 (Password Encryption):** The system shall never store user passwords in plain text; all passwords must be hashed using a strong cryptographic algorithm (e.g., `bcrypt` or `Argon2`). * 
**NFR-2.2 (Data Isolation):** Each student shall only have read and write access to their own tasks; unauthorized access to another user's data must be strictly blocked. *
 **NFR-2.3 (Input Validation):** The system shall validate and sanitize all user inputs to prevent common vulnerabilities such as SQL Injection and Cross-Site Scripting (XSS). 
### 4.3 Usability Requirements * 
**NFR-3.1 (Ease of Use):** The user interface shall be clean and intuitive enough that a first-time student user can register and create their first task within **2 minutes** without external documentation.                        **NFR-3.2 (Responsive Design):** The interface shall adapt cleanly across desktop laptops and mobile screen    sizes without horizontal scrolling or overlapping text. 
### 4.4 Reliability & Availability *
 **NFR-4.1 (Data Persistence):** Once a task is created, edited, or marked completed, the changes shall be immediately committed to the database so zero data is lost if the browser is closed or refreshed.   **NFR-4.2 (Error Handling):** If invalid input is submitted (such as saving a task without a title), the system shall display a clear, human-readable error message rather than crashing. 
### 4.5 Maintainability & Portability * 
**NFR-5.1 (Modular Codebase):** The system shall be structured using modular, well-documented code so team members can independently develop and test features across future phases.


scope

   In Scope:

Student registration and login.
- Personal dashboard.
- Create, view, update and delete tasks.
- Course or task management.
- Task deadlines and priorities.
- Task status management.
- Search, filtering and sorting.
- Notifications and reminders.
- Progress tracking.


Out Scope:

- group chat
- guider Agent 
-  Automated synchronization with external university Learning Management Systems (e.g., Moodle, Canvas, Google Classroom).
- connecting student thourgh platform by there level or similarity  behaviour 
 
Objective: 
- Centralize all coursework, assignments, and exam deadlines into a single platform so students stop relying on scattered notes.

- Prevent Missed Deadlines: Provide clear deadline visibility, priority tagging, and overdue alerts so students can manage time effectively before exam and submission periods. 
- Improve Task Prioritization: Enable students to categorize tasks by urgency and course so they focus on high-impact assignments first.
- Deliver a Clean, Intuitive Workflow: Ensure students can add, update, and filter tasks quickly with minimal clicks and zero steep learning curve.