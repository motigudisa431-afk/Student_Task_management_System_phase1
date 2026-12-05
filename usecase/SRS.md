# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

## Student Task Management and Personal Timetable System

**Version:** 1.0

## 1. Introduction

### 1.1 Purpose

The purpose of this system is to help students manage their academic and personal activities consistently through a flexible digital task management and timetable platform.

Students can create tasks, organize their activities, select their preferred dates and times, receive notifications, and monitor their progress.

The system aims to reduce manual planning difficulties, save students' time, improve consistency, and encourage effective time management.

### 1.2 Problem Statement

Many students struggle to maintain consistency in their daily activities. They perform tasks at different times every day, forget important activities, miss deadlines, and find it difficult to organize their daily routines.

Traditional manual planning methods can make it difficult to manage activities and remember scheduled tasks.

Therefore, a system is needed that provides students with a flexible digital platform where they can create tasks, organize their own timetables, receive timely notifications, and track their progress.

### 1.3 Objectives

The main objectives of the system are:

1. To help students manage their academic and personal activities.
2. To provide a flexible daily and weekly timetable.
3. To allow students to organize tasks according to their preferred times.
4. To reduce the time and effort required for manual planning.
5. To remind students about scheduled activities through notifications.
6. To help students maintain consistent daily routines.
7. To monitor task completion and improve time management.

### 1.4 Scope

The system will provide the following functionalities:

- Student registration and login.
- Personal task creation and management.
- Manual task scheduling.
- Daily and weekly timetable views.
- Flexible task organization and rescheduling.
- Drag-and-drop task arrangement.
- Schedule conflict detection.
- Break scheduling.
- Notifications and reminders.
- Task completion tracking.
- Daily and weekly progress reports.

The system is intended for students who want to organize their activities and develop consistent study habits.

## 2. Overall Description

### 2.1 Product Perspective

The system will be a web-based application accessible through modern web browsers.

It will contain three main components:

**Frontend:** Provides the interface for students to manage tasks and organize their timetables.

**Backend:** Handles user authentication, task management, timetable operations, and notifications.

**Database:** Stores student accounts, tasks, schedules, and progress information.

### 2.2 User Classes

**1. Student**

The primary user who registers, logs in, creates tasks, organizes personal schedules, receives notifications, and monitors progress.

**2. Administrator (Optional)**

Manages user accounts and general system settings when administrative functionality is required.

### 2.3 Operating Environment

- Operating Systems: Windows, Linux, and macOS.
- Browsers: Chrome, Firefox, Edge, and other modern browsers.
- Devices: Computers, tablets, and smartphones.
- Internet connection for online access and server-based services.

## 3. Functional Requirements

### 3.1 User Account Management

**FR-01: Student Registration**

The system shall allow students to register using their name, email address, and password.

**FR-02: Student Login**

The system shall allow registered students to log in using their email and password.

**FR-03: Student Logout**

The system shall allow students to securely log out of their accounts.

**FR-04: Personal Account Access**

The system shall allow each student to access and manage only their own tasks, schedules, and progress information.

### 3.2 Task Management

**FR-05: Add Task**

The system shall allow students to create tasks by entering a title, description, priority, deadline, and estimated duration.

**FR-06: View Tasks**

The system shall display all tasks belonging to the logged-in student.

**FR-07: Update Task**

The system shall allow students to edit existing task information.

**FR-08: Delete Task**

The system shall allow students to delete tasks that are no longer needed.

**FR-09: Task Priority**

The system shall allow students to assign High, Medium, or Low priority to their tasks.

**FR-10: Task Deadline**

The system shall allow students to specify deadlines for their tasks.

### 3.3 Personal Timetable Management

**FR-11: Personal Timetable**

The system shall provide each student with a personal daily and weekly timetable.

**FR-12: Manual Task Scheduling**

The system shall allow students to choose their preferred dates, starting times, and ending times for activities.

**FR-13: Flexible Task Organization**

The system shall allow students to arrange activities in any order according to their preferences.

**FR-14: Drag-and-Drop Scheduling**

The system shall allow students to move tasks between timetable slots using drag-and-drop functionality.

**FR-15: Daily Timetable View**

The system shall display scheduled activities for a selected day.

**FR-16: Weekly Timetable View**

The system shall display scheduled activities for an entire week.

**FR-17: Schedule Modification**

The system shall allow students to move, edit, or reschedule activities whenever necessary.

**FR-18: Schedule Conflict Detection**

The system shall detect overlapping activities and inform students about scheduling conflicts.

**FR-19: Break Management**

The system shall allow students to create, schedule, edit, and delete their own break periods.

**FR-20: Schedule Saving**

The system shall save confirmed timetable changes so students can access their schedules later.

### 3.4 Notification and Reminder Management

**FR-21: Upcoming Activity Notification**

The system shall notify students before a scheduled activity begins according to their reminder settings.

**FR-22: Activity Start Notification**

The system shall notify students when it is time to start a scheduled activity.

**FR-23: Activity End Notification**

The system shall notify students when the scheduled time for an activity ends.

**FR-24: Next Activity Reminder**

The system shall remind students when it is time to move to their next scheduled activity.

**FR-25: Unfinished Task Reminder**

The system shall remind students about unfinished tasks and approaching deadlines.

### 3.5 Task Progress Management

**FR-26: Update Task Status**

The system shall allow students to mark tasks as Completed, Pending, or Missed.

**FR-27: Task Progress Tracking**

The system shall record task completion information and update student progress.

**FR-28: Daily Progress Report**

The system shall display daily summaries of completed, pending, and missed tasks.

**FR-29: Weekly Progress Report**

The system shall display weekly summaries of student task completion and productivity.

## 4. Non-Functional Requirements

**NFR-01: Usability**

The system shall provide a simple, clear, and user-friendly interface.

**NFR-02: Performance**

The system shall respond to normal user operations within 3 seconds under expected operating conditions.

**NFR-03: Security**

The system shall securely hash passwords and protect student information.

**NFR-04: Privacy**

Students shall only be able to access their own tasks, schedules, and personal information.

**NFR-05: Reliability**

The system shall save confirmed changes and prevent accidental loss of stored information.

**NFR-06: Compatibility**

The system shall work with commonly used modern web browsers.

**NFR-07: Availability**

The system should be accessible whenever students need it, subject to network and server availability.

**NFR-08: Notification Accuracy**

The system shall send notifications according to saved timetable times, subject to device permissions and notification service availability.

**NFR-09: Flexibility**

The system shall allow students to organize and modify their timetables according to their individual preferences.

**NFR-10: Maintainability**

The system shall be designed so that new features and improvements can be added easily.

**NFR-11: Data Integrity**

The system shall maintain accurate relationships between student accounts, tasks, schedules, and progress records.

## 5. Business Rules and Constraints

1. Students must register and log in before managing personal tasks.
2. Each task must have a title.
3. Students can assign priorities and deadlines to their tasks.
4. Students decide when and how to schedule their activities.
5. The system must identify overlapping scheduled activities.
6. Students can modify their schedules whenever necessary.
7. Students are responsible for reviewing and confirming their schedules.
8. The system must save confirmed schedule changes.
9. Notifications must follow the saved timetable.
10. Students must enable supported notification permissions to receive browser notifications.
11. Students cannot access another student's private information.

## 6. Assumptions and Dependencies

- Students have access to a computer, tablet, or smartphone.
- Students have an internet connection for online system access.
- Students provide accurate task and schedule information.
- The system has a working backend and database.
- Notification delivery depends on supported browser or device services and permissions.
- Students are responsible for keeping their tasks and timetables updated.

## 7. Acceptance Criteria

The system will be considered successful when:

1. Students can register, log in, and log out successfully.
2. Students can add, view, edit, and delete tasks.
3. Students can assign task priorities and deadlines.
4. Students can create their own daily and weekly timetables.
5. Students can choose their preferred dates and times for activities.
6. Students can organize activities in their preferred order.
7. Students can move tasks between timetable slots.
8. The system detects overlapping activities and informs students.
9. Students can add and manage break periods.
10. Students can edit and reschedule activities.
11. The system saves timetable changes.
12. Students receive reminders about upcoming, starting, and ending activities.
13. Students can mark tasks as completed, pending, or missed.
14. Students can view daily and weekly progress reports.
15. Students cannot access other students' private information.

## 8. Expected Outcome

The Student Task Management and Personal Timetable System will provide students with a flexible platform to organize their daily and weekly activities according to their preferred schedules.

By providing task management, personal timetables, timely notifications, and progress tracking, the system will help students reduce planning difficulties, save time, improve consistency, and develop better time management habits.
