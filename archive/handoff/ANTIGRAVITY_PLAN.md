# Handing TrueNorth to Antigravity: setup + tasks

## Before you start (2 min, you)
1. Save the new UI code (the Sandstone HTML from the other AI) as
   `C:\Users\Aditya Aaryan\Desktop\crustdata\new_ui.html` (OUTSIDE the TrueNorth folder).
2. Save the files I sent you into `C:\Users\Aditya Aaryan\Desktop\crustdata\handoff\`:
   README_sections.md, diagram.md, DEMO_SCRIPT.md, CODE_TOUR.md.
3. Make sure Claude Code is NOT running anything. Only one agent at a time.
4. In Antigravity: open the folder `C:\Users\Aditya Aaryan\Desktop\crustdata\TrueNorth`.
5. Keep the server running in your own cmd window: `uv run uvicorn app.server:app --port 8001 --reload`
   and check http://localhost:8001 after each task.

---

## PROMPT 0: setup (paste first, once)
```
You are taking over a hackathon project mid-build (ContextCon 05, code freeze 6:00 PM today). Another AI agent built it.
Before doing anything, read these files fully: CLAUDE.md (these are your rules; follow every one), PROGRESS.md (what has
been built, step by step), docs/SPEC.md, README.md, and C:\Users\Aditya Aaryan\Desktop\crustdata\handoff\CODE_TOUR.md.
Then run `uv run pytest -q` and `git status` and `git log --oneline -10`.

Working rules (in addition to CLAUDE.md):
- Do exactly ONE task at a time, only what the task asks. Then stop and wait for my next task.
- Never edit tests or data/golden/* to make tests pass. Never rewrite git history. Never edit credits.csv.
- Never hard-code or simulate results in the UI: every number, status and message comes from the real API.
- Never put API keys in code or commits (.env stays untracked). Never add code that contacts people.
- Keep the deterministic design: the LLM only reads text; app/checker.py and app/firm.py make every decision.
- Wording: never "verified", "pass", "fail", "fraud", "fake", "zero-hallucination". Say "consistent", "questions for the
  committee", "cannot check", "listed on CV", "documented on profile".
- End EVERY task with: run `uv run pytest -q` (all must pass), append a short entry to PROGRESS.md (what changed, files,
  test result, 3-line plain explanation), then `git add -A`, `git commit -m "<clear message>"`, `git push`, and show me
  the test summary + commit hash.

Reply with: a 5-line summary of the project, the test result, and the last 3 commits. Do not change anything yet.
```

---

## TASK A: install the new UI (keep every feature)
```
TASK A. Replace static/index.html with the design in C:\Users\Aditya Aaryan\Desktop\crustdata\new_ui.html, then make these
fixes. Edit only static/ (no app/, tests/, data/ changes).
1. Keep every API wiring from the CURRENT static/index.html (read it before replacing; also `git show HEAD:static/index.html`):
   /api/options, /api/check-cv, /api/audit (SSE stage/call/result events), /api/report.html, and the TENDER read/approve
   endpoints. The new design dropped the tender feature: restore it in "Audit a bid" as an optional "Read a tender" box
   (textarea + Read button) that shows each proposed position with numbers and source sentences + an Approve button, and
   passes the approved tender to the audit exactly as the current page does.
2. Replace the truncated World Bank links (2 places) with:
   https://www.worldbank.org/en/news/press-release/2026/03/18/world-bank-group-debars-pricewaterhousecoopers-associates-africa-ltd-pricewaterhousecoopers-limited-kenya-and-pricewate
3. Years bar: first bar "CLAIMED ON CV", second "DOCUMENTED ON PROFILE"; when documented is null draw 0 width and grey "no profile".
4. Wording: "Career-Graph Verification for Tender Committees" -> "Career Check for Tender Committees"; "Read Verification
   Rules" -> "Read the rules"; replace "normalized employer names" with "employer names, titles and dates copied word for
   word (anything not in the CV is rejected)".
5. Activity bar only visible on #/studio.
6. Under the result metrics: "Checked N expert(s) and M CV rows in X s · C credits" from real data only
   (X = time from Run click to the result event).
7. Only these external URLs may appear: the 3 source links (World Bank, infracon NHAI PDF, MoRTH PDF), the GitHub repo,
   cdn.tailwindcss.com, and the Google Fonts link for Fraunces/Inter/JetBrains Mono. Remove any others.
Then start the server on port 8000, load the page, run "Check one CV" on data/bid/cvs/SAMPLE_real_format.md text and
"Audit a bid" (cached is fine), and confirm results, Pip, Activity and tender read/approve work. Finish as the rules say.
```

## TASK B: CV upload (PDF / Word / text)
```
TASK B. Add CV file upload. Backend: /api/check-cv also accepts a multipart file (.pdf, .docx, .txt, .md, max 5 MB);
extract text with pypdf (PDF) and python-docx (Word) (add both with `uv add`; add them to the README licence table:
pypdf BSD-3-Clause, python-docx MIT), then run the existing pipeline unchanged. Scanned PDF with no text -> clear message:
"This PDF is a scanned image; text could not be read. OCR is not supported yet." CLI: check-cv accepts .pdf/.docx.
Frontend: a drag-and-drop / "Choose file" box above the CV textarea in "Check one CV" (file fills the request instead of
the textarea). Tests: generate a small PDF and DOCX in a temp folder and check both parse to the same claims as the text.
Finish as the rules say.
```

## TASK C: audit uploaded CVs as a bid
```
TASK C. Add POST /api/audit-upload: firm name (required), firm domain (optional), and 1-6 CV files (each with optional
profile URL, optional position, employment full_time/associate). Build the bid IN MEMORY (never write into data/), run the
existing audit, stream the same SSE events and result shape as /api/audit. Frontend: in "Audit a bid", a second mode
"Upload CVs" with these fields. Tests with 2 generated CV files (no paid calls: no profile URLs; firm lookup mocked).
Finish as the rules say.
```

## TASK D: README, diagram, demo script, code tour
```
TASK D. Docs only.
1. In README.md replace every TODO section with the matching section from
   C:\Users\Aditya Aaryan\Desktop\crustdata\handoff\README_sections.md (keep the existing How to run / How it's built /
   licence sections; add the new upload commands to How to run; add "Antigravity" next to Claude Code in Open-source and tools).
2. Copy handoff\diagram.md to docs/diagram.md and put its Mermaid block in README under "How it's built" (replace "Diagram: TODO").
3. Copy handoff\DEMO_SCRIPT.md over demo/DEMO_SCRIPT.md and handoff\CODE_TOUR.md to docs/CODE_TOUR.md.
4. Update the test count in README and in the UI footer to the real number from `uv run pytest -q`.
Finish as the rules say.
```

## STOP adding features at 4:00 PM
After 4:00 only fixes. Then: you record the 2-minute live video (Fresh ON), upload it (Loom / unlisted YouTube /
Drive anyone-with-link), get the Mermaid share link from mermaid.live, and submit the form by 5:30.

## If Antigravity breaks something
```
Stop. Run `git status` and `git diff --stat`. Revert files the current task did not need (git restore <file>). Run the
tests. If the last commit broke things, make a NEW commit that restores the previous version of the broken file
(`git show HEAD~1:<file> > <file>`); never rewrite history. Then explain what happened.
```
