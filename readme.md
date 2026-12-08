# Navigate Student Enrollment Column Builder for CUNY

A single-file browser app that turns a Navigate **Enrollments Report** (one row per student, per course, per meeting time) into **one row per student**:

- a numbered column block for each active course (Number, Section, Instructor, Meeting Days/Times, with the meeting rows combined into one string such as `MW 5:45 PM-7:55 PM`),
- one combined **Dropped Courses** column with a count and Last Drop Date,
- optional columns for any **Assigned Staff relationship** (e.g. Faculty Mentor, Academic Advisor - ASAP) and any **category** as Yes/No, chosen from the file itself,
- Academic Standing, Graduation Status and Major derived from Categories.

Everything runs in the browser. Nothing is uploaded; the report never leaves your computer.

## Use

Open `index.html` (or the GitHub Pages link for this repo), upload the Enrollments Report CSV, click **Process file**, answer the prompts to choose the relationships and categories you want as columns, and click **Download CSV**.

Required columns: `Student ID`, `Enrollment Course Number`, `Enrollment Section Name`. Optional: `Enrollment Instructor`, `Dropped?`, `Dropped Date`, `Class Days`, `Start Time`, `End Time`, `Assigned Staff`, `Categories`.

A sibling of the [Navigate File Generator for CUNY](https://github.com/joshgoldblatt-ctrl/NavigateColumnSplitter), built on the same design system. Version history is in the comment block at the top of `index.html`.

Works with any CUNY campus's Navigate Enrollments Report; nothing campus-specific is built in. Formerly named Navigate Enrollment Roll-Up; the repository keeps that name.

Developed by Josh Goldblatt using Claude.
