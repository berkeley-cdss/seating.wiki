# Exam Seating App

[![codecov](https://codecov.io/gh/berkeley-eecs/seating/graph/badge.svg?token=0FJ178HK0N)](https://codecov.io/gh/berkeley-eecs/seating)

The exam seating app's primary goal is to assign seats to students for exams.

## Introduction

The entire app is protected behind Canvas (bCourses) authentication and authorization, so only Berkeley students can access the app. Only individuals that are enrolled in a certain course can access the app for that course - the type of enrollment (student, staff, etc.) fetched from Canvas determines the level of access.

Course staff can create, edit, and delete exams, rooms, students rosters and preferences, assign seats to students, and mass email students about their assignments. Students can view their available seat assignment.

## Features and Benefits

- One stop platform to manage and access all course exams for both course staff and students.
- Ensures fair seating arrangements for all students taking the exam, while taking into account student seating and room preferences (e.g. lefty chair, small room, dsp accomodation etc.)
- Securely stores sensitive student and exam data, abiding by FERPA and other privacy laws, allowing only authorized staff to access the data.
- Streamlines the administrative process by automating seat assignment and room allocation, reducing the workload on staff and minimizing human errors.
- Allowing exam seating email notification and seating chart projection during the exam, smoothing the logistical processes for both students and staff.
- Allows staff to easily identify cheaters during exams by seating location, minimizing the possibility of academic misconduct or cheating during exams.