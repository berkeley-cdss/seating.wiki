This section aims to give guidance to course staff and course instructors who are using this app to manage exams. You will learn about the basic and advanced features and some common workflows.

# Basic Guide

## Step 1: Logging in



You will always need to login with your canvas credentials in order to access the app. This credential will determines your course staff identity and give you access to relevant courses to manage. You will manage all course you are staffing in this one single app!

![image](https://github.com/berkeley-eecs/seating/assets/82516689/e69f1a4b-7906-48de-99f1-bbce47346277)
![image](https://github.com/berkeley-eecs/seating/assets/82516689/bae284fd-54a5-48af-bd5f-d1eb3d9eafb0)

## Step 2: Working with Course Offerings

After logging in you will be able to see a list of enrolled courses (we call it "course offerings"). Each row shows you a course start date and the course name. 

![image](https://github.com/berkeley-eecs/seating/assets/82516689/3175adeb-4ca2-4921-8319-fd04617013f5)

If you don't see the "Staff Course Offerings" you are looking for, it means this tool has not been set up for that course yet. Click "Import Courses From Canvas" to set up a course to be used with the seating tool. You have to be a staff member of that course in Canvas (bCourses).


Click into any offering listed under "Staff Offerings" you want to work with to start managing exams for that offering.

## Step 3: Working with Exams

You will see a list of existing exams created for this offering, if other course staff have already logged in and created some. Click into any of them to start working with the exam.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/4a337cbc-0b77-4b44-b162-c28abd8ec369)

If nobody has created any exam under that course, the list is empty. If you want to create a new exam, click the "ADD EXAM" button. You will see a form. Simply type in relevant information and click "CREATE". 

![image](https://github.com/berkeley-eecs/seating/assets/82516689/92c78594-49cb-4aa1-9500-b0b6830bfc6c)

`name` of exam is a unique id used internally in the app, while `display_name` is what students see.

After the exam is created, you can see it in the list.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/f8f326c6-c1bc-4713-91f1-1b09c750bb56)

You can star or delete exams on this page too. Starring an exam won't do anything other than a visual effect. Sometimes you want to star an exam to denote that this exam is the most current one.

## Step 4: Working with Rooms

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

## Step 5: Working with Student Roster

Now, you should import student roster to the app. Go to student page and see a list of students already imported by navigating from the top navigation bar.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/4d8d191c-9b3f-489a-877e-8ab2b62eb28d)

Most likely, for a newly created exam, no student has been imported yet. Please be aware that rooms and students for different exams are all independent, even for exams in the same course. This is because all the same set of students will take all exams of a course, and most likely different exams use different sets of rooms too.

Click the add student icon (the little head) to import students. There are multiple ways to import students as well, but in this guide we will use the most common way - importing from canvas roster.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/4c370034-106d-455f-9705-0b0467a84107)

Simply click "IMPORT". This pulls the student rosters from the canvas API and populate them into the app. It might take some time, and when it is finished you will be directed back to the student list page.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/b7e8bed0-c50c-4b2f-a3b3-bb3b64c22dca)

You might see import errors. That is because canvas student roster sometimes has insufficient information (a student without email or without name, for example). Make sure to check through the errors and make sure everybody who wants to take the exam is added.

You can edit or delete student information on this page.

## Step 6: Edit Student Preferences and Assigning Seats

As mentioned before, student roster could come from different sources (Google Sheets, csv upload, Canvas API Roster etc.) but they will be consolidated within the app itself. We encourage you to use the app data as the single source of truth. Remember, multiple imports of the same student will be merged.

After importing student list, you may need to tweak student preferences (e.g. lefty, righty, front, back, etc.) in app to indicate specific preferences. Simply click the edit icon (the pen) on student roster page to do so.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/7c4a7547-213a-4a83-8e93-6e69a5064b0d)

Wants and Avoids comes in comma-separated form. For example, if a student should avoid "righty" and "broken" seat, you should type in "righty,broken" in the "New Avoids" field.

The room wants and room avoids present you a list of room this student should want or avoid. When you have multiple room sessions for an exam, you might want to force allocate certain students to a room - then this feature will be useful.

When you are done editing, click "MAKE EDITS" to submit.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/d1480098-985a-425b-900d-51413432d840)

You will see the updated student list. Keep editing until you finalize all student preferences. 

A question to think about for course staff is how you would gather student preferences. You can ask students to fill out a google form and give them checkboxes, then read information from the google form and fill up their preference in the app manually, or somehow export to a google spreadsheet and import it to app (the app does support import google sheet information, but make sure they are in the correct format. For details please see next section). I have not tested any automatic workflow from google form to google spreadsheet yet.

## Step 7: Assigning seats!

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

## Step 8: Emailing Students

You are done assigning! Now, you can click the "Email" button to bulk send out emails to students about their seat assignments.

Minimally, you need to put in a sender's address. It is recommended to also cc all email to an instructor/admin inbox so that you know which emails are sent.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/fc4fcace-e60f-415b-88c9-b4ff59f3f616)

You can also edit the email template. For example, add some signature, add some other information to include, etc. The stuff in `{{ }}` are placeholders that gets substituted when email sent out. There is a "PREVIEW" button to let you preview the html content.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/90f5d750-d81a-4b18-93c7-16f4c88762a5)

Double check, and click "SEND"!

Woohoo, we got the email :)

![image](https://github.com/berkeley-eecs/seating/assets/82516689/0551458e-97f5-4a58-ba88-aff7cb8ccde6)

Remember, you can always re-trigger email sending individually by clicking the email icon on the student row.

## Step 9: Getting Seating Chart

You can project the seating chart to the audience during the exam. Simply go to the respective room page.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/b7626eeb-adde-4ea2-8395-25a448fc2bb0)

Now you are done with the basic guide.

# Advanced Topics

## Importing From Google Sheet/CSV

You could import students or rooms from a public google sheet or from uploading a csv file. Please note that the google sheet needs to be public. When you are creating your custom google sheet or csv file, you will need to be aware of the format of google sheet or csv file:

After you prepared your sheet, simply enter google sheet url and tab name/upload the csv and import.

### Student sheet format

![image](https://github.com/berkeley-eecs/seating/assets/82516689/b68def84-c4ca-45a9-ada5-3e106810d138)

Regardless using Google sheet or csv file, the student sheet needs to have the following headers: `email` `name` `student id` `canvas id`. 

All remaining headers are treated as student preference values and are optional. For example if a student's `lefty` column is marked `true`, that means this student wants this LEFTY seats. If `false`, it means this student should avoid LEFTY seat. Leaving it empty means this attribute won't appear in student wants or avoids at all. A student who wants LEFTY will be assigned to a LEFTY seat in our assigning algorithm.

Importing students this way has the benefit of importing their preferences as well so you don't need to manually edit them in app one by one.

### Room sheet format

![image](https://github.com/berkeley-eecs/seating/assets/82516689/8d62e157-5efe-41ed-9a64-5141998f88f8)

Regardless using Google sheet or csv file, the student sheet needs to have the following headers: `row` `seat` `x` `y`.

Each row in the room sheet represents a seat, the "row" and "seat" columns specify the name of a seat, for example, "row"=A and "seat"=1 then this seat is named "A1". The "x" and "y" are the coordinates in the seating chart. If "x" is left blank, it defaults to one space stage right (house left) to the previous seat. If "y" is left blank, it defaults to the Y coordinate of the previous seat.

All remaining headers of the sheet are treated as seat attribute values and are optional. For example if a seat's `lefty` column is checked, then that means the seat is LEFTY, and vice versa. Blank values means false.

The above describes adding "fixed seats" to a room, i.e., a seat with a fixed position and thus a name. We can also add "movable seats" to a room. Simply leave all `row` `seat` `x` `y` field blank, and only fill in the attributes. Such seat does not have name or position but still exist in a room and students might get assigned to it. Think about movable chairs in a room.

Importing rooms from master sheet is essentially still importing room from a google sheet, but the course staff over the years have compiled a master sheet for common exam rooms which can be accessed [here](https://docs.google.com/spreadsheets/d/16a1uZJl54A5_J2XpyzIBblH7LPlFCKc5Cx86CFTbZTA), and this url is hardcoded into the app already for convenience. If you mapped out a new room, consider contributing to the master room sheet.

## Room Preferences

Sometimes you have more than one room session and you want certain students to be only assigned to a particular session. For example, all DSP students should get to the DSP room.

This is possible. Simply edit student room wants and avoid to make sure the assigning algorithm only put them in certain rooms.

![image](https://github.com/berkeley-eecs/seating/assets/82516689/5066949b-9370-487b-8c64-89ce806091e9)

## Movable Seats

There are many cases where exact seating location does not matter and only which room to go to matters. For example, you have a pretty small room with 10 or so seats and you just want to slot in 10 students and let the course staff on the spot to manage them.

This is possible. For details refers to this [PR](https://github.com/berkeley-eecs/seating/pull/27).


