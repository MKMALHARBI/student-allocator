# Student Placement Allocator: user manual

[دليل المستخدم بالعربية](manual_ar.md)

The program allocates students to training hospitals or research projects. It works offline: the students' data stays on the computer and is sent nowhere. The pages on the left follow the order of the work, from loading the files to the letters for students.

**Contents**

1. [Starting the program](#1-starting-the-program)
2. [Files](#2-files)
3. [Students](#3-students)
4. [Places](#4-places)
5. [Settings](#5-settings)
6. [Allocation](#6-allocation)
7. [Timetable](#7-timetable)
8. [Lists and letters](#8-lists-and-letters)
9. [Record of changes](#9-record-of-changes)
10. [Late students](#10-late-students)
11. [Saving and opening an allocation](#11-saving-and-opening-an-allocation)

## 1. Starting the program

On Windows, double-click `StudentAllocator.exe`. The first time, Windows may show "Windows protected your PC", because the file is not signed: click **More info**, then **Run anyway**. On Linux, allow the file to run (`chmod +x StudentAllocator-linux`) and open it.

The buttons at the bottom of the left side switch between English and Arabic (**عربي** / **English**) and between the light and dark themes. **File format** shows how the files are laid out. **New**, **Open** and **Save** at the top work on a whole allocation (section 11).

## 2. Files

![Files page](images/en_01_files_empty.png)

Load one Excel workbook with a students sheet and a places sheet, or two separate CSV or Excel files. Drag a file onto a box, or click the box to choose it. Accepted files are `.xlsx`, `.xlsm` and `.csv` (comma, semicolon or tab separated); save old `.xls` files as `.xlsx` first.

- **Try with example data** loads 80 students and 5 hospitals to try the program.
- **Save templates** writes an Excel template with instructions and two CSV templates, ready to fill.
- **Open a saved allocation** opens an `.allocation` file.

**The students file** has one row per student: `student_id`, `gpa`, and the choices `choice_1`, `choice_2`, … in order, with as many choice columns as needed. `name`, `priority_place`, `priority_reason` and `priority_note` are optional, and any other numeric column (for example `entry_exam`) can be used as an extra ranking criterion. **The places file** has one row per place: `place` and `seats`. Place names in the students file must be written exactly as in the places file.

Other column names in English or Arabic are recognised too, such as `ID`, `Student name`, `المعدل`, `Choice 1` or `الرغبة الأولى`. When a column is not found, the program asks you to match it:

![Matching columns](images/en_28_mapping.png)

The program then checks the files. Problems that must be fixed (an empty ID, a repeated ID, a GPA that is not a number, a choice that is not in the places table) are listed with their row, and the files are loaded only when there are none. Warnings, such as a priority place that is not among the student's choices or fewer seats than students, are listed for you to read. Click **Use these files** to load them.

![Files loaded](images/en_02_files_loaded.png)

After a file is loaded, a new file can **replace** all students and places, or **add** to them: students with a new ID, and the choices of students who had none.

## 3. Students

![Students page](images/en_03_students.png)

Find a student by ID, name or priority reason. The buttons above the table show groups of students: all, with a priority, late, without a place, withdrawn, changed by hand, passed over, and lost a place to a lower GPA. Select a student, then:

- **Edit student** corrects the name, GPA, choices and other columns. The ID stays fixed once the student has taken part in an allocation.
- **Priority** gives the student a priority: the place, the reason, the level and a note such as the document it rests on. A higher level comes first. The priority place must be among the student's choices.
- **Withdraw** records a withdrawal, with an optional reason; the student's seat becomes free for the next round. **Undo withdrawal** brings the student back.
- **Add student** adds one student, and **Add students from a file** adds several.

![Giving a priority](images/en_24_priority.png)

## 4. Places

![Places page](images/en_04_places.png)

The hospitals or projects and the number of students each can take. **Add place** adds a place, and **Edit place** renames it or changes its seats; a new name is applied everywhere, including earlier rounds. Once students hold confirmed places at a place, its seats cannot go below their number. The table also shows how many students chose each place first, and marks places chosen first by more students than they have seats.

## 5. Settings

![Settings page](images/en_05_settings.png)

**Allocation method**: choose a method from the list; deferred acceptance is the default. The methods are grouped by the information they use. The line under the list names the settings the chosen method uses, and the settings it does not use are switched off.

*Use the places' orders*

- **Deferred acceptance**: each place orders students by priority, then GPA. Students apply to their choices in order; a place keeps the best applicants it can seat. No student is left wanting a place that took a student ranked below them there, and no student gains by ranking places untruthfully when the number of choices is unlimited.
- **Super-stable matching**: as in deferred acceptance, each place orders students by priority, then GPA, but students equal on every criterion stay equal: no lottery breaks their tie. No student is left wanting a place that took a student ranked below or equal to them there. Such an allocation may not exist; the program then says so.
- **Boston mechanism**: each place orders students by priority, then GPA. In step 1, each place takes, in its order, the students who chose it first; in step 2, students not yet placed apply to their second choice, which takes them only into the seats it still has; and so on. Places become final at each step, so a student can be passed over by a student ranked below them who chose the place higher, and a student can gain by ranking places untruthfully.

*GPA order at every place*

- **GPA order**: students choose one at a time in order of GPA (then any extra criteria); each takes their highest choice that still has a seat. Priorities are set aside. No student loses a place to a student with a lower GPA.

*Ignore the places' orders*

- **Random serial dictatorship**: students choose one at a time in an order drawn by lottery; each takes their highest choice that still has a seat. Priorities and GPA are set aside. No student gains by ranking places untruthfully when the number of choices is unlimited.
- **Probabilistic serial**: each student receives shares of their choices in order: all students take shares of their highest choice that still has seats, at the same speed, until its seats run out. A student's shares are their chances of each place, and the lottery draws one allocation with these chances. Priorities and GPA are set aside.
- **Hungarian method with MacLean costs**: finds the allocation with the lowest total cost over all students, where choice 1 costs 1, choice 2 costs 3, choice 3 costs 7, choice 4 costs 15, choice 5 costs 31 and any other place 94 (MacLean costs). A student can be placed at a place they did not choose. Of allocations with the same total cost, it takes the one that gives students higher choices, and the lottery decides any tie left. Priorities and GPA are set aside.
- **Rank-maximal matching**: places as many students as possible at their first choice, then as many as possible at their second choice, and so on. It can leave a student without a place whom another allocation would place. Priorities and GPA are set aside; the lottery chooses among equally good allocations.

**Priority** (deferred acceptance, super-stable matching and the Boston mechanism)

- **Priority always comes first**: at the place of their priority, a priority student comes before every student without priority, whatever the GPA. A higher level comes before a lower one.
- **Priority adds points to the GPA**: at the place of their priority, each level above 1 adds the chosen number of GPA points. 0 means GPA alone.

**Priority reasons** lists the reasons in use and how many students hold each; a reason can also be added in advance. Each student's level is set in that student's priority.

**Ranking criteria** (the methods that use the places' orders, and GPA order): students are compared by GPA first; equal values are decided by the next criterion, and remaining ties by the lottery. Any numeric column of the students file can be added as a criterion, with higher or lower values better.

**Use only each student's first choices** limits the number of choices used in the first round. Later rounds use every choice.

**Lottery**: students who are still equal are ordered by a lottery, and some methods use it for more, as their description says. The same lottery number gives the same result every time, and a student's draw depends only on their ID. **New lottery** draws a new number.

Every change to the settings is kept in the record of changes.

## 6. Allocation

![Allocation page](images/en_07_alloc_round1.png)

1. Click **Run allocation**. The page shows how many students were placed, how many received their first choice or one of their first three choices, how many priority students are at the place of their priority, and how many were passed over by a student ranked below them or lost a place to a lower GPA. The charts show which choice students received and the seats filled at each place.
2. Select a student in the results to see why they have their place.
3. **Compare methods** applies all 8 methods to the same students, seats, priorities and lottery, without changing anything. A dash marks super-stable matching when no such allocation exists.
4. **Run again** after changing students, places or settings, or **Discard this round**.
5. Click **Confirm round 1**. A confirmed round stays fixed.

![Comparing the methods](images/en_26_compare.png)

When students are waiting for a place (late students, withdrawals, or students without a seat), the page offers **Place the waiting students in round 2**. A new round places them in the seats left; confirmed places stay as they are.

![Students waiting](images/en_08_alloc_waiting.png)

**Changes by hand.** Once every round is confirmed, select a student and click **Change place…**. The student can be moved to a free seat or swapped with another student, with a stated reason. Before the change is applied, the program shows what it does, including any students who would be passed over.

![Moving a student](images/en_20_change_move.png)

![Swapping two students](images/en_21_change_swap.png)

## 7. Timetable

![Timetable page](images/en_11b_timetable.png)

When a place cannot take all its students at the same time, they are split into shifts that share the working hours of the training day; two shifts in an 8-hour day are 4 hours each. Each student trains in their shift on the training day every week of the training period.

1. **Training period**: set the start and end dates. The number of weeks follows from the dates and can be changed, for example for a break. The period is printed below the timetable.
2. **Shifts at each place**: enter how many students the place takes at a time, its working hours and its training day. The number of shifts follows from the number at a time, and the working hours are divided equally between the shifts. The place's students are split evenly across the shifts in order of ID.
3. **Students by shift**: a student can be moved to another shift. **Split again evenly** returns to the even split. Students placed later join the shift with the fewest students.

**Save timetable (PDF)** gives one page per place, and **Save timetable (Excel)** one sheet per place.

## 8. Lists and letters

![Lists and letters page](images/en_11_export.png)

- **Full results (Excel)**: every student with their place, choice, round, priority and the reason for their result; a sheet for each place; a summary; and the record of changes. For the coordinator.
- **Lists for places (PDF)**: one page per hospital or project with the IDs and names of its students, to send to each place.
- **Letters for students (PDF)**: one page per student with their place and the reasons, naming no other student.
- **Results table (CSV)**: the full results as a plain table for other programs.
- **Training timetable (PDF or Excel)**, as set up on the Timetable page.

When the last round is not yet confirmed, the files show it as it stands.

## 9. Record of changes

![Record of changes](images/en_12_record.png)

Every change is listed with its time and reason: files loaded, students added, edited or withdrawn, priorities, places, settings, rounds run and confirmed, changes by hand, and changes to the timetable. The record is saved with the allocation and included in the Excel results.

## 10. Late students

Students who submit after a round is confirmed are added from a file (**Add students from a file**, or a new file on the Files page) or one by one (**Add student**). A file can hold new students and the choices of students who had none. They are marked late and placed in the next round, in the seats left; confirmed places stay as they are. On the timetable, each joins the shift with the fewest students at their place. Students without a place for another reason, such as a student restored after a withdrawal or taken out of a place by hand, are placed in the same way.

## 11. Saving and opening an allocation

**Save** writes the whole allocation (students, places, settings, rounds, the timetable and the record of changes) to one `.allocation` file, and **Open** reads it back. **New** starts an empty allocation. When the program is closed with unsaved changes, it asks whether to save them first.
