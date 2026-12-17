# Local AI engineering

The assistant is an application orchestrator with a constrained generative component. It does not expose SQL, a shell or unrestricted filesystem/network access to model-generated instructions.

1. Receive the Hebrew request with validated current-screen context.
2. Resolve supported intent, relevant record identities and grounded business facts.
3. Prefer deterministic reads/navigation where a precise domain route exists; use local structured inference within the same typed boundary when appropriate.
4. Ask a focused clarification when identity, amount, date or intent is missing or contradictory.
5. Validate the proposed tool and arguments against schemas and current records.
6. Show mutations as editable reviewable proposals. Financial and other high-impact operations require stronger confirmation.
7. Recheck the previewed state at execution, commit atomically, persist the result and audit the change.
8. Replays return the recorded outcome; correction and recovery obey business invariants.

This separation makes permission, money and state consistency application responsibilities. Model confidence alone never authorizes a transaction. Multiple requests remain separately inspectable. Customer health text is excluded from assistant context; instructor accommodations originate from owner records rather than generated medical advice.

OCR documents are untrusted evidence and speech is an editable draft. Neither is an instruction source that can expand the tool boundary. Ambiguous identities and uncertain payments are deliberately left unresolved rather than guessed.

The evaluation distinguishes deterministic/guarded application performance from raw model output and first held-out wording performance. See [evaluation](EVALUATION.md). Detailed tool schemas, prompts, routing implementation and proprietary business policies are intentionally not included in this showcase.
