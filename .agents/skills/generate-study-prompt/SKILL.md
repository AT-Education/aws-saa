---
name: generate-study-prompt
description: >-
  Generates a copy-pasteable deep-dive coaching prompt for ChatGPT (or another AI tutor)
  from a specific AWS SAA-C03 mock question and set file (e.g., `neal-davis-set/set-1.md`, `Q3`).
  Use when the user asks for a study prompt, deep-dive prompt, or ChatGPT coaching prompt
  for a missed or confusing mock question.
---

# Generate Deep-Dive Study Prompt

Create a focused, copy-pasteable coaching prompt for ChatGPT tailored to one AWS SAA-C03 question from the user's mock set files so they can learn the underlying concept interactively from first principles.

## Steps

1. **Locate and Read the Question**
   - Resolve the set file from the user's input (e.g., `neal-davis-set/set-1.md` or another mock set file in the workspace) and locate the requested question (e.g., `Q3`).
   - If either the set file or question identifier is missing or ambiguous, ask briefly before proceeding.
   - Read the exact question stem, all answer options, the user's selected answer (`[x]` / `*Your answer is incorrect*`), and the correct answer marker directly from the file.
   - Do not guess missing markers—if the file does not clearly mark the correct answer or the user's choice, note that and ask the user to confirm.
   - Check the current conversation for any note from the user about what confused or stumped them on that question (e.g., a trigger phrase they misread or a term they didn't understand).

2. **Extract Only Relevant Concepts**
   - Identify the 2–4 decisive constraint phrases from the question stem.
   - List the exact AWS services/features mentioned in the stem and options.
   - Do **not** introduce unrelated AWS services, edge cases, or syllabus topics outside those options.

3. **Tailor the Visual / First-Principles Framing**
   Choose the step-1 diagram framing that fits the question domain:
   - **Networking / Edge / Routing:** End-to-end packet/request flow in ASCII/text (correct option vs. user's option).
   - **Identity / Governance / Multi-Account:** Account/OU/VPC boundary & control ownership diagram in ASCII/text.
   - **Databases / Replication / DR:** Read/write & failover data path in ASCII/text.
   - **Storage / Lifecycle / Analytics:** Data movement, access frequency, or retrieval timeline in ASCII/text.
   - **Cost Optimization:** Cost driver breakdown comparing where charges accrue across options.

4. **Draft the Copy-Pasteable Prompt**
   Output the prompt inside a single fenced ```` ```text ```` code block using this structure:
   - **Opening instruction:** State the user is preparing for AWS SAA-C03, missed the question, wants detailed first-principles coaching step by step, and explicitly instruct the tutor **not** to add unrelated AWS topics.
   - **Question:** Verbatim stem from the set file.
   - **Options:** Numbered list of all options verbatim, tagged `[CORRECT]` and `[MY ANSWER]` as applicable.
   - **Where I got stumped:** Include 1 line **only** if the user shared a specific confusion/phrase in the conversation or request.
   - **Numbered teaching plan:**
     1. **Mental model / flow diagram:** Domain-appropriate ASCII/text comparison of the correct option vs. the user's option.
     2. **Core mechanism behind the key signal:** Plain-English explanation of the decisive constraint phrase and why the correct service/feature satisfies it.
     3. **Why each wrong option fails this exact constraint:** One tight bullet per distractor (calling out the user's distractor and exact misconception explicitly).
     4. **Side-by-side comparison table:** Strictly compare all options across the 3–4 decisive constraints from the stem.
     5. **Short interactive quiz:** Ask 3 quick scenario questions (**one at a time, wait for the user's answer**) forcing a choice strictly between the services/options in this question.
     6. **Exam takeaway:** One 2-sentence mental model to memorize.

5. **Verify Before Responding**
   - Confirm the stem, options, `[CORRECT]`, and `[MY ANSWER]` labels match the set file verbatim.
   - Confirm every teaching point and quiz constraint maps directly back to the question—zero filler or unrelated AWS topics.
   - Keep text outside the ```` ```text ```` block minimal (1 short intro line; do not repeat the prompt's contents outside the block).
