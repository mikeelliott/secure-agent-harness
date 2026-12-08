# Secure harness template (version 1.0)

Drop-in files for a builder adding the security layer to an AI coding setup. They go with the spec (`../spec.md`); requirement IDs in brackets point to it.

| File | Use |
|---|---|
| `shared-rules-block.md` | Paste into every repo's `AGENTS.md`; `CLAUDE.md` imports it with `@AGENTS.md`. Adds sandbox, outbound, untrusted-content, review and test rules to a basic block, numbered 1 to 14. |
| `worker-brief.md` | What a coordinating session hands each worker, including the review step and the report format. |
| `threat-model.md` | One per repo that handles client data. |
| `mcp-inventory.md` | One per machine or team: every MCP server and connector. |
| `sandbox-settings-examples.md` | Sandbox, permission and hook settings for Claude Code (repo level and managed), an outline of the guard hook, and Codex config and requirements settings, with the doc versions they were checked against. |
| `pre-release-checklist.md` | Before and after every production deploy. |

**Version note.** The settings examples were written against Claude Code 2.1.337 and Codex 0.173.0-alpha.4.1, using their documentation as read on December 7 and 8, 2026. Key names change between releases. Check each key against the current docs pages named in the file before you use it, and test with the commands in the spec.

**Start small.** Apply the template to one internal repo and one client system first. The first repo carries the design work; later repos mostly get a copy and a drift check.

Nothing here makes a system secure or compliant by itself. Each control has a test in the spec. Run it and keep the output.
