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

* Cleaned up Student Task page by separating Current and Past assignment lists
* Added pagination to past-due assignments on task list
* Refactored the controller classes: TODO
* TODO

## Overview of Files Modified

TODO: Make additions as you fill out below section
app/views/student_task/list.html.erb
app/controllers/student_task_controller.rb
app/helpers/student_task_helper.rb
config/initializers/will_paginat_array_fix.rb


## Detailed Explanation of Changes made: Primary tasks

### Adding past-due assignments to task page
TODO: Explanation (include screenshots!)
Currently, the student task list consists of one list of all assignments that are and have been assigned to the student regardless of their due date. Now a separate table exists for assignments that are past due. This table is sorted to show the most recent past due assignments at the top of the table. The table that used to be all student tasks is now assignments that are currently due. This table is sorted by due date to show assignments that are due the soonest at the top of the table.
![](https://imgur.com/a/wsJDQ)

### Highlighting current and next due dates
TODO: Explanation (include screenshots!)

### Checking for correction in due dates of assignments
TODO: Explanation (still waiting on ability to create assignments for this one)

### Separate Teamed-with list from Tasks list
TODO: Explanation (include screenshots!)

### Show required action for reviews
TODO: Explanation (include screenshots!)

### Testing
TODO: Explanation (include screenshots!)

## Detailed explanation of changes made: Additional tasks

### Separating current and past tasks lists
TODO: Explanation (include screenshots!)

### Added pagination to past-due assignments
TODO: Explanation (include screenshots!)

### Refactoring of TODO
TODO: Explanation

