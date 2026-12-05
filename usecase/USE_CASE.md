# USE CASE DOCUMENT
## Student Task Management and Personal Timetable System

### 1. Introduction

This document describes the use cases of the Student Task Management and Personal Timetable System. It explains how students interact with the system to manage their tasks, organize their personal timetables, receive notifications, and track their progress.

### 2. Actors

The system has the following actors:

**1. Student**

The main user of the system. A student can:
- Register and log in.
- Add, view, update, and delete personal tasks.
- Create and organize a personal timetable.
- Choose preferred dates and times for activities.
- Receive notifications and reminders.
- Update task status and view progress reports.

**2. Administrator (Optional)**

The administrator manages user accounts and system settings when administrator functionality is included in the project.

### 3. Use Case Descriptions

#### UC-01: Register Account

- **Actor:** Student
- **Description:** Allows a new student to create an account.
- **Precondition:** The student does not already have an account.
- **Main Flow:**
  1. The student opens the registration page.
  2. The student enters the required information.
  3. The system validates the information.
  4. The system creates the account.
  5. The system displays a successful registration message.
- **Postcondition:** The student has an account.

#### UC-02: Login

- **Actor:** Student
- **Description:** Allows a registered student to access their account.
- **Precondition:** The student has an account.
- **Main Flow:**
  1. The student opens the login page.
  2. The student enters their email and password.
  3. The system checks the login information.
  4. The system grants access if the information is correct.
- **Postcondition:** The student is logged in.

#### UC-03: Manage Tasks

- **Actor:** Student
- **Description:** Allows students to manage their personal tasks.
- **Precondition:** The student is logged in.
- **Main Flow:**
  1. The student opens the task management page.
  2. The student can add a new task.
  3. The student can view existing tasks.
  4. The student can update task information.
  5. The student can delete tasks.
- **Postcondition:** The student's task information is saved and updated.

#### UC-04: Set Task Priority and Deadline

- **Actor:** Student
- **Description:** Allows students to assign priority levels and deadlines to tasks.
- **Precondition:** The student is logged in.
- **Main Flow:**
  1. The student selects a task or creates a new task.
  2. The student chooses a priority level: High, Medium, or Low.
  3. The student sets the task deadline.
  4. The system saves the changes.
- **Postcondition:** The task has the selected priority and deadline.

#### UC-05: Create Personal Timetable

- **Actor:** Student
- **Description:** Allows students to create their own daily or weekly timetable.
- **Precondition:** The student is logged in.
- **Main Flow:**
  1. The student opens the timetable page.
  2. The student selects a daily or weekly view.
  3. The system displays an empty or existing timetable.
  4. The student can begin organizing activities.
- **Postcondition:** The student has a personal timetable.

#### UC-06: Schedule and Organize Activities

- **Actor:** Student
- **Description:** Allows students to manually arrange tasks and activities in their timetable.
- **Precondition:** The student is logged in and has access to the timetable.
- **Main Flow:**
  1. The student selects a task or activity.
  2. The student chooses a preferred date.
  3. The student selects the start and end times.
  4. The student places the activity in the timetable.
  5. The student can move or reschedule activities whenever necessary.
  6. The system checks for overlapping activities.
  7. The system warns the student if a scheduling conflict exists.
  8. The student saves the timetable.
- **Postcondition:** The timetable is updated with the student's chosen activities and times.

#### UC-07: Manage Breaks

- **Actor:** Student
- **Description:** Allows students to add and manage break periods in their timetable.
- **Precondition:** The student is logged in.
- **Main Flow:**
  1. The student selects an available time.
  2. The student adds a break.
  3. The student chooses the break duration.
  4. The system saves the break in the timetable.
- **Postcondition:** The break is included in the personal timetable.

#### UC-08: Receive Notifications and Reminders

- **Actor:** Student
- **Description:** Provides reminders about scheduled activities, unfinished tasks, and approaching deadlines.
- **Precondition:** The student has scheduled activities or tasks.
- **Main Flow:**
  1. The system checks the student's saved timetable and task deadlines.
  2. The system sends a notification before an activity starts.
  3. The system notifies the student when an activity starts and ends.
  4. The system reminds the student about the next scheduled activity.
  5. The system sends reminders about unfinished tasks and approaching deadlines.
- **Postcondition:** The student receives relevant notifications and reminders.

#### UC-09: Update Task Status

- **Actor:** Student
- **Description:** Allows students to update the progress status of their tasks.
- **Precondition:** The student is logged in and has existing tasks.
- **Main Flow:**
  1. The student opens the task list.
  2. The student selects a task.
  3. The student updates its status to Completed, Pending, or Missed.
  4. The system saves the updated status.
- **Postcondition:** The task status is updated.

#### UC-10: View Progress Reports

- **Actor:** Student
- **Description:** Allows students to review their daily and weekly task progress.
- **Precondition:** The student is logged in and has task records.
- **Main Flow:**
  1. The student opens the progress report page.
  2. The student selects a daily or weekly report.
  3. The system calculates completed, pending, and missed tasks.
  4. The system displays the progress report.
- **Postcondition:** The student can review their task progress.

#### UC-11: Manage User Accounts (Optional)

- **Actor:** Administrator
- **Description:** Allows the administrator to manage student accounts.
- **Precondition:** The administrator is logged in.
- **Main Flow:**
  1. The administrator opens the user management page.
  2. The administrator views registered student accounts.
  3. The administrator can manage account information or account status.
  4. The system saves the changes.
- **Postcondition:** User account information is managed.

#### UC-12: Manage System Settings (Optional)

- **Actor:** Administrator
- **Description:** Allows the administrator to manage general system settings.
- **Precondition:** The administrator is logged in.
- **Main Flow:**
  1. The administrator opens the settings page.
  2. The administrator views available settings.
  3. The administrator updates the required settings.
  4. The system saves the changes.
- **Postcondition:** System settings are updated.

### 4. Main System Workflow

1. The student registers and logs in.
2. The student creates and manages personal tasks.
3. The student creates a daily or weekly timetable.
4. The student manually selects the dates and times for activities.
5. The student organizes activities and adds breaks.
6. The system checks for overlapping activities.
7. The student saves the timetable.
8. The system sends notifications and reminders.
9. The student updates task statuses.
10. The student views daily and weekly progress reports.

### 5. Expected Outcome

The system provides students with a personal space to manage their tasks and organize their daily and weekly activities. Students remain in control of their schedules by choosing their own preferred times. The system supports them through timetable management, conflict warnings, notifications, reminders, and progress tracking.
