SCIENCE CORNER — Lesson Planner & Worksheet Generator
Version 11 · Tamil Medium · Classes 6–10 · Offline & Online
SCIENCE CORNER is a teacher-oriented science lesson planning and worksheet application for the Tamil Nadu State Board curriculum. It helps teachers prepare editable Tamil lesson plans, create question papers for selected learning topics, and export print-ready A4 documents. An optional Python server supports online worksheet distribution, student submissions and teacher assessment.
Developed by: P. Loganathan, B.T. Assistant (Science), Government High School, Gettuhalli, Dharmapuri District, Tamil Nadu.
> தமிழ் வழி அறிவியல் ஆசிரியர்களுக்கான பாடத்திட்டம் மற்றும் பயிற்சித்தாள் உருவாக்கும் செயலி. இணைய இணைப்பின்றிப் பாடத்திட்டம் தயாரிக்கலாம். இணையவழி மாணவர் விடைப் பதிவுக்கு தனி server தேவை.
Contents
Features
Curriculum coverage
Quick start
Worksheet workflow
A4 printing and PDF
Online worksheets
Optional AI generation
GitHub publishing and hosting
Project structure
Testing and limitations
Privacy, security and academic review
Features
Lesson planning
Classes 6, 7, 8, 9 and 10, with all three terms for Classes 6 and 7.
Full-unit, single-subtopic, multiple-subtopic and custom-topic selection.
Class-specific Tamil lesson-plan formats, textbook-derived teaching objectives and numbered learning outcomes (LOs).
Teacher-editable text, activities, assessment questions, objectives and follow-up tasks.
Six mind-map layouts: bubble, tree, flow, web, stack and brace; a single integrated map branches from the main unit.
Individual, pair and group learning choices for Classes 6–8.
LOT, MOT and HOT assessment questions, reinforcement, remedial teaching, writing and follow-up activities.
Local saving, loading, editing, deletion and HTML export.
A4 portrait lesson-plan printing with justified body text, bold underlined subheadings, aligned label/value fields and teacher/headmaster signature spaces.
Teaching-period controls remain available in the app but are excluded from the printed lesson plan.
Worksheets
Optional worksheet generation after preparing a lesson plan.
Automatic drafts or teacher-created worksheets for the selected unit/subtopics.
10-, 20- and 25-mark totals; recommended or teacher-defined question patterns.
At least five one-mark MCQs, each with four distinct choices and a teacher-reviewed correct answer.
Written questions carrying 1–5 marks; exact total and confirmed pattern validation.
Editable questions and options, separate worksheet HTML downloads and worksheet-only PDF/print output.
Single-page, two-page and duplicate-copy A4 layouts, with measured fitting and overflow warnings.
Downloaded worksheet HTML supports typed student answers and saving an answer-filled HTML copy.
Online assessment (optional server)
Publish teacher-reviewed worksheets and share unique student links.
Receive submissions using school-assigned student codes.
Server-side automatic MCQ scoring; teacher grading and feedback for written responses.
Teacher dashboard, worksheet open/close/delete controls and CSV export.
SQLite persistence and optional AI-assisted worksheet drafting with web search.
Curriculum coverage
Class	Term I	Term II	Term III	Units	LO identifiers
6	7	7	6	20	S-601–S-613
7	7	6	6	19	S-701–S-716
8	Full year	—	—	23	S-801–S-815
9	Full year	—	—	25	901–919
10	Full year	—	—	23	1001–1019
Total				110	
The application contains 233 grouped lesson topics. LO mappings and textbook-derived objective summaries are teaching aids and require teacher review; ICT-specific labels used in some units are local application identifiers, not official LO codes.
Quick start
Option A — Offline, no installation
Download and extract the V11 ZIP release.
Open `index.html` in a modern browser, preferably Chrome or Edge. The standalone `SCIENCE_CORNER_Class_6_to_10_Complete_V11.html` release can also be opened directly.
Select class, term (where applicable), unit and lesson topics.
Generate and edit the lesson plan. Save it locally, print it or export HTML.
If a worksheet is needed, continue to the worksheet workflow below.
No Python installation or API key is required for offline lesson planning and worksheet creation. External teaching-resource links need internet access. Browser-local saved plans may be specific to the browser, profile and file origin; keep exported copies of important work.
Option B — Local server
Requirements: Python 3 (3.10+ recommended), a modern browser, and permission to run a local server. The server uses the Python standard library, so no runtime `pip install` is required.
On Windows, double-click `START_WINDOWS.bat` after extracting the entire ZIP. Alternatively, open a terminal in the extracted application directory and run:
```bash
python start.py
```
Use `python3 start.py` on systems where Python 3 is named `python3`.
Teacher application: http://127.0.0.1:8765/
Teacher dashboard: http://127.0.0.1:8765/teacher
Copy the teacher token displayed in the terminal and keep it private. The launcher creates a random token unless `SC_TEACHER_TOKEN` is already configured. Press `Ctrl+C` to stop the server.
> `127.0.0.1` is local to the computer running the server. It is not a public student-accessible website.
Worksheet workflow
Generate a lesson plan for the chosen unit or subtopics.
Answer Yes when asked whether a worksheet is required.
Choose Automatic or Teacher-created.
Choose 10, 20 or 25 marks.
Select the recommended pattern or customize the MCQ and written-question counts; confirm the pattern.
Generate the draft or fill in the teacher-created question slots.
Review every question, MCQ option, correct answer and mark allocation. Complete missing slots.
Select the page layout, then download HTML, open the worksheet-only PDF/print preview, or publish online when connected to the server.
Recommended question patterns
Question type	10 marks	20 marks	25 marks
1-mark MCQs	5	5	5
2-mark written	1	3	4
3-mark written	1	3	4
Questions	7	11	13
Marks	10	20	25
Custom patterns support one-mark MCQs and written questions worth 1, 2, 3, 4 or 5 marks. The app requires at least five MCQs and the exact selected total. Incomplete questions, missing answers/options, or mismatched patterns prevent export or publication.
A4 printing and PDF
The Worksheet Page Setup selector offers three layouts:
Layout	Orientation	Use
Single page per sheet	A4 portrait	Standard worksheet, continued on more sheets if necessary
Two consecutive pages per sheet	A4 landscape	Two worksheet panels on a physical sheet
Two identical copies per sheet	A4 landscape	Print-and-cut handouts for two students, if both copies fit
The app adjusts font size (9.5–11 pt), spacing and answer lines. It warns when a layout cannot fit legibly; the duplicate-copy mode falls back to the standard layout when necessary. No question should be discarded to force a fit.
Click Worksheet PDF / Print Preview, check the preview and select Save as PDF in the browser print dialog. Use A4, 100% scale, 1 page per sheet, and disable browser headers and footers. The app already arranges two panels when selected, so do not apply a second browser two-up layout.
Worksheet PDFs are separate from lesson-plan PDFs. They do not include the lesson-plan content or MCQ answer keys. This is a browser print-to-PDF workflow rather than a direct PDF-file API.
Online worksheets
Open the application through its running server rather than as a local file.
Prepare and review the worksheet, including the correct answers to MCQs.
Choose Publish Online, enter the teacher token and confirm academic review.
Share the generated `/w/<worksheet-id>` link with students using a reachable HTTPS server address.
Students enter their assigned code and submit their answers. The server prevents a second submission using the same code for that worksheet.
Open `/teacher` to view submissions, grade written questions, add feedback, export CSV, or close/reopen the worksheet.
MCQs are scored server-side, and the student question response omits the correct-answer field. Written questions require teacher assessment. The database is `worksheets.sqlite3` by default.
Optional AI generation
The Python server can request worksheet drafts from the OpenAI Responses API with web search. This is optional and may incur API charges. No API key is needed for offline drafting, teacher-created worksheets or normal server publication.
Set `OPENAI_API_KEY` securely in the server environment before launch. An optional `OPENAI_MODEL` selects a model that supports the Responses API and web search (the V11 code defaults to `gpt-5-mini`; availability depends on the API account).
Example for Windows PowerShell, using a masked prompt to avoid putting the key directly into command history:
```powershell
$secret = Read-Host "OpenAI API key" -AsSecureString
$env:OPENAI_API_KEY = [System.Net.NetworkCredential]::new('', $secret).Password
python start.py
```
The API receives selected lesson concepts and the question pattern, not student submissions. Review AI questions, options, answers and cited resources before publication. Live API generation has not been tested in the supplied release.
GitHub publishing and hosting
1. Publish the code on GitHub
Create a repository (for example, `science-corner`), extract the V11 ZIP, and upload the contents of `SCIENCE_CORNER_Online_V11/` to the repository root along with this `README.md`. Keep the supplied HTML files and Python files together.
You may also attach the standalone V11 HTML and ZIP to a GitHub Release for teachers to download. Do not upload real student records, database files, API keys or tokens.
2. Use GitHub Pages for the offline/static application
Ensure `index.html` is in the repository root.
Open Settings → Pages in the repository.
Choose Deploy from a branch, select the `main` branch and `/ (root)`, then save.
Open the Pages URL displayed by GitHub after deployment.
GitHub Pages hosts static HTML, CSS and JavaScript. Lesson planning, local worksheet drafting and print/export functions can run in the browser. GitHub Pages cannot execute `server.py`, save submissions in SQLite, or run the optional AI endpoint. Static hosting is not the complete online assessment system. No Pages deployment has been performed for this release.
3. Host the full online app on a Python server
Use a suitable host with persistent private storage, an HTTPS reverse proxy, school-approved access controls and backups. Deploy the application directory and use `python server.py` as the start command. Configure environment variables through the hosting provider's secret/configuration settings.
Variable	Purpose
`SC_TEACHER_TOKEN`	Required for direct server startup; strong private secret, at least 16 characters
`SC_HOST`	Bind address; defaults to `127.0.0.1`. Use the host's required internal interface, e.g. `0.0.0.0` behind its proxy
`PORT`	Listening port; defaults to `8765`
`SC_DB`	Private persistent SQLite path; defaults to `worksheets.sqlite3` beside the server
`OPENAI_API_KEY`	Optional server-only AI credential
`OPENAI_MODEL`	Optional AI model override
For a full deployment, serve the app and API from the same HTTPS origin. A GitHub Pages frontend does not automatically connect to a separately hosted API. Do not expose the raw development HTTP server directly to the public internet. Add rate limiting, appropriate access control, monitoring, retention and backup policies before real student use.
Suggested `.gitignore` entries:
```gitignore
__pycache__/
*.py[cod]
.venv/
.env
.env.*
*.sqlite3
*.sqlite3-*
*.db
worksheet_results*.csv
```
Project structure
```text
science-corner/
├── README.md             # This GitHub documentation
├── README.txt            # Original release instructions
├── index.html            # Integrated teacher lesson planner and worksheet builder
├── student.html          # Online student worksheet interface
├── teacher.html          # Online assessment dashboard
├── server.py             # HTTP API, validation, scoring, SQLite, optional AI
├── start.py              # Local launcher and teacher-token setup
├── START_WINDOWS.bat     # Windows launcher
├── test_app.py           # Server regression tests
├── test_browser.py       # Previous pattern/builder UI regression tests
├── test_v11.py           # V11 layout and PDF tests
├── test_v11_popup.py     # Preview and export tests
└── TEST_RESULTS.txt      # Documented release validation
```
Technology: HTML, CSS, JavaScript, Python standard library and SQLite. Browser automation tests use Playwright and Chromium; PDF inspection additionally uses PyMuPDF.
Testing and limitations
Run the server tests from the extracted application directory:
```bash
python test_app.py
```
The tests use a temporary SQLite database and a real local HTTP server. Optional browser tests require `playwright` and, for PDF inspection, `pymupdf`:
```bash
python -m pip install playwright pymupdf
python -m playwright install chromium
```
Before running the included browser scripts outside the original testing environment, update their hard-coded `/mnt/data` paths, standalone HTML filename and Chromium executable path to match your computer. The scripts were originally run using browser `set_content` rather than a complete deployed public site.
Recorded release validation
Test	Result
V10 question counts and marks	1,029/1,029 cases
V10 interface tests	27/27
V11 layout UI fixtures	27/27
V11 actual Tamil PDF renders	9/9 (11 physical A4 sheets)
HTTP server regression tests	6/6
The six server tests were rerun successfully while preparing this README. Other counts are inherited from `TEST_RESULTS.txt`, not new tests performed for this documentation.
Known limitations:
In 576 of 1,029 V10 automatic-builder cases, source notes did not supply enough distinct MCQs; teacher completion is required. Offline MCQs are cloze drafts, not independently verified textbook question-bank records.
A 25-mark portrait sample required two sheets. The tested 20- and 25-mark duplicate-copy layouts used safe fallback; actual fitting depends on question length and answer space.
Live AI, production HTTPS deployment, full end-to-end internet hosting and physical printer output have not been verified.
The original academic data was preserved, not comprehensively reverified for V11. Teacher review is essential.
Privacy, security and academic review
SCIENCE CORNER V11 is a single-teacher prototype intended for classroom practice, not a secure high-stakes examination platform. Student codes are not verified identities. Anyone with a valid shared link may read the worksheet and submit with an unused code while submissions are open. Use pseudonymous school-assigned codes, not student names, contact details or sensitive data. Keep the teacher token, database, backups and exported results private. Never put an API key in HTML or commit credentials to GitHub. Dashboard deletion permanently removes a worksheet and its submissions.
Review all lesson content, LO mappings, teaching objectives, MCQ answers and AI suggestions before classroom use. Textbook-derived content and learning outcomes remain subject to the rights and terms of their respective sources. Confirm permission to redistribute academic content before public publication.
Author and acknowledgements
P. Loganathan (ப. லோகநாதன்)  
B.T. Assistant (Science) / பட்டதாரி ஆசிரியர்  
Government High School, Gettuhalli, Dharmapuri District, Tamil Nadu
Curriculum references: Tamil Nadu School Education Department / SCERT science textbooks and the supplied Tamil learning-outcome documents. The app is an independent teacher resource, not an official government software release.
License
The supplied V11 package does not specify a software license. The repository owner should choose a suitable license and add a `LICENSE` file after checking rights to the bundled educational content. No open-source license is asserted by this README.
