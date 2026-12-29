# Documentation Standards & Governance

## 1. Repository Map
- `src/`: Source code, API routes, and configuration schemas (Source of Truth).
- `docs/tutorials/`: Step-by-step learning lessons for new users.
- `docs/how-to/`: Task-oriented guides for solving specific problems.
- `docs/reference/`: Technical specifications, CLI flags, and API endpoints.
- `docs/explanation/`: Conceptual architecture and background context.

## 2. Information Architecture & Style (Diátaxis)
- Classify every new or updated page into one of the four Diátaxis quadrants above; never mix reference tables into tutorials.
- Use active voice, present tense, and second-person ("you").
- Keep code examples minimal, self-contained, and runnable.

## 3. Anti-Hallucination & Accuracy Guardrails
- **Strict Grounding:** Never invent CLI flags, environment variables, API endpoints, or default values not explicitly defined in `src/`.
- **Source Verification:** Before modifying any doc file, read the corresponding source file in `src/` to verify parameter names, data types, and return codes.
- **Human Escalation Tag:** If code behavior is ambiguous or a breaking change lacks context, do NOT guess. Insert `<!-- TODO(eng-review): [Specific question for engineer] -->` directly above the affected paragraph.

## 4. Pull Request Output Format
- Summarize all updated files by Diátaxis quadrant in the PR description.
- List every `TODO(eng-review)` item in a dedicated checklist so reviewing engineers can resolve them before merging.

