---
name: audit-agent-readability
description: Audits and refactors Markdown technical documentation so every H2/H3 section is self-contained, explicit, and parsable by AI agents and RAG chunkers without altering code payloads or metadata.
---

# Agent-Readability & Chunking Auditor

## Purpose
Optimize technical documentation for AI agent retrieval (RAG, MCP, LLM ingestion) by ensuring every heading section (`##` and `###`) can stand alone as an isolated vector chunk while strictly preserving code literals, JSON payloads, and YAML frontmatter.

## Workflow
When asked to audit or refactor Markdown files for agent readability:

1. **Extract Global Context First:** Scan the top of the document (above the first `##` heading) for global prerequisites, environment variables (e.g., `$RG_NAME`), SKU/version constraints, or destructive warnings.
2. **Audit Every H2/H3 Section Independently:** Treat each `##` and `###` block as an isolated chunk that an AI agent will read without seeing the rest of the page. Apply the four rules below to **every** section.
3. **Preserve Blast Radius (Strict Prohibitions):** Apply the negative constraints before saving any output.
4. **Generate an Audit Summary:** Briefly list which chunks were updated and which rules were triggered.

## Core Rules

### Rule 1: Eliminate Context-Orphaned Chunks
* If a top-level warning, destructive-action alert, SKU/version requirement, or required environment variable applies to commands or steps in an `##` or `###` section, **explicitly restate or reference that constraint inside every affected section**—including verification or troubleshooting sections.
* Never assume an agent reading `## Verify...` saw a warning under `# Title` or `## Prerequisites`.

### Rule 2: Resolve Ambiguous Pronouns Across Chunk Boundaries
* Never start a section or instruction with ambiguous pronouns (`this`, `it`, `that`, `the following`) when referring to a tool, resource, CLI, or configuration object defined in an earlier section.
* Explicitly name the product, resource type, and CLI/API tool in the first sentence of every `##` and `###` section.

### Rule 3: Replace UI-Dependent & Hidden Interactive Content
* **Visual Cues:** Replace color, shape, or spatial UI instructions (e.g., *"purple gear icon in the top-right"*, *"green toggle"*) with semantic UI labels or deterministic CLI/API equivalents where known (e.g., **Settings > Diagnostics > External Streaming**).
* **Hidden DOM Elements:** Flatten `<details>`, `<summary>`, tabs, or click-to-expand accordions into standard Markdown subheadings (`###`) or visible callout blocks (`> **Note:**`) so text-only scrapers and agents ingest critical limits and edge cases.

### Rule 4: Standardize Executable Code & Command Syntax
* **Extract Inline Commands:** Move multi-flag or executable CLI commands buried inside narrative prose into standalone fenced code blocks.
* **Enforce Language Tags:** Every fenced code block (` ``` `) must include an explicit language identifier (`bash`, `json`, `yaml`, `powershell`, `text`). Never leave an untagged ` ``` ` block.

## Strict Prohibitions (Blast Radius Guardrails)
* **DO NOT** modify YAML frontmatter (`--- ... ---`) keys or values.
* **DO NOT** alter string literals, deliberate typos, log messages, or pronouns inside fenced code blocks (`bash`, `json`, etc.). Code outputs often reflect exact legacy firmware or API responses.
* **DO NOT** delete existing HTML comments (`<!-- ... -->`) unless explicitly instructed.
* **DO NOT** rewrite sections that already satisfy Rules 1–4.
