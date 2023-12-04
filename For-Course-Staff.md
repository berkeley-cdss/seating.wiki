This section aims to give guidance to course staff and course instructors who are using this app to manage exams. You will learn about the basic and advanced features and some common workflows.

## Quick Start (A Basic Workflow)

### Step 1: Logging in

You will always need to login with your canvas credentials in order to access the app. This credential will determines your course staff identity and give you access to relevant courses to manage. You will manage all course you are staffing in this one single app!

![image](https://github.com/berkeley-eecs/seating/assets/82516689/bae284fd-54a5-48af-bd5f-d1eb3d9eafb0)

### Step 2: Working with Course Offerings

After logging in you will be able to see a list of enrolled courses (we call it "course offerings"). Each row shows you a course start date and the course name. 

![image](https://github.com/berkeley-eecs/seating/assets/82516689/729418dd-1c1f-4b2e-8f6c-933e9498d835)

Click into any offering listed under "Staff Offerings" you want to work with to start managing exams for that offering.

### Step 3: Working with Exams

You will see a list of existing exams created for this offering, if other course staff have already logged in and created some. Click into any of them to start working with the exam.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/4a337cbc-0b77-4b44-b162-c28abd8ec369)

If nobody has created any exam under that course, the list is empty. If you want to create a new exam, click the "ADD EXAM" button. You will see a form. Simply type in relevant information and click "CREATE". 

![image](https://github.com/berkeley-eecs/seating/assets/82516689/92c78594-49cb-4aa1-9500-b0b6830bfc6c)

`name` of exam is a unique id used internally in the app, while `display_name` is what students see.

After the exam is created, you can see it in the list.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/f8f326c6-c1bc-4713-91f1-1b09c750bb56)

You can star or delete exams on this page too. Starring an exam won't do anything other than a visual effect. Sometimes you want to star an exam to denote that this exam is the most current one.

### Step 4: Working with Rooms

After clicking into an exam, you will see a list of existing rooms already imported for this exam. They represent the actual rooms to be used.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/c5016b2a-0ad6-4780-8179-e86cccd9435a)

For our newly created exam, both list are empty. You will want to import rooms and students so you can start assigning seats. 

Click the "ADD ROOMS" to import a room. There are multiple ways to import a room but for this guide, we will use the most common way, which is importing from the room master sheet.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/831ff033-e60b-488b-8c4b-c3744182c0a2)

Simply check the room you want to use for this exam, and type in the start time and duration (these are optional) for using this room, and click "IMPORT".

![image](https://github.com/berkeley-eecs/seating/assets/82516689/628c4b4b-2277-44ae-9702-9ee72e1df4a2)

Now, room should be imported.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/16bad89d-b5a4-4b5a-b4e0-9644f265e215)

You can edit room information or delete room on this page too. Of course you can add more rooms by following the same procedure. The same room can also be added multiple times as long as they have a different start time.

### Step 5: Working with Student Roster

Now, you should import student roster to the app. Go to student page and see a list of students already imported by navigating from the top navigation bar.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/4d8d191c-9b3f-489a-877e-8ab2b62eb28d)

Most likely, for a newly created exam, no student has been imported yet. Please be aware that rooms and students for different exams are all independent, even for exams in the same course. This is because all the same set of students will take all exams of a course, and most likely different exams use different sets of rooms too.

Click the add student icon (the little head) to import students. There are multiple ways to import students as well, but in this guide we will use the most common way - importing from canvas roster.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/4c370034-106d-455f-9705-0b0467a84107)

Simply click "IMPORT". This pulls the student rosters from the canvas API and populate them into the app. It might take some time, and when it is finished you will be directed back to the student list page.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/b7e8bed0-c50c-4b2f-a3b3-bb3b64c22dca)

You might see import errors. That is because canvas student roster sometimes has insufficient information (a student without email or without name, for example). Make sure to check through the errors and make sure everybody who wants to take the exam is added.

You can edit or delete student information on this page.

### Step 6: Edit Student Preferences and Assigning Seats

As mentioned before, student roster could come from different sources (Google Sheets, csv upload, Canvas API Roster etc.) but they will be consolidated within the app itself. We encourage you to use the app data as the single source of truth. Remember, multiple imports of the same student will be merged.

After importing student list, you may need to tweak student preferences (e.g. lefty, righty, front, back, etc.) in app to indicate specific preferences. Simply click the edit icon (the pen) on student roster page to do so.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/7c4a7547-213a-4a83-8e93-6e69a5064b0d)

Wants and Avoids comes in comma-separated form. For example, if a student should avoid "righty" and "broken" seat, you should type in "righty,broken" in the "New Avoids" field.

The room wants and room avoids present you a list of room this student should want or avoid. When you have multiple room sessions for an exam, you might want to force allocate certain students to a room - then this feature will be useful.

When you are done editing, click "MAKE EDITS" to submit.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/d1480098-985a-425b-900d-51413432d840)

You will see the updated student list. Keep editing until you finalize all student preferences. 

A question to think about for course staff is how you would gather student preferences. You can ask students to fill out a google form and give them checkboxes, then read information from the google form and fill up their preference in the app manually, or somehow export to a google spreadsheet and import it to app (the app does support import google sheet information, but make sure they are in the correct format. For details please see next section). I have not tested any automatic workflow from google form to google spreadsheet yet.

### Step 7: Assigning seats!

If you are now sure about your student and room data, click the "Assign" button (the checkbook icon) to start assigning seats. 

![image](https://github.com/berkeley-eecs/seating/assets/82516689/f2207420-4613-4ca3-9017-7cef2f74f38e)

Just click "ASSIGN" to assign seats.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/6fe8f880-3463-415d-8d5a-7c3a2ae00a3d)

Oops. We see an error. This ususally means we don't have enough seats to fit certain student preference. Indeed, we have a student who wants LEFTY seat, but if we look into the room we have imported for this exam, there is no LEFTY seat at all!

![image](https://github.com/berkeley-eecs/seating/assets/82516689/ca2d48cc-55f4-4c3e-8383-2854adff9e2c)

Every seat is RIGHTY. To resolve this issue, you probably need to discuss with the other staff to see if you could make an accomodation for this student. Either get a new room with LEFTY seats, or make a special arrangement for this one single student. In this guide, we will assume that the course staff is able to get another small room with LEFTY seat. We will import that room.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/01c25f7e-fbb5-44d4-95d4-bb23dfefe8e5)

Now go back to student list and attempt assigning again. Now it works.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/35bebd10-28ba-4148-83fa-1cbd6ec315c0)

Everybody has a seat now.

### Step 8: Emailing Students

You are done assigning! Now, you can click the "Email" button to bulk send out emails to students about their seat assignments.

Minimally, you need to put in a sender's address. It is recommended to also cc all email to an instructor/admin inbox so that you know which emails are sent.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/fc4fcace-e60f-415b-88c9-b4ff59f3f616)

You can also edit the email template. For example, add some signature, add some other information to include, etc. The stuff in `{{ }}` are placeholders that gets substituted when email sent out. There is a "PREVIEW" button to let you preview the html content.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/90f5d750-d81a-4b18-93c7-16f4c88762a5)

Double check, and click "SEND"!

Woohoo, we got the email :)

![image](https://github.com/berkeley-eecs/seating/assets/82516689/0551458e-97f5-4a58-ba88-aff7cb8ccde6)

Remember, you can always re-trigger email sending individually by clicking the email icon on the student row.

Now you are done with the basic guide.

## Advanced Topics

### Importing Rooms or Student From Google Sheet/CSV

You could import students or rooms from a public google sheet or from uplo

### Importing Rooms

- All Room data are entered from a Google Sheet. Thus, you will need login to Google to import rooms. You can only use Google Sheets that you have access to from your Google account.
- There is a [master room sheet](https://drive.google.com/open?id=1cHKVheWv2JnHBorbtfZMW_3Sxj9VtGMmAUU2qGJ33-s) containing some commonly used exam rooms and seat information. This sheet is already hardcoded into the seating app. To import a room from the master sheet, simply select the room name from the checkbox menu.
- You can also create your own sheet and type in the sheet url and tab to import a custom room. You may reference [rooms](https://drive.google.com/drive/u/1/folders/0B7ZiW-W5STesMG50eDgxNlJBZ1E) used in the past years.
- On the import page, you can preview the seating chart for a room by specifying a room name, Google Sheets URL, and sheet name. Create the room when you're sure it's ready.
- If you created your own room sheet because it previously did not exist, consider adding the sheet to the master sheet.

#### Google Sheets Format for Rooms

- One row of the spreadsheet corresponds to one row.
- The "Row" and "Seat" columns specify the name of a seat.
- The "X" and "Y" are the coordinates in the seating chart. If "X" is left blank, it defaults to one space stage right (house left) to the previous seat. If "Y" is left blank, it defaults to the Y coordinate of the previous seat.
- The remaining columns are arbitrary TRUE/FALSE "attributes", which can give labels to seats such as LEFTY, RIGHTY, AISLE, FRONT, or RESERVED. A blank value is interpreted as FALSE. Student preferences are given in terms of these labels, and are used to match students to seats.

#### Importing Students

- Student data can be imported from a Google Sheet. Thus, you will need login to Google to import students. You can only use Google Sheets that you have access to from your Google account.
- To import students for an exam, create a Google spreadsheet with the columns "Name", "Student ID", "Email", and "Canvas ID". The remaining columns are arbitrary attributes (ex: LEFTY, RIGHTY, BROKEN) that express student preferences - check your room sheet for the available attributes.
- For example, if a student has LEFTY=TRUE, they will be assigned a seat with the LEFTY attribute. If a student has LEFTY=FALSE, they will be assigned a seat without the LEFTY attribute. If a student's LEFTY attribute is blank, then they will could be assigned to either a LEFTY or non-LEFTY seat as if they don't care.
- Student data can also be imported from Canvas Roster. Importing students this way results in all students from the roster being added to the database without any preferences/attributes. You can then manually add preferences/attributes to students.
- Remember, data can come from different sources but must be consolidated within the app itself. Multiple imports of the same student will be merged according to their Canvas ID (other fields would be updated to the latest import, if they are different).

#### Reviewing Data, Assigning Seats

- After importing rooms and students, you might need to review data (especially student preferences) before assigning seats. If you see problems, just edit student datatable on the app. The workflow is pretty intuitive as it basically resembles a spreadsheet.
- Any change of student preference attributes will make the student unassigned. You will need to reassign seats after making changes.
- Assign students by clicking on the `assign` button. Only unassigned students will be assigned a seat.
- You can mannually unassign students from the student table too.

#### Emailing students

In the emailing page, you should specify minimally sender's address and sender's signature. The signature is appended to the end of the email body. You can also specify additional text to be appended to the end of the email body (this is a good place to tell students what to do if they have concerns about their seating assignments). The email body is generated from a template. The template is a html file that you can edit. The template is located at `server/services/email/templates/assignment_inform_email.html` and its variables are automatically filled in.

#### Get Roster Photos

(Under Construction; content might be outdated)

To allow for roster photos to appear in the app, set the `PHOTO_DIRECTORY` env
variable to a directory containing files at the path:

    {PHOTO_DIRECTORY}/{Course Offering}/{bCourses ID}.jpeg

The bCourses ID column is used to determine which photo to display for which
student.

In the past, we've used the DownThemAll Firefox extension to grab all of our
roster photos from bCourses. That extension no longer works in Firefox Quantum,
so you can either use an old version of Firefox with support for legacy add-ins,
or use the script `download_bcourses_photos.py` in this repo.

#### During the exam

(Under Construction; content might be outdated)

Staff can project the seating chart, and use the seating chart to identity
cheaters.