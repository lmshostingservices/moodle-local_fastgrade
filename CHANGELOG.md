# Changelog

All notable changes to the Fast Grade (local_fastgrade) plugin are documented here.

## 1.6.2 - 2026-12-09

### Fixed
- Auto-marking and Instant Feedback no longer treat a correct negative answer as the opposite of a negative key point. A key point such as "Never stands directly behind an animal" is now covered by "I never stand right behind them"; before, it was shown as "mentioned, but says the opposite" and the answer lost credit. Saying the opposite ("I always stand directly behind the animal") is still flagged.
- Both engines (browser and server) are fixed and tested against the same shared cases (88 browser cases, all passing).
- Maths marking now checks working written in an unknown other than x, such as "D = 450 / 10" for a drench dose. Before, a capital letter such as D (which the maths engine keeps as a name of its own) made every line look correct and the final answer read "no solutions", so a wrong answer could be passed. Messages now use the student's own letter ("the line before gives D = 45").

No settings change and nothing to do after upgrading.

## 1.6.1 - 2026-12-07

Code-quality release: passes Moodle's plugin checks (coding style, documentation comments, stylesheet, JavaScript). No changes to features or settings.

### Fixed
- Installing the on-device speech engine no longer leaves the dialog waiting when the install fails; it now says the install failed.
- The automated test for the quiz-essay check now also runs on Moodle 4.4 and 4.5.

## [v1.6.0] - 2026-11-21

### New: Instant Feedback for students

- Students can check a practice answer and get feedback straight away, in **quiz essay questions** and **assignment online text**. Off by default: turn it on in *Fast Grade settings > Instant Feedback for students*, then set it up from **Instant Feedback** in the activity's menu.
- Teachers choose the ideas the answer should contain and the wording that shows each one, terms that must be used, values to check and unsafe statements to flag. They write the messages for found, part-way and missing ideas, add up to three hints and link a learning resource. **Fill from this activity** starts from the grader information, rubric or existing auto-marking checks.
- Three feedback modes: guidance only (the default), guidance with a practice score (clearly marked as not a grade), and hints only (one hint per check).
- Checks per answer and retries are set by the teacher, within a site limit, and enforced on the server. The same answer checked twice, or a double click, uses no check. A blank answer uses no check.
- Assignments: feedback while writing, after submitting, or both. Quizzes: during an attempt only. Never in quizzes that use a secure browser.
- **Try it** shows the teacher exactly what a student would see. **Practice report** shows checks, students, gain from first to last check, ideas missed most often, answers to look at, and each student's checks with their answers.
- Answers are checked on the server, so the wording looked for and any model answer never reach the student's browser. Checking never saves, submits or grades anything. Practice checks are kept apart from grades.
- New tables `local_fastgrade_ifset` (set-ups) and `local_fastgrade_ifattempt` (practice checks), new capability `local/fastgrade:useinstantfeedback`, new web services `local_fastgrade_instant_check` and `local_fastgrade_instant_manage`. Privacy API, backup (set-ups) and restore updated.

### Auto-marking reads answers more carefully (markers and Instant Feedback)

- **Negation.** A key phrase only counts when it is said the right way round: "do not wear PPE", "never isolate", "without consulting", "PPE is not necessary" or "PPE is optional" no longer count as evidence. A double negative ("never forget to wear PPE") still counts, and a phrase that is negative itself ("do not remove the guard") is matched correctly. Negated phrases are flagged to the marker; key points said the opposite way are shown as part-way at most.
- **Contradictions.** An answer that says something and also says its opposite is not given credit and is flagged.
- **Spelling.** UK and US spellings match (organise/organize, colour/color, centre/center, licence/license, paediatric/pediatric). Likely spelling slips in longer words still match ("equiptment", "isolaton"), with strict limits so different words do not ("conduct" is not "conduit").
- **New check: Answer checks** (added to every whole-answer criterion by default). These flag a list of key words with no explanation, repeated sentences used as padding, a copied question, an unchanged response template, off-topic answers, no reason when asked to explain, no example when asked for one, and fewer items than asked for. Vague wording, hedged wording and text speak are noted but do not change the score.
- **New rule: In order.** Steps must be mentioned in the order given (for example isolate, lock out, test for dead).
- **New rule: Value.** A number, with an optional unit, must be inside a range when it appears near given words (for example 230 V for single-phase supply).
- The server copy of the engine (`classes/local/engine`) and the browser engine are tested against the same 86 shared cases (`tests/fixtures/engine_spec.json`).
- **Answered parts.** A sentence only counts as answering a part when it uses at least two of its own words, said the right way round. Restating the question's wording no longer earns credit.
- **Negation scope.** "Never" or "not" now stops at the end of its own clause, so one negative is not counted twice ("I never skip the check and I do not need help").

### New: optional AI marking of typed answers (LMS Labs credits)

- **Compare with AI** on the Auto tab shows the free rules and LMS Labs AI side by side for each criterion, with where they agree. It costs 1 credit per answer, and the marker confirms first. A kept result is never charged twice.
- Teachers can choose AI instead of the free rules for an activity's Instant Feedback when the site allows it. The free rules still run on every check and are kept, so the practice report shows how often AI and the rules agree. Students get the free rules whenever AI is unavailable, out of credits or over the daily limit.
- Off by default. Four new settings: AI marking for markers, AI for student Instant Feedback, consent to send typed answers to LMS Labs AI (required for either), and a daily credit limit for student checks (default 200). No student name or id is sent. New table `local_fastgrade_aitext`, new web service `local_fastgrade_ai_compare`.
- **Needs LMS Labs:** this uses a new LMS Labs endpoint, `/api/ai/text-marking` (contract in `docs/lmslabs-text-marking-api.md`). Until it is live, AI requests fail safely: markers see "AI check failed" and students get the free rules, with no credits used.

### Other

- After a student submits, "Feedback on my submission" now shows on the page Moodle returns them to (it needed a reload before).
- Student answers are turned into plain text in the browser before checking, and the web service accepts plain text only.
- Auto-marking's answer checks now count the criterion's own wording as on topic, so a good answer is no longer flagged as "little to do with the question".
- Added the missing name for the licence-check cache (Site administration > Caching).
- In hints mode, a missing idea is labelled "Something still to add" instead of being left blank.
- The licence check for student-facing features is shared across the site for an hour, so students do not each cause a call to LMS Labs. The check itself is unchanged.

### Tested

- Moodle 5.3.1+ (PostgreSQL 17, PHP 8.3), upgraded from v1.5.4 with `admin/cli/upgrade.php`; database schema check clean.
- PHPUnit: 54 tests, 307 assertions, all passing (33 existing tests unchanged, 21 new). Browser engine: 86/86 shared cases. Old and new engines give identical results on answers without negation.
- Browser test in Chrome as a teacher and a student: set-up, Try it (a negated answer gets 0 of 3; a correct answer in other words gets 3 of 3), student check in assignment online text (TinyMCE) and in a quiz essay attempt, hints mode, unsafe statement flagged, no hidden wording in the student page, practice report, phone-sized screen. No JavaScript errors.
- Not tested: Moodle 4.4 and 4.5 (only 5.3 was available here), and AI marking against the live LMS Labs endpoint (built and tested on the LMS Labs side; check it after the LMS Labs release).

## [v1.5.4] - 2026-11-17

### Fixed
- Maths check: a substitution check written as the last line (for example `2(6) + 5 = 17` after `x = 6`) is no longer taken as the final answer. Before, it gave "no solutions" or a list of thousands of values and marked a correct answer wrong. Lines like `2x = 2x` that are true for every x are skipped the same way.

## [v1.5.3] - 2026-11-17

### Fixes

- AI photo checks: the confirm button now only asks about credits that will be spent. Photos already read the same way (same photo, turn, task and checks) cost nothing, so they are left out of the price ("Send 1 photo for 2 credits? 1 already read, no charge."), and when everything is already read the results show straight away with no question. Before, it said "Send 2 photos for 4 credits?" and then charged nothing.
- Leaving the marking screen no longer shows the browser's "Leave site?" warning when the work is already saved as a draft. It still warns when a change has not been saved yet (still saving, failed or offline) or marks are still being saved.

## [v1.5.2] - 2026-11-17

### Fixes (found testing on a live site)

- PDF pages could stay drawn at the wrong size when the screen re-fitted while a page was still drawing (for example as the layout settles just after opening, on a slower server). The page was recorded as drawn at the new size, so it was never redrawn: it looked slightly too small, and word selection, highlights and auto-marking boxes sat off the printed words. The page now records the size it was actually drawn at and redraws. This was in earlier versions too.
- On themes that set one font on everything (with !important), the invisible text on PDF pages was measured in one font and shown in another, so it ran past the printed words (up to a few percent per line). The text layer now keeps PDF.js's own font, spacing and weight.

## [v1.5.1] - 2026-11-17

### Fixes

- Built with Moodle's own JavaScript build (Grunt). Moodle's build keeps only the default export of a module that also has named exports, so the four modules that mixed them were split or tidied. Without this, marks on typed answers stopped drawing after the first one.
- Submissions opened before upgrading still showed the suggested 0 that earlier versions made for maths working in a photo, because the saved draft was reused. When the working is in a photo, an untouched suggested 0 (grade or quiz criterion) is now taken back. Grades and scores a marker typed or approved are never changed.

### Tested

- Clean Moodle 5.3.1 site with v1.4.2 and marks made under it, upgraded from the release ZIP, then a full browser test pass (see the release notes). Also checked on Moodle 4.5 LTS.

## [v1.5.0] - 2026-11-16

### Rotate photos and pages

- Rotate left and Rotate right buttons in the marking toolbar (Shift+L and Shift+R) turn a photo a quarter turn, or the PDF page in view. Shift-click turns every page of a PDF. Requested by a teacher marking photographed maths working that arrived sideways.
- Marks already on the page turn with it and stay on the same words, and undo and redo keep working after a turn.
- The turn is saved with the marks (new `viewjson` field on the marking record, saved in the same request as the marks), so other markers and the student's feedback page show the photo the same way. The student cannot turn it.
- After a turn, the line finder used by the M1, A1, B1, ft and A0 stamps reads the lines of working again, so stamps go to the end of each line.
- Photo check (AI) and Read the working with AI send the photo turned the way the marker turned it. A turned photo is a new request; turning it back uses the kept result, with no new charge.

### Fixes

- Maths working in a photo or scan is no longer treated as "no working": auto-marking used to suggest 0 marks for every photo answer. The Auto tab now shows "In a photo" and leaves the mark to the marker.
- Download with marks now works for photos (the button was missing, and the student's download held only the comments list). The PDF shows the photo the right way up with its marks.
- Download with marks no longer drops every mark on a PDF page that has its own rotation (common for landscape pages and scans). Turned pages are saved turned, with stamps and text upright.
- Clicking and selecting words on a PDF page with its own rotation now works: the invisible text layer was the wrong size and mirrored, so highlights and auto-marking suggestions landed in the wrong place.
- The toolbar wraps onto a second row in a narrow pane instead of hiding undo, zoom, find and download off the edge.
- "1 suggestion" instead of "1 suggestions" in the auto-marking messages.
- Tests: the activity deletion test uses the Moodle 5.2+ API when it is there.

### Tested

- Moodle 5.3.1 (PostgreSQL 17, PHP 8.3) upgraded from v1.4.2 with data in place, and a fresh install; PHPUnit suite passes (33 tests). Checked in Chrome with phone photos (EXIF portrait, sideways with no EXIF, upside down), a scanned PDF and a typed PDF with /Rotate 90, in a quiz and an assignment, as marker and as student.

## [v1.4.2] - 2026-11-09

### Changed (Moodle Plugins directory review, MMRT-256)

- Spreadsheet, slide notes, code and zip viewers now read file data through a new web service, `local_fastgrade_get_file_data`, called with `core/ajax`. The old `filedata.php` AJAX script has been removed.
- Rule labels made by auto-marking (word counts, reference list, in-text citations, legislation, headings), legislation notes and two maths labels now come from the language pack, so they can be translated.
- The release ZIP now includes directory entries.

## [v1.4.1] - 2026-11-04

### Release

- New Moodle version number (2026110400) so the release pipeline accepts it as newer than the build already promoted as v1.4.0 (2026110300). Includes every change listed under v1.3.1.

## [v1.3.1] - 2026-11-03

### Fixes

- Photo check (AI): the buttons and the cost question now read naturally for one photo ("Check the photo with AI", "Send 1 photo for 2 credits?") instead of "1 photo(s)".
- Photo check (AI): a negative credit balance from LMS Labs is treated as unknown and is no longer shown as "-1 credits left".
- Photo check (AI): a performance criterion checked only by a Photo check is no longer auto-filled from the text rules. Before, a photo submission had "Not shown yet" and the lowest level pre-filled on those criteria, even after using the AI's suggested level. Now they are left for the marker and the AI suggestion, and the Auto tab no longer shows an empty "Not found (0/0)" text result for them.
- Photo check (AI): the results panel no longer cuts off text on the right in a narrow marking pane; each item's evidence wraps under it.
- Tested against the live LMS Labs AI service with photos from bricklaying, hairdressing, welding, early childhood and aged care practicals.

## [v1.3.0] - 2026-11-02

### Maths marking (no AI)

- More topics checked line by line: inequalities (including quadratic inequalities, and a flagged slip when the sign is not flipped after dividing by a negative), simultaneous equations (two linear equations, or a line and a curve, with follow-through after a substitution slip) and integration (indefinite integrals checked by differentiating back, definite integrals checked by value). Trigonometric identities and proofs are not checked yet; those lines show Not checked.
- Final answers for simultaneous equations are read across lines ("y = 2" then "x = 3"), and Similar answers groups them by their (x, y) pairs.
- The student guide now shows how to type integrals, inequalities and simultaneous equations.

### Fixes

- The student list's filter now shows the saved choice when the marking screen opens. Before, it could show "Needs marking" while the list was filtered by an older choice such as Marked, so the list looked empty ("Nothing matches").
- A wrong final answer with no single expected value (an inequality or an integral) now says "Check the final answer." instead of ending with an empty "The expected answer is .". A correct integral after an earlier slip is shown as correct, not as follow-through.

### Optional AI photo checks (LMS Labs credits)

Everything above still works without AI. This is an optional extra, off by default.

- Photo check (AI): a teacher adds it to a criterion in Set up checks and lists what the photo should show (for example "Salmon in the centre of the plate"). In the marking screen, a marker presses Check photos with AI, sees the cost and confirms. LMS Labs AI suggests, for each criterion, whether the photo shows each thing, with its evidence and one thing to improve. A Use level button fills the rubric level only when the marker presses it.
- Read the working with AI: for a maths question, LMS Labs AI types out handwritten working exactly as written, and the maths engine (no AI) checks every line.
- Cost: 2 LMS Labs credits per photo, using the same Site ID and API key as the other LMS Labs plugins. Results are kept, so the same photo and criteria are never charged twice. A photo that cannot be checked is not charged.
- Settings: step-by-step instructions, a green "Connected to LMS Labs AI" light with the credit balance, a permission box that must be ticked before anything is sent, and the learners' ages (default: some under 18).
- Privacy: only the photo (resized, with location and camera data removed), the task and the criteria are sent; no names or user IDs. Results are covered by the Moodle privacy API and deleted with the activity.

## [v1.2.0] - 2026-11-01

### Maths marking (no AI)

- Maths working check: a built-in maths engine (computer algebra, running in the marker's browser) reads typed working one line at a time and checks that each line follows from the line before. The first line that does not follow is flagged in amber with the reason, and later lines that follow on from it are credited as follow-through.
- Final answers are checked by value, so x = -1/2, x = -0.5 and "x = 3, x = -1/2" are all the same answer. Equations, factorising, fractions, indices, logarithms, surds, the quadratic formula (with ±), differentiation are covered.
- Ready to go: a quiz question or assignment brief with an equation in it gets the maths check automatically. The expected answer comes from the equation itself, or from the grader information, or from a model answer you type.
- Works with your criteria: rubric, marking guide and question criteria about method or working are judged on the steps, and criteria about accuracy or the answer on the final answer. Suggested levels and scores fill in for you to check.
- Final answers: Similar answers on a maths question groups students by their final answer, so you can mark each different answer once.
- Mark stamps for photographed working: stamp M1, A1, B1, ft or A0 on each line of a photo or scan. Fast Grade finds the lines of writing on the page (plain image processing, no AI), places each stamp at the end of the line, adds up the marks and puts the total in the grade box when you choose. Press L for the stamp tool, and L again for the next mark.
- How students should submit their working: copyable instructions for typed working and for photos, and a box to try typed working against the engine, in Set up checks.

### Fixes

- Photos and files attached to quiz essay answers now open in the marking screen (they could fail to load).
- Similar answers keeps the line breaks in plain-text quiz answers.
- Similar answers also groups differentiation answers by their gradient value.

## [v1.1.2] - 2026-10-27

### Theme compatibility

- Buttons, tabs and icons now look the same in every theme. Some themes (Academi, for example) style every button and its hover state site-wide, which left white text on a white background when you hovered. Fast Grade's own styles now take priority over theme button and link styles.
- Hovering no longer changes text colour. Hovers only add a light background tint, a border or an underline, so text stays readable in any theme and in dark mode.
- Keyboard focus shows a clear blue outline on every Fast Grade button and link.

### Fixes

- Leader lines point to the right line when the commented text wraps over several lines.
- Positive and neutral suggested cells in spreadsheets use green and blue outlines instead of amber.
- Rule titles in the Live feedback panel no longer wrap mid-title.
- Auto-marking no longer ends a part label on a small word such as "so" or "but".

## [v1.1.1] - 2026-10-27

### Site access

- Verify the existing LMS Labs site unlock before staff grading, reporting, exports and web services.
- Use shared AI Configuration credentials, with optional per-plugin credentials in settings.
- Checking access never charges credits. Acquire the one-time 50-credit unlock through the explicit LMS Labs confirmation.
- Preserve student access to previously delivered feedback and standard Moodle grading.

## [v1.1.0] - 2026-10-27

### Auto-marking

- Auto-mark all: run the checks on every submission still waiting and keep each result as a draft for a marker to check and approve. A progress card shows each submission as it is marked and has a Stop button. Nothing is released, and work a marker has started is left alone.
- No setup needed. Ready-made checks are built from what each activity already has:
  - the assignment description and Activity instructions;
  - PDF or text files attached to the instructions, such as an assessment brief;
  - rubric and marking guide criteria, plus the instruction step each criterion matches;
  - other grading forms, such as Assignment Benchmarks, read through Moodle's grading form API;
  - essay grader information, question text, response template and word limits;
  - online text word limits.
- Where checks come from: an admin setting (on by default) and a per-activity choice in Set up checks.
- New Key ideas check: finds each idea in a criterion anywhere in the work, in everyday words too. For example, barriers and guards count as controls, likelihood and consequence count as a risk rating, and "lesson" counts as learning.
- Instruction parsing: list steps, questions in one sentence ("what…, how… and what…"), "Question 1:" prompts, word limits, referencing styles and legislation named in full.
- Partial credit: a criterion that is partly met suggests a middle level instead of the lowest. Key ideas carry more weight on slides and spreadsheets.
- PowerPoint: speaker notes count as evidence, and criteria about speaker notes are measured by how many slides have useful notes.
- Excel: spreadsheets are now auto-marked, with marks on cells. Criteria about formulas are measured by how many totals use formulas, and criteria about calculations by whether totals add up (including grand totals with a contingency). Wrong totals are flagged on the cell.
- Answered parts are marked as evidence on the sentence that answers them. Single shared words (a title or heading) no longer count.
- Clearer suggested feedback ("Aim for 150–300 words (this has 52)", "Add a reference list at the end"), with repeated points removed.
- Word limits and layout checks weigh a quarter as much as content when an answer is marked.

### Marking screen

- Thin leader lines join each comment card to its mark, in the card's colour (amber for improvement, green for positive). They highlight when you hover.
- Double-clicking a paragraph in a PDF now selects exactly that paragraph at any zoom. Before, overlapping text layers could select the whole page or misplace the highlight.
- Panel tabs keep readable hover colours under themes that darken buttons on hover.

## [v1.0.0] - 2026-10-27

This is the first release.

### Grading

- Marking screens for assignments and quiz essay questions, with annotation, voice feedback, rubrics, marking guides and a comment bank.
- Auto-marking without AI:
  - It fills in levels, remarks, annotations, overall feedback and the grade for the marker to review and approve.
  - It uses the rubric's own descriptions when no rules are set.

### Download

- Download all submissions for an assignment or a quiz essay question, either the latest version or every version.

### Report

- The report covers criteria, markers, feedback, auto-marking, integrity and workload.
- It has filters, a pivot table, saved and shared views, print to PDF, and CSV, Excel, ODS and JSON export.

### Integrations, data and support

- EssayGuard and DocGuard panels.
- Beacon metrics and reports (needs Beacon 2.10).
- Backup and restore, privacy provider, and clean-up when an activity or course is deleted.
- Supports Moodle 4.4, 4.5, 5.0, 5.1, 5.2 and 5.3.

### Fixes before release

- Auto-marking:
  - Headings and single table cells no longer count as evidence.
  - A table is judged as one block.
  - PDF lines that wrap mid-sentence are joined back up.
  - Word forms such as "prioritise" and "priorities" are matched.
- Reference check:
  - Recognises organisation authors such as Safe Work Australia.
  - No longer mistakes "(WA 2020)" for a citation.
  - Joins references that wrap over several lines.
- Selecting text in a PDF no longer jumps to the end of the page when the drag ends between lines.
- Quiz essays show the question above the answer.
- In the margin's pin view, the selected comment opens so it can be read, accepted or rejected.
- The comment box grows with the text.
- The top bar no longer overlaps the attempt picker on narrower screens.
- Radio buttons use a round focus ring.
- Focus mode and hiding the student list no longer collapse the marking screen.

### Code quality
- Passes the Moodle coding standard (moodle-cs) with no errors.
- Added the LICENSE file (GNU GPL v3).
- Multi-line calls and arrays laid out one argument per line.
- Database recordsets are always closed.
- Page scripts check capabilities explicitly.
- JSON web service parameters are documented; private notes use PARAM_TEXT.
