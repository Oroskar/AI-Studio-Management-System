<p align="center"><img src="assets/hero.svg" alt="Studio Operations AI — a private local AI and business systems engineering case study" width="100%"></p>

<p align="center"><strong>Applied AI Engineering · Generative AI · Data Engineering &amp; Analysis · Automation</strong><br>Private implementation. Public engineering evidence. Fictional demonstration data.</p>

<p align="center"><a href="#see-the-application">Product tour</a> · <a href="#the-engineering">Architecture</a> · <a href="#evaluation-without-inflated-accuracy-claims">Evaluation</a> · <a href="docs/TECHNICAL_CASE_STUDY.md">Technical case study</a></p>

# From a Hebrew request to a trustworthy business action

A local-first studio management system that turns day-to-day requests into grounded answers, real application navigation and reviewable actions. It connects scheduling, attendance, memberships, payments, external-provider reconciliation, documents and operational follow-up in one Hebrew RTL workspace.

The engineering challenge was to make AI useful around **money, ambiguous identities and imperfect source material** while keeping the owner in control. The model does not get a database shell or permission to execute arbitrary actions.

> **Showcase only.** This repository contains documentation, anonymized screenshots, diagrams and aggregate evaluation evidence. The full implementation is maintained privately; a technical walkthrough is available upon request. Application source, proprietary rules, datasets, installers, databases and a working application are not distributed here. The studio identity is anonymized.

## At a glance

| Evidence | Observed result | What it establishes |
|---|---:|---|
| Backend tests | **130 passed** | Business invariants, access controls, workflows and recovery checks |
| Browser scenarios | **29 passed** | Connected UI workflows; includes responsive screen checks |
| Known guarded-routing regression | **212 / 212** | Previously developed or inspected synthetic request scenarios |
| Original first held-out run | **59 / 61 · 96.7%** | First separate wording set, before its failures were fixed |
| Upgrade first held-out run | **22 / 24 · 91.7%** | A second first-run set; later tuning is reported separately |
| Raw local model benchmark | **10 / 12** | Small structured-call benchmark, distinct from guarded routing |
| Recurring software/service cost | **$0 on existing hardware** | No paid API, subscription, hosting or cloud inference |

Evidence snapshot: **16 December 2026**. These are implementation-authored checks, not independent certification. No claim of measured revenue growth, time saved or universal Hebrew accuracy is made. [Methodology and denominators →](docs/EVALUATION.md)

## The business problem

A small owner-operated studio needs reliable answers to practical questions: who is attending, which memberships need attention, which receipts are actually recorded, what an external provider paid, and what needs follow-up. Paper notes, separate spreadsheets, voice memos and manual reconciliation make those questions harder to answer consistently.

The product brings that work together while respecting three constraints: **Hebrew-first usability, local processing of sensitive information, and zero recurring service fees**. It supports operational decisions; it is not a certified accounting, medical or legal system.

## See the application

The following are **actual browser captures of the working application**, not product mockups. They were taken from a separate anonymized copy using a fresh fictional seed. Participants use generic demo labels; no customer contact details, check photographs or business documents are included. The application remains Hebrew/RTL; the explanations below are in English.

### A short real UI tour

![Actual application tour with fictional data](assets/demo.gif)

*Silent screen recording converted to GIF. The tour shows real dashboard, scheduling, instructor, finance and reporting screens. It demonstrates navigation; it is not an accuracy benchmark.*

### Daily operations, brought into focus

![Daily dashboard — fictional studio metrics and follow-ups](assets/screenshots/dashboard.png)

The dashboard connects recorded activity, upcoming sessions, follow-up tasks and financial attention points. Configurable layouts keep frequently used workflows accessible.

<table><tr><td width="50%"><img src="assets/screenshots/calendar.png" alt="Weekly calendar with fictional classes"><br><strong>Scheduling and attendance</strong><br>Class context, capacity and attendance feed the same business records.</td><td width="50%"><img src="assets/screenshots/instructor.png" alt="Instructor roster with generic demo participants"><br><strong>Instructor workflow</strong><br>Autosave, corrections and dedicated undo remain connected to auditable records.</td></tr><tr><td><img src="assets/screenshots/finance.png" alt="Financial workspace containing only fictional values"><br><strong>Recorded money versus expectations</strong><br>Receipts, allocation, corrections and reconciliation have explicit semantics.</td><td><img src="assets/screenshots/insights.png" alt="Business reports computed from fictional records"><br><strong>Grounded analysis</strong><br>Trends, occupancy and scenarios show their assumptions and data limits.</td></tr></table>

### An assistant inside the workflow

![Hebrew assistant opening an actual calendar view](assets/screenshots/assistant.png)

A Hebrew request opens the actual requested view. Read/navigation responses stay distinct from mutations, which require validated proposals and the appropriate owner confirmation.

<details><summary><strong>Responsive workspace — mobile browser emulation</strong></summary><p align="center"><img src="assets/screenshots/mobile.png" alt="Mobile browser layout of the fictional dashboard" width="320"></p>Emulation checks layout, not physical camera/microphone permissions, certificate trust or phone connectivity. Network access remains local to the Mac; phone access is not enabled.</details>

## The engineering

![Local system architecture](assets/diagrams/system-architecture.svg)

| Layer | Technology | Engineering purpose |
|---|---|---|
| Interface | React 19, TypeScript, Vite, locally hosted Heebo, Recharts | Hebrew RTL workflows, responsive layouts and grounded reporting |
| Application | Python, FastAPI, Pydantic | Typed boundaries, server-side validation and business services |
| Data integrity | SQLite WAL, serialized transactions, integer minor units | Consistent writes, bounded corrections, retry protection and auditability |
| Local generative AI | Ollama, Qwen3:4b | Structured proposals with relevant context; no remote AI service |
| Local media | faster-whisper / Whisper-small, Tesseract Hebrew + English, FFmpeg | Offline transcription and OCR into editable review drafts |
| Documents & recovery | Local PDF generation, scrypt + Fernet encrypted archives | Hebrew outputs and verifiable restoration outside the live data directory |
| Verification & deployment | Pytest, Playwright, PyInstaller, macOS DMG tooling | Executable invariants, real browser workflows and a portable local runtime |

### A guarded local AI agent

```mermaid
flowchart LR
  A[Hebrew request + validated UI context] --> B[Grounded intent and identity resolution]
  B --> C{Ambiguous or incomplete?}
  C -- Yes --> D[Focused clarification]
  C -- No --> E[Allowlisted typed proposal]
  E --> F[Validate arguments and current records]
  F --> G{Read or mutation?}
  G -- Read --> H[Grounded answer or real navigation]
  G -- Mutation --> I[Editable preview + owner confirmation]
  I --> J[Recheck state and execute atomically]
  J --> K[Persist result, audit and retry safely]
```

The assistant combines deterministic domain routing and grounded reads with schema-constrained local-model proposals. The application validates identities, arguments and current state. Ambiguous names trigger clarification. Compound requests remain individually reviewable. Read-only navigation does not silently become permission to write. [Agent architecture →](docs/AI_ENGINEERING.md)

### Financial integrity is an application responsibility

Money is stored in integer minor units. Authoritative records distinguish received funds from expected provider compensation. Transactions, uniqueness constraints, request identity and persisted results protect retries; stale previews reject changed state. Financial corrections preserve history rather than pretending a destructive undo erased money. [Integrity and recovery →](docs/RELIABILITY_AND_PRIVACY.md)

### OCR and speech are evidence, not authority

OCR and voice input produce drafts that the owner can inspect and correct. The model does not infer a payment amount or customer identity from an unclear transcription. A remaining synthetic speech failure withheld the misheard payment instead of guessing it. Printed OCR checks do not establish handwriting, camera or bank-layout accuracy.

## Evaluation without inflated accuracy claims

The **212/212** result measures the guarded application's **known regression set**, not unrestricted neural-model performance. First held-out reports are preserved separately: **59/61** and **22/24** before tuning. Held-out cases become known after inspection.

- **Guarded routing latency:** original set median **6.6 ms**, p95 **14.3 ms**; upgrade set median **7.4 ms**, p95 **19.8 ms**. These exclude model inference, transcription and a user's end-to-end wait.
- **Raw Qwen3:4b:** **10/12**, median **1.065 s**, small known structured-call benchmark; calls were not executed as business mutations.
- **Synthetic local speech pipeline:** **6/7**, word error rate **13.1%**, median transcription **2.012 s**. macOS synthesized speech to offline Whisper; not spontaneous human speech or a physical microphone test.
- **Printed fictional OCR:** **7/7 field/no-commit checks** on one rendered page, **0.166 s** in the saved warm run. Earlier cold run: **0.383 s**. This is a fixture check, not a general OCR accuracy rate.

[Full evaluation methodology →](docs/EVALUATION.md) · [Aggregate evidence JSON →](evidence/validation-summary.json)

## Technical challenges that shaped the design

| Challenge | Design response | Verification or honest limit |
|---|---|---|
| Hebrew phrasing and word boundaries | Domain-aware routing, typed destinations and clarification | First held-out failures retained; known regressions rerun |
| Duplicate financial operations | Integer ledger semantics, serialized writes, uniqueness and stored results | Concurrent retry, duplicate clearance and correction invariants |
| A visible interface masking a broken workflow | Exercise actual saves, state changes, downloads and restored records | 29 browser scenarios; no blanket claim that every control was independently tested |
| Uncertain diaries, OCR and speech | Source-preserving drafts, editable review and explicit financial approval | Manual correction supported; handwriting and physical capture unvalidated |
| Hebrew PDF preview and downloads | Actual PDF rendering and controlled Blob reuse under CSP | Rendered Hebrew samples and browser save/download checks |
| A Mac app that still relied on a developer folder | Bundle the runtime/models; store business data outside app files | Relocated app tests, encrypted restore and no external non-system load paths |
| Apple Silicon launched through Rosetta | Check physical hardware capability and dispatch ARM explicitly | Complete translated-launcher regression after a real false-Intel warning was caught |

## Privacy, recovery and deployment

Local inference keeps operational data on existing hardware. Sensitive health text is excluded from assistant context; sources remain untrusted input. One-use desktop entry still leads to protected sessions and server-side mutation controls. No public/LAN deployment is enabled.

Encrypted backups use a consistent snapshot, separate password and restore into a fresh directory with integrity checks. Business data lives outside the application bundle so replacing app files does not delete records. Owner-specific backup destination, recovery-key handling and actual external-drive behavior still require acceptance.

The macOS distribution bundles free local dependencies and models in a drag-to-Applications DMG. The launcher was tested after relocation, with clean data, upgrade preservation and encrypted restoration. It is **ad-hoc signed, not Developer-ID signed or notarized**. The target owner's Mac and physical-device permissions have not been tested. **No installer or working app is distributed from this repository.**

## Scope and limitations

This is a desktop acceptance candidate with measured checks, not an independently certified production platform. Real handwriting, noisy human speech, physical phone/camera/microphone/printer behavior, target-Mac performance and owner backup setup remain acceptance items. A local application also relies on a trusted, secured OS account. Editable documents are not legal/medical advice or certified tax documents. There are no measured business-outcome claims.

The full implementation is maintained privately. A technical walkthrough is available upon request, subject to the owner's confidentiality requirements.

---

**Documentation and original showcase artwork: all rights reserved.** This is not an open-source release. Third-party components retain their own licenses; see [usage terms](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md). [Disclosure and media provenance →](docs/DISCLOSURE.md)
