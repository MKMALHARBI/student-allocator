# Student Placement Allocator: user manual

Version 2.2 · AI-generated manual · [دليل المستخدم بالعربية](manual_ar.md)

The program allocates students to training hospitals or research projects. It works offline: the students' data stays on the computer and is sent nowhere. The pages on the left of the window follow the order of the work.

![The eight pages of the program in the order of the work](images/en_fig_steps.png)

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

The left side of the window holds **New**, **Open** and **Save**, which work on a whole allocation (section 11), and the eight pages. A page opens once it has something to work on: Students, Places and Settings after the files are loaded, Timetable and Lists and letters after the first round is run.

**Program settings**, at the bottom of the left side, holds the settings of the program itself:

| Setting | Choices |
|---|---|
| Language | English, العربية, বাংলা, 简体中文, Français, Deutsch, हिन्दी, Bahasa Indonesia, Italiano, 日本語, 한국어, Bahasa Melayu, فارسی, Português, Русский, Español, Türkçe, اردو |
| Appearance | Light, Dark, Same as the system |
| Size | 90 %, 100 %, 110 % or 125 %; applies at the next start |
| PDF paper size | A4 or Letter |
| Folder for saved files | The folder in which the program offers to save files |
| Open the last allocation at start | On or off |

**File format**, below it, shows how the two files are laid out.

## 2. Files

![Files page](images/en_01_files_empty.png)

Load one Excel workbook with a students sheet and a places sheet, or two separate CSV or Excel files. Drag a file onto a box, or click the box to choose it. Accepted files are `.xlsx`, `.xlsm` and `.csv` (comma, semicolon or tab separated); save old `.xls` files as `.xlsx` first.

- **Try with example data** loads 80 students and 5 hospitals.
- **Save templates** writes an Excel template with instructions and two CSV templates, ready to fill.
- **Recent allocations** lists the allocations opened or saved last; click one to open it.

### The two files

The first row of each file holds the column names.

| Students file | Required | Meaning |
|---|---|---|
| `student_id` | Yes | Unique number or code |
| `name` | Optional | Shown in the results |
| `gpa` | Yes | Grade point average; higher is better |
| `choice_1`, `choice_2`, … | Yes | The student's choices in order, one column each; unused cells stay empty |
| `priority_place` | Optional | The student's priority place: one of the student's choices, usually the first |
| `priority_reason` | Optional | The reason for the priority, for example a health condition, a disability or transport |
| `priority_level` | Optional | The level of the priority, 2 to 9; a higher level comes first, and an empty cell means 2 |
| `priority_note` | Optional | A note, for example the supporting document |
| any other numeric column | Optional | Can be a ranking criterion after GPA, for example `entry_exam` |

| Places file | Required | Meaning |
|---|---|---|
| `place` | Yes | Hospital, project or site |
| `seats` | Yes | Number of students the place can take |

Place names in the students file are written as in the places file; capital and small letters count as the same. Other column names in English or Arabic are recognised too, such as `ID`, `Student name`, `المعدل`, `Choice 1` or `الرغبة الأولى`. When a required column is not found, the program opens the window in which each item is matched to a column of the file; **Match student columns** and **Match place columns** open it again.

![Matching columns](images/en_28_mapping.png)

### The check

The program checks the files as soon as they are chosen. Problems are listed with their row, and the files are loaded once none is left: an empty or repeated ID, a GPA that is not a number, a choice or a priority place that is not in the places table, a place chosen twice by one student, a priority place that is not among the student's choices, a priority level that is not a whole number up to 9, seats that are not a whole number, a place listed twice. Warnings, such as fewer seats than students, a student with no choices or a GPA above 5, are listed to read and leave the files usable.

![Problems found in a file](images/en_14_files_errors.png)

Files without problems are loaded at once into an empty allocation, and the page then shows the current allocation.

![Files loaded](images/en_02_files_loaded.png)

When the allocation already holds students, a new file is checked and then used in one of two ways:

- **Add to the current students** adds the students with a new ID, the places they need, and the choices of students who had none. Students already in the allocation stay as they are.
- **Replace all students and places** starts again from the new files. With a students file alone the button reads **Replace all students**. Once a round is confirmed, a file can only add students.

## 3. Students

![Students page](images/en_03_students.png)

Find a student by ID, name or priority reason. The list beside the search box shows one group of students: all, with a priority, late, without a place, withdrawn, changed by hand, passed over, or lost a place to a lower GPA.

- **Add student** adds one student. Several students are added from a file on the Files page.
- **Edit** opens the student's details: the name, the GPA, the other numeric columns, the choices in order and the priority.
- **Withdraw** records a withdrawal with an optional reason; the student's seat becomes free for the next round. **Undo withdrawal** brings the student back.
- **Delete** removes a student who has taken part in no confirmed round; a student in a confirmed round is withdrawn instead.

![The details of a student, with a priority](images/en_24_priority.png)

**This student has a priority** opens the four fields of the priority: the place, which is one of the student's choices; the reason; the level, where a higher level comes first; and a note, such as the document the priority rests on. The reasons already in use are offered in the list, and a new reason can be typed.

The ID stays fixed once the student has taken part in an allocation. A student who holds a confirmed place keeps the ID, the GPA, the choices and the priority as they were when the place was given.

## 4. Places

![Places page](images/en_04_places.png)

The hospitals or projects and the number of students each can take. **Add place** adds a place; **Edit** renames it or changes its seats, and a new name is applied everywhere, including earlier rounds; **Delete** removes it, together with its place in the students' choices. Once students hold confirmed places at a place, its seats stay at their number or more, and the place cannot be deleted.

The table also shows how many students chose each place first, how many hold a priority there, how many are placed and how many seats are free. A number in colour in **First choice of** marks a place chosen first by more students than it has seats.

## 5. Settings

![Settings page](images/en_05_settings.png)

### Allocation method

Choose a method from the list; deferred acceptance is the default. The list groups the methods by the information they use, and the settings that the chosen method does not use are switched off.

| Group in the list | Method | How it allocates |
|---|---|---|
| Use the places' orders | **Deferred acceptance** | Each place orders students by priority, then GPA. Students apply to their choices in order, and a place keeps the best applicants it can seat. No student is left wanting a place that took a student ranked below them there. |
| | **Super-stable matching** | As deferred acceptance, but students equal on every criterion stay equal: no lottery breaks their tie. Such an allocation may not exist; the program then says so. |
| | **Boston mechanism** | Each place first takes, in its order, the students who chose it first; students not yet placed then apply to their second choice, which takes them into the seats it still has; and so on. Places become final at each step, so a student can be passed over by a student ranked below them who chose the place higher. |
| GPA order at every place | **GPA order** | Students choose one at a time in order of GPA, then any extra criteria; each takes their highest choice that still has a seat. Priorities are set aside. |
| Ignore the places' orders | **Random serial dictatorship** | Students choose one at a time in an order drawn by lottery; each takes their highest choice that still has a seat. |
| | **Probabilistic serial** | All students take shares of their highest choice that still has seats, at the same speed, until its seats run out. A student's shares are their chances of each place, and the lottery draws one allocation with these chances. |
| | **Hungarian method with MacLean costs** | Finds the allocation with the lowest total cost over all students: choices 1 to 5 cost 1, 3, 7, 15 and 31, and any other place 94. A student can be placed outside their choices. |
| | **Rank-maximal matching** | Places as many students as possible at their first choice, then as many as possible at their second choice, and so on. It can leave a student without a place whom another allocation would place. |

| Method | Priority | Ranking criteria | Lottery |
|---|---|---|---|
| Deferred acceptance | Used | Used | Orders students who are still equal |
| Super-stable matching | Used | Used | Not used |
| Boston mechanism | Used | Used | Orders students who are still equal |
| GPA order | Set aside | Used | Orders students who are still equal |
| Random serial dictatorship | Set aside | Set aside | Draws the order of the students |
| Probabilistic serial | Set aside | Set aside | Draws the allocation from the students' chances |
| Hungarian method with MacLean costs | Set aside | Set aside | Decides between allocations of the same cost |
| Rank-maximal matching | Set aside | Set aside | Chooses among equally good allocations |

### Priority

- **Priority always comes first**: at the place of their priority, a priority student comes before every student without a priority, whatever the GPA. A higher level comes before a lower one.
- **Priority adds points to the GPA**: at the place of their priority, a level 2 student gains the chosen number of GPA points, a level 3 student twice that number, and so on. 0 means GPA alone.

**Priority reasons** lists the reasons in use and the number of students who hold each; **show** opens these students on the Students page. **Add reason** adds a reason in advance.

### Ranking criteria

Students are compared by GPA first; equal values are decided by the next criterion, and students still equal by the lottery. Any numeric column of the students file can be added as a criterion, with higher or lower values better.

### Use only each student's first choices

Limits the number of choices used in the first round. Later rounds use every choice.

### Lottery

The same lottery number gives the same result every time, and a student's draw depends only on their ID. **New lottery** draws a new number.

### Compare methods

**Compare methods** applies all 8 methods to the same students and seats, those not fixed by a confirmed round, with the same priorities and lottery, and changes nothing. The method chosen on the page is in bold, and a dash marks super-stable matching when no such allocation exists.

![Comparing the methods](images/en_26_compare.png)

| Measure | What it counts |
|---|---|
| Placed | Students with a place |
| First choice | Students placed at their first choice |
| One of the first 3 choices | Students placed at their first, second or third choice |
| Average choice received | The mean position of the place received in the student's choices; a student with no place, or placed outside the choices used, counts as one below the last choice |
| Priority students at their place | Priority students placed at the place of their priority |
| Passed over by a student ranked below them | Students who want a place that took a student ranked below them there |
| Lost a place to a lower GPA | Students who want a place that took a student with a lower GPA |
| Without a place | Students left with no place |
| Placed outside their choices | Students placed at a place they did not choose |

Every change to the settings is kept in the record of changes. After a round is confirmed, the settings apply to the next round.

## 6. Allocation

![Allocation page](images/en_07_alloc_round1.png)

1. Click **Run allocation**. When a method takes longer than a moment, a small window shows its name and the time; **Stop** ends the run and leaves the allocation as it was.
2. Read the result. The six figures at the top are measures of the table in section 5, and the charts show which choice students received and the seats filled at each place.
3. **Run again** after changing students, places or settings, or **Discard this round**.
4. Click **Confirm round 1**. A confirmed round stays fixed.

![The window shown while a method works](images/en_29_run.png)

### Why this result

Select a student in the table to read why they have their place: the place and the choice received, each place they ranked higher, and the student who came before them there and by what. **Letter (PDF)** saves the letter of the selected student.

![Why a student has their place](images/en_07c_alloc_why.png)

### Later rounds

When students are waiting for a place (late students, students restored after a withdrawal, or students left without a seat), the page offers **Place the waiting students in round 2**. The new round places them in the free seats; confirmed places stay as they are.

![Rounds on the example data](images/en_fig_rounds.png)

![Students waiting](images/en_08_alloc_waiting.png)

### Changes by hand

Once every round is confirmed, select a student and click **Change place…**. The student can be moved to a free seat or swapped with another student, with a stated reason. Before the change is applied, the window shows what it does, including the students who would be passed over.

![Moving a student](images/en_20_change_move.png)

![Swapping two students](images/en_21_change_swap.png)

![Every round confirmed](images/en_10_alloc_confirmed.png)

## 7. Timetable

When a place cannot take all its students at the same time, they are split into shifts that share the working hours of the training day. Each student trains in their shift on the training day every week of the training period.

![Shifts on the example data](images/en_fig_shifts.png)

![Timetable page](images/en_11b_timetable.png)

1. **Training period**: set the start and end dates. The number of weeks follows from the dates and can be changed, for example for a break.
2. **Shifts at each place**: enter how many students the place takes at a time, its working hours and its training day. The number of shifts follows from the number at a time, and the working hours are divided equally between the shifts. The place's students are split evenly across the shifts in order of ID.
3. **Students by shift**: a student can be moved to another shift. **Split again evenly** returns to the even split. Students placed later join the shift with the fewest students.

**Save timetable (PDF)** gives one page per place, and **Save timetable (Excel)** one sheet per place, each with the training day, the working hours and the training period. The page names the places that hold students and have no training day yet.

## 8. Lists and letters

![Lists and letters page](images/en_11_export.png)

| File | Contents | For |
|---|---|---|
| **Full results (Excel)** | Every student with their place, choice, round, priority and the reason for their result; a summary; a sheet for each place; the record of changes | The coordinator |
| **Lists for places (PDF)** | One page per hospital or project with the IDs and names of its students | Each place |
| **Letters for students (PDF)** | One page per student with their place and the reasons, naming no other student | Each student |

The training timetable is saved on the Timetable page, and the letter of one student on the Allocation page. While the last round is not confirmed, the files show it as it stands and the page says so.

## 9. Record of changes

![Record of changes](images/en_12_record.png)

Every change is listed with its time and reason: files loaded, students added, edited, withdrawn or deleted, priorities, places, settings, rounds run, discarded and confirmed, changes by hand, and changes to the timetable. The search box finds entries by any word. The record is saved with the allocation and included in the Excel results.

## 10. Late students

Students who submit after a round is confirmed are added from a file on the Files page (**Add to the current students**) or one by one on the Students page (**Add student**). A file can hold new students and the choices of students who had none. They are marked late and placed in the next round, in the free seats; confirmed places stay as they are. On the timetable, each joins the shift with the fewest students at their place. Students without a place for another reason, such as a student restored after a withdrawal or taken out of a place by hand, are placed in the same way.

## 11. Saving and opening an allocation

**Save** writes the whole allocation (students, places, settings, rounds, the timetable and the record of changes) to one `.allocation` file, and **Open** reads it back; a saved allocation dropped on the Files page opens too. **New** starts an empty allocation. Ctrl+S saves, Ctrl+Shift+S saves under another name, Ctrl+O opens and Ctrl+N starts a new allocation. When the program is closed with unsaved changes, it asks whether to save them first.
