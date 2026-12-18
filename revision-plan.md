# AWS SAA-C03 — 17-Day Revision & 12-Mock Battle Plan

**Start Date:** December 16, 2026  
**Target Window:** 17 Days (Dec 16, 2026 – Jan 1, 2027)  
**Daily Time Cap:** Max **4 hours/day** (68 hours total)  
**Mock Test Stack:**
1. **Neal Davis** (Udemy) — Mocks #1–6 *(Gap-finder & technical depth ramp; swap to Stephane Maarek if you prefer a smoother baseline)*
2. **Tutorials Dojo** (Udemy) — Mocks #7–12 *(Primary exam simulator, saved for the final stretch)*

---

## 1. Time-Budget Logic

- **1 full SAA-C03 mock** (65 questions, 130-min exam clock) + **thorough autopsy** takes **3.5–4 hours**.
- **12 full mocks = 12 days (48 hours)**.
- Remaining **5 days (20 hours)** = **4 days** of domain-by-domain revision + **1 day** for final synthesis / buffer.

---

## 2. Daily 4-Hour Operating Templates

### A. Revision Day Template (Days 1–4)
| Block | Duration | Activity |
|---|---|---|
| **1. Decision & Signal Review** | 90 min | Read that domain's section in `AWS-SAA-C03-Exam-meta-information.md` (*Task → Decision → Service* and *Exam Signal → Auto-Response* tables). |
| **2. Targeted Gap-Patching** | 75 min | Jump into `AWS Certified Solutions Architect Slides v45.pdf` **only** for services, limits, or edge cases you feel shaky on (do not read linearly). |
| **3. Active Constraint Drills** | 45 min | Run scenario drills using `domain1-mcq-practice-prompt.md` (Day 1), `domain2-mcq-practice-prompt.md` (Day 2), `domain3-mcq-practice-prompt.md` (Day 3), and `domain4-mcq-practice-prompt.md` + `general-practice-coaching-template.md` (Day 4). |
| **4. Mental Model Lock-In** | 30 min | Re-read that domain's One-Page Mental Model and Common Traps in `AWS-SAA-C03-Exam-meta-information.md`. |

### B. Mock Day Template (Days 5–16)
> Udemy Tutorials Dojo runs in Timed Mode only—keep strict boundaries on review so you stay within 4 hours.

| Block | Duration | Activity |
|---|---|---|
| **1. Timed Mock Exam** | 110–125 min | Run 65 questions under strict exam conditions. **2-Pass Rule:** never spend > 2 minutes on Pass 1; pick your best instinct, flag, and move on. Target finishing in ~115 mins. |
| **2. Triage Autopsy** | 90 min | Filter Udemy results directly to **Incorrect** and **Flagged/Guessed** questions only. Skip confident-correct questions. Tag every miss using the 5 diagnostic tags below. |
| **3. Micro-Patch & Log** | 25 min | Append 1-line reflex rows to `exam-reflex-playbook.md` (**bold** any repeat miss) and patch the top 1–2 recurring knowledge gaps in slides/docs. |

### Diagnostic Mistake Tags (For Error Log)
Format each Error Log line as: `Domain | Layer | Tag | 1-Line Exam Reflex`
- **`Hard Constraint Violation`** — Missed a constraint like *least operational overhead*, *RTO < 5 min*, or *no internet access*.
- **`Feasible but Suboptimal`** — Option works technically, but loses on cost, ops overhead, or performance.
- **`Wrong Failure Scope`** — Confused AZ vs. Region vs. Account, or scaling vs. disaster recovery.
- **`Over-Engineered`** — Picked complex custom infrastructure over a managed AWS native option.
- **`Knowledge Gap`** — Did not know the service behavior, tier, or limit.

---

## 3. Day-by-Day 17-Day Schedule

### Phase 1: High-Yield Domain Revision (Days 1–4 | 16 Hours)
- [ ] **Day 1 (Dec 16) — Domain 1: Design Secure Architectures (30% Exam Weight)**
  - `AWS-SAA-C03-Exam-meta-information.md` (Domain 1: IAM, SCPs, KMS, VPC endpoints, SG/NACL, Cognito, Secrets Manager)
  - Slides gap-check + 45-min drill via `domain1-mcq-practice-prompt.md`
- [ ] **Day 2 (Dec 17) — Domain 2: Design Resilient Architectures**
  - `AWS-SAA-C03-Exam-meta-information.md` (Domain 2) + `AWS_Disaster_Recovery_SAA.md`
  - Focus: Multi-AZ vs. Read Replicas, SQS/SNS/EventBridge decoupling, Backup / Pilot Light / Warm Standby / Multi-Site DR
  - 45-min drill via `domain2-mcq-practice-prompt.md`
- [ ] **Day 3 (Dec 18) — Domain 3: Design High-Performing Architectures**
  - `AWS-SAA-C03-Exam-meta-information.md` (Domain 3)
  - Focus: EBS/EFS/FSx tiers, S3 Transfer Acceleration/Multipart, CloudFront/Global Accelerator, ElastiCache/DAX, Kinesis/Glue/Athena
  - 45-min drill via `domain3-mcq-practice-prompt.md`
- [ ] **Day 4 (Dec 19) — Domain 4: Cost Optimization + Cross-Domain Synthesis**
  - `AWS-SAA-C03-Exam-meta-information.md` (Domain 4 + Cross-Domain Decision Atlas)
  - `AWS-Certified-Solutions-Architect-Associate_Sample-Questions.pdf`
  - 45-min drill via `domain4-mcq-practice-prompt.md` + mixed synthesis via `general-practice-coaching-template.md`

---

### Phase 2: Block A — Neal Davis Mocks #1–6 (Days 5–10 | 24 Hours)
*Goal: Surface technical blind spots, build 65-question pacing, and populate your Error Log. Do not panic if early scores sit around 60–70%.*

- [ ] **Day 5 (Dec 20) — Mock #1 (Neal Davis #1)** + Autopsy + Error Log Setup | Score: `___%`
- [ ] **Day 6 (Dec 21) — Mock #2 (Neal Davis #2)** + Autopsy + Micro-Patch | Score: `___%`
- [ ] **Day 7 (Dec 22) — Mock #3 (Neal Davis #3)** + Autopsy + **Milestone 1:** spend 30 mins aggregating top 5 mistake patterns from Mocks #1–3 | Score: `___%`
- [ ] **Day 8 (Dec 23) — Mock #4 (Neal Davis #4)** *(5-min `exam-reflex-playbook.md` cover-test before start)* + Autopsy | Score: `___%`
- [ ] **Day 9 (Dec 24) — Mock #5 (Neal Davis #5)** *(5-min `exam-reflex-playbook.md` cover-test before start)* + Autopsy | Score: `___%`
- [ ] **Day 10 (Dec 25) — Mock #6 (Neal Davis #6)** + Autopsy + **Milestone 2:** audit domain-by-domain % across Mocks #1–6 to identify lowest-scoring domain/layer | Score: `___%`

---

### Phase 3: Block B — Tutorials Dojo Mocks #7–12 (Days 11–16 | 24 Hours)
*Goal: Calibrate to authentic AWS phrasing and distractor logic. Target **72%+** on TD #1–2 and **78–85%+** by TD #5–6.*

- [ ] **Day 11 (Dec 26) — Mock #7 (Tutorials Dojo #1)** + Autopsy + 20-min drill on weakest domain | Score: `___%`
- [ ] **Day 12 (Dec 27) — Mock #8 (Tutorials Dojo #2)** + Autopsy + 20-min drill on weakest domain | Score: `___%`
- [ ] **Day 13 (Dec 28) — Mock #9 (Tutorials Dojo #3)** + Autopsy + **Milestone 3:** 40-min deep fix on your #1 recurring service trap | Score: `___%`
- [ ] **Day 14 (Dec 29) — Mock #10 (Tutorials Dojo #4)** *(Strict exam simulation: no phone, no pauses, ≤ 120 mins)* + Autopsy | Score: `___%`
- [ ] **Day 15 (Dec 30) — Mock #11 (Tutorials Dojo #5)** *(Strict exam simulation)* + Autopsy | Score: `___%`
- [ ] **Day 16 (Dec 31) — Mock #12 (Tutorials Dojo #6)** *(Strict exam simulation)* + Autopsy | Score: `___%`

---

### Phase 4: Final Synthesis / Buffer (Day 17 | 4 Hours)
- [ ] **Day 17 (Jan 1) — Choose Based on Mocks #10–12 Average:**
  - **Path A (Avg ≥ 78% — Recommended):** Skip a 13th full mock to avoid mental fatigue.
    - 90 min: Sweep your complete Error Log from Mocks #1–12.
    - 90 min: Read `AWS_SAA_Cross_Domain_Decision_Atlas.pdf` and `AWS_SAA_48hr_Ultra_Compressed_Atlas.pdf`.
    - 60 min: Light drill on your last 2–3 shaky topics, then stop early.
  - **Path B (Avg < 78%, missed a day, or fewer than 12 mocks completed):**
    - 115 min: Take **Mock #13** (or catch-up Mock #12).
    - 85 min: Wrong-only rapid autopsy.
    - 40 min: `AWS_SAA_48hr_Ultra_Compressed_Atlas.pdf`.
