# Exam & Quiz Generator for Educators

> **DEPI - AI & Automation Capstone Project**  
> **Domain:** Education &nbsp;
> **Core platform:** n8n + Google Gemini + Google Workspace APIs

**Turn lecture PDFs into reviewed, ready-to-schedule quizzes - with lecturer approval built in.**

[![Watch the project demo](https://img.shields.io/badge/▶%20Watch-Project%20Demo-0EA5A4?style=for-the-badge)](https://drive.google.com/file/d/1coLSz75sf6bKNtrdaV2MhuTZJXVGSPEO/view?usp=drive_link)

| Resource            | Link                                                                                                           |
| ------------------- | -------------------------------------------------------------------------------------------------------------- |
| Video demo          | [Watch on Google Drive](https://drive.google.com/file/d/1coLSz75sf6bKNtrdaV2MhuTZJXVGSPEO/view?usp=drive_link) |
| Workflow repository | [GitHub repository](https://github.com/3mrZain7agag/depi-ai-automation-n8n-graduation-project)                 |

---

## Overview

The **Exam & Quiz Generator for Educators** is an end-to-end, multi-agent automation system built with **n8n** and connected to a custom bilingual (**English / Arabic**) web portal called **EDU TOOLS**.

A lecturer uploads one or more lecture PDFs and configures the exam from the portal. The system transcribes the documents with page markers, plans questions across the source material, and uses two specialized AI agents to draft and independently review each question. Deterministic validation adds a second layer of quality control. Approved questions are stored in a central question bank and assembled into an unpublished, auto-graded Google Forms quiz with a PDF answer key. After the lecturer approves the draft, the workflow publishes the quiz at the scheduled start time, closes it after the configured duration, and emails a results summary.

The central design principle is **AI-assisted generation with evidence-based validation and human approval** - not one-shot question generation.

## The problem

Creating and administering a university assessment manually can require lecturers to:

- Write balanced questions across a set of lecture materials.
- Prepare answer keys and explanations.
- Check that every answer is actually supported by the course material.
- Build and configure an online quiz.
- Open and close the assessment at the correct time.
- Collect submissions and compile the results.

A single AI prompt can also produce ambiguous questions, weak distractors, or answers that are not supported by the uploaded lecture.

## The solution

The workflow combines:

1. **Page-aware source processing** - uploaded PDFs are transcribed with page tags, then divided into question-generation chunks.
2. **A Writer Agent** - creates structured questions using only the provided source text.
3. **Deterministic validation** - checks schemas, question rules, options, duplicates, and exact source evidence.
4. **A blind Reviewer Agent** - independently solves each question without seeing the Writer's answer.
5. **A controlled rewrite loop** - rejected questions return to the Writer with specific feedback for up to three attempts.
6. **Lecturer approval** - the Google Form remains unpublished until the lecturer explicitly approves it.
7. **Automated exam lifecycle** - scheduled publication, automatic closing, and results reporting.

## End-to-end workflow

```mermaid
flowchart TD
    A[EDU TOOLS bilingual portal] --> B[Webhook receives lecturer data and PDF files]
    B --> C[Normalize PDFs and transcribe with Gemini]
    C --> D[Build page-aware chunks and question plan]
    D --> E[Writer Agent creates structured questions]
    E --> F[Layer 1: deterministic code validation]
    F --> G[Layer 2: blind AI Reviewer]
    G --> H{Question passes?}
    H -- No --> I[Return targeted feedback]
    I --> E
    H -- Yes --> J[Save to Google Sheets QuestionBank]
    J --> K[Create Google Forms quiz and PDF answer key]
    K --> L[Keep quiz unpublished and email lecturer]
    L --> M{Lecturer approves?}
    M -- No --> N[Remain unpublished]
    M -- Yes --> O[Wait until scheduled start]
    O --> P[Publish quiz]
    P --> Q[Wait until end time and close quiz]
    Q --> R[Retrieve responses and build results summary]
    R --> S[Email results to lecturer]
```

### Five workflow stages

| Stage                            | What happens                                                                                                                                                               | Main result                               |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| **1. Intake & transcription**    | The portal submits lecturer details, exam parameters, ownership confirmation, and PDF uploads to the n8n webhook. Gemini transcribes each PDF with physical page markers.  | Page-tagged source text                   |
| **2. Generation & review**       | The question plan distributes work across the source pages. Writer and Reviewer agents process questions in batches, with code validation and a maximum of three attempts. | Validated questions or flagged exceptions |
| **3. Quiz package creation**     | Approved questions are saved to Google Sheets. Google Forms creates an auto-graded quiz, while PDFShift renders an answer key with explanations and source references.     | Unpublished Google Form + PDF answer key  |
| **4. Draft delivery & approval** | The lecturer receives the editable form and answer key by email. The workflow pauses until an explicit approval decision is received.                                      | Human-approved exam package               |
| **5. Scheduling & results**      | The quiz opens at the scheduled start, closes after the selected duration, and the lecturer receives a compiled results email.                                             | Timed assessment + results summary        |

## Question generation options

The intake configuration supports:

- **Question count:** 1-50 questions.
- **Question types:** Multiple choice, True / False, Multiple select, and Short answer.
- **Difficulty:** Easy, Medium, and Hard. The selected percentages must total 100%.
- **Exam timing:** Start date/time and duration in minutes. The workflow calculates the closing time from the start time plus the duration, using Cairo time.
- **Lecturer ownership confirmation:** Required before the uploaded material is processed.

The exported workflow defaults to a 30% Easy / 50% Medium / 20% Hard mix when no mix is supplied. The default number of questions is 20. For generated Google Forms, the workflow assigns 1 point to Easy, 2 to Medium, and 3 to Hard questions.

## Quality assurance and academic integrity

### Layer 1 - deterministic validation

The code validation stage checks, among other rules:

- Required question fields and structured output.
- Question-type-specific option and answer-index rules.
- Non-empty, unique options and prohibited "all / none of the above" options.
- Evidence quotes that appear in the provided source pages.
- Duplicate or highly similar questions in the same quiz.

### Layer 2 - independent blind review

The Reviewer Agent solves each question independently, without seeing the Writer's selected answer. It then checks whether:

- Its independently selected answer matches the Writer's answer.
- The cited evidence supports the answer.
- The question has one clear interpretation.
- Distractors are plausible and the question is answerable from the source.
- The difficulty label is reasonable.

### Retry and human-review policy

A rejected question is returned to the Writer with targeted feedback. The workflow allows up to **three attempts**. If a question still fails, it is flagged as `needs_human_review` and excluded from the student-facing form rather than being silently accepted.

### Built-in guardrails

- The lecturer must confirm ownership rights for the uploaded lecture material.
- The Writer and Reviewer are instructed to use only supplied lecture text; no web-search tools are provided to them.
- The generated Google Form is kept unpublished until lecturer approval.
- If automated publishing through the Forms API fails, the lecturer can publish manually from the form editor link.

## Data and generated outputs

The workflow maintains two Google Sheets tabs:

| Sheet tab      | Purpose                                                                                                                                                                                        |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `QuestionBank` | Stores question text, options, correct answer, accepted short answers, explanation, topic, difficulty, type, source file/page, evidence quote, review status, attempts, and lecturer metadata. |
| `Runs`         | Tracks each execution, requested and accepted question counts, items needing human review, rewritten items, form details, lecturer information, and run status.                                |

Each completed run can produce:

- An editable Google Forms quiz with automatic grading.
- A PDF answer key with explanations and source citations.
- A structured QuestionBank record for each generated item.
- A run log for operational traceability.
- A lecturer email containing the published status and, after closure, a student results summary with submission count, average, highest and lowest scores, and student-level results.

## Technology stack

| Area                      | Technology / service                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------- |
| Workflow automation       | **n8n** (Webhook, Code, IF, Wait, Split in Batches, LangChain Agent nodes)            |
| AI processing             | **Google Gemini API** with structured output parsing and model fallback configuration |
| Agent architecture        | Writer Agent + independent Reviewer Agent                                             |
| Source intake             | Bilingual EDU TOOLS web portal + n8n Webhook                                          |
| Question bank and logs    | Google Sheets API                                                                     |
| Quiz creation and grading | Google Forms API                                                                      |
| Notifications and reports | Gmail API                                                                             |
| PDF generation            | PDFShift API                                                                          |

> The specific frontend framework and hosting platform for EDU TOOLS are not specified in the supplied project documentation, so they are intentionally not listed here.

## Setup overview

Use the n8n workflow JSON supplied with the project files to configure your own environment:

1. Import the supplied workflow JSON into your n8n instance.
2. Create credentials for Google Gemini, Google Sheets, Gmail, Google Forms OAuth2, and PDFShift.
3. Enable the required Google APIs and scopes for Forms content and response retrieval, Sheets access, and Gmail delivery.
4. Create a Google spreadsheet with tabs named `QuestionBank` and `Runs`, using the columns expected by the workflow.
5. Connect the EDU TOOLS portal to the workflow's production webhook and ensure the form fields and PDF binary uploads match the parser's expected inputs.
6. Confirm the configured Gemini models are available to your API project, then test a complete run with sample lecture material.
7. Verify the draft form and answer key, approve the run, and test the scheduled publish / close lifecycle before using it with a live class.

**Important:** n8n credential references in an exported workflow do not carry usable API secrets. Recreate and select your own credentials after importing. Never commit API keys, OAuth tokens, private webhook URLs, student records, or lecturer data to GitHub.

## Project success criteria

The supplied project documentation defines the following acceptance target:

- Generate a 20-question quiz from one lecture.
- Achieve at least **95% question accuracy**.
- Maintain **100% verbatim source-page traceability**.
- Complete the exam scheduling and results-reporting lifecycle automatically.

These are the project's stated success criteria, not independently measured benchmark results in this README.

## Project resources

- **GitHub:** [depi-ai-automation-n8n-graduation-project](https://github.com/3mrZain7agag/depi-ai-automation-n8n-graduation-project)
- **Demo video:** [Watch the walkthrough on Google Drive](https://drive.google.com/file/d/1coLSz75sf6bKNtrdaV2MhuTZJXVGSPEO/view?usp=drive_link)

---

**Developed as an AI & Automation capstone project for the DEPI.**
