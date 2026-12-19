# Student Placement Allocator

<p><strong>User manual</strong> · Version 2.2.0 · Windows edition · <a href="manual_en.pdf">PDF</a></p>
<p align="center"><img src="images/placements.svg" width="500" alt="Student Placement Allocator"></p>

<a name="contents"></a>

## Contents

<a href="#windows">1 · Installing and opening the program</a><br>
<a href="#workflow">2 · Quick start</a><br>
<p><b>3 · Operating tasks</b></p>
<a href="#places_file">3.1 · Prepare the places file</a><br>
<a href="#students_file">3.2 · Prepare the students file</a><br>
<a href="#load">3.3 · Load the files</a><br>
<a href="#columns">3.4 · Match unrecognised columns</a><br>
<a href="#student">3.5 · Correct a student’s details</a><br>
<a href="#priority">3.6 · Set a student’s priority level</a><br>
<a href="#withdrawal">3.7 · Record or undo a withdrawal</a><br>
<a href="#seats">3.8 · Check and change seat numbers</a><br>
<a href="#method">3.9 · Choose a method and priority rule</a><br>
<a href="#ranking">3.10 · Set ranking and lottery options</a><br>
<a href="#run">3.11 · Run the first round</a><br>
<a href="#results">3.12 · Check an individual result</a><br>
<a href="#confirm">3.13 · Confirm the round</a><br>
<a href="#late">3.14 · Place late students</a><br>
<a href="#move">3.15 · Move a student to a free seat</a><br>
<a href="#swap">3.16 · Swap two students’ places</a><br>
<a href="#hours">3.17 · Set training days and hours</a><br>
<a href="#shifts">3.18 · Adjust shifts and save the timetable</a><br>
<a href="#timetable">3.19 · Read the printed timetable</a><br>
<a href="#letters">3.20 · Export results and print letters</a><br>
<a href="#record">3.21 · Find a change</a><br>
<a href="#project">3.22 · Save and reopen a project</a><br>
<a href="#language">3.23 · Switch the interface language</a><br>
<a href="#methods">4 · Eight allocation methods</a><br>
<a href="#file_errors">5.1 · Troubleshooting files</a><br>
<a href="#errors">5.2 · Troubleshooting allocations</a><br>
<a href="#terms">6 · Glossary</a><br>

<a name="windows"></a>

## 1 · Installing and opening the program

<p><b>Windows 10 or 11 · 64-bit</b><br>Download <code dir="ltr">StudentAllocator.exe</code> from the <a href="https://github.com/MKMALHARBI/student-allocator/releases/latest">latest release</a>. No installation is required.</p>

1. Double-click `StudentAllocator.exe` to open **Files**.
2. Select **Try with example data** to load 80 students and five places.
3. Select **New** and, if prompted, **Don't save** to clear the example.

<p align="center"><img src="images/en_windows.png" width="760" alt="Installing and opening the program"></p>

[Contents](#contents)

<a name="workflow"></a>

## 2 · Quick start

1. Load your workbook or both CSV files in **Files**.
2. Check choices and priority levels in **Students**.
3. Verify the seat counts in **Places**.
4. Choose an allocation method in **Settings**.
5. In **Allocation**, select **Run allocation**, check the results and select **Confirm round 1**.
6. Set dates, days and shifts in **Timetable** and save the timetable.
7. Export from **Lists and letters** and select **Save** to keep the project.

<p align="center"><img src="images/en_workflow.png" width="760" alt="Quick start"></p>

[Contents](#contents)

## 3 · Operating tasks

<a name="places_file"></a>

### 3.1 · Prepare the places file

1. In **Files**, select **Save templates** and choose a folder.
2. Replace the examples on the `places` sheet with one name per row in `place`.
3. Enter a whole number in `seats` for each place and save the file.

<p align="center"><img src="images/en_places_file.png" width="760" alt="Prepare the places file"></p>
<p><b>One workbook · <code dir="ltr">allocation_template.xlsx</code></b><br>Use the <code dir="ltr">places</code> and <code dir="ltr">students</code> sheets, or fill in <code dir="ltr">places_template.csv</code> and <code dir="ltr">students_template.csv</code> separately.</p>

[Contents](#contents)

<a name="students_file"></a>

### 3.2 · Prepare the students file

1. Replace the sample rows in `students` with one unique `student_id` per student.
2. Enter each student’s grade point average in `gpa`.
3. Copy place names in preference order from `choice_1` onwards.
4. For priority, enter a listed choice in `priority_place` and the need in `priority_reason`.
5. Save the file with any extra numeric columns you need for ranking.

<p align="center"><img src="images/en_students_file.png" width="760" alt="Prepare the students file"></p>
<p><b><strong>File format</strong></b><br>Keep the column headings and leave unused choices empty.</p>

[Contents](#contents)

<a name="load"></a>

### 3.3 · Load the files

1. Select **Students file** and open the workbook or students file.
2. Select **Places file** for a separate places file only.
3. Review any warnings or errors under **Checking your files**.
4. Compare the student, place and seat totals with your files.

<p align="center"><img src="images/en_load.png" width="760" alt="Load the files"></p>
<p><b><code dir="ltr">.xlsx</code> · <code dir="ltr">.xlsm</code> · <code dir="ltr">.csv</code></b><br>New projects load valid files automatically, including the <code dir="ltr">places</code> sheet in a shared workbook.</p>

[Contents](#contents)

<a name="columns"></a>

### 3.4 · Match unrecognised columns

1. Choose the students sheet under **Sheet**.
2. Match **Student ID** and **GPA** to your headings.
3. Tick only the choice columns under **Choice columns, in order**.
4. Put the first choice at the top with **Move up** or **Move down**.
5. Select **Use these columns**.

<p align="center"><img src="images/en_columns.png" width="760" alt="Match unrecognised columns"></p>
<p><b><strong>Match student columns</strong> · <strong>Match place columns</strong></b><br>If the dialogue does not open automatically, choose the matching button under <strong>Checking your files</strong>.</p>

[Contents](#contents)

<a name="student"></a>

### 3.5 · Correct a student’s details

1. Search by ID or name in **Students**.
2. Double-click the student’s row.
3. Correct **Name** or **GPA**.
4. Select a choice and use **Move up** or **Move down** to reorder it.
5. Select **Save**.

<p align="center"><img src="images/en_student.png" width="760" alt="Correct a student’s details"></p>
<p><b><strong>Add student</strong></b><br>For a new student, enter a unique ID and GPA, then select each place and click <strong>Add</strong>.</p>

[Contents](#contents)

<a name="priority"></a>

### 3.6 · Set a student’s priority level

1. In **Edit student**, tick **This student has a priority**.
2. Choose a place from the student’s list under **Priority place**.
3. Enter the need under **Reason**.
4. Choose a **Level** from 2 to 9, with 9 highest.
5. Enter any supporting reference under **Note**.
6. Select **Save**.

<p align="center"><img src="images/en_priority.png" width="760" alt="Set a student’s priority level"></p>
<p><b><strong>Priority</strong></b><br>Give priority for a need, such as a disability or a lack of transport.</p>

[Contents](#contents)

<a name="withdrawal"></a>

### 3.7 · Record or undo a withdrawal

1. Select the student in **Students**.
2. Click **Withdraw**.
3. Enter the reason if available.
4. Select **OK** to record the withdrawal.
5. To reverse it, filter by **Withdrawn** and select the student.
6. Click **Undo withdrawal**.

<p align="center"><img src="images/en_withdrawal.png" width="760" alt="Record or undo a withdrawal"></p>

[Contents](#contents)

<a name="seats"></a>

### 3.8 · Check and change seat numbers

1. Compare total seats with the student count in **Places**.
2. Double-click the row for the place.
3. Enter the new capacity under **Seats**.
4. Select **Save**.

<p align="center"><img src="images/en_seats.png" width="760" alt="Check and change seat numbers"></p>
<p><b><strong>Add place</strong></b><br>For a new place, enter its name and seat count, then select <strong>Save</strong>.</p>

[Contents](#contents)

<a name="method"></a>

### 3.9 · Choose a method and priority rule

1. In **Settings**, choose an option under **Allocation method**.
2. Select **Priority always comes first** to rank priority levels before GPA.
3. For a points system, select **Priority adds points to the GPA** instead.
4. Set **GPA points per level** if you chose the points system.

<p align="center"><img src="images/en_method.png" width="760" alt="Choose a method and priority rule"></p>
<p><b><strong>Priority</strong></b><br>Only <strong>Deferred acceptance</strong>, <strong>Super-stable matching</strong> and <strong>Boston mechanism</strong> use priority.</p>

[Contents](#contents)

<a name="ranking"></a>

### 3.10 · Set ranking and lottery options

1. Choose an extra numeric column and select **Add criterion** to break GPA ties.
2. Tick **Use only the first** and set a first-round limit if needed.
3. Keep the same **Lottery number** to repeat a draw on unchanged data.
4. Select **Compare methods** to preview the alternatives.

<p align="center"><img src="images/en_ranking.png" width="760" alt="Set ranking and lottery options"></p>
<p><b><strong>Settings</strong></b><br>Later rounds use all choices with free seats. Grey controls do not apply to the selected method.</p>

[Contents](#contents)

<a name="run"></a>

### 3.11 · Run the first round

1. Check the method beside **Allocation**.
2. Verify the student, place and seat counts.
3. Select **Run allocation**.
4. Compare **Placed** with the number of students.

<p align="center"><img src="images/en_run.png" width="760" alt="Run the first round"></p>
<p><b><strong>First choice</strong></b><br>In the example, all 80 students received a place and 66 received their first choice.</p>

[Contents](#contents)

<a name="results"></a>

### 3.12 · Check an individual result

1. Search by ID below **Why this result**.
2. Select the row and check **Place** and **Choice**.
3. Read the explanation for this student’s result.
4. Select **Letter (PDF)** to save this student’s letter if needed.

<p align="center"><img src="images/en_results.png" width="760" alt="Check an individual result"></p>
<p><b><strong>Without a place</strong></b><br>Clear the search and select this filter to find students still waiting.</p>

[Contents](#contents)

<a name="confirm"></a>

### 3.13 · Confirm the round

1. Check that the round is ready to confirm.
2. Select **Confirm round 1** once the results are final.
3. Select **Yes** to fix these places for later rounds.

<p align="center"><img src="images/en_confirm.png" width="760" alt="Confirm the round"></p>
<p><b><strong>Run again</strong> · <strong>Discard this round</strong></b><br>Before confirmation, rerun after edits or discard the round to return its students to waiting.</p>

[Contents](#contents)

<a name="late"></a>

### 3.14 · Place late students

1. After confirmation, load the late entries through **Students file**.
2. Check the number of students in the incoming file.
3. Select **Add to the current students**.
4. Open **Allocation** and check the waiting count and free seats.
5. Select the next round button, shown here as **Place the waiting students (1) in round 2**.

<p align="center"><img src="images/en_late.png" width="760" alt="Place late students"></p>
<p><b><strong>Allocation</strong></b><br>Review and confirm the new round. Earlier confirmed places stay fixed.</p>

[Contents](#contents)

<a name="move"></a>

### 3.15 · Move a student to a free seat

1. In **Allocation**, select the student and click **Change place…** after confirmation.
2. Select **Move to a free seat**.
3. Choose the new place under **Move to**.
4. Type the reason for the change under **Reason**.
5. Review **What this change does**.
6. Select **Apply change**.

<p align="center"><img src="images/en_move.png" width="760" alt="Move a student to a free seat"></p>

[Contents](#contents)

<a name="swap"></a>

### 3.16 · Swap two students’ places

1. Select the first student and click **Change place…** after confirmation.
2. Select **Swap with another student**.
3. Choose a student at a different place under **Swap with**.
4. Type the reason for the change under **Reason**.
5. Check both destinations and any warnings under **What this change does**.
6. Select **Apply change**.

<p align="center"><img src="images/en_swap.png" width="760" alt="Swap two students’ places"></p>

[Contents](#contents)

<a name="hours"></a>

### 3.17 · Set training days and hours

1. In **Timetable**, enter the **Start** and **End** dates.
2. Check the calculated value under **Weeks**.
3. Under **At a time**, enter how many students each place can train together.
4. Set the start and finish under **Working hours**.
5. Select the **Training day** for each place.
6. Check the shift times beneath each row.

<p align="center"><img src="images/en_hours.png" width="760" alt="Set training days and hours"></p>
<p><b>08:00–16:00</b><br>Two shifts in an 8-hour training day are 4 hours each at the same place.</p>

[Contents](#contents)

<a name="shifts"></a>

### 3.18 · Adjust shifts and save the timetable

1. Select a place under **Students by shift**.
2. Change a student’s time slot in the **Shift** column if needed.
3. Use **Split again evenly** only to reset that place’s shifts.
4. Select **Save timetable (Excel)** for one sheet per place.
5. Select **Save timetable (PDF)** for a printable page per place.

<p align="center"><img src="images/en_shifts.png" width="760" alt="Adjust shifts and save the timetable"></p>

[Contents](#contents)

<a name="timetable"></a>

### 3.19 · Read the printed timetable

1. Find the page headed with the place name.
2. Check the training day and working hours above the table.
3. Read the shift number and its start and finish times.
4. Find the student’s ID and name under that shift.
5. Check the weeks and training start and end dates below the table.

<p align="center"><img src="images/en_timetable.png" width="760" alt="Read the printed timetable"></p>

[Contents](#contents)

<a name="letters"></a>

### 3.20 · Export results and print letters

1. Select **Save Excel file** for the full results.
2. Select **Save lists** for a PDF grouped by place.
3. Select **Save letters** and save the PDF with one letter per student.
4. Select **Open file** and press `Ctrl+P` in the PDF viewer to print.

<p align="center"><img src="images/en_letters.png" width="760" alt="Export results and print letters"></p>
<p><b><strong>Letter (PDF)</strong></b><br>For one letter, select the student under <strong>Why this result</strong> on the <strong>Allocation</strong> page.</p>

[Contents](#contents)

<a name="record"></a>

### 3.21 · Find a change

1. Open **Record of changes**.
2. Enter a place name or student ID in the search box.
3. Check **Time** and **Change** to identify the entry.
4. Read **Details** and any recorded **Reason**.

<p align="center"><img src="images/en_record.png" width="760" alt="Find a change"></p>
<p><b><code dir="ltr">Hospital A</code></b><br>The example shows a change to Monday and a limit of 10 students at a time.</p>

[Contents](#contents)

<a name="project"></a>

### 3.22 · Save and reopen a project

1. Select **Save** and choose a file name and folder the first time.
2. Check the `.allocation` file name above the buttons.
3. Select **Open** and choose the saved file to resume work.

<p align="center"><img src="images/en_project.png" width="420" alt="Save and reopen a project"></p>
<p><b><code dir="ltr">Ctrl+Shift+S</code></b><br>Save a separate copy before changing a project.</p>

[Contents](#contents)

<a name="language"></a>

### 3.23 · Switch the interface language

1. Select **Program settings** at the bottom of the sidebar.
2. Choose a language from **Language**.
3. Select **Save** to update the interface.

<p align="center"><img src="images/en_language.png" width="760" alt="Switch the interface language"></p>
<p><b><strong>PDF paper size</strong></b><br>Choose <code dir="ltr">A4</code> or <strong>Letter</strong> here before exporting PDFs.</p>

[Contents](#contents)

<a name="methods"></a>

## 4 · Eight allocation methods

| Method | What students receive |
| --- | --- |
| **Deferred acceptance** | Places hold top applicants as students try choices in order. |
| **Super-stable matching** | No draw breaks ties, so allocation may fail. |
| **Boston mechanism** | First choices secure seats before second choices. |
| **GPA order** | Higher GPAs get first pick of available seats. |
| **Random serial dictatorship** | Students take their best choice left in lottery order. |
| **Probabilistic serial** | Students share chances before a draw assigns seats. |
| **Hungarian method with MacLean costs** | Favours high choices but may assign unlisted places. |
| **Rank-maximal matching** | Maximises first choices, then seconds, and so on. |

[Contents](#contents)

<a name="file_errors"></a>

## 5.1 · Troubleshooting files

| Message | Cause | Fix |
| --- | --- | --- |
| The student ID, GPA or choice columns were not found. Match the columns. | Unrecognised headings. | Use **Match student columns** to assign the required columns. |
| The place name or seats column was not found. Match the columns. | A required heading is missing. | Use **Match place columns** to identify both columns. |
| Students, row 3: ID 'S001' already appears in row 2. | Two rows share an ID. | Correct the ID in row 3 or remove the duplicate. |
| Students, row 3 (ID S001), column choice_1: 'Hospital X' is not in the places table. | The choice has no matching place. | Copy the exact name from `place` or add the missing place. |
| Students, row 3 (ID S001): no choices. | The choice cells are blank. | Enter the ranked choices or add them later. |
| Places, row 3: seats of 'Hospital A' must be a whole number from 0 to 100000, found '2.5'. | A fractional seat count. | Enter a whole number and reload the file. |
| The file could not be saved: it is open in another program or the folder does not allow writing. | The file is locked or the folder is restricted. | Close the file elsewhere or save a copy in another folder. |

[Contents](#contents)

<a name="errors"></a>

## 5.2 · Troubleshooting allocations

| Message | Cause | Fix |
| --- | --- | --- |
| Choose the place of the priority. | Priority is ticked without a place. | Choose a listed place or clear **This student has a priority**. |
| Write the reason for the priority. | Priority has no reason. | Fill in **Reason** before saving. |
| No super-stable allocation exists for these students and seats. Choose another method. | Ties prevent a valid result. | Try **Deferred acceptance** in **Settings**. |
| Data or settings changed. Run again before confirming. | The current round predates an edit. | Click **Run again** and recheck placements. |
| Write the reason for this change. | A move or swap has no reason. | Enter **Reason** before applying the change. |
| Choose the training day of at least one place. | No place has a training day. | Select a day for each place with students. |
| The working hours of Hospital A end before they start. | The finish time is too early. | Set the finish later on the same day. |
| The end of the training period comes before its start. | The dates are reversed. | Correct **Start** and **End**. |

[Contents](#contents)

<a name="terms"></a>

## 6 · Glossary

| Term | Meaning |
| --- | --- |
| Student ID | A unique number or code for one student. |
| GPA | Grade point average used to rank students. |
| Place | A training site or project that accepts students. |
| Seat | Capacity for one student at a place. |
| Choice | A place on a student’s ordered list of preferences. |
| Priority | Preference for a student with a need at a particular place. |
| Priority level | The strength of a priority, from 2 to 9. |
| Lottery number | The number used to reproduce a draw on the same data. |
| Round | One allocation of waiting students to available seats. |
| Confirmation | Fixes a round’s placements for future rounds. |
| Shift | A time slot within one training day at a place. |
| Project | An `.allocation` file with the data, rounds, timetable and changes. |

[Contents](#contents)
