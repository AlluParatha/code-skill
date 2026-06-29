# Code Bootstrap Agent — Application Design

## What This Application Is

The Code Bootstrap Agent is a Phase 4 application. It takes MIS and ADR — the same single source of truth used by the Architecture Generator — and produces a pilot-quality code scaffold for every module in the MIS Module Breakdown.

It does not write production code. It writes a high-quality implementation scaffold — classes, interfaces, and integration points — that a developer refines and integrates into the real codebase. Where the real codebase is unavailable, it makes confident, clearly marked assumptions about external dependencies rather than leaving gaps.

This follows the same blueprint philosophy established in the Implementation Planner: work like a senior engineer who knows the domain but hasn't seen this specific codebase. Give a developer something immediately useful to start from, never a vague placeholder.

---

## Core Philosophy

### MIS + ADR as the Only Source of Truth

This application reads only MIS and ADR, plus KB code context when available through the existing `KBStore` interface. It does not read BRD, Rally artifacts, user stories, or agile tasks directly. Everything it needs has already been normalized upstream.

### Pilot Quality, Not Production Quality

Generated code is a starting scaffold, not a deliverable. Every file carries a header comment stating this. Every assumed external dependency is marked `[ASSUMED]` in code comments, the same convention used in MIS for assumed structures. A developer reading the generated code should immediately understand what is grounded in MIS/ADR and what is an informed guess.

### Batch Through Every Module

A single run processes every module listed in the MIS Module Breakdown section. There is no per-feature selection step — the run is comprehensive by design, mirroring how MIS itself is a complete plan rather than a partial one.

### No Human-in-the-Loop for Code

Unlike Agile Artifact Creator and other generation steps, code output does not route through the Decision Queue regardless of confidence score. The developer is the review step — they read and refine the scaffold when they actually integrate it. Confidence scores are still computed and recorded, but they inform the developer rather than blocking the pipeline.

---

## Multi-Agent Pipeline — Per Module

Three agents run per module, mirroring the Analyst → Planner → Critic pattern already used for MIS generation.

```
For each module in MIS Module Breakdown:

Agent 1 — Code Planner          (small LLM)
  Input:   MIS module section + ADR + KB code context (if available)
  Output:  file_plan.json
           — what files, classes, interfaces to create
           — each one's single responsibility
           — assumed external dependencies, clearly listed
          ↓
Agent 2 — Code Writer           (moderate LLM)
  Input:   file_plan.json + MIS + ADR
  Output:  actual code files for the module
          ↓
Agent 3 — Code Reviewer         (small LLM)
  Input:   generated code + file_plan.json
  Output:  review_report.json
           — does code match the plan
           — are [ASSUMED] dependencies clearly marked in comments
           — any syntax red flags
           — confidence score
          ↓
Module scaffold written to disk regardless of confidence score
Confidence score recorded in manifest for developer visibility
```

This repeats once per module. A project with six modules in MIS runs this three-agent sequence six times.

---

## Language Selection

```
1. Query KB for code_descriptor artifacts relevant to this project
2. KB has code_descriptors?
     YES → extract language from metadata field "language"
           use that language for all generated code in this run
     NO  → prompt user to select:
           [1] Python
           [2] JavaScript
           [3] Java
3. Selected language is locked for the entire run and recorded in
   code_manifest.json — every module's scaffold uses the same language
```

If KB has code descriptors in multiple languages (e.g. a polyglot repo), the Code Planner agent for each module independently determines the most relevant language for that specific module based on its KB context, overriding the run-level default for that module only. This is the one exception to the run-level lock — handled at the planner level, not the CLI level.

---

## Application Structure

```
apps/code_bootstrap_agent/
├── app.py                          ← run() entry point
│
├── cli/
│   ├── __init__.py
│   ├── input_collection.py         ← MIS path, ADR path, language selection
│   └── progress.py                 ← per-module progress, final summary
│
├── agents/
│   ├── __init__.py
│   ├── code_planner.py             ← Agent 1
│   ├── code_writer.py              ← Agent 2
│   ├── code_reviewer.py            ← Agent 3
│   └── language_resolver.py        ← KB query + language lock logic
│
├── prompts/
│   ├── code_planner.md
│   ├── code_writer.md
│   └── code_reviewer.md
│
└── output/
    └── scaffold_writer.py          ← writes generated files to disk with headers
```

---

## Agent 1 — Code Planner

**Model:** Small LLM via Copilot SDK
**Input:** MIS module section + ADR + KB code context (if available)
**Prompt:** `apps/code_bootstrap_agent/prompts/code_planner.md`

Decides what gets built before any code is written. Mirrors the MIS principle of deciding before justifying.

```json
{
  "module": "PasswordResetService",
  "language": "python",
  "files": [
    {
      "file_path": "services/password_reset_service.py",
      "responsibility": "Handles password reset token generation, validation, and expiry",
      "classes": ["PasswordResetService"],
      "depends_on": ["AuthenticationService", "NotificationService"],
      "assumed_dependencies": [
        {
          "name": "AuthenticationService",
          "assumption": "[ASSUMED] Exposes a method to validate user identity by email",
          "confidence": 0.6
        },
        {
          "name": "NotificationService",
          "assumption": "[ASSUMED] Exposes a send_email(to, subject, body) method",
          "confidence": 0.7
        }
      ]
    },
    {
      "file_path": "models/password_reset_token.py",
      "responsibility": "Data model for reset tokens with expiry tracking",
      "classes": ["PasswordResetToken"],
      "depends_on": [],
      "assumed_dependencies": []
    }
  ]
}
```

The planner explicitly separates grounded dependencies (found in KB) from assumed ones (not found, confidently guessed). This separation is what the Writer and Reviewer agents both rely on.

---

## Agent 2 — Code Writer

**Model:** Moderate LLM via Copilot SDK
**Input:** `file_plan.json` + MIS + ADR
**Prompt:** `apps/code_bootstrap_agent/prompts/code_writer.md`

Writes the actual code. One batched call per module covering all planned files for that module — not one call per file. This keeps shared context (naming conventions, import patterns) consistent across files within a module.

**Every generated file carries a standard header:**

```python
"""
PILOT SCAFFOLD — Generated by Code Bootstrap Agent
Module: PasswordResetService
Generated from: MIS section "Password Reset Feature", ADR-004

This is a starting implementation scaffold, not production-ready code.
Review all [ASSUMED] markers before integrating into the real codebase.
"""

# [ASSUMED] AuthenticationService.validate_identity(email) -> bool
# Confidence: 0.6 — not found in KB, inferred from MIS integration strategy
from services.authentication_service import AuthenticationService

# [ASSUMED] NotificationService.send_email(to, subject, body) -> None
# Confidence: 0.7 — not found in KB, inferred from MIS integration strategy
from services.notification_service import NotificationService


class PasswordResetService:
    """Handles password reset token generation, validation, and expiry."""

    def __init__(self, auth_service: AuthenticationService, notification_service: NotificationService):
        self.auth_service = auth_service
        self.notification_service = notification_service

    def request_reset(self, email: str) -> "PasswordResetToken":
        """Generates a reset token if the email belongs to a valid user."""
        # implementation scaffold
        ...
```

Comments carrying `[ASSUMED]` markers and confidence scores are mandatory wherever `file_plan.json` listed an assumed dependency. The Writer agent is instructed never to silently use an assumed dependency without the marker.

---

## Agent 3 — Code Reviewer

**Model:** Small LLM via Copilot SDK
**Input:** Generated code + `file_plan.json`
**Prompt:** `apps/code_bootstrap_agent/prompts/code_reviewer.md`

Independent check after generation, with fresh context — same principle as the MIS Critic and the Architecture Generator's verification turns.

```json
{
  "module": "PasswordResetService",
  "matches_plan": true,
  "assumption_markers_present": true,
  "syntax_flags": [],
  "missing_from_plan": [],
  "confidence_score": 0.81,
  "notes": "All planned classes implemented. Assumed dependencies clearly marked.
            Token expiry logic present but not validated against MIS timing
            requirement of 15 minutes — verify manually."
}
```

The review report is written to disk alongside the code regardless of score. It does not block writing the scaffold — it is developer-facing information, not a pipeline gate.

---

## Pipeline Flow

```
app.py: run()
      ↓
CLI: Input Collection
  → MIS path
  → ADR path
  → KB path (for code context + language detection)
      ↓
Language Resolution
  → Query KB for code_descriptors
  → Found: use detected language
  → Not found: prompt user [Python / JavaScript / Java]
      ↓
For each module in MIS Module Breakdown:
      ↓
  Agent 1 — Code Planner    (small LLM)
      ↓
  Agent 2 — Code Writer     (moderate LLM)
      ↓
  Agent 3 — Code Reviewer   (small LLM)
      ↓
  Write scaffold + review_report.json to disk
      ↓
[Repeat for next module]
      ↓
Final Summary
  → All modules processed
  → Confidence scores per module
  → Total [ASSUMED] dependency count
      ↓
Run complete ✅
```

---

## CLI Flow

```
╔══════════════════════════════════════════╗
║   Code Bootstrap Agent                  ║
╚══════════════════════════════════════════╝

  MIS path:
  > runs/2026-06-05_091200/mis/MIS.md
  ✅  MIS loaded — 6 modules in Module Breakdown

  ADR path:
  > runs/2026-06-05_091200/mis/ADR.md
  ✅  ADR loaded

  KB path:
  > runs/2026-06-04_143022/kb/
  ✅  KB found — 847 artifacts

  ──────────────────────────────────────────
  Resolving language...
  ⚠️  No code_descriptors found in KB for this project.

  Select target language:
  [1] Python
  [2] JavaScript
  [3] Java
  > 1
  ✅  Language locked: Python

  ──────────────────────────────────────────
  Generating code scaffolds — 6 modules
  ──────────────────────────────────────────

  [1/6] DigitalLoanService
        Planning...   ✅
        Writing...    ✅  2 files generated
        Reviewing...  ✅  confidence 0.84

  [2/6] MultiCopyInventory
        Planning...   ✅
        Writing...    ✅  3 files generated
        Reviewing...  ✅  confidence 0.79

  [3/6] MembershipTierManager
        Planning...   ✅
        Writing...    ✅  2 files generated
        Reviewing...  ✅  confidence 0.88

  [4/6] AuditLogger
        Planning...   ✅
        Writing...    ✅  2 files generated
        Reviewing...  ✅  confidence 0.91

  [5/6] RecommendationService
        Planning...   ✅
        Writing...    ✅  2 files generated
        Reviewing...  ⚠️  confidence 0.58 — review recommended

  [6/6] NotificationService
        Planning...   ✅
        Writing...    ✅  1 file generated
        Reviewing...  ✅  confidence 0.86

  ──────────────────────────────────────────
  Code Bootstrap Complete ✅
  runs/2026-06-05_091200/code/
  ──────────────────────────────────────────
  Modules processed         6
  Files generated          12
  [ASSUMED] dependencies     9
  Average confidence     0.81
  Needs review (< 0.65)      1  → RecommendationService
  ──────────────────────────────────────────

  Test generation is optional. Run now? [Y/n]
  > n
  Skipped. Run again later with: code-bootstrap --tests-only
```

---

## Run Folder Layout

```
runs/{timestamp}/
├── mis/
│   ├── MIS.md                          ← input
│   └── ADR.md                          ← input
│
└── code/
    ├── code_manifest.json              ← run metadata, language, confidence summary
    ├── DigitalLoanService/
    │   ├── file_plan.json
    │   ├── digital_loan_service.py
    │   └── review_report.json
    ├── MultiCopyInventory/
    │   ├── file_plan.json
    │   ├── ...
    │   └── review_report.json
    └── ...
```

---

## code_manifest.json

```json
{
  "run_id": "2026-06-05_140500",
  "based_on_mis": "runs/2026-06-05_091200/mis/MIS.md",
  "based_on_adr": "runs/2026-06-05_091200/mis/ADR.md",
  "language": "python",
  "language_source": "user_selected",
  "modules_processed": 6,
  "total_files_generated": 12,
  "total_assumed_dependencies": 9,
  "average_confidence": 0.81,
  "modules_needing_review": ["RecommendationService"],
  "tests_generated": false,
  "completed_at": "2026-06-05T14:18:00"
}
```

---

## Test Generation — Optional Separate Step

Test generation is not part of the main three-agent pipeline. It is offered after code generation completes and can also be triggered independently in a later run against an existing code scaffold.

```
Agent 4 — Test Writer        (moderate LLM, only if requested)
  Input:   generated code for a module + file_plan.json
  Output:  test files for that module
```

```
runs/{timestamp}/code/
└── DigitalLoanService/
    ├── digital_loan_service.py
    ├── file_plan.json
    ├── review_report.json
    └── tests/
        └── test_digital_loan_service.py    ← only if test generation was run
```

Test Writer follows the same `[ASSUMED]` marking convention — if a dependency was assumed in the source code, the test mocks it explicitly with a comment noting the assumption rather than testing against real behavior.

---

## LLM Call Summary

| Agent | Model | Fires |
|---|---|---|
| Code Planner | Small LLM | Once per module |
| Code Writer | Moderate LLM | Once per module, batched across that module's files |
| Code Reviewer | Small LLM | Once per module |
| Test Writer | Moderate LLM | Once per module, only if test generation requested |

For a 6-module project: 6 planner calls + 6 writer calls + 6 reviewer calls = 18 LLM calls total without tests, 24 with tests enabled.

---

## CLAUDE CODE — UPDATE Master_plan.md

**Where:** In the `## Project Structure` section, inside the `apps/` folder listing.

**What to add:**

```
├── apps/
│   ├── agile_artifact_creator/
│   ├── implementation_planner/
│   ├── architecture_generator/
│   ├── code_bootstrap_agent/        ← new — see Code_Bootstrap_Agent_Design.md
│   │   ├── app.py
│   │   ├── cli/
│   │   │   ├── input_collection.py
│   │   │   └── progress.py
│   │   ├── agents/
│   │   │   ├── code_planner.py
│   │   │   ├── code_writer.py
│   │   │   ├── code_reviewer.py
│   │   │   └── language_resolver.py
│   │   ├── prompts/
│   │   │   ├── code_planner.md
│   │   │   ├── code_writer.md
│   │   │   └── code_reviewer.md
│   │   └── output/
│   │       └── scaffold_writer.py
│   ├── chatbot/
│   ├── traceability/
│   └── impact_analyzer/
```

**Where:** In the `## Current Status & Phases` section.

**What to add:** After Phase 4 (Implementation Planner), add:

```
### Phase 5 — Code Bootstrap Agent Application
Design complete — see Code_Bootstrap_Agent_Design.md.
Generates pilot-quality code scaffolds for every module in MIS Module Breakdown.
Three-agent pipeline per module: Planner → Writer → Reviewer.
No HIL gate — confidence scores inform the developer, do not block output.
Test generation is a separate optional step, not bundled by default.
Implementation begins after Architecture Generator is stable.
```
