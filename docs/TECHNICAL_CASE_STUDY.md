# Engineering case study

## Product constraints

The system serves a Hebrew-speaking owner working on an existing Mac. The business problem combines recurring classes, memberships, attendance, incoming payments, external providers and operational notes. The design prioritizes one authoritative local record, visible confirmation for changes and zero recurring infrastructure/service cost.

## Applied AI

Natural-language interaction is useful only when it reaches actual workflows. The assistant can navigate to a real view, ground an answer in current records and propose typed actions. Ambiguity handling, confirmation semantics, current-state checks and deterministic financial calculations surround the local generative model. This is closer to an application-aware orchestration system than an unconstrained chatbot.

## Data and analysis

Operational tables feed attendance, recorded receipts, allocations, expected provider compensation, retention signals and occupancy views. Calculators expose assumptions and avoid silently writing financial records. Missing or incomplete attendance data is identified as a possible explanation rather than converted into an unsupported profitability claim. No revenue uplift, savings percentage or adoption statistic has been measured.

## Failure-driven improvements

- Hebrew route variants exposed word-boundary and definite-form failures. First-run holdouts were preserved; fixes were checked against known regression sets.
- Retry and undo tests uncovered entitlement/reactivation and capacity issues. Reservation state and actual attendance now participate in the same validation boundary.
- Browser tests found that a visible PDF interface did not guarantee a working preview/download. Actual generated pages, Blob reuse under CSP and saved-document opening were checked.
- Packaging exposed both dynamic native-library resolution and Rosetta architecture detection issues. The final build preserves a coherent native dependency subtree and uses physical hardware detection plus explicit ARM dispatch.
- A synthetic speech payment remained unclear. The system withholds it for correction rather than treating a partially understood sentence as permission to record money.

## Delivery and boundaries

A standalone local macOS runtime bundles the free dependencies/models, while business data and configuration live outside the app bundle. Relocation, clean data, upgrade preservation, encrypted recovery, local inference, OCR/audio/PDF and native widget creation were checked. Physical target-Mac installation and hardware acceptance remain unverified. The private implementation and installers are not released in this repository.

## Development provenance

Implementation used AI-assisted development with executable backend/browser checks, preserved evaluation checkpoints and manual review. The public case study describes observed engineering work and its limits; it does not imply every line was manually authored or that an external auditor certified the system.
