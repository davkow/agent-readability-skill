# How `audit-agent-readability` Works (For Beginners to Agent Skills)

If you are new to `SKILL.md` files, think of one as a **reusable checklist or playbook** saved inside a project (`.agent/skills/<skill-name>/SKILL.md`). Instead of typing a long prompt from scratch every time you ask an AI to audit documentation—and hoping it remembers your rules—you save the workflow once in `SKILL.md`, and any compatible AI assistant can follow the exact same steps and safety rules on demand.

---

## Why `audit-agent-readability` Was Created

Traditional documentation linters check spelling, grammar, and human readability. They miss structural patterns that break **AI agent retrieval**—when a RAG pipeline, vector database, or MCP server splits a Markdown page into small chunks by `##` and `###` headings and feeds an agent only *one* section at a time.

Before this skill, teams ran into two common failures:

1. **Human-friendly pages fail when read one heading at a time.**
   A critical warning at the top of a page (like *"Only supported on VpnGw2 or higher"*), a required environment variable (`$RG_NAME`), or an opening pronoun (*"Run the following to check it"*) makes sense to a human scrolling top-to-bottom—but an AI retrieving just `## Verify connection status` misses the warning and loses what *"it"* refers to. Meanwhile, visual UI cues (*"click the purple gear icon"*) and collapsed `<details>` blocks hide limits from text-only scrapers.
2. **Unassisted AI rewrites often break valid metadata and code examples.**
   Without strict guardrails, an AI asked to "improve the docs" can accidentally alter YAML frontmatter, strip HTML comments, or "fix" intentional quirks inside code blocks (such as a legacy firmware typo `"Recieved"` or a pronoun inside a JSON string).

`audit-agent-readability` was created to make every `##` and `###` section **self-contained and machine-parsable**, while leaving metadata and code payloads untouched.

---

## What the Skill Actually Does

When you point an agent at Markdown files using [`SKILL.md`](../.agent/skills/audit-agent-readability/SKILL.md), it follows a repeatable 4-step playbook:

1. **Extracts global context first:** Scans everything above the first `##` heading for prerequisites, environment variables (`$RG_NAME`), SKU/version constraints, and destructive-action warnings.
2. **Audits every `##` and `###` section as an isolated chunk** against four rules:
   - **Rule 1 — Eliminate context-orphaned chunks:** Restates or references applicable warnings, SKU requirements, and environment variables inside every affected subsection—including verification and troubleshooting sections.
   - **Rule 2 — Resolve ambiguous pronouns across boundaries:** Replaces vague starters (*"this"*, *"it"*, *"the following"*) by explicitly naming the product, resource type, and CLI/API tool in the first sentence of every `##` and `###` section.
   - **Rule 3 — Replace UI-dependent & hidden content:** Turns color/location UI directions (*"green toggle switch"*) into semantic labels (**Settings > Diagnostics > External Streaming**) and flattens `<details>` / `<summary>` accordions into visible subheadings (`###`) or callouts (`> **Note:**`).
   - **Rule 4 — Standardize executable code & command syntax:** Moves inline CLI commands out of prose into standalone fenced code blocks, and ensures every fenced code block has an explicit language tag (`bash`, `json`, etc.).
3. **Enforces "Blast Radius Guardrails"** so edits stay safe:
   - **Never** modifies YAML frontmatter (`--- ... ---`) keys or values.
   - **Never** alters string literals, deliberate typos, log messages, or pronouns inside fenced code blocks.
   - **Never** deletes existing HTML comments (`<!-- ... -->`) unless explicitly asked.
   - **Never** rewrites sections that already satisfy Rules 1–4 (proven in [`valid-reference-trap.md`](../skill-output/valid-reference-trap.md), which stayed byte-for-byte identical).
4. **Outputs a brief Audit Summary** listing which sections were updated and which rules were triggered.

---

## Why This Pattern Works Well for Repeatable Doc Tasks

For someone new to Agent Skills, this is the main takeaway: a `SKILL.md` turns a one-off prompt into a **predictable, testable tool**. Because the rules and guardrails are written down—and verified against both flawed docs and control traps ([`seeded-samples/`](../seeded-samples/) → [`skill-output/`](../skill-output/))—anyone on a team can run the skill on new Markdown documentation and get consistent, RAG-ready improvements without risking broken code examples or metadata.
