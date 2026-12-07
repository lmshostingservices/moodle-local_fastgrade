# Fast Grade (local_fastgrade)

## Summary

Fast marking for Moodle assignments and quiz essays: annotate, use rubrics and comment banks, and release feedback in one screen.

## Description

Fast Grade replaces two Moodle marking screens:

- the assignment grader
- the quiz manual-grading screen for essay questions

It works on Moodle 4.4 to 5.3. It is a standalone plugin. It shares no marking code with other graders. Nothing in its marking engine uses AI. It sends the site's LMS Labs Site ID and API key over HTTPS to verify its one-time paid access; no submissions, grades or student information are sent for this check.

## LMS Labs access

Fast Grade requires a one-time 50-credit unlock or an existing site purchase. There are no ongoing AI usage charges. In LMS Labs Plugins, select Fast Grade and explicitly confirm its unlock. Then use the same site's credentials in Moodle's shared AI Configuration, or enter them under Site administration > Plugins > Local plugins > Fast Grade. Checking access never charges credits. Successful checks are cached for five minutes in the current session, bound to this Moodle URL and credentials. If verification is unavailable, Fast Grade staff tools remain locked; core Moodle grading and previously released student feedback remain available.

## What markers get

**Mark on the work itself.** Highlight, underline, box, strike or pin a comment on PDFs, Word documents (converted to PDF when the site has a document converter set up), images and online text. Every mark is either Positive (green) or Improvement (amber). Fast Grade never puts red on a student's work.

**Turn photos and pages.** Rotate left and right (Shift+L, Shift+R) turn a sideways or upside-down photo, or the PDF page in view (Shift-click for every page). Marks turn with the page, and the turn is saved, so other markers, the student and the downloaded PDF all see it the right way up.

**Voice feedback.** Dictate any comment. Speech is turned into text in the marker's browser. The default is on-device only. A site can also allow the browser's own speech service. Fast Grade records how much feedback was spoken.

**Rubrics and marking guides.** These sit beside the work, each with a remark box per criterion. A comment bank, keyboard shortcuts and "Save & next" keep the flow fast.

**Auto-marking (no AI).** For each criterion the teacher sets key points, required terms and minimum word counts. If no rules are set, they come from the rubric's own descriptions. Fast Grade fills in a draft for every submission:

- levels
- remarks
- annotations on covered points
- an overall Strengths / To improve comment
- the grade

The marker reviews, edits and approves the draft. Nothing reaches a student until it is approved.

**Maths marking (no AI).** A built-in maths engine checks typed working line by line, flags the first step that does not follow, credits follow-through and checks the final answer by value. It covers equations, indices, logs, surds, the quadratic formula, differentiation, inequalities, simultaneous equations and integration. Criteria about method are judged on the working and criteria about accuracy on the answer. Photographed working is marked with M1, A1, B1, ft and A0 stamps that add up to the grade. The engine is CortexJS Compute Engine (MIT), bundled and run in the marker's browser.

**Reads answers carefully.** Auto-marking only counts a key phrase when the student says it the right way round. "Do not isolate the power" is not evidence for "isolate the power", an answer that says both is flagged, and the marker is told why. Small spelling slips and UK/US spellings still match. Checks on the answer as a whole flag key-word lists, padding, a copied question or an unchanged template, off-topic answers, missing reasons or examples, too few items, and vague, hedged or text-speak wording. Rules can also check that steps come in the right order and that values (such as 230 V) are in range.

**Compare with AI (optional, LMS Labs credits).** Off by default. When a site turns it on, the Auto tab shows the free rules and LMS Labs AI side by side for each criterion, with where they agree. 1 credit per answer, only when a marker confirms.

**Download all submissions.** Download the whole assignment, or one quiz essay question, as a ZIP. Choose the latest version only or every version, with one folder per student.

**Optional AI photo checks (LMS Labs credits).** Off by default. When a site turns it on and a teacher adds a Photo check (AI) to a criterion, a marker can ask LMS Labs AI whether each photo shows what the criterion asks for, or have it type out handwritten maths working for the maths engine to check. 2 LMS Labs credits per photo; the marker confirms the cost every time and approves every result.

**Integrations.** Fast Grade shows EssayGuard and DocGuard results when those plugins are installed. It adds marking metrics and reports to Beacon (2.10 or later).

## Instant Feedback for students

Off by default (*Fast Grade settings > Instant Feedback for students*). When it is on, a teacher can set up any assignment with online text, or any essay question in a quiz, from **Instant Feedback** in the activity's menu:

- the ideas the answer should contain, with the wording that shows each one, messages for found, part-way and missing, up to three hints and a learning resource to link
- terms that must be used (spelt correctly), values to check, and incorrect or unsafe statements to flag
- the feedback mode (guidance only, guidance with a practice score, or hints only), checks per answer, and for assignments whether feedback is offered while writing, after submitting, or both
- **Fill from this activity** turns the grader information, rubric or auto-marking checks into ideas to edit
- **Try it** shows exactly what a student would see for any sample answer
- **Practice report**: checks, students, gain from first to last check, ideas missed most often, answers to look at, and each student's checks

Students press **Check my answer** under the essay question or online text box. The answer is checked on the server with the same rules as auto-marking, so the wording looked for is never sent to the browser. Checking does not save, submit or grade anything. It is not offered in quizzes that use a secure browser, after a quiz attempt is finished, or (unless the site allows it) once work has been graded. Answers that cannot be judged (blank, random typing, off topic) are sent to the teacher rather than scored.

The standard checks are free and use no AI. A teacher may choose AI instead for an activity when the site allows it (1 LMS Labs credit per check, paid by the site, with a daily limit). The free rules still run on every check so teachers can compare them in the report, and students get them whenever AI is unavailable.

## The report

The report opens from the chart icon in the grader, or from the activity menu. It has these tabs:

- Overview
- Criteria
- Questions
- Markers
- Feedback
- Auto-marking
- Integrity
- Workload

The report also offers:

- filters on every field
- a pivot table
- saved and shared views
- print to PDF
- export to CSV, Excel, ODS or JSON

Levels use one colour scale everywhere:

| Level | Colour |
|---|---|
| Lowest | #d00180 |
| Third | #fe8500 |
| Second | #0176ee |
| Top | #22c65e |

## Install

1. Copy the folder to `local/fastgrade` and visit *Site administration > Notifications*.
2. Settings are in *Site administration > Plugins > Local plugins > Fast Grade*.

## Capabilities

| Capability | Default roles | What it allows |
|---|---|---|
| `local/fastgrade:grade` | Teacher, Editing teacher, Manager | Use Fast Grade to mark. Marking also needs the activity's own grading capability. |
| `local/fastgrade:managecriteria` | Editing teacher, Manager | Set auto-marking rules for an activity. |
| `local/fastgrade:managecoursebank` | Editing teacher, Manager | Edit the course comment bank. |
| `local/fastgrade:managesitebank` | Manager | Edit the site comment bank. |
| `local/fastgrade:viewfeedback` | Student, Teacher, Editing teacher, Manager | See annotated feedback on returned work. |
| `local/fastgrade:viewreport` | Teacher, Editing teacher, Manager | Open the report and export it, and the Instant Feedback practice report. |
| `local/fastgrade:useinstantfeedback` | Student, Teacher, Editing teacher, Manager | Check practice answers with Instant Feedback where a teacher has set it up. |

Instant Feedback set-up uses `local/fastgrade:managecriteria`.

## Privacy and backup

- The privacy API covers every table.
- Annotations, feedback history and marking data are included in activity backup and restore. Rubric criteria are remapped on restore.
- Deleting an activity or course removes its Fast Grade data.
- Instant Feedback set-ups are backed up with the activity. Practice checks are kept apart from grades and are covered by the privacy API; they are not included in backups.

## Tests

```
vendor/bin/phpunit --testsuite local_fastgrade_testsuite
node local/fastgrade/tests/js/engine_spec.mjs
```

Both auto-marking engines (the browser one used by markers and the server one used by Instant Feedback) are run against the same cases in `tests/fixtures/engine_spec.json`.

## Licence

GNU GPL v3 or later. Third-party libraries are listed in `thirdpartylibs.xml`: pdf.js, pdf-lib and WordNet.

© 2026 LMS Hosting Services / LMS Labs
