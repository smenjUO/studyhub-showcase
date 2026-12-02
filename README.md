# StudyHub

An Android app that helps university students organize coursework and collaborate in course-based study groups. Built for SEG2105 (Introduction to Software Engineering) at the University of Ottawa, Fall 2026, by a team of five.

**Tech stack:** Kotlin, Jetpack Compose, Firebase Realtime Database, MVVM (ViewModels + StateFlow)

## Features

**Three user roles**
- **Admin:** manages course categories and student accounts (disable, enable, delete)
- **Student:** creates and joins courses, manages tasks, searches for study groups, requests membership and tracks request status
- **Study Group Leader:** everything a student can do, plus creating and managing study groups and accepting or rejecting membership requests

**Highlights**
- Courses with code, term, location and optional image, organized under admin-defined categories
- Task tracking per course with due dates, completion status, and owner-only editing
- Study group search by group name, course code, course title, or category, showing active groups only
- Membership requests with pending, accepted, or rejected status, and capacity checks when a leader accepts
- Group member list, group message board, and read-only visibility of all members' tasks for the group's course
- Cascading deletes: removing a category removes its courses and their tasks

## Architecture
- UI layer: Jetpack Compose screens
- Logic layer: ViewModels exposing StateFlow
- Data layer: Firebase Realtime Database with live listeners, so every screen updates in real time

## Screenshots

| Welcome | Study Group Search | Group Task View |
|:---:|:---:|:---:|
| <img src="screenshots/Welcome.png" width="220"> | <img src="screenshots/SearchStudyGroup.png" width="220"> | <img src="screenshots/GroupTaskView.png" width="220"> |

| Tasks | Registered Students | Membership Status |
|:---:|:---:|:---:|
| <img src="screenshots/ViewTasks.png" width="220"> | <img src="screenshots/RegisteredStudents.png" width="220"> | <img src="screenshots/MembershipStatus.png" width="220"> |

## My contributions (Steve Menjura)
- Category class, view model, and management page (add, list)
- Task class, view model, and task management page; integrated tasks into the course view
- Composition delete (deleting a course removes its tasks)
- Study group search and filter by name, course code, course title, and category
- Shared task visibility in the study group view
- Final UML domain model

## Setup
1. Clone the repo and open it in Android Studio
2. Create your own Firebase project and add your `google-services.json` to `app/`
3. Run on an emulator or device
