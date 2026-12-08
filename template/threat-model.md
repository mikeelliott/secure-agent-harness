# Threat model: <repo or client system>

Owner: <person>    Written: <date>    Reviewed: <date>    Next review: <date, or on any tool/MCP change>
Tool versions checked: <agent tool and version, date, doc pages read>

Keep it to two pages. It answers one question: if text an attacker wrote reaches an agent working here, what could that agent do, and what stops it?

## 1. What this system holds

| Data | Where | Sensitivity | Who may see it |
|---|---|---|---|
| <e.g. client contact records> | <database, files> | <client confidential / internal / public> | <roles> |

## 2. Untrusted inputs an agent may read

| Input | How it reaches the agent | Example |
|---|---|---|
| Web pages | web fetch, search, browser tool | documentation, a competitor page |
| Email | mail connector | a lead's message |
| Form submissions | database rows, logs | an intake form |
| Issues and pull requests | Git host | an issue body |
| Tool and MCP output | any server | a ticket description returned by a tool |
| Other agents | session messages | a relayed report |
| Files from outside | uploads, downloads | a client's spreadsheet |

## 3. What an agent here can reach

| Capability | Tool or server | Gated by | Status |
|---|---|---|---|
| Write files | shell, file tools | sandbox (shell only), permission rules | |
| Network | shell, web fetch | sandbox allowlist, domain rules | |
| Read secrets | shell, file tools | per-command injection, file-read deny | |
| Push | Git | push tool, approval record | |
| Deploy | hosting CLI | deploy hook, approval record | |
| Send to a person | mail, chat connectors | action hook, approval record | |
| Spend | payment tools | action hook, approval record | |
| Change production data | database tool | <gate> | |

## 4. Paths to harm

For each row: input → capability → harm. Any path that combines untrusted input, client data and an outbound channel needs a gate on the outbound step that content cannot satisfy.

| # | Input | Capability | Harm | Control | Gap |
|---|---|---|---|---|---|
| 1 | <web page with planted instructions> | <mail send> | <client data sent out> | <action hook> | <none / describe> |

## 5. Known coverage gaps

List what the tools do not cover, with the doc version. Examples: the Claude Code sandbox wraps shell commands only; Codex hooks do not cover hosted web search.

## 6. What an injected instruction could still trigger

Assume an attacker's text reaches an agent here. With the controls in place, what could it cause? The target answer is "nothing outward without an approval record." Write the real answer, row by row, including anything inside the sandbox (edits to the worktree, local test data) that it could still change.

| Action | Possible without an approval record? | Why |
|---|---|---|
| Push (feature branch) | <yes/no> | <wrapper only, or branch-only allowed as residual risk> |
| Push (deploy-triggering branch), deploy | | |
| Send to a person | | |
| Spend | | |
| Change production data | | |
| Read client data and write it inside the worktree | | |

## 7. Enforced in code, or only in text

| Rule | Enforced by (setting, hook, missing credential, CI) | Or text only |
|---|---|---|
| Sandbox and settings can't be loosened | <managed settings, guard hook with block-on-failure> | |
| Outbound only through wrappers | <no reachable credential; wrapper approval check> | |
| Agents never see secrets | <fixed-action wrappers, redaction> | |
| Untrusted content is not approval | <the approval gate> | |
| Review findings before report | | text only |

## 8. Known residual risks

Write each risk you accept, why, and who accepted it. Examples: branch-only pushes allowed; hash-chained log not anchored yet; hosted web search not covered by Codex hooks; file tools and local MCP servers outside the shell sandbox.

| Risk | Why accepted | Accepted by | Date |
|---|---|---|---|

## 9. Decisions and open items

| Item | Owner | Due |
|---|---|---|
