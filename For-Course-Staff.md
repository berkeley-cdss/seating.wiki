This section aims to give guidance to course staff and course instructors who are using this app to manage exams. You will learn about the basic and advanced features and some common workflows.

If you are looking to view/update classroom layouts: [Seating Spreadsheet](https://docs.google.com/spreadsheets/d/16a1uZJl54A5_J2XpyzIBblH7LPlFCKc5Cx86CFTbZTA/edit?usp=sharing) (requires UC Berkeley login). To see how a room renders, or to build a new layout from one, use the [Seating Layout Preview](Seating-Layout-Preview).

# Basic Guide

## Step 1: Logging in

You will always need to login with your Canvas credentials in order to access the app. This credential will determine your course staff identity and give you access to relevant courses to manage.

![Seating Tool welcome page](https://github.com/berkeley-cdss/seating/assets/82516689/e69f1a4b-7906-48de-99f1-bbce47346277)
![CalNet log in page](https://github.com/berkeley-cdss/seating/assets/82516689/bae284fd-54a5-48af-bd5f-d1eb3d9eafb0)

## Step 2: Working with Course Offerings

After logging in you will be able to see a list of enrolled courses (we call it "course offerings"). Each row shows you a course start date and the course name. 

![Seating Tool Offering page showing "Staff Course Offerings", "Student Course Offerings", and "Other Course Offerings"](https://github.com/berkeley-cdss/seating/assets/82516689/3175adeb-4ca2-4921-8319-fd04617013f5)

If you don't see the "Staff Course Offerings" you are looking for, it means this tool has not been set up for that course yet. Click "Import Courses From Canvas" to set up a course to be used with the seating tool. You have to be a staff member of that course in Canvas (bCourses).

!["Add New Course Offerings" page](https://github.com/berkeley-cdss/seating/assets/82516689/72bb4c7f-21d6-49a0-a04d-9dd5d5affe53)

Click into any offering listed under "Staff Offerings" you want to work with to start managing exams for that offering.

## Step 3: Working with Exams

You will see a list of existing exams created for this offering, if other course staff have already logged in and created some. Click into any of them to start working with the exam.

![Example exams page with two listed exams](https://github.com/berkeley-cdss/seating/assets/82516689/6f4681ed-d064-4ff5-a4bf-722bce5f7b73)

If nobody has created an exam under that course, the list will naturally be empty. If you want to create a new exam, click the "ADD EXAM" button. You will see a form. Simply type in relevant information and click "CREATE". 

![Create new exams page filled out to add a "final" exam](https://github.com/berkeley-cdss/seating/assets/82516689/7ff6e980-bffc-4b09-b16c-cba2f8584ff3)

"Exam Internal Name" is a unique id used internally in the app and cannot contain spaces. , "Exam Display Name" is what students see.

After the exam is created, you will see it in the list.

![Example exams page with three listed exams, including the newly created "final" exam](https://github.com/berkeley-cdss/seating/assets/82516689/1beda94c-bdd4-465b-a26c-4994039c7b3c)

You can star or delete exams on this page too. Starring an exam is only a visual effect. Sometimes you want to star an exam to denote that this exam is the most current one. There is one active exam per course at all time, and that row is highlighted yellow.

## Step 4: Working with Rooms

After clicking into an exam, you will see a list of rooms already imported for this exam. They represent the actual rooms in which students sit for this exam.

![Rooms page with "No room set up yet."](https://github.com/berkeley-cdss/seating/assets/82516689/b87c493e-b9df-4be2-8135-5836b1a08d89)

Click "ADD ROOMS" to import a room. There are multiple ways to import a room but for this guide, we will use the most common way, which is importing from the room master sheet.

![Import room page toggled to "Import from master sheet"](https://github.com/berkeley-cdss/seating/assets/82516689/edd1892e-83e0-49f2-9f35-29e8e6761db8)

Place a check next the room you want to use for the exam, and type in the start time and duration (these are optional) for using this room, and click "IMPORT".

![The check next to 2060 VLSB has been marked and start time and duration have been entered.](https://github.com/berkeley-cdss/seating/assets/82516689/59becba7-eacf-4310-8cd7-3ef5b71fb6dd)

Now, the room should be imported.

![Rooms page with 2060 VLSB listed](https://github.com/berkeley-cdss/seating/assets/82516689/941240ad-70b3-473c-9027-212db021633a)

You can edit room information and delete rooms on this page too. You can add additional rooms following the same procedure. The same room can be added multiple times as long as each has a different start time.

## Step 5: Working with Student Rosters

Now, you should import your student roster to the app. Go to the student page (found on the top navigation bar) and see a list of already imported students.

![Students page containing no students](https://github.com/berkeley-cdss/seating/assets/82516689/a394e18f-8b0f-4299-90d4-3e947d0621c0)

Most likely, for a newly created exam, no student has been imported yet. 

Please be aware that rooms and students for different exams are all independent, even for exams in the same course. It is possible that not all students will take all exams for a course (like in the case of late drops). And most likely different exams will use different rooms, too.

Click the add student icon (the little head) to import students. There are multiple ways to import students as well, but in this guide we will use recommended way - importing from Canvas roster.

![Import students page toggled to "Import from Canvas roster"](https://github.com/berkeley-cdss/seating/assets/82516689/e913d46d-8ce0-45f8-abc5-a9487f094b66)

There are various import strategies to configure, but we just leave everything as default as we are importing for the first time. The options will be more relevant if we import rosters multiple times and needs to resolve conflicts. Clicking "IMPORT" pulls the student rosters from Canvas and populates them into the app. It might take some time, and when it is finished you will be directed back to the student list page.

![Student page now showing students have been added to the seating tool](https://github.com/berkeley-cdss/seating/assets/82516689/c5ed457a-2e7c-4ddf-a515-8372647788a0)

Now, all students are imported and show up in our application.

You might see import errors. That is because canvas student roster sometimes has insufficient information (a student without an email or a name, for example). If this happens you will be notified. Make sure to check through the errors and ensure everybody who needs to take the exam is added.

You can edit or delete student information on this page.

## Step 6: Editing Student Preferences

As mentioned before, the student roster could come from different sources (Google Sheets, CSV upload, Canvas Roster etc.) but they will be consolidated within the app itself. We encourage you to use the app data as the single source of truth.

Students are uniquely identified by their Canvas ID (bCourses ID). If the same students are imported multiple times with different info each time, the conflict must be resolved. This tool allows various strategies to resolve conflict (merge, overwrite, ignore, etc.). For more information, read Advanced Topics below.

Continuing with our simple example, after importing the student list, you may need to tweak student preferences (e.g. lefty, righty, front, back, etc.) in app to indicate specific preferences. 

First off, we will add a "righty" preferences to all students. Click the pen icon on top of the roster, check "Edit all" and put "righty" for "New Wants".

Wants and Avoids comes in comma-separated form. For example, if a student should avoid "righty" and "broken" seat, you should type in "righty,broken" in the "New Avoids" field.

The room wants and room avoids present you a list of room this student should want or avoid. When you have multiple room sessions for an exam, you might want to force certain students to have a certain room - then this feature will be useful.

![Update profile for multiple students page](https://github.com/berkeley-cdss/seating/assets/82516689/19ba060f-0894-41ce-a1a9-a165949ab478)

Click "MAKE EDITS" to submit.

In the current view, you should see that all students (incorrectly) want a "righty" seat. Then, we tweak a specific student to prefer "lefty" and avoid "hallway". Click the edit icon (the pen icon) on a student row to do so. You will be directed to a similar edit page where you are only editing one single student. Again, when you are done editing, click "MAKE EDITS" to submit.

![Students page with new wants/avoids edits](https://github.com/berkeley-eecs/seating/assets/82516689/a883242d-139a-4fdc-a0e5-ed2b0d4153d0)

All changes will show up on the updated student list. Keep editing until you finalize all student preferences. 

Course staff should consider how to gather student preferences. Assuming we don't have too many unique preferences here, you may want to ask students to fill out a Google Form (giving them checkboxes), then read information from the Google Form submission to fill their preferences into the app manually. You don't have to edit one by one; the app supports bulk editing.

If the scale is large, this app supports importing and exporting Google Sheet or CSV. For bulk editing student preferences, you may want to export the roster from app, make edits (manually, or by course maintained scripts), and import again. Make sure they are in the correct format. For details please see the advanced topics.

**If you're attempting to assign alternate seating, be sure to assign the appropriate alternate seating preference to every student.** The preference is named exactly as it is on the Rooms Google Sheet.

## Step 7: Assigning seats

If you are now sure about your student and room data, click the "Assign" button (the checkbook icon) to start assigning seats. 

![Assign students page](https://github.com/berkeley-cdss/seating/assets/82516689/f2207420-4613-4ca3-9017-7cef2f74f38e)

Just click "ASSIGN" to assign seats.

![Students page shown with no seats and a warning message that ends with "Seat with such preference does not exist or runs out"](https://github.com/berkeley-cdss/seating/assets/82516689/18a3fca9-c7b8-40ee-8e80-530cd96696ab)

Oops. We see an error. This usually means we don't have enough seats to fit certain student preference. Indeed, we have a student who wants LEFTY seat, but if we look into the room we have imported for this exam, there is no LEFTY seat at all!

![Page showing 2060 VLSB seating](https://github.com/berkeley-cdss/seating/assets/82516689/ca2d48cc-55f4-4c3e-8383-2854adff9e2c)

Every seat is RIGHTY. To resolve this issue, you probably need to discuss with the other staff to see if you could make an accommodation for this student. Either get a new room with LEFTY seats, or make a special arrangement for this one student. In this guide, we will assume that the course staff is able to get another small room with LEFTY seat. We will import that room.

![Rooms list showing Evans 10 and 2060 VLSB](https://github.com/berkeley-cdss/seating/assets/82516689/3c0ce1f3-fd23-4389-8cc1-f130d18b8334)

Now go back to student list and attempt assigning again. Now it works.

![Student page with all students assigned a seat.](https://github.com/berkeley-cdss/seating/assets/82516689/c2f286a6-c6a1-4a2f-b647-38b7f864631b)

Everybody has a seat now.

## Step 8: Emailing Students

> [!WARNING]
> The email feature of the seating tool is [known to be buggy especially for large courses](https://github.com/berkeley-cdss/seating/issues/86). Therefore, we recommend using [YAMM](https://yamm.com/) as a workaround until this issue is fixed. To do this, you should [export](#export) the roster for your course with their assigned seats from the seating tool as a CSV, upload that CSV to Google Sheets, and then connect YAMM to that Google Sheet to send your emails.

You are done assigning! Now, you can click the "Email" button to bulk send out emails to students about their seat assignments.

Minimally, you need to put in a sender's address. It is recommended to also cc all email to an instructor or SPA inbox so that you know which emails are sent.

![Email draft page](https://github.com/berkeley-cdss/seating/assets/82516689/fc4fcace-e60f-415b-88c9-b4ff59f3f616)

You can also edit the email template. For example, you could add a signature or other information. The stuff in `{{ }}` are placeholders that gets substituted when email sent out. There is a "PREVIEW" button to preview HTML content.

![Email preview](https://github.com/berkeley-cdss/seating/assets/82516689/90f5d750-d81a-4b18-93c7-16f4c88762a5)

Double check the email, and click "SEND"!

Woohoo, we got the email :)

![Email found in inbox](https://github.com/berkeley-cdss/seating/assets/82516689/0551458e-97f5-4a58-ba88-aff7cb8ccde6)

Remember, you can always re-trigger email sending individually by clicking the email icon on the student row.

## Step 9: Getting Seating Chart & Public Seat URL

You can project the seating chart to the audience during the exam. Simply go to the respective room page.

![Seating chart of Evans 10 with assigned seats](https://github.com/berkeley-cdss/seating/assets/82516689/b7626eeb-adde-4ea2-8395-25a448fc2bb0)

Public single seat urls that are student-facing can be retrieved by exporting the student roster from the student page.

Now you are done with the basic guide.

# Advanced Topics

## Importing From Google Sheet/CSV

You could import students or rooms from a public Google Sheet or from uploading a CSV file, or even from typing in some CSV rows (suitable for small scale). Please note that the Google Sheet needs to be public. 

Google Sheet or CSV all use the same format. When you are creating your custom google sheet or CSV file, you will need to be aware of the format of Google Sheet or CSV file:

After you prepared your sheet, simply enter Google Sheet URL and tab name and import. Or, if you are using CSV, upload it to import.

### Student sheet format

![Screenshot of a Google Sheet example](https://github.com/berkeley-cdss/seating/assets/82516689/b68def84-c4ca-45a9-ada5-3e106810d138)

Regardless using Google sheet or csv file, the student sheet needs to have the following headers: `email` `name` `student id` `canvas id`. 

All remaining headers are treated as student preference values and are optional (with a few reserved keywords: `['email', 'name', 'bcourses id', 'canvas id', 'student id', 'emailed', 'seat id', 'assignment', 'session name', 'room name', 'seat name', 'public seat url']`). 

For example if a student's `lefty` column is marked `true`, that means this student wants LEFTY seats. If `false`, it means this student should avoid LEFTY seat. Leaving it empty means this attribute won't appear in student wants or avoids at all. A student who wants LEFTY will be assigned to a LEFTY seat in our assigning algorithm. Preferences are case-insensitve.

Importing students this way has the benefit of importing their preferences as well so you don't need to manually edit them in app one by one.

### Room sheet format

![Example room sheet](https://github.com/berkeley-cdss/seating/assets/82516689/8d62e157-5efe-41ed-9a64-5141998f88f8)

Regardless using Google sheet or csv file, the student sheet needs to have the following headers: `row` `seat` `x` `y`.

Each row in the room sheet represents a seat, the "row" and "seat" columns specify the name of a seat, for example, "row"=A and "seat"=1 then this seat is named "A1". The "x" and "y" are the coordinates in the seating chart. If "x" is left blank, it defaults to one space stage right (house left) to the previous seat. If "y" is left blank, it defaults to the Y coordinate of the previous seat.

All remaining headers of the sheet are treated as seat attribute values and are optional. For example if a seat's `lefty` column is checked, then that means the seat is LEFTY, and vice versa. Blank values means false.

The above describes adding "fixed seats" to a room, i.e., a seat with a fixed position and thus a name. We can also add "movable seats" to a room. Simply leave all `row` `seat` `x` `y` field blank, and only fill in the attributes. Such seat does not have name or position but still exist in a room and students might get assigned to it. This will work for movable chairs in a room.

Importing rooms from master sheet is essentially still importing room from a google sheet, but the course staff over the years have compiled a master sheet for common exam rooms which can be accessed [here](https://docs.google.com/spreadsheets/d/16a1uZJl54A5_J2XpyzIBblH7LPlFCKc5Cx86CFTbZTA), and this url is hardcoded into the app already for convenience. If you mapped out a new room, consider contributing to the master room sheet.

## Import Strategy

Students are uniquely identified by their Canvas ID. If rows with the same Canvas ID show up multiple times during multiple imports and their information differs, the conflict must be resolved. Here are the possible strategies for resolving conflicts this app supports. You can configure these while importing students.

- `Revalidate Existing Seat Assignments`
	- `True`: Preferences might get updated after this import. Choose `True` to revalidate the existing seat assignment (if any) against the new preferences. If not valid, assignment would be set to null.
	- `False`: no revalidation. 
- `Student Basic Info Update Import Strategy` / `Student Preference Update Import Strategy`
	- `MERGE`: New values would be used if present, unless new value is blank or not provided, in which case old values are used.
	- `OVERWRITE`: New values would be used. If blank, then the existing values would be nullified too.
	- `IGNORE`: only old values are used.
- `Seat Assignment Import Strategy`
	- `IGNORE`: don't import seat assignment, even though it might be present in the import sheet.
	- `FORCE`: always import seat assignment, ignoring any preferences, existing or updated.
	- `REVALIDATE`: import the new seat assignment only if it conforms to the existing/updated preferences
- `New Row Strategy`
	- `APPEND`: add in new students
	- `IGNORE`: don't add in new students that are not already existing
- `Missing Row Strategy`
	- `REMOVE`: remove students that are missing from the new sheet
	- `IGNORE`: don't remove students that are missing from the new sheet

## Export

The import and export of students in this app is fully symmetric, in the sense that there is no information loss if you export a student roster (with preferences configured and potentially even some seats assigned) and import it again **to the same exam.**

The exported sheet would have these columns: `['name', 'email', 'student id', 'canvas id', 'session name', 'seat name', 'emailed', 'room id', 'seat id', 'public seat url']` minimally, with any preferences being an additional column as specified in the import sheet format.

The `session name` `seat name` `public seat url` are just for course staff to read.

## Room Preferences

Sometimes you have more than one room session and you want certain students to be only assigned to a particular session. For example, all DSP students should get to the DSP room.

This is possible. Simply edit student room wants and avoid to make sure the assigning algorithm only put them in certain rooms.

![Profile update page with room preferences selected](https://github.com/berkeley-cdss/seating/assets/82516689/5066949b-9370-487b-8c64-89ce806091e9)

If you are using CSV or Google Sheets you can upload room preferences there. However, you have to know the internal ID of a room. It is easiest to find a room's internal id from the room's URL: https://seating.eecs.cloud/offerings/<offering-id>/exams/<exam-name>/rooms/<room-id>/ Let's say you want to set a student to avoid Evans 10, and you know Evans 10 has an internal ID of 23. Just add a `room:23` column and set it to `false` for that student row.

