# AWS SAA-C03 Exam Preparation

A focused study repository for the AWS Certified Solutions Architect - Associate (SAA-C03) exam. It combines exam structure, domain-specific practice prompts, revision planning, architecture decision guides, and reference PDFs.

## Table of Contents

- [About This Repository](#about-this-repository)
- [Repository Contents](#repository-contents)
  - [Study Plans and Exam Guidance](#study-plans-and-exam-guidance)
  - [Practice Prompts](#practice-prompts)
  - [Reference PDFs](#reference-pdfs)
- [Recommended Study Workflow](#recommended-study-workflow)
- [17-Day Revision Plan](#17-day-revision-plan)
- [File Guide](#file-guide)
- [Getting Started](#getting-started)
- [Security and Maintenance](#security-and-maintenance)
- [Contributing](#contributing)

## About This Repository

This repository is designed to help candidates:

- Understand how AWS SAA-C03 domains, tasks, knowledge areas, and skills are organized.
- Learn to convert exam wording into architecture decisions.
- Review disaster recovery strategies and service trade-offs.
- Practice all four exam domains with structured prompts.
- Complete timed mock exams and diagnose recurring mistakes.
- Use condensed references during the final revision stage.

The materials are intended as study aids. Always confirm current exam requirements, service behavior, and limits with official AWS documentation.

## Repository Contents

### Study Plans and Exam Guidance

| File | Purpose |
|---|---|
| [revision-plan.md](revision-plan.md) | A 17-day schedule covering domain revision, 12 mock exams, and final synthesis. |
| [AWS-SAA-C03-Exam-meta-information.md](AWS-SAA-C03-Exam-meta-information.md) | Detailed explanation of exam structure, question construction, domains, tasks, skills, and mock-exam analysis. |
| [aws-saa-resource-comparison.md](aws-saa-resource-comparison.md) | Comparison of the repository's main study resources and guidance on when to use each one. |
| [AWS_Disaster_Recovery_SAA.md](AWS_Disaster_Recovery_SAA.md) | Research on RTO, RPO, HA versus DR, recovery strategies, and AWS service choices. |

### Practice Prompts

| File | Exam Coverage |
|---|---|
| [domain1-mcq-practice-prompt.md](domain1-mcq-practice-prompt.md) | Domain 1: Secure AWS architectures. |
| [domain2-mcq-practice-prompt.md](domain2-mcq-practice-prompt.md) | Domain 2: Resilient AWS architectures. |
| [domain3-mcq-practice-prompt.md](domain3-mcq-practice-prompt.md) | Domain 3: High-performing AWS architectures. |
| [domain4-mcq-practice-prompt.md](domain4-mcq-practice-prompt.md) | Domain 4: Cost-optimized AWS architectures. |
| [general-practice-coaching-template.md](general-practice-coaching-template.md) | Mixed-domain coaching and general practice sessions. |

### Reference PDFs

| File | Purpose |
|---|---|
| [AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf](AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf) | Official exam guide reference. |
| [AWS-Certified-Solutions-Architect-Associate_Sample-Questions.pdf](AWS-Certified-Solutions-Architect-Associate_Sample-Questions.pdf) | Official-style sample questions for practice. |
| [AWS Certified Solutions Architect Slides v45.pdf](AWS%20Certified%20Solutions%20Architect%20Slides%20v45.pdf) | AWS course slides for targeted topic review. |
| [AWS_SAA_Cross_Domain_Decision_Atlas.pdf](AWS_SAA_Cross_Domain_Decision_Atlas.pdf) | Condensed cross-domain decision framework for final review. |
| [AWS_SAA_48hr_Ultra_Compressed_Atlas.pdf](AWS_SAA_48hr_Ultra_Compressed_Atlas.pdf) | Ultra-condensed study reference for last-stage revision. |
| [AWS-meta.pdf](AWS-meta.pdf) | PDF format of the exam meta-information. |
| [AWS-SAA-C03-Exam-meta-information.pdf](AWS-SAA-C03-Exam-meta-information.pdf) | PDF reference for exam structure and question reasoning. |
| [disaster-recovery-workloads-on-aws.pdf](disaster-recovery-workloads-on-aws.pdf) | AWS disaster recovery reference. |
| [AWS mindmap.jpg](AWS%20mindmap.jpg) | Visual AWS architecture and service review map. |

## Recommended Study Workflow

1. Start with [AWS-SAA-C03-Exam-meta-information.md](AWS-SAA-C03-Exam-meta-information.md) to understand the exam's domain-task-skill model.
2. Review the four domains with the corresponding practice prompts.
3. Use [AWS_Disaster_Recovery_SAA.md](AWS_Disaster_Recovery_SAA.md) for RTO, RPO, availability, and recovery strategy decisions.
4. Follow [revision-plan.md](revision-plan.md) during the intensive revision period.
5. Use the mock-exam prompts to practice timed questions, inspect incorrect answers, and log recurring mistakes.
6. Review [AWS_SAA_Cross_Domain_Decision_Atlas.pdf](AWS_SAA_Cross_Domain_Decision_Atlas.pdf) near the exam as a rapid decision aid.

## 17-Day Revision Plan

The included revision plan uses a 4-hour daily cap and is organized into five phases:

- Days 1-4: Domain-by-domain revision.
- Days 5-10: Neal Davis-style mock exam practice and diagnostics.
- Days 11-16: Tutorials Dojo-style mock exam practice and exam-pacing calibration.
- Day 17: Final synthesis or one catch-up mock.

Before each mock:

- Work under timed conditions.
- Use a strict first-pass limit.
- Flag uncertain answers.
- Avoid reviewing correct answers until the autopsy stage.

After each mock:

- Review incorrect and flagged questions only.
- Tag the mistake as a hard constraint violation, suboptimal option, wrong failure scope, over-engineered solution, or knowledge gap.
- Log one exam reflex from each recurring pattern.

## File Guide

- Use Markdown (`.md`) files for searchable study notes and AI-assisted practice.
- Use PDF files for official references, slides, and condensed visual revision.
- Keep the `keys.txt` file out of Git history and never place credentials or API keys in repository files.
- Treat the mind map and compressed atlases as supplements, not substitutes for the full exam guide or official AWS documentation.

## Getting Started

No build step or software installation is required.

1. Clone or download the repository.
2. Open [revision-plan.md](revision-plan.md) and set the dates or mock sequence for your exam.
3. Read [AWS-SAA-C03-Exam-meta-information.md](AWS-SAA-C03-Exam-meta-information.md) for a domain overview.
4. Choose a domain prompt and begin active practice.
5. Maintain an error log outside the repository or in a private, untracked file.

Example next actions:

- Reviewing the four domains: start with [domain1-mcq-practice-prompt.md](domain1-mcq-practice-prompt.md).
- Reviewing disaster recovery: open [AWS_Disaster_Recovery_SAA.md](AWS_Disaster_Recovery_SAA.md).
- Finalizing a study schedule: open [revision-plan.md](revision-plan.md).
- Practicing mixed scenarios: open [general-practice-coaching-template.md](general-practice-coaching-template.md).

## Security and Maintenance

Do not commit credentials, API keys, private exam answers, or other sensitive material. If a secret has already been committed, rotate it immediately and remove it from the repository history.

Keep third-party PDFs and downloaded resources aligned with the current SAA-C03 exam guide. Remove or replace outdated material when AWS updates its services or exam objectives.

## Contributing

Updates should improve:

- Accuracy and alignment with current SAA-C03 objectives.
- Exam-signal clarity and decision-oriented explanations.
- Domain coverage and mock-exam diagnostics.
- Readability without changing the meaning of the source material.
