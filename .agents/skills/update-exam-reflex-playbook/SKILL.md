---
name: update-exam-reflex-playbook
description: >-
  Updates exam-reflex-playbook.md with newly uncovered knowledge gaps, constraint traps,
  and repeat misses after completing an AWS SAA-C03 domain MCQ practice session
  (domain1-4 prompts) or mock exam review. Use when the user finishes a domain drill,
  says they completed MCQ practice, or asks to log/sync practice gaps into the playbook.
---

# Update Exam Reflex Playbook on Practice Gaps

Use this procedure whenever the user completes an AWS SAA-C03 domain MCQ practice session (e.g., via `domain1-mcq-practice-prompt.md`–`domain4-mcq-practice-prompt.md` or `general-practice-coaching-template.md`) or reviews a mock exam and needs `exam-reflex-playbook.md` updated with their gaps.

## Steps

1. **Collect Gaps from the Practice Session**
   - Review the current conversation for every question where the user:
     - Answered incorrectly on the first attempt (including misses rescued after a Socratic nudge),
     - Triggered `$TELLME`,
     - Missed the 1-digit Trade-Off Lock-In (`1`/`2`/`3`), or
     - Expressed hesitation between two plausible options.
   - If the drill or mock happened outside the current conversation, ask the user to paste their missed/flagged items or `Domain | Layer | Tag | 1-Line Exam Reflex` lines.

2. **Inspect the Current Playbook**
   - Read `/home/myfriendarnab/Desktop/aws-saa/exam-reflex-playbook.md` before making edits so you know what signals already exist across Layers 1–5 and `Mock Error Additions`.

3. **Classify, Deduplicate, and Format Each Gap**
   - Map each gap to the appropriate section in `exam-reflex-playbook.md`:
     - **Layer 1:** Identity, Governance & Data Security (`Domain 1`)
     - **Layer 2:** Networking, Edge & Encryption in Transit (`Domains 1, 3, 4`)
     - **Layer 3:** Compute, Decoupling & Resilience / DR (`Domains 2, 3`)
     - **Layer 4:** Storage, Databases & Analytics (`Domains 3, 4`)
     - **Layer 5:** Cost Optimization Traps (`Domain 4`)
   - **If a matching `Exam Signal` already exists:**
     - **Bold** the `Exam Signal` text and `Immediate Choice` in that row to flag it as a repeat miss.
     - Refine the `Trap That Usually Fools You` cell if a new distractor angle tripped the user.
   - **If it is a new gap from domain MCQ practice:**
     - Append a new 3-column row to the matching Layer table:
       `| *"Short exam trigger phrase"* | **Specific AWS Service / Feature** | Why runner-up fails / missed constraint |`
   - **If it came from a numbered mock test (e.g., `ND #1`, `TD #3`):**
     - Append a row to `Mock Error Additions` with the `Mock #` identifier, and bold any matching Layer 1–5 row if it is a repeat miss.
   - **Row quality rules:**
     - Keep `Exam Signal` concise (2–8 words matching real SAA-C03 phrasing).
     - Keep `Immediate Choice` actionable (service + exact feature/mode, not generic labels).
     - Keep `Trap That Usually Fools You` to one crisp line stating the distractor flaw (`Hard Constraint Violation`, `Feasible but Suboptimal`, `Wrong Failure Scope`, or `Over-Engineered`).

4. **Apply Edits & Sync Progress**
   - Use `edit_file` on `/home/myfriendarnab/Desktop/aws-saa/exam-reflex-playbook.md` without altering unrelated rows.
   - If the user indicates a full scheduled day's drill or mock from `/home/myfriendarnab/Desktop/aws-saa/revision-plan.md` is complete, offer or check off that item in `revision-plan.md` (and fill in the score if provided).

5. **Validate & Report**
   - Re-read the modified table sections in `exam-reflex-playbook.md` to confirm clean markdown table formatting and zero duplicate rows.
   - Summarize for the user:
     - New rows added (by Layer),
     - Existing rows **bolded** as repeat misses, and
     - Top 1–2 recurring patterns to prioritize during their next 5-minute pre-mock cover-test.
