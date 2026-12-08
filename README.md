# Weekly Attendance Tracker
 
A C++ console program that helps a college student track absences for one week and warns them before they hit their attendance limit.
 
The student has **5 classes** spread across Monday to Friday. Each day, the program asks whether they attended each class that meets. After Friday it prints a report. If the student has skipped the **same class twice**, they get a warning, because a third absence would hit the attendance limit of **3**.
 
## Features
 
- Lets you enter your own names for the 5 classes, or keep the defaults
- Follows a fixed weekly schedule (4 classes meet twice a week, 1 meets only on Friday)
- Asks a Y/N question for every class meeting and rejects any other answer
- Shows how many allowed absences you've used right after each skip
- Prints an end-of-week report with meetings, skips and absences left for each class
- Shows your overall attendance percentage for the week
- Warns you about any class you've skipped twice
 
## Weekly schedule
 
| Day       | Classes                                |
|-----------|----------------------------------------|
| Monday    | Class 1, Class 2                       |
| Tuesday   | Class 3, Class 4                       |
| Wednesday | Class 1, Class 2                       |
| Thursday  | Class 3, Class 4                       |
| Friday    | Class 5 (the once-a-week class)        |
 
## Requirements
 
- A C++ compiler with C++17 support (for example g++ 7 or newer, or clang++)
- A terminal to run the program in
 
## Build and run
 
```bash
g++ -std=c++17 -O2 -o attendance attendance_tracker.cpp
./attendance
```
 
On Windows, run `attendance.exe` instead of `./attendance`.
 
## Example
 
```
Did you attend English 102? (Y/N): N
  Absence recorded. English 102: 1 of 3 allowed absences used.
...
=====================================================
                END OF WEEK REPORT
=====================================================
Class                      Met   Skipped        Left
-----------------------------------------------------
English 102                  2         2           1
Biology 190                  2         0           3
Psychology 101               2         0           3
Statistics 120               2         0           3
First-Year Seminar           1         1           2
-----------------------------------------------------
Overall attendance this week: 66.7% (6 of 9 classes)
 
*** WARNING: You've skipped English 102 2 times.
    One more absence will put you at the attendance limit (3).
```
 
## How the code works
 
1. **Setup:** the program asks for your 5 class names and prints the week's schedule.
2. **Recording the week:** two nested loops go through each day (`d`) and each class slot (`s`). The schedule gives the class number `c` for that slot. The program counts the meeting, asks if you attended, and counts a skip if you answer N.
3. **Report:** after Friday it prints a table for every class and your overall attendance rate.
4. **Warnings:** a loop checks each class. Two or more absences gives a warning.
 
## How arrays are used
 
| Array | Type | What it stores |
|-------|------|----------------|
| `DAY_NAMES[5]` | `const string` | The names "Monday" to "Friday", so day numbers 0–4 can be printed as names |
| `SCHEDULE[5][2]` | `const int` (2D) | Which class meets in each slot on each day. Rows are days, columns are slots. `-1` means no class |
| `classNames[5]` | `string` | The names of the 5 classes, which the user can change |
| `meetings[5]` | `int` | How many times each class met this week |
| `absences[5]` | `int` | How many times each class was skipped |
 
`classNames`, `meetings` and `absences` are **parallel arrays**: index `0` refers to the same class in all three. Writing `= {0}` starts every counter at zero.
 
The main loop ties them together:
 
```cpp
int c = SCHEDULE[d][s];       // which class meets now
if (c == -1) continue;        // empty slot
meetings[c]++;                // count the meeting
if (went == 'N') absences[c]++;   // count the skip
```
 
## Changing the rules
 
The rules are stored as constants at the top of `attendance_tracker.cpp`:
 
```cpp
const int ABSENCE_LIMIT = 3;   // absences allowed per class
const int WARNING_LEVEL = 2;   // when to start warning
```
 
Change either number and rebuild to use a different limit.
 
## Project files
 
| File | Description |
|------|-------------|
| `attendance_tracker.cpp` | The full program source code |
| `README.md` | This file |
 
## Possible improvements
 
- Track a full semester instead of one week
- Save absences to a file so they carry over between weeks
- Let each class have its own attendance limit
