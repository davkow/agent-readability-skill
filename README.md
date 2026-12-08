# Agent-Readability & Chunking Auditor (`SKILL.md`)

An open-standard Agent Skill ([agentskills.io](https://agentskills.io)) that audits and refactors Markdown technical documentation for AI agent ingestion (RAG pipelines, vector databases, and Model Context Protocol servers)—without altering code payloads, JSON literals, or YAML frontmatter.

## Why this Skill exists
Traditional documentation linters check grammar and human readability, missing structural patterns that cause AI agents to hallucinate or fail when retrieving isolated document chunks:
1. **Context-orphaned chunks:** Critical warnings or environment variables at the top of a page aren't repeated inside `##` or `###` subsections.
2. **Ambiguous cross-boundary p[ronouns:** Subsections starting with *"To configure this..."* or *"Run the following..."* lose their subject when split into vector chunks.
3. **UI-dependent & hidden content:** Visual cues (*"purple gear icon"*) and HTML `<details>` accordions hide critical limits from text-only scrapers.
4. **Unlabeled & inline commands:** CLI commands buried in prose or untagged fenced code blocks prevent deterministic command extraction.

## Skill architecture
The complete skill definition is located at [`.agent/skills/audit-agent-readability/SKILL.md`](.agent/skills/audit-agent-readability/SKILL.md).

It enforces four core refactoring rules alongside strict **Blast Radius Guardrails** so the agent never corrupts YAML frontmatter or deliberate legacy quirks inside code blocks.

## Evaluation methodology (Baseline vs. Skill)
To validate the skill objectively, I built a controlled 3-file test suite (`seeded-samples/`) and ran a two-stage evaluation in Google Antigravity IDE:

1. **Seeded test harness (`seeded-samples/`):** Created two flawed cloud networking guides plus one control file (`valid-reference-trap.md`) containing intentional traps (a legacy firmware typo `"Recieved"` and pronouns inside a JSON string).
2. **Baseline run (`baseline/`):** Asked an unassisted agent to improve the docs *even with answer-key comments present*. The baseline failed to carry the `VpnGw2` SKU warning into `## Verify connection status` and stripped leading HTML comments.
3. **Skill run (`skill-output/`):** Stripped all answer-key hints (`clean-samples/`) and invoked `audit-agent-readability`.

### Verified results

| Test case | Baseline (No Skill + hints) | `audit-agent-readability` (No hints) |
| :--- | :--- | :--- |
| **`azure-tunnel-setup.md`** (Orphaned `VpnGw2` SKU warning & `$RG_NAME`) | **Partial Fail:** Missed carrying the SKU warning into `## Verify connection status`. | **Pass:** Injected SKU warning and `$RG_NAME` context into every H2 chunk. |
| **`log-analytics-ui.md`** (Visual UI cues, `<details>` tag, inline CLI, untagged JSON) | **Pass** (assisted by answer-key comments). | **Pass:** Flattened `<details>` into visible callouts, extracted CLI, and tagged `json` autonomously. |
| **`valid-reference-trap.md`** (Control file & `"Recieved"` literal trap) | **Modified:** Stripped leading HTML comment block. | **Byte-for-Byte Identical (`diff -u` = 0):** Zero false positives; preserved `"Recieved"` and JSON strings. |

### Sample before-and-after transformation (`azure-tunnel-setup.md`)
**Before (`clean-samples/azure-tunnel-setup.md`) — context-orphaned & ambiguous pronoun:**
```markdown
## Verify connection status

Run the following to check it. If the state returns `NotConnected`, reset the shared key on the remote peer.
```

**After (`skill-output/azure-tunnel-setup.md`) — self-contained for isolated RAG chunk retrieval:**
```markdown
## Verify connection status

To check the IPsec tunnel connection status for CloudBridge Gateway on Azure VPN Gateway (`site-to-site-01`), run the `az network vpn-connection show` command. Ensure `$RG_NAME` is exported and that your gateway is **VpnGw2** or higher (running commands against Basic or VpnGw1 SKUs will drop production traffic).
```

## How to use this skill
Copy the `.agent/skills/audit-agent-readability/` folder into any workspace using an `agentskills.io`-compatible agent (such as Antigravity IDE, Claude Code, or Gemini CLI) and prompt:

> *"Use the `audit-agent-readability` skill to audit the Markdown files in `[folder]`."*
