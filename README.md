# Exam & Quiz Generator for Educators

> **DEPI – AI & Automation Capstone Project** · **Domain:** Education · **Core stack:** n8n + Google Gemini + Google Workspace APIs

**Project Team:** Ali Elgeishe · Ahmed Zidan · Omar Yasser · Zaid Maher · Amr Hagag · Mohamed Mahmoud

**Turn lecture PDFs into reviewed, auto-graded quizzes, with lecturer approval built in.**

## Demo

<!--
DEMO VIDEO (plays inline on GitHub):
1. Click the pencil icon to edit this README on github.com.
2. Drag the demo .mp4 into the editor. GitHub uploads it and inserts a link like
   https://github.com/user-attachments/assets/xxxxxxxx
3. Keep that link on its own line right here (delete these comment lines), then commit.
-->

If the video does not load, [watch it on Google Drive](https://drive.google.com/file/d/1coLSz75sf6bKNtrdaV2MhuTZJXVGSPEO/view?usp=drive_link).

| Resource | Link |
| --- | --- |
| Technical documentation | [`docs/Project_Documentation.pdf`](docs/Project_Documentation.pdf) |
| n8n workflow | [`workflow/exam-quiz-generator.json`](workflow/exam-quiz-generator.json) |

---

## Overview

The **Exam & Quiz Generator for Educators** is an end-to-end, multi-agent automation built with **n8n** and connected to a bilingual (English / Arabic) web portal called **EDU TOOLS**.

A lecturer uploads one or more lecture PDFs and sets the exam options in the portal. The workflow transcribes the PDFs with page markers, plans the questions across the material, and uses a **Writer Agent** and an independent **Reviewer Agent** to draft and check every question. Code-based validation adds a second quality layer. The results go to a central question bank and into an unpublished, auto-graded Google Form with a PDF answer key. Once the lecturer approves, the workflow opens the quiz at the scheduled start, closes it after the chosen duration, and emails a results summary.

The core idea is **AI-assisted generation + evidence-based validation + human approval**, not one-shot question generation.

## The problem

Building and running an exam by hand means writing balanced questions, preparing answer keys, checking that every answer is supported by the course material, setting up an online quiz, opening and closing it on time, and compiling the results. A single AI prompt does not fix this: it can produce ambiguous questions, weak distractors, or answers the lecture never supports.

## The solution

1. **Page-aware source processing:** PDFs are transcribed with page tags and split into one chunk per page.
2. **Writer Agent:** creates structured questions using only the source text it is given.
3. **Layer 1, deterministic validation:** schema, question-type rules, options, duplicates, and near-verbatim evidence quotes.
4. **Layer 2, blind Reviewer Agent:** solves each question without seeing the Writer's answer.
5. **Controlled rewrite loop:** rejected questions go back to the Writer with specific feedback, up to three attempts.
6. **Lecturer approval:** the Google Form stays unpublished until the lecturer approves.
7. **Automated exam lifecycle:** scheduled publish, automatic close, and results reporting.

## System overview

![n8n workflow overview](docs/images/shot-system-overview.jpg)

```mermaid
flowchart TD
    A[EDU TOOLS bilingual portal] --> B[Webhook receives lecturer data and PDF files]
    B --> C[Validate input and transcribe PDFs with Gemini]
    C --> D[Build page chunks and question plan]
    D --> E[Writer Agent creates structured questions]
    E --> F[Layer 1: deterministic code validation]
    F --> G[Layer 2: blind AI Reviewer]
    G --> H{Question passes?}
    H -- No, attempts left --> I[Return targeted feedback]
    I --> E
    H -- Yes --> J[Save to Google Sheets QuestionBank]
    H -- No, 3 attempts used --> X[Flag needs_human_review]
    X --> J
    J --> K[Create Google Form quiz and PDF answer key]
    K --> L[Keep form unpublished and email lecturer]
    L --> M{Lecturer decision}
    M -- Keep as draft --> N[Remains unpublished]
    M -- Approve --> W{Exam window still open?}
    W -- No --> V[Email lecturer, nothing published]
    W -- Yes --> O[Wait until scheduled start]
    O --> P[Publish quiz]
    P --> Q[Wait until end time and close quiz]
    Q --> R[Retrieve responses and build results summary]
    R --> S[Email results to lecturer]
```

### Five workflow stages

| Stage | What happens | Main result |
| --- | --- | --- |
| **1. Intake & transcription** | The portal posts lecturer details, exam parameters, ownership confirmation and PDFs to the n8n webhook. The workflow validates the input and Gemini transcribes each PDF with physical page markers. | Page-tagged source text |
| **2. Generation & review** | A question plan spreads questions across the source pages. Writer and Reviewer agents work in batches of 5, with code validation and at most three attempts per question. | Validated questions or flagged exceptions |
| **3. Quiz package creation** | All results (including flagged ones) are saved to Google Sheets. Google Forms builds an auto-graded quiz from the approved questions, and PDFShift renders an answer key with explanations and source references. | Unpublished Google Form + PDF answer key |
| **4. Draft delivery & approval** | The lecturer gets the editable form, student link, answer key and an approval link by email. The workflow pauses until a decision (Approve / Keep as draft). | Human-approved exam package |
| **5. Scheduling & results** | The quiz opens at the scheduled start, closes after the duration, and the lecturer receives a results email. | Timed assessment + results summary |

## How it works, step by step

| # | Step | Screenshot |
| --- | --- | --- |
| 1 | Lecturer fills the portal form (PDFs, question count, difficulty mix, start time, duration, ownership confirmation) | ![Step 1](docs/images/shot-step-1.jpg) |
| 2 | n8n execution starts when the webhook receives the submission | ![Step 2](docs/images/shot-step-2.jpg) |
| 3 | PDF transcription and question plan (difficulty × type × source pages) | ![Step 3](docs/images/shot-step-3.jpg) |
| 4 | Writer / Reviewer / Decide loop validates and refines questions | ![Step 4](docs/images/shot-step-4.jpg) |
| 5 | Question Bank saved in Google Sheets | ![Step 5](docs/images/shot-step-5.jpg) |
| 6 | Draft Google Form quiz created (unpublished, auto-graded, explanation shown as feedback) | ![Step 6](docs/images/shot-step-6.jpg) |
| 7 | Email to the lecturer with the PDF answer key and approval link | ![Step 7](docs/images/shot-step-7.jpg) |
| 8 | Lecturer approval form (Approve / Keep as draft) | ![Step 8](docs/images/shot-step-8.jpg) |
| 9 | Quiz published at the scheduled start time + reminder email | ![Step 9](docs/images/shot-step-9.jpg) |
| 10 | Results summary emailed after the exam window closes | ![Step 10](docs/images/shot-step-10.jpg) |

## Question generation options

- **Question count:** 1–50 (default 20).
- **Question types:** Multiple choice, True / False, Multiple select, Short answer.
- **Difficulty mix:** Easy / Medium / Hard percentages must total 100%. Default when none is supplied: 30 / 50 / 20.
- **Exam timing:** start date/time and duration in minutes. Closing time = start + duration, in Cairo time (`Africa/Cairo`).
- **Ownership confirmation:** required before any material is processed.
- **Scoring in the generated form:** Easy = 1 point, Medium = 2, Hard = 3. Three required identity fields (Student Name, Student Email, Academic ID) are added before the questions.

## Quality assurance and academic integrity

### Layer 1: deterministic validation

- Required fields and structured output.
- Question-type rules for options and answer indexes.
- Non-empty, unique options; no "all / none of the above".
- **Evidence quote check:** the quote is normalized and must match the cited page (or the adjacent context page) with at least 80% overlap of 4-word sequences (near-verbatim). The source page is corrected automatically if the quote sits on the other context page.
- Duplicate or highly similar questions in the same quiz.

### Layer 2: independent blind review

The Reviewer Agent solves each question without seeing the Writer's answer, then checks that:

- its answer matches the Writer's (compared in code for choice questions; short-answer questions rely on the Reviewer's verdict),
- the cited evidence supports the answer,
- the question has one clear reading,
- distractors are plausible and the question is answerable from the source,
- the claimed difficulty is reasonable (a difficulty mismatch alone does not fail a question).

### Retry and human-review policy

A rejected question returns to the Writer with targeted feedback, up to **three attempts**. If it still fails, it is flagged `needs_human_review`: it is saved in the Question Bank, listed in a separate warning section of the answer key, and **not** added to the student-facing form.

### Guardrails

- The lecturer must confirm ownership of the uploaded material, and the workflow rejects submissions without it.
- The Writer and Reviewer are instructed to use only the supplied lecture text, and neither agent has web-search or other tools.
- The Google Form stays unpublished until the lecturer approves; "Keep as draft" leaves it unpublished.
- If approval arrives after the exam window has ended, nothing is published and the lecturer is notified.
- If publishing through the Forms API fails, the lecturer can publish manually from the form editor link in the draft email.

## Data and outputs

| Sheet tab | Purpose |
| --- | --- |
| `QuestionBank` | Question text, options, correct answer, accepted short answers, explanation, topic, difficulty, type, source file/page, evidence quote, review status, attempts, review notes, lecturer name and email. |
| `Runs` | One row per execution: requested vs. accepted questions, items needing review, rewritten items, form ID and edit URL, lecturer details, status (`pending_approval`, `published`). |

Each run can produce an auto-graded Google Form, a PDF answer key with explanations and citations, one QuestionBank row per question, a run log entry, and lecturer emails (draft package, published reminder, and a results summary with submission count, average, highest and lowest scores, per-student results, and a flag for duplicate Academic IDs).

## Technology stack

| Area | Technology / service |
| --- | --- |
| Workflow automation | **n8n** (Webhook, Code, IF, Wait, Split in Batches, LangChain Agent nodes) |
| Hosting | n8n hosted on **Microsoft Azure** so approval waits and scheduled open/close run unattended |
| AI | **Google Gemini API** with structured output parsing and fallback models |
| Models | Transcription: `gemini-3.5-flash-lite` · Writer: `gemini-3.5-flash` (fallback `gemini-3.6-flash`) · Reviewer: `gemini-3.5-flash-lite` (fallback `gemini-3.7-flash`) |
| Intake | Bilingual EDU TOOLS web portal + n8n Webhook |
| Question bank & logs | Google Sheets API |
| Quiz creation & grading | Google Forms API |
| Notifications | Gmail API |
| PDF generation | PDFShift API |

## Repository structure

```
.
├── README.md
├── workflow/
│   └── exam-quiz-generator.json     # n8n workflow export (sanitized)
└── docs/
    ├── Project_Documentation.pdf    # full technical documentation
    └── images/                      # workflow and step screenshots
```

## Setup

1. In n8n, import `workflow/exam-quiz-generator.json` (**Workflows → Import from file**).
2. Create credentials for Google Gemini, Google Sheets, Gmail, Google OAuth2 (Forms API + Drive API enabled; scopes `forms.body` and `forms.responses.readonly`), and PDFShift (HTTP Basic Auth: user `api`, password = your PDFShift API key), then select them on the matching nodes.
3. Create a Google Sheet with tabs `QuestionBank` and `Runs`, then replace `YOUR_SPREADSHEET_ID` in the three Google Sheets nodes (`Save to Question Bank`, `Log Run`, `Mark Published`).
   - `QuestionBank` header row: `row_key, run_id, q_id, lecture, topic, difficulty, type, question, options, correct, accepted_answers, explanation, source_file, source_page, evidence_quote, review_status, attempts, review_notes, lecturer, lecturer_email, created_at`
   - `Runs` header row: `run_id, lecture, lecturer, lecturer_email, requested, in_form, needs_human, rewritten, form_id, form_edit_url, status, created_at`
4. Point the EDU TOOLS portal at the production webhook (`POST <your-n8n-host>/webhook/EQG`, multipart/form-data, PDFs as binary files). Expected fields: Lecturer Name, Lecturer Email, Course Name, Exam Title, Number of Questions, Difficulty Mix (e.g. `Easy 50% / Medium 30% / Hard 20%`), Question Types, Exam Start Date & Time, Exam Duration, Ownership Confirmation.
5. Start times are safest in ISO format (e.g. `2026-12-06T14:00`). Other formats are read using `DATE_ORDER` (`MDY` or `DMY`) in the `Normalize & Split PDFs` node.
6. Confirm the configured Gemini models are available to your API project, then run a full test with sample lecture material and approve the draft before using it with a live class.

> n8n exports do not carry API secrets. Never commit API keys, OAuth tokens, private webhook URLs, student records, or lecturer data to this repository.

## Known limitations

- Writer and Reviewer both use Gemini models, so their errors can be correlated; a Reviewer from another provider would reduce this.
- The approval wait has no timeout; if the lecturer never responds, the run stays waiting.
- The webhook has no authentication of its own; access control relies on the EDU TOOLS portal and keeping the webhook URL private.
- Free-tier Gemini token limits and PDFShift's 50 free credits limit lecture size and the number of answer keys.

## Success criteria

The project documentation defines this acceptance target:

- Generate a 20-question quiz from one lecture with at most 1 flawed question (≥ 95% accuracy).
- Every quiz question carries a cited source file, page and near-verbatim evidence quote.
- Run exam scheduling and results reporting automatically.

These are the stated targets, not independently measured benchmark results.

---

Developed as an AI & Automation capstone project for DEPI (Digital Egypt Pioneers Initiative).
