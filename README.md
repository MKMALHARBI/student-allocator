# Student Placement Allocator

A desktop program that allocates students to training hospitals or research projects. It works offline, in English, Arabic and 16 other languages, on Windows and Linux. All data stays on the computer.

<p align="center"><img src="docs/images/en_07_alloc_round1.png" width="800" alt="The Allocation page after the first round"></p>

## What it does

<p align="center"><img src="docs/images/en_fig_steps.png" width="800" alt="The eight pages of the program in the order of the work"></p>

- Reads the students and places from one Excel workbook or two CSV/Excel files, and checks them.
- Allocates by any of the 8 methods compared in the article below, chosen from a list: **deferred acceptance** (the default), **super-stable matching** and the **Boston mechanism**, in which each place orders students by priority and then GPA; **GPA order**, in which students choose one at a time in order of GPA; and **random serial dictatorship**, **probabilistic serial**, the **Hungarian method with MacLean costs** and **rank-maximal matching**, which use only the students' choices and a lottery. **Compare methods** shows the outcomes of all 8 on the same data.
- Handles priority students (for reasons such as a health condition, a disability or transport) with a level for each student, extra ranking criteria after GPA, a limit on the number of choices, and a lottery for ties.
- Runs each method in a second process: the window stays in use, and a long run can be stopped.
- Works in rounds. A confirmed round stays fixed, and late students and students without a place are placed in later rounds in the seats left.
- Moves or swaps students by hand, with a stated reason, and shows who each change affects.
- Splits each place's students into shifts that share the working hours of the training day.
- Saves the full results (Excel), a list for each place (PDF), a letter for each student (PDF), the training timetable (PDF or Excel), and a record of every change.

## Download

Download the program from the [latest release](../../releases/latest):

| System | File |
|---|---|
| Windows 10 or 11 (64-bit) | `StudentAllocator.exe` |
| Linux (64-bit) | `StudentAllocator-linux` |

The program is one file and needs no installation.

- **Windows:** double-click `StudentAllocator.exe`. The first time, Windows may show "Windows protected your PC", because the file is not signed: click **More info**, then **Run anyway**.
- **Linux:** allow the file to run (`chmod +x StudentAllocator-linux`), then open it.

## Manuals

- User manual (English): [web page](docs/manual_en.md) · [PDF](docs/manual_en.pdf)
- دليل المستخدم (العربية): [صفحة](docs/manual_ar.md) · [PDF](docs/manual_ar.pdf)

## Example files

The [examples](examples) folder holds an Excel template with instructions, CSV templates for students and places, and an example allocation with 80 students and 5 hospitals. The program writes the same files with **Save templates** and loads the example with **Try with example data**.

## File format

| Students file | Required | Meaning |
|---|---|---|
| `student_id` | yes | A unique number or code for each student |
| `name` | no | The student's name |
| `gpa` | yes | Grade point average; higher is better |
| `choice_1`, `choice_2`, … | yes | The student's choices in order |
| `priority_place` | no | The place where the student holds a priority: one of the student's choices |
| `priority_reason` | no | Why the student holds the priority |
| `priority_level` | no | The level of the priority, 2 to 9; a higher level comes first, and an empty cell means 2 |
| `priority_note` | no | A note on the priority, such as the document it rests on |
| any numeric column | no | An extra ranking criterion after GPA, e.g. `entry_exam` |

| Places file | Required | Meaning |
|---|---|---|
| `place` | yes | The name of the hospital, project or site |
| `seats` | yes | The number of students the place can take |

Other column names in English or Arabic, such as `ID`, `المعدل` or `الرغبة الأولى`, are recognised too, and any column can be matched by hand. Place names in the students file are written as in the places file.

## Article

The allocation methods are described and compared in:

Alharbi MKM, Al-Otaibi SSMA. Placement Priority Versus Grade Point Average in the Allocation of Students to Hospitals and Research Projects: Simulation Study.

## Licence

The program is free for research, teaching and any other noncommercial use under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). Commercial use needs a separate written licence from the author, granted in return for 50% of the profits from that use.

## Author

Dr Mohammed Khalaf Alharbi
Department of Radiological Sciences, College of Applied Medical Sciences, Taif University
Mkharbi@tu.edu.sa · mo.alharbi@canberra.edu.au
