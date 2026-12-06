# SOFTWARE REQUIREMENTS SPECIFICATION
## Student Task Manager (STM)

**Document Version:** 1.0  
**Date:** December 5, 2026   
**Document Status:** Initial Version

---

# TABLE OF CONTENTS

1. Introduction
   - 1.1 Purpose
   - 1.2 Project Scope
   - 1.3 Problem Statement
   - 1.4 Project Objectives
   - 1.5 Definitions and Abbreviations
   - 1.6 References

2. Overall Description
   - 2.1 Product Perspective
   - 2.2 Product Functions
   - 2.3 User Classes and Characteristics
   - 2.4 Operating Environment
   - 2.5 Design and Implementation Constraints
   - 2.6 Assumptions and Dependencies

3. Specific Requirements
   - 3.1 Functional Requirements
   - 3.2 Non-Functional Requirements
   - 3.3 External Interface Requirements

4. System Scope
   - 4.1 Features Included in Version 1
   - 4.2 Features Excluded from Version 1

5. Use Case Model
   - 5.1 System Actors
   - 5.2 Use Case List
   - 5.3 Use Case Descriptions

6. Data Requirements
   - 6.1 User Information
   - 6.2 Course Information
   - 6.3 Task Information
   - 6.4 Notification Information

7. Requirement Prioritization

8. Validation and Acceptance Criteria

9. Future Enhancements

---

# 1. INTRODUCTION

## 1.1 Purpose

The purpose of this Software Requirements Specification (SRS) document is to define the functional and non-functional requirements of the Student Task Manager (STM).

The document describes the expected behavior, features, constraints, interfaces, and performance requirements of the proposed system.

It will also guide the development, testing, implementation, and evaluation of the Student Task Manager.

## 1.2 Project Scope

The Student Task Manager is a web-based application designed to help students organize and manage their academic activities in one centralized platform.

The system will allow students to create personal accounts, manage their courses, add academic tasks, set deadlines, assign priorities, update task statuses, and receive deadline reminders.

Students will also be able to search, filter, and sort their tasks according to different criteria.

A personalized dashboard will provide an overview of upcoming tasks, overdue tasks, completed tasks, pending activities, and overall progress.

The initial version will focus on individual student task management rather than group collaboration.

The main goal is to provide students with an accessible and organized platform that improves academic planning, time management, and productivity.

## 1.3 Problem Statement

Students regularly deal with multiple academic responsibilities, including assignments, projects, quizzes, examinations, presentations, and other coursework.

Many students manage these activities using different methods, such as notebooks, mobile phone notes, calendars, emails, and social media applications.

Using multiple platforms makes it difficult to maintain a clear overview of academic responsibilities.

As a result, students may:
- Forget important academic deadlines.
- Submit assignments late.
- Have difficulty prioritizing tasks.
- Start preparing for examinations too late.
- Lose track of ongoing assignments and projects.
- Struggle to monitor their academic progress.

There is therefore a need for a centralized system that allows students to organize academic activities, manage deadlines, receive reminders, and monitor their progress.

The proposed Student Task Manager aims to address these problems by providing a simple and efficient task-management platform specifically designed for students.

## 1.4 Project Objectives

The main objective of the Student Task Manager is to improve students' academic organization and time management.

The specific objectives are:

1. To provide a centralized platform for managing academic tasks and activities.
2. To allow students to create, view, update, and delete their tasks.
3. To enable students to organize tasks according to courses, deadlines, priorities, and statuses.
4. To provide deadline reminders and notifications to reduce missed deadlines.
5. To provide a personalized dashboard displaying academic activities and progress.
6. To enable students to search, filter, and sort their tasks easily.
7. To provide secure student registration, authentication, and personal data management.
8. To improve students' productivity and academic planning.

## 1.5 Definitions and Abbreviations

| Term             |           Definition |

| STM              | Student Task Manager |
| SRS              | Software Requirements Specification |
| Task             | An academic activity such as an assignment, project, quiz, or examination preparation. |
| Course           | An academic subject or unit associated with a student's academic program. |
| Deadline         | The date and time by which a task should be completed. |
| Priority         | The importance level assigned to a task. |
| Status           | The current state of a task. |
| Dashboard        | A personalized interface displaying task summaries and progress. |
| Authentication   | The process of verifying a user's identity. |
| Notification     | A message sent to inform a student about an upcoming or overdue task. |
| CRUD             | Create, Read, Update, and Delete operations. |
| Guest            | A user who has not authenticated into the system. |

---

# 2. OVERALL DESCRIPTION

## 2.1 Product Perspective

The Student Task Manager is a standalone, web-based application intended to support individual students in managing their academic responsibilities.

The application will maintain a centralized database containing student accounts, courses, tasks, deadlines, priorities, statuses, and notification information.

Students will interact with the system through a graphical user interface using a web browser.

The system will process user requests, store relevant information, and display updated information through the dashboard and other application pages.

The system will operate independently in its initial version and will not require integration with university learning management systems.

## 2.2 Product Functions

The major functions of the Student Task Manager include:

**1. User Account Management**
- Student registration.
- Student login and logout.
- Password recovery.
- Profile management.

**2. Course Management**
- Add new courses.
- View registered courses.
- Edit course information.
- Delete courses.

**3. Task Management**
- Create academic tasks.
- View task details.
- Update existing tasks.
- Delete tasks.
- Assign tasks to courses.

**4. Deadline Management**
- Set task deadlines.
- Display upcoming deadlines.
- Automatically identify overdue tasks.
- Schedule deadline reminders.

**5. Priority and Status Management**
- Assign task priorities.
- Update task statuses.
- Identify completed and pending tasks.

**6. Search and Organization**
- Search tasks using keywords.
- Filter tasks by course, status, priority, and deadline.
- Sort tasks according to different criteria.

**7. Dashboard and Progress Tracking**
- Display upcoming tasks.
- Display overdue tasks.
- Display completed tasks.
- Display tasks in progress.
- Calculate overall task completion progress.

**8. Notification Management**
- Send deadline reminders.
- Notify students about overdue tasks.
- Allow students to configure reminder preferences.

## 2.3 User Classes and Characteristics

The system will support the following user classes:

| User Class      | Description |
|---|---|---|
| Guest           | An individual who has not registered or logged into the system. | 
| Student         | A registered user who uses the system to manage academic activities. | 
| Administrator   | A person responsible for maintaining and supporting the system. | 

**Primary User:** Student.

Students are the primary users of the application. The interface should therefore be simple, understandable, and easy to navigate, even for users with limited technical experience.

## 2.4 Operating Environment

The system is expected to operate in the following environment:

**Hardware Requirements**
- Desktop computers.
- Laptop computers.
- Tablets.
- Smartphones.

**Software Requirements**
- Operating systems: Windows, Linux, Android, and iOS.
- Web browsers: Google Chrome, Microsoft Edge, Mozilla Firefox, and Safari.
- Internet connection.
- Web server and database server.

The system should support responsive interfaces so that students can access it using different screen sizes.

## 2.5 Design and Implementation Constraints

The development of the Student Task Manager will be subject to the following constraints:

1. The system must require authentication before students can access personal academic information.
2. The system must protect student information against unauthorized access.
3. The application must support commonly used modern web browsers.
4. The first version will focus on individual task management.
5. The system will depend on internet connectivity for normal online operation.
6. The database must maintain the relationship between students, courses, and tasks.
7. Notification delivery will depend on the availability of the notification or email service.

## 2.6 Assumptions and Dependencies

The following assumptions are made during system development:

1. Students have access to a device capable of running a modern web browser.
2. Students have access to an internet connection.
3. Students provide valid information during registration.
4. Students are responsible for entering accurate task details and deadlines.
5. Each student manages their own courses and academic tasks.
6. Email notifications depend on the availability of an external email service.
7. Browser notifications require the user's permission.

---

# 3. SPECIFIC REQUIREMENTS

This section describes the functional, non-functional, and external interface requirements of the Student Task Manager.

## 3.1 Functional Requirements

Functional requirements describe the specific services and operations that the system must provide to its users.

Each functional requirement is assigned a unique identification number and priority.

### 3.1.1 User Account Management

| ID | Functional Requirement |
|---|---|---|
| FR-01 | The system shall allow new students to create accounts by providing their name, email address, password, academic level, and department. |
| FR-02 | The system shall allow registered students to log in using their registered email address and password. |
| FR-03 | The system shall allow authenticated students to log out securely. |  
| FR-04 | The system shall allow students to reset forgotten passwords through their registered email addresses. |
| FR-05 | The system shall allow students to view and update their profile information. | 
| FR-06 | The system shall prevent registration using an email address that is already registered. |    

### 3.1.2 Dashboard Management

| ID | Functional Requirement | Priority |
|---|---|---|
| FR-07 | The system shall provide each authenticated student with a personalized dashboard. |  
| FR-08 | The dashboard shall display upcoming tasks and their deadlines. |     
| FR-09 | The dashboard shall display overdue tasks. |  
| FR-10 | The dashboard shall display completed tasks. |        
| FR-11 | The dashboard shall display tasks that are currently in progress. |   
| FR-12 | The dashboard shall display the student's overall task completion progress. |     

### 3.1.3 Course Management

| ID | Functional Requirement | 
|---|---|---|
| FR-13 | The system shall allow students to add new courses. | 
| FR-14 | The system shall allow students to view their registered courses. | 
| FR-15 | The system shall allow students to update course information. | 

### 3.1.4 Task Management

| ID | Functional Requirement | 
|---|---|---|
| FR-18 | The system shall allow students to create academic tasks by providing a title, description, course, task type, deadline, priority, and status. |
| FR-19 | The system shall allow students to view all their created tasks. |
| FR-20 | The system shall allow students to view the details of an individual task. | 
| FR-21 | The system shall allow students to update existing task information. | 
| FR-22 | The system shall allow students to delete tasks after confirmation. |
| FR-23 | The system shall allow students to assign tasks to categories such as assignment, project, quiz, examination, or presentation. | 
| FR-24 | The system shall allow students to assign one or more tasks to a course. |    

### 3.1.5 Deadline and Priority Management

| ID | Functional Requirement | 
|---|---|---|
| FR-25 | The system shall allow students to set a due date and time for each task. | 
| FR-26 | The system shall allow students to assign a priority level to each task: High, Medium, or Low. |  
| FR-27 | The system shall automatically identify tasks as overdue when their deadlines pass and they have not been completed. | 
| FR-28 | The system shall display task deadlines in a clear and understandable format. | 

### 3.1.6 Task Status Management

| ID | Functional Requirement |     
|---|---|---|
| FR-29 | The system shall allow students to set task statuses as Not Started, In Progress, or Completed. |     
| FR-30 | The system shall automatically identify incomplete tasks whose deadlines have passed as overdue. |    
| FR-31 | The system shall allow students to update task statuses whenever necessary. |     
| FR-32 | The system shall maintain the completion status of each task. |   

### 3.1.7 Search, Filtering, and Sorting

| ID | Functional Requirement | 
|---|---|---|
| FR-33 | The system shall allow students to search for tasks using task titles, descriptions, courses, or keywords. |
| FR-34 | The system shall allow students to filter tasks by course, prioriity, status and due dates. |  

### 3.1.8 Notification and Reminder Management

| ID | Functional Requirement |     
|---|---|---|
| FR-35 | The system shall allow students to enable or disable task reminders. |    
| FR-36| The system shall allow students to select preferred reminder times before a task deadline. |  
| FR-37 | The system shall send reminders when the scheduled reminder time is reached. |    
| FR-38 | The system shall notify students when an incomplete task becomes overdue. |   
| FR-39 | The system shall prevent reminders from being sent for tasks that have already been completed. |  

### 3.1.9 Progress Tracking

| ID | Functional Requirement | 
|---|---|---|
| FR-40 | The system shall calculate task completion progress based on completed and total tasks. | 
| FR-41 | The system shall allow students to view the number of completed tasks. |  
| FR-42 | The system shall allow students to view the number of pending and overdue tasks. |    
| FR-43 | The system shall provide a visual representation of task completion progress. |   
| FR-44 | The system shall allow students to view their completed task history. |   

### 3.1.10 Security and Access Control

| ID | Functional Requirement |     
|---|---|---|
| FR-45 | The system shall require authentication before granting access to personal student information. |     

---

## 3.2 Non-Functional Requirements

Non-functional requirements describe the quality attributes, performance expectations, and operational constraints of the system.

### 3.2.1 Usability Requirements

| ID | Requirement |
|---|---|
| NFR-01 | The system shall provide a simple, clear, and user-friendly interface. |
| NFR-02 | The system shall allow students to perform common operations without requiring technical training. |
| NFR-03 | The system shall allow students to create a task within three clicks or taps, excluding the time required to enter information. |
| NFR-04 | The system shall provide clear error messages when invalid information is entered. |
| NFR-05 | The system shall maintain consistent navigation and interface design throughout the application. |

### 3.2.2 Performance Requirements

| ID | Requirement |
|---|---|
| NFR-06 | The system shall load the student dashboard within three seconds under normal network conditions. |
| NFR-07 | The system shall display task search and filtering results within two seconds for accounts containing up to 1,000 tasks under normal operating conditions. |
| NFR-08 | The system shall process ordinary task creation and update requests within three seconds under normal operating conditions. |

### 3.2.3 Reliability Requirements

| ID | Requirement |
|---|---|
| NFR-09 | The system shall maintain accurate and consistent student task information. |
| NFR-10 | The system shall be available at least 99% of the time during academic periods, excluding planned maintenance. |
| NFR-11 | The system shall minimize data loss through appropriate database backup and recovery mechanisms. |
| NFR-12 | The system shall prevent incomplete or invalid task information from being stored. |

### 3.2.4 Security Requirements

| ID | Requirement |
|---|---|
| NFR-13 | The system shall store passwords using secure password-hashing algorithms. |
| NFR-14 | The system shall require authenticated access to private student information. |
| NFR-15 | The system shall enforce authorization rules to prevent students from accessing other students' data. |
| NFR-16 | The system shall protect sensitive information during communication between the browser and server using HTTPS. |
| NFR-17 | The system shall securely manage user sessions and authentication credentials. |

### 3.2.5 Privacy Requirements

| ID | Requirement |
|---|---|
| NFR-18 | The system shall collect only the personal information necessary for its operation. |
| NFR-19 | The system shall prevent unauthorized disclosure of student information. |

### 3.2.6 Maintainability Requirements

| ID | Requirement |
|---|---|
| NFR-20 | The system shall be developed using modular components to simplify maintenance. |
| NFR-21 | The system shall use readable, organized, and documented source code. |
| NFR-22 | The system shall allow future features to be added without requiring major modifications to existing components. |

### 3.2.7 Portability Requirements

| ID | Requirement |
|---|---|
| NFR-23 | The system shall operate on major modern web browsers. |
| NFR-24 | The system shall provide a responsive interface compatible with desktop computers, tablets, and smartphones. |

### 3.2.8 Scalability Requirements

| ID | Requirement |
|---|---|
| NFR-25 | The system shall support an increasing number of registered students and academic tasks without major architectural changes. |
| NFR-26 | The system shall support future expansion of its database and application functionality. |

### 3.2.9 Accuracy Requirements

| ID | Requirement |
|---|---|
| NFR-27 | The system shall calculate task completion percentages accurately. |
| NFR-28 | The system shall identify overdue tasks according to their deadlines and completion statuses. |
| NFR-29 | The system shall deliver scheduled reminders within five minutes of their configured delivery time under normal operating conditions. |

### 3.2.10 Accessibility Requirements

| ID | Requirement |
|---|---|
| NFR-30 | The system shall provide sufficient contrast between text and background elements. |
| NFR-31 | The system shall support keyboard navigation for essential operations. |
| NFR-32 | The system shall use clear labels and understandable interface elements. |

---

## 3.3 External Interface Requirements

External interface requirements describe how the system interacts with users, hardware, software, and external services.

### 3.3.1 User Interface Requirements

The system shall provide the following interfaces:

| Interface | Description |
|---|---|
| Registration Page | Allows new students to create accounts. |
| Login Page | Allows registered students to authenticate. |
| Dashboard | Displays task summaries, deadlines, and progress. |
| Task Management Page | Allows students to create, view, update, and delete tasks. |
| Add/Edit Task Form | Collects task information, deadlines, priorities, and statuses. |
| Course Management Page | Allows students to manage academic courses. |
| Search and Filter Interface | Helps students locate specific tasks. |
| Notification Center | Displays reminders and overdue notifications. |
| Profile Page | Allows students to view and update personal information. |
| Progress Page | Displays completed, pending, and overdue task statistics. |

### 3.3.2 Software Interface Requirements

| Software Interface | Description |
|---|---|
| Database Management System | Stores student accounts, courses, tasks, and notification information. |
| Web Browser | Provides access to the application. |
| Email Service | Sends password recovery messages and email reminders. |
| Browser Notification API | Supports browser notifications when permission is granted. |
| Web Server | Handles client requests and application operations. |

### 3.3.3 Hardware Interface Requirements

The system does not require specialized hardware.

It shall operate on standard computing devices, including:

- Desktop computers.
- Laptop computers.
- Smartphones.
- Tablets.

### 3.3.4 Communication Interface Requirements

1. The system shall communicate between the client and server through standard web communication protocols.
2. The system shall use HTTPS to protect transmitted information.
3. The system shall communicate with the database through an appropriate database connection.
4. The system shall use an external email service when email notifications are required.

---

# 4. SYSTEM SCOPE

## 4.1 Features Included in Version 1

The first version of the Student Task Manager will include the following features:

1. Student registration and authentication.
2. Student profile management.
3. Personal dashboard.
4. Course management.
5. Task creation, viewing, editing, and deletion.
6. Task deadlines and priorities.
7. Automatic overdue identification.
8. Task searching, filtering, and sorting.
9. Deadline reminders and notifications.
10. Academic task progress tracking.
11. Secure access to personal student information.
---

# 5. USE CASE MODEL

A use case describes how an external actor interacts with the system to accomplish a particular goal.

## 5.1 System Actors

The Student Task Manager has the following actors:

| Actor | Description |
|---|---|
| Guest | An unauthenticated user who can register or log in. |
| Student | The primary user who manages academic tasks and courses. |
| Administrator | A user responsible for account administration and system monitoring. |
| Notification Service | An external service responsible for delivering reminders and notifications. |

## 5.2 Use Case List

| Use Case ID | Use Case Name | Primary Actor |
|---|---|---|
| UC-01 | Register Account | Guest |
| UC-02 | Log In | Guest |
| UC-03 | Reset Password | Guest |
| UC-04 | View Dashboard | Student |
| UC-05 | Manage Profile | Student |
| UC-06 | Add Course | Student |
| UC-07 | View Courses | Student |
| UC-08 | Update Course | Student |
| UC-09 | Delete Course | Student |
| UC-10 | Create Task | Student |
| UC-11 | View Task | Student |
| UC-12 | Update Task | Student |
| UC-13 | Delete Task | Student |
| UC-14 | Set Task Priority | Student |
| UC-15 | Set Task Deadline | Student |
| UC-16 | Update Task Status | Student |
| UC-17 | Search Tasks | Student |
| UC-18 | Filter and Sort Tasks | Student |
| UC-19 | Receive Deadline Reminder | Student / Notification Service |
| UC-20 | Receive Overdue Notification | Student / Notification Service |
| UC-21 | View Progress | Student |
| UC-22 | View Task History | Student |
| UC-23 | Log Out | Student |
| UC-24 | Manage User Accounts | Administrator |

## 5.3 Use Case Relationships

The following relationships describe interactions between use cases:

**Include Relationships**

- Manage Tasks includes Create Task, View Task, Update Task, and Delete Task.
- Create Task includes Set Task Deadline and Set Task Priority.
- View Dashboard includes View Upcoming Tasks, View Overdue Tasks, and View Progress.
- Manage Courses includes Add Course, View Courses, Update Course, and Delete Course.

**Extend Relationships**

- Reset Password extends Log In when a student cannot remember their password.
- Receive Overdue Notification occurs when a task deadline passes without completion.
- Receive Deadline Reminder occurs when a configured reminder time is reached.

## 5.4 Detailed Use Case Descriptions

### UC-01: Register Account

| Item | Description |
|---|---|
| Use Case ID | UC-01 |
| Use Case Name | Register Account |
| Primary Actor | Guest |
| Description | Allows a new student to create an account. |
| Precondition | The user is not registered or logged in. |
| Postcondition | A new student account is successfully created. |

**Main Flow:**

1. The guest opens the registration page.
2. The system displays the registration form.
3. The guest enters their name, email, password, academic level, and department.
4. The guest submits the registration form.
5. The system validates the entered information.
6. The system checks whether the email address is already registered.
7. The system creates a new student account.
8. The system displays a registration success message.

**Alternative Flow:**

- If required information is missing, the system displays an error message.
- If the email address already exists, the system informs the guest and requests another email address.
- If the password does not satisfy security requirements, the system requests a stronger password.

### UC-02: Log In

| Item | Description |
|---|---|
| Use Case ID | UC-02 |
| Use Case Name | Log In |
| Primary Actor | Guest |
| Description | Allows registered students to access their accounts. |
| Precondition | The student has an existing account. |
| Postcondition | The student is authenticated and redirected to the dashboard. |

**Main Flow:**

1. The guest opens the login page.
2. The system displays the login form.
3. The guest enters their registered email and password.
4. The guest submits the form.
5. The system validates the credentials.
6. The system authenticates the student.
7. The system redirects the student to the dashboard.

**Alternative Flow:**

- If the credentials are incorrect, the system displays an error message.
- If the required fields are empty, the system requests the missing information.
- If the student forgets the password, they can initiate the password recovery process.

### UC-03: Create Task

| Item | Description |
|---|---|
| Use Case ID | UC-03 |
| Use Case Name | Create Task |
| Primary Actor | Student |
| Description | Allows students to add new academic tasks. |
| Precondition | The student is logged in. |
| Postcondition | A new task is saved and displayed in the student's task list. |

**Main Flow:**

1. The student opens the task management page.
2. The student selects the Add Task option.
3. The system displays the task creation form.
4. The student enters the task title and description.
5. The student selects the associated course.
6. The student selects the task type.
7. The student sets the deadline.
8. The student assigns a priority level.
9. The student selects the task status.
10. The student selects a reminder preference if desired.
11. The student submits the form.
12. The system validates the entered information.
13. The system saves the task in the database.
14. The system displays a success message.
15. The new task appears in the task list and dashboard.

**Alternative Flow:**

- If required fields are missing, the system displays validation errors.
- If the deadline is invalid, the system requests a valid date and time.
- If the selected course does not exist or does not belong to the student, the system rejects the invalid association.

### UC-04: Update Task

| Item | Description |
|---|---|
| Use Case ID | UC-04 |
| Use Case Name | Update Task |
| Primary Actor | Student |
| Description | Allows students to modify existing task information. |
| Precondition | The student is logged in and the task exists. |
| Postcondition | The task information is updated successfully. |

**Main Flow:**

1. The student opens the task list.
2. The student selects a task.
3. The student chooses the Edit option.
4. The system displays the existing task information.
5. The student modifies the required fields.
6. The student submits the changes.
7. The system validates the updated information.
8. The system saves the changes.
9. The system displays a success message.

**Alternative Flow:**

- If the updated information is invalid, the system displays an error message.
- If the task no longer exists, the system informs the student.

### UC-05: Delete Task

| Item | Description |
|---|---|
| Use Case ID | UC-05 |
| Use Case Name | Delete Task |
| Primary Actor | Student |
| Description | Allows students to remove tasks they no longer need. |
| Precondition | The student is logged in and the task exists. |
| Postcondition | The selected task is removed from the active task list. |

**Main Flow:**

1. The student opens the task list.
2. The student selects the task to delete.
3. The student clicks the Delete option.
4. The system displays a confirmation message.
5. The student confirms the deletion.
6. The system deletes the selected task.
7. The system updates the task list.

**Alternative Flow:**

- If the student cancels the deletion, the system keeps the task unchanged.

### UC-06: Manage Courses

| Item | Description |
|---|---|
| Use Case ID | UC-06 |
| Use Case Name | Manage Courses |
| Primary Actor | Student |
| Description | Allows students to organize their academic courses. |
| Precondition | The student is logged in. |
| Postcondition | Course information is successfully managed. |

**Main Flow:**

1. The student opens the course management page.
2. The system displays the student's courses.
3. The student selects an operation: Add, View, Update, or Delete.
4. The system performs the selected operation.
5. The system validates any submitted information.
6. The system updates the database.
7. The system displays the updated course information.

**Alternative Flow:**

- If required information is missing, the system displays an error.
- If a course has associated tasks, the system requests confirmation before deleting it and prevents accidental loss of associated information.

### UC-07: Receive Deadline Reminder

| Item | Description |
|---|---|
| Use Case ID | UC-07 |
| Use Case Name | Receive Deadline Reminder |
| Primary Actor | Notification Service / Student |
| Description | Notifies students about approaching task deadlines. |
| Precondition | The student has created a task and enabled reminders. |
| Postcondition | The student receives a deadline reminder. |

**Main Flow:**

1. The system checks scheduled task reminders.
2. The system identifies a task whose reminder time has arrived.
3. The system checks whether the task is completed.
4. If the task is incomplete, the system sends a notification.
5. The student receives the reminder.
6. The student opens the notification and views the task.

**Alternative Flow:**

- If the task has already been completed, the system does not send the reminder.
- If the notification service is temporarily unavailable, the system records the failed delivery for appropriate retry handling.

### UC-08: View Progress

| Item | Description |
|---|---|
| Use Case ID | UC-08 |
| Use Case Name | View Progress |
| Primary Actor | Student |
| Description | Allows students to monitor academic task completion. |
| Precondition | The student is logged in. |
| Postcondition | Task progress information is displayed. |

**Main Flow:**

1. The student opens the dashboard or progress page.
2. The system retrieves the student's task information.
3. The system calculates completed, pending, and overdue tasks.
4. The system calculates the task completion percentage.
5. The system displays the progress information using statistics or charts.

**Alternative Flow:**

- If the student has not created any tasks, the system displays an appropriate empty-state message.

---

# 6. DATA REQUIREMENTS

This section describes the main information that the system must store and manage.

## 6.1 User Information

The system shall maintain the following student information:

| Attribute | Description |
|---|---|
| User ID | Unique identifier for each student. |
| Full Name | Student's full name. |
| Email | Student's registered email address. |
| Password Hash | Securely hashed password. |
| Academic Level | Student's current academic year or level. |
| Department | Student's academic department. |
| Registration Date | Date the account was created. |

## 6.2 Course Information

| Attribute | Description |
|---|---|
| Course ID | Unique identifier for each course. |
| Course Name | Name of the academic course. |
| Course Code | Course identification code. |
| Description | Additional course information. |
| User ID | Identifier of the student who owns the course. |

## 6.3 Task Information

| Attribute | Description |
|---|---|
| Task ID | Unique identifier for each task. |
| Title | Name of the academic task. |
| Description | Detailed task information. |
| Task Type | Assignment, project, quiz, examination, presentation, etc. |
| Course ID | Associated course identifier. |
| Due Date | Task deadline. |
| Status | Not Started, In Progress, or Completed. |
| Created Date | Date the task was created. |
| Updated Date | Date the task was last modified. |
| User ID | Identifier of the student who owns the task. |

**Note:** Overdue is a condition calculated from the task's due date and completion status. It is not necessary to store it as a separate manually selected status.

## 6.4 Notification Information

| Attribute | Description |
|---|---|
| Notification ID | Unique identifier for each notification. |
| Task ID | Associated task identifier. |
| User ID | Student receiving the notification. |
| Reminder Time | Scheduled reminder date and time. |
| Notification Type | Deadline reminder or overdue notification. |
| Delivery Status | Pending, Sent, or Failed. |
| Created Date | Date the notification was created. |

---

# 7. REQUIREMENT PRIORITIZATION

The MoSCoW method will be used to classify requirements according to their importance.

The categories are:

- Must Have: Essential features required for the first release.
- Should Have: Important features that should be implemented if resources permit.
- Could Have: Useful features that can be added if time and resources are available.
- Won't Have for Now: Features excluded from the current release.
---

# 8. VALIDATION AND ACCEPTANCE CRITERIA

Acceptance criteria define the conditions that must be satisfied for the system to be considered functional and acceptable.

The following criteria will be used to evaluate the Student Task Manager:

| ID | Acceptance Criterion |
|---|---|
| AC-01 | A new student can successfully register an account using valid information. |
| AC-02 | A registered student can log in and access their personal dashboard. |
| AC-03 | A student can create, view, update, and delete academic tasks. |
| AC-04 | A student can add, view, update, and delete courses. |
| AC-05 | A student can associate tasks with specific courses. |
| AC-06 | A student can assign deadlines and priority levels to tasks. |
| AC-07 | The system automatically identifies incomplete tasks whose deadlines have passed as overdue. |
| AC-08 | A student can update task statuses. |
| AC-09 | A student can search, filter, and sort academic tasks. |
| AC-10 | A student receives reminders according to configured reminder preferences. |
| AC-11 | A student can view completed, pending, and overdue task statistics. |
| AC-12 | The system calculates task completion progress accurately. |
| AC-13 | A student cannot access or modify another student's private tasks or courses. |
| AC-14 | The system provides a responsive interface on supported devices. |
| AC-15 | The system stores passwords securely and prevents unauthorized access. |

---

# 9. CONCLUSION

The Student Task Manager is proposed as a centralized academic task-management solution designed to help students organize their academic responsibilities more effectively.

This Software Requirements Specification defines the expected system behavior, functional and non-functional requirements, user interactions, data requirements, system constraints, and acceptance criteria.

By providing task management, course organization, deadline reminders, priority assignment, and progress tracking, the system aims to reduce missed deadlines and improve students' academic organization and productivity.

This document will serve as the foundation for the subsequent design, implementation, testing, and evaluation phases of the Student Task Manager project.

**END OF DOCUMENT**