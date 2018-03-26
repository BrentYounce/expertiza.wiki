# Introduction

## About Expertiza
> Expertiza is a web application where students can submit and peer-review learning objects (articles, code, web sites, etc). It is used in select courses at NC State and by professors at several other colleges and universities.
> -- <cite> [Expertiza project](https://github.com/expertiza/expertiza) </cite>

## Project E1800 Overview
For the E1800 project, a course project for CSC 517 at NCSU during the Spring of 2018, certain improvements were made to the Expertiza system. Primarily, the goal of this project was to add past-due assignments to the student task list. The full list of tasks (the original task list with modifications from instructor feedback) is:

* Issue #80: Add past-due assignments to task list (on Student Task page). 
* Highlight with specific colors current and next due dates (on Student Task page). 
* Check for correction in due dates of assignments
* On the Student Task page, separate the list of 'teamed with' students from the current tasks box.
* Show required action on: every student has to review others work and give feedback. 
* Write all the required tests before implementing/refactoring the methods in the above mentioned classes. 

Some Additional tasks accomplished by our team are:

* Added pagination to past-due assignments on task list
* Refactored the controller classes: TODO
* TODO

## Overview of Files Modified

TODO: Make additions as you fill out below section

app/views/student_task/list.html.erb<br/>
app/controllers/student_task_controller.rb<br/>
app/helpers/student_task_helper.rb<br/>
config/initializers/will_paginate_array_fix.rb<br/>


## Detailed Explanation of Changes made: Primary tasks

### Adding past-due assignments to task page
TODO: Explanation (include screenshots!)<br/>
Currently, the student task list consists of one list of all assignments that are and have been assigned to the student regardless of their due date. Now a separate table exists for assignments that are past due. This table is sorted to show the most recent past due assignments at the top of the table. The table that used to be all student tasks is now assignments that are currently due. This table is sorted by due date to show assignments that are due the soonest at the top of the table. <br/>

This change mostly involved changes to the student_task_controller.rb and list.html.erb files. A helper function was also added to the student_task_helper.rb file to break a string into multiple lines, even in the middle of a word, if it contains a word that is very long.<br/>

In the student_task_controller.rb, a separate instance variable was created to contain only student tasks that are past due and sorted by date. The existing instance variable was recycled to contain all of the student tasks that are still currently due.<br/>

In the list.html.erb file a new table was created to hold all of the past assignments. Both the current assignments and past assignments tables are also individually paginated if there are more than 10 of either.<br/>

To create the ability for the will_paginate gem to add pagination based on an array the will_paginate_array_fix.rb file was added to the initializers folder.<br/>

![Past Due Table](https://imgur.com/a/wsJDQ)
<br/>

### Highlighting current and next due dates
TODO: Explanation (include screenshots!)<br/>
Currently, all of the tasks in the table have a white background regardless of when the task is due. To make it more apparent when due dates are approaching, each row will now highlight green, yellow, orange, or red depending on how many days out the assignment is due.<br/><br/>
This change involved adding a function to the student_task_helper.rb file as well as a change in list.html.erb.<br/><br/>
The change in student_task_helper.rb was a function that receives a due_date in Time format, converts it to DateTime then does a subtraction to DateTime.now to get how many days until the due date. Based on the result the function will return a string containing a color that will be the background of an individual row in the current assignments table.<br/>
![Background Coloring](https://imgur.com/o7nrSn1)<br/>


### Checking for correction in due dates of assignments
TODO: Explanation (still waiting on ability to create assignments for this one)

### Separate Teamed-with list from Tasks list
TODO: Explanation (include screenshots!)<br/>
Currently, the current tasks list, as well as students you have worked with, exist in the same box. This looks cluttered, so they have been separated to be their own boxes.<br/><br/>

This change involved editing list.html.erb.<br/><br/>

The information about students you have worked with was moved out of the existing "taskbox" div tag and into its own "taskbox" div tag to separate it. <br/><br/>
![Students Teamed with Task box](https://imgur.com/bT2ik5t)


### Show required action for reviews
TODO: Explanation (include screenshots!)

This change involved editing list.html.erb.<br/><br/>
The existing "Current Assignments" table was modified, so that the cells pertaining to the "Current Stage" would be formatted based on if the current stage was "Review". If the current stage is review, an icon appears next to the review link, as to draw users attention towards it. The hover text for the icon reads "Please complete peer review stage.", which is meant to heighten the importance of completing the peer review. 

### Testing
TODO: Explanation (include screenshots!)

## Detailed explanation of changes made: Additional tasks

### Separating current and past tasks lists
TODO: Explanation (include screenshots!)

### Added pagination to past-due assignments
TODO: Explanation (include screenshots!)<br/>
If there are more than 10 past or current assignments due, each table will individually paginate. Meaning you could be on page 2 of current assignments but also page 4 of past assignments. 

### Refactoring of TODO
TODO: Explanation

