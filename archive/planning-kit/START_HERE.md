# START HERE — what YOU do, and when

This kit has **no code**. It has everything Claude Code needs to write the code on Sunday, one step at
a time: rules (`CLAUDE.md`), the spec, Crustdata notes, verified test cases, real tender data and
step prompts. Your job is the parts only a human can do.

---

## RULEBOOK (read 21 Nov) — what changed in this kit
- **Code goes in the organizer repo you receive at kickoff**, not your own repo. Code, README, diagram AND
  the demo video must be committed there before code freeze.
- **No stored results, no faked demo:** there is no offline/replay mode any more. The demo is a live
  `audit --fresh` run. The cache only prevents paying twice and lets a failed run resume.
- **Judges may bring unseen inputs**, and nobody may type results by hand during a run: the LLM CV reader
  (STEP 06 Part B) is now **required**, so you need an LLM API key. STEP 09a (reading an unseen tender, with
  your approval) replaces the Streamlit page in the buffer slot.
- **Live fix + design question in the finals:** after every step, read the 3-line explanation Claude Code writes
  in PROGRESS.md and open the file it changed. Know checker.py and dates.py well.
- **"Teammates play the client, the vendors, the candidates"**: ask at the help desk first thing whether using
  consenting volunteers' public profiles as expert test data is OK. If not: use your own profile as one expert,
  public NHAI CVs (initials only) for the CV-only checks, and the golden cases for the profile logic.
- Never edit credits.csv, logs or git history. Credit any open-source code in the README.

## TODAY — Friday 20 Nov (registration closes today)
1. **Register on both:** the event registration form AND the YC events page. Use your name exactly the
   same way on both, and your @pilani.bits-pilani.ac.in email.
2. **Crustdata credits:** BITS email + promo code (handbook shows `CONTEXTCONBITS`; if refused, try `CONTEXTCON-BITS`).
   Already have an account? app.crustdata.com/billing/credits → "Have a promo code?" → Redeem.
   Copy the API key into a safe note.
3. **Check the model name works** (1 min, once `.env` has your key), in PowerShell:
   `curl.exe https://api.anthropic.com/v1/models -H "x-api-key: YOUR_KEY" -H "anthropic-version: 2023-06-01"`
   If `claude-sonnet-5-5` is in the list, keep it. If not, put the Sonnet id that IS listed into ANTHROPIC_MODEL.
4. **LLM key (now required):** get an Anthropic (or other) API key with a little credit, or confirm the organizers provide one.
4. **Message volunteers now** (they need time to reply). You need **3–4 working engineers**, ideally
   civil/highway/infra (BITS civil seniors, alumni, relatives at L&T, Tata Projects, consultancies).
   Message below. Ask for their LinkedIn URL and a yes.

### Consent message (copy, edit)
> Hi <name>, I'm building a hackathon project (Crustdata × Y Combinator, BITS Pilani, Sunday) that
> checks key-expert CVs in government tenders against public professional profiles. Could I use your
> public LinkedIn profile as test data? I'd write a sample CV from it, and in one or two cases change
> a date or title on purpose to test whether the tool catches it. In the demo video I'll show only your
> initials, and I won't contact anyone or share anything beyond what's on your public profile.
> Is that OK? If yes, please send your LinkedIn URL.

## SATURDAY 21 Nov
5. **Check each volunteer has usable data** (dated jobs) before you write their CV. Paste their URLs
   here in the chat and I'll check them on Crustdata (~1 credit each). Volunteers with no dates still
   work as a "cannot check" case, but you need at least 2 with good histories.
6. **Write the demo bid** (data, not code):
   - `data/bid/bid.json`: fill names, URLs, positions. Pick the firm (e.g. X1's current employer, with
     its domain) and set who is `full_time`.
   - For each volunteer: `data/bid/cvs/X1.md` from the template, based on their real profile, and
     `data/bid/claims/X1.json` with exactly the same content in structured form.
   - **Seed 2 changes on purpose** (e.g. X2: second job's start moved 2 years earlier; X3: a past title
     changed to "Team Leader"). Write them in `seeded_changes`. **Keep at least one CV fully truthful.**
   - Keep X4 as the "no profile URL" case.
7. **Verify the tender numbers:** open the NHAI PDF linked in `data/tender.json`, find Appendix-EC
   (CV evaluation) and the key-personnel requirements, and confirm 12/5 and 10/5 years and the
   postgraduate requirement. Fix anything different and note the page number. Save the page as a screenshot.
8. **Laptop setup** (tools, not project code): Python 3.11, `uv`, git, GitHub logged in (`gh auth login`),
   Claude Code installed and logged in, a screen recorder (OBS or the built-in one). Test that recording
   works with audio.
9. **Read** `CLAUDE.md`, `docs/SPEC.md` §5–6 and `demo/DEMO_SCRIPT.md` once, so the rules aren't new on Sunday.
10. **Don't write or test any project code before Sunday.** The rules say "bring ideas, not code", and
    anything prepared must be declared. Everything in this kit is declared in the README.

### Questions for the help desk (Sunday 10:30, before you start)
- "I've prepared specs, step prompts and hand-written synthetic test data, with no code. Is that OK if declared?"
- "Does the event key allow `/person/enrich` with employment history and education, and `/company/identify`?"
- "May I use a demo bid built from public profiles of volunteers who consented, with initials in the video?"
- "Are LLM API credits provided, or should I bring my own key?"

---

## SUNDAY 22 Nov — the day
| Time | You | Prompt |
|---|---|---|
| 10:35 | Team formation: you're solo. Optional one-line pitch if you want a helper: "Agent that checks tender bids for inflated expert CVs." | — |
| 10:45 | Clone the organizer repo, copy kit in, first commit "pre-event materials (declared, no code)" | STEP_00 |
| 11:00 | Smoke test with X1's URL and the firm domain | STEP_01 |
| 11:15 | Models + normaliser | STEP_02 |
| 11:50 | Checker + 17 golden tests (the core) | STEP_03 |
| 12:40 | One expert end to end → **1 PM milestone** | STEP_04 |
| 1:00 | All experts + firm + report.md | STEP_05 |
| 1:40 | Date parser (always) + CV parser (skip if no LLM key) | STEP_06 |
| 2:15 | HTML report; **push + submit at 2:30 checkpoint** | STEP_07 |
| 2:30 | Robustness; ask a mentor to break it | STEP_08 |
| 3:30 | Read an unseen tender with approval (or buffer if behind). Streamlit only if far ahead | STEP_09a (STEP_09) |
| 4:15 | README + diagram | STEP_10 |
| 5:00 | Buffer: fix what the mentor broke; full `audit --fresh` live run; try one CV you've never used | — |
| 5:30 | Record 2-minute LIVE video on an unseen CV, upload (Loom/YouTube unlisted/Drive), test links in a private window, submit form | — |
| 6:00 | **Code freeze** | — |

### How to use the prompts (this is what stops hallucination)
1. Paste **one** step file's code block. Wait until it finishes and stops.
2. Do the **"You check"** line yourself. Look at the output; don't just trust "done".
3. If it's wrong or it wandered, use `prompts/RESCUE.md`.
4. Only then paste the next step. Never paste two steps at once.
5. If you start a new Claude Code session, use the "context got long" prompt in RESCUE.md first.
6. Behind schedule? Skip in this order: STEP_09 → STEP_09a → parts of STEP_08. **Never skip STEP_03, STEP_06 (A and B) or STEP_07.**

### Submission form (from the dashboard)
Team name (same every time) · one line · theme ("1.2 The Career Check") · PUBLIC GitHub repo whose history starts
after 10:15 AM · demo video LINK (Loom / unlisted YouTube / Drive anyone-with-link, 2 min, one video) · "How does
your product work?" · diagram LINK open to anyone · "Anything written before 10:15 AM?" (declare the kit: specs,
prompts, test data, no code) · per member: name as registered, BITS email, YC email if different, BITS ID,
personal email, GitHub username. README sections: follow docs/README_TEMPLATE.md (matches the dashboard).

## Files in this kit
```
START_HERE.md            this file
CLAUDE.md                rules Claude Code follows (goes in repo root)
PROGRESS.md              Claude Code's step log (keeps it from forgetting)
docs/SPEC.md             what to build: models, rules, statuses, firm check
docs/CRUSTDATA.md        endpoints, real response shapes, costs, gotchas
docs/README_TEMPLATE.md  README skeleton matching the judges' questions
data/tender.json         real NHAI key-expert requirements (verify Saturday)
data/bid/                templates for the demo bid, CVs and claims (fill Saturday)
data/golden/             17 expert + 5 firm cases + 29 real CV date strings, checked against the spec
prompts/STEP_00..10, 09a one prompt per block; RESCUE.md for when it goes wrong
demo/DEMO_SCRIPT.md      2-minute script + Q&A answers
```
