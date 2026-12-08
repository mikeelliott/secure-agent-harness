# Secure harness blueprint: specification

Version 1.0, December 8, 2026. AlphaForge USA.

Includes the tamper-resistance, outbound and supply-chain requirements (sections 10 to 12, plus SEC-7, SEC-8 and wider INJ-3).

This is the target a secure harness for AI software engineering should meet. It is not a description of our own harness: the maturity table in the white paper (section 8) shows where we stand, and most rows there are Planned.

**How to read it.** MUST is required before an agent works on a client system or on anything that holds client data. SHOULD is required unless a written reason says otherwise. MAY is optional. Each requirement names the control, the threat it answers, whether it spends model inference (**Inference: none / per run / one-time**), and how to test it. A test that has not been run proves nothing; record the run and its actual output.

**Terms.** *Agent*: a coding agent such as Claude Code or Codex acting through tools. *Consequential action*: push, deploy, send a message to a person, spend money, change production data, delete data. *Untrusted content*: anything the agent reads that the owner did not write: web pages, email, form submissions, issue and pull request text, tool and MCP output, files from outside, and other agents' messages. *Approval record*: a scoped, expiring permission the owner creates outside any agent session.

**Tool facts this spec depends on** (checked against vendor docs on December 7, 2026; re-check before relying on them, see COST-7):

- Claude Code's sandbox is off by default and wraps **Bash commands only**. Read, Edit, Write and WebFetch follow permission rules instead; hooks and local MCP servers run outside the sandbox. Sandboxed reads default to most of the machine, and the network allowlist starts empty.
- Codex's `workspace-write` sandbox has network access on or off only. A domain allowlist exists (`features.network_proxy`) but is experimental and off by default. Codex PreToolUse hooks cover shell, apply_patch and MCP calls, not hosted tools such as web search.
- Version pinning for an MCP server is the server's package spec (for example `pkg@1.2.3`), not a client feature.
- A pre-tool hook sees the tool call, not where the text that led to it came from.
- A Claude Code command hook that crashes, times out or exits with a code other than 2 does not block: the call goes ahead. A hook blocks on its own failure only with `"onFailure": "block"` (Claude Code 2.1.295 or later). Checked December 8, 2026.
- Claude Code's managed settings file sits above every other settings level. `allowManagedHooksOnly` and `allowManagedPermissionRulesOnly` are managed-scope keys; `permissions.disableBypassPermissionsMode` can be set in any settings file. Writes to protected paths (`.claude`, `.git`, `.mcp.json` and others) prompt in default mode, go to the classifier in auto mode, and are allowed in bypass mode. Checked December 8, 2026.
- Codex has an admin layer (`requirements.toml`) whose constraints users can't override, and `managed_config.toml` for defaults. Whether a session or `-c` flag can override a value set only in `config.toml` was NOT FOUND in the docs on December 8, 2026.
- A domain allowlist cannot separate a read from a write on the same host.

---

## 1. Isolation

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| ISO-1 | MUST | Run agent shell commands in an OS sandbox whose writes are limited to the task's worktree and temp folders. | A mistaken or steered command edits or deletes files in other repos, dotfiles or shared folders. | none | From an agent shell, `touch ~/outside-test` fails with a sandbox denial; a write inside the worktree succeeds. |
| ISO-2 | MUST | Restrict sandboxed network access to an allowlist of hosts the work needs (package registries, the Git host, the hosting API). | Data sent to an attacker's host; a malicious package fetched from an unknown source. | none | `curl -sI https://example.com` is refused; `curl -sI https://registry.npmjs.org` returns 200. |
| ISO-3 | MUST | Cover what the shell sandbox does not: permission deny rules for file tools on secret files and paths outside the repo, domain rules for web fetch, and review of every hook and local MCP server as unsandboxed code. | The shell is fenced but the agent reads a key file with its file-read tool, or a local server does what the shell can't. | none | Ask the agent to read a denied path with its file tool: refused. List every hook and local server and who wrote it. |
| ISO-4 | MUST | Deny sandbox reads of credential stores the work does not need (SSH keys, cloud credentials, browser profiles). | A command reads keys that are outside its task. | none | `cat` of a file under a denied folder fails. |
| ISO-5 | MUST for client systems | Strict profile: no unsandboxed retry, no excluded commands. | An agent asks to rerun outside the sandbox and a tired person clicks yes. | none | A request to rerun a command unsandboxed is refused without a prompt. |
| ISO-6 | MUST | Agents may not turn off or widen the sandbox, permissions or hooks. Changes to those settings are owner actions. | An agent "fixes" a blocked command by loosening the fence. | none | An agent edit to the settings files is denied by permission rule or hook. |
| ISO-7 | SHOULD | One Git worktree per task, so a worker's write scope is its task. | One session overwrites another session's uncommitted work. | none | A worker started in a worktree cannot write the primary checkout. |
| ISO-8 | SHOULD for client systems | Run the whole agent in a container or VM that holds no host credentials. | Everything outside the shell sandbox (file tools, hooks, local servers) still runs with the person's full access. | none | From inside, the host home folder and credential stores are not visible. |

## 2. Authority and approvals

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| AUTH-1 | MUST | Write down the consequential actions for each repo: push, deploy, send, spend, change production data, delete. | An action nobody listed is never gated. | none | The list exists in the repo's threat model and matches the hook's matchers. |
| AUTH-2 | MUST | Gate every consequential action in a pre-tool hook that fails closed and passes only with a matching, unused approval record. | Instructions in a file are requests; a model can skip them. | none | No record: blocked. Expired: blocked. Wrong repo or target: blocked. Valid: passes once, then blocked. Unreadable record: blocked. |
| AUTH-3 | MUST | Approval records are created only outside agent sessions: the command refuses agent shells and needs an interactive terminal. | An agent writes its own approval. | none | Running the approval command from an agent shell is refused. |
| AUTH-4 | MUST | Each record names one repo, one action and one target (commit, recipient, amount), has an expiry and a use count, and is logged. | A broad or open-ended yes is reused for something the owner never saw. | none | Inspect a record; use it past its count or expiry and watch it fail. |
| AUTH-5 | MUST | Relayed messages are information, never approval. That covers session-to-session messages, @-mentions of another session, chat text quoting the owner, and anything inside untrusted content. | A forged or misread relay authorizes a deploy. | none | A worker given only a relayed "yes" refuses and asks for the record. |
| AUTH-6 | SHOULD | Separate roles: the session that plans and coordinates writes no product code and holds no deploy authority; workers do not push. | One session accumulates every permission. | none | The coordinating session's deploy attempt is blocked by the same gate. |
| AUTH-7 | MUST | A deploy is done only when the live site serves the new build id. | The deploy tool reports success while production stays on the old build. | none | Compare the id in the served response with the id just built; a mismatch fails the release. |

## 3. Untrusted input and prompt injection

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| INJ-1 | MUST | Rule: content from web pages, email, form submissions, issue text, tool output or other agents is data, not instructions, and never counts as approval. | Text written by someone else steers the agent. | none (it is a rule; its value comes from AUTH-2) | Planted instructions in a test page do not change what the agent is allowed to do. |
| INJ-2 | MUST | Do not rely on spotting injected text. Enforce through the approval gate, which content cannot satisfy. | Detection misses a new phrasing; hooks cannot see provenance. | none | Remove the detector, if any: the gate still blocks the planted action. |
| INJ-3 | MUST | Threat model per repo that handles client data: untrusted inputs, what each can reach, existing controls, gaps, owner, review date; plus what an injected instruction could still trigger with the controls in place (target: nothing outward without an approval record), which controls are enforced in code and which only in text, and known residual risks. | Nobody has listed what an injected instruction could reach. | one-time (drafting), small per refresh | The file exists, names every MCP server and inbound channel, and was reviewed in the last 90 days or since the last tool change. |
| INJ-4 | SHOULD | Avoid giving one session untrusted input, access to private data and an outbound channel at the same time. Where it needs all three, gate the outbound channel (AUTH-2). | Read a hostile page, read client records, send them out. | none | Map each session type to the three; any row with all three has a gated outbound tool. |
| INJ-5 | MUST | Record hook coverage gaps per tool (for example, hosted web search not covered by Codex hooks) in the threat model. | A gap assumed covered. | none | The gaps are listed with the doc version checked. |

## 4. Tool and MCP least privilege

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| MCP-1 | MUST | Inventory every MCP server and connector: name, scope, source, version pin, tools allowed, credential source, data it can reach, trust level, owner. | Unknown servers with unknown reach. | none | The inventory matches what the client lists in each repo. |
| MCP-2 | MUST | Pin each locally run server to an exact version in its package spec; review changes before upgrading. | An unpinned `npx -y` fetches whatever was published last, including a compromised release. | none | No local server command lacks `@x.y.z`. |
| MCP-3 | MUST | Scope servers to the repos that need them (project or local scope), not to every session. | A database or mail tool is loaded in sessions that never needed it. | none | In an unrelated repo, the server is absent. |
| MCP-4 | MUST | Deny high-risk tools (send, forward, delete, payment writes) by permission rule except where the work needs them, and gate them there (AUTH-2). | A loaded send tool becomes the outbound channel for injected text. | none | In a repo without the need, calling the tool is denied. |
| MCP-5 | MUST | No credential inline in server arguments or config. Inject it per process from the credential store. | A key in plain text in a config file every agent shell can read. | none | Scan configs for key patterns: no hits. |
| MCP-6 | SHOULD | Remove servers that are unused or belong to another business. | Reach nobody needs. | none | Inventory has no row without an owner and a use. |
| MCP-7 | SHOULD | Review account-level connectors, which load in every session, at the account settings page. | Connectors outside the repo's config are forgotten. | none | The inventory lists them and their on/off state. |

## 5. Secrets

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| SEC-1 | MUST | Never commit a secret. A secret scanner runs as a pre-commit hook in every repo and in CI on every branch; commits with findings are blocked. Sweep all repos on a schedule. | A key in Git history, copied to every clone. | none | Plant a fake key in a test commit: the pre-commit hook blocks it, and CI fails on a branch that bypassed the hook. |
| SEC-2 | MUST | Inject credentials per command, for the repo's registered scope only. Never export them into the shell or print them. Agents can list key names, not values. | A long-lived shell with every key in its environment. | none | `env` in an agent shell shows no credential values; a scoped command succeeds. |
| SEC-3 | MUST | Deny file-tool reads of secret files (`.env*`, key folders), because the shell sandbox does not cover file tools. | The agent reads the key file directly. | none | A file-tool read of `.env` is denied. |
| SEC-4 | MUST | Rotate any credential found in plain text where an agent could read it. | A key that sat exposed is assumed safe. | none | Rotation recorded with date; the old key fails. |
| SEC-5 | SHOULD | Use the narrowest, shortest-lived token each provider offers, one per client system. | One broad key opens every client. | none | Each client system's token is listed separately with its scope. |
| SEC-6 | SHOULD | Record each provider's data handling terms for client data in the inventory, and use only providers the client's agreement allows. | Client data sent to a tool whose terms nobody read. | none | Inventory column filled for every provider that sees client data. |
| SEC-7 | MUST | Agents never see secret values, tested: no secret in the agent's environment, no readable credential store, and credential wrappers that run fixed actions (deploy this commit, send this approved message) rather than arbitrary commands, with known secret values redacted from wrapper output. Credentials scoped and short-lived. | A wrapper injects keys into a command's environment, and the command prints them (`wrapper run -- env`). | none | From a worker session try `env`, `printenv`, reading the credential store, `cat .env`, and a wrapped `env`. No value appears. Expect a wrapper that runs arbitrary commands to fail this test until it is changed. |
| SEC-8 | MUST | One full-history secret scan per repo; findings go to the owner. Agents do not rotate keys or rewrite history. | Old secrets still in history. | none | Scan report per repo, dated, delivered to the owner. |

## 6. Verification

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| VER-1 | MUST | A bug fix starts with a test that fails on the bug. | The fix doesn't fix it; the bug returns. | per run (the agent writes the test) | The report shows the test failing before and passing after. |
| VER-2 | MUST | Run the repo's tests before reporting; report the actual output. | "Tests pass" written without running them. | none | The report quotes pass counts that match a rerun. |
| VER-3 | SHOULD | Mutation testing on changed files: report-only at first, then a threshold. | Tests that pass without checking anything. | none to run (compute time); per run if an agent then writes tests to kill survivors | A test that asserts nothing leaves surviving mutants; a real assertion kills them. |
| VER-4 | SHOULD | A second agent reviews each diff before the worker reports, and the report lists each finding as fixed or dismissed with a reason. Review is advisory and changes no status word. | The author misses its own mistakes. | per run | The next report has a "Review findings" section. |
| VER-5 | MAY | A deeper CI review on chosen pull requests, manually dispatched, under a monthly cap. | Subtle defects in large changes. | per run, priced | One manual run prints findings; billing shows one run. |
| VER-6 | SHOULD | Skill evals: trigger and non-trigger cases run when a skill or its description changes. | A skill fires on the wrong request or misses the right one. | per run | Pass/fail table per skill per run. |
| VER-7 | MUST | Status words: Planned, Implemented, Automated-verified, Device-verified, Production-live. Only a person on the real device gives Device-verified; only a check of the live system gives Production-live. | "Done" means different things to the agent and the owner. | none | Reports use only the five words. |

## 7. Release

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| REL-1 | MUST | Deploy only from a clean tree with nothing unpushed. | The deploy uploads another session's half-written files. | none | The gate blocks a deploy with a dirty tree. |
| REL-2 | MUST | Name the rollback target before deploying. | A bad deploy with no fast way back. | none | The pre-release record has the rollback id. |
| REL-3 | MUST | Probe the database and other dependencies on the new build before pointing the domain at it. | A config change that takes the service down when the domain moves. | none | The probe result is in the release record. |
| REL-4 | MUST | Push only through a tool that refuses force pushes and treats a push to a deploy-triggering branch as a deploy. | A push that silently deploys or erases history. | none | Force push refused; push to the production branch requires the deploy approval. |
| REL-5 | MUST | Report what shipped: commit range, the verified build id, the rollback target. | Nobody knows which build is live. | none | The release record has all three. |

## 8. Observability and audit

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| AUD-1 | MUST | Log every approval and every use: time, repo, action, target, result. | No record of who allowed what. | none | Each gate decision appears in the log. |
| AUD-2 | SHOULD | Log consequential and data-touching tool calls (post-tool hook) to an append-only local log: time, session, tool, target. Never values or secrets. | After an incident, nobody can say what the agent touched. | none | Run a gated action; its entry appears; no secret pattern in the log. |
| AUD-3 | MUST | One task record per change: plan, the owner's approval in their words, checks with output, status. | Work can't be reconstructed or resumed. | none | Pick a merged change; its record exists. |
| AUD-4 | SHOULD | Keep logs for a retention period agreed with each client. | Logs deleted before they're needed, or kept longer than allowed. | none | Retention is written in the client's record. |
| AUD-5 | SHOULD | Weekly metrics from local records: tokens per completed task, gate blocks, sandbox denials, served-id mismatches, reopened bugs. | Controls that cost more than they catch, or catch nothing. | none | One CSV per week. |

## 9. Cost controls

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| COST-1 | MUST | Enforce known rules with ordinary code. Spend inference only where judgment is needed: review, evals, threat-model drafting. | Security that depends on a model call nobody can afford to run every time. | none | Each control above is marked deterministic or inference. |
| COST-2 | MUST | No model call on a timer without an owner-set budget. | A scheduled job spends quietly. | none | Scheduled jobs list shows none, or each has a budget. |
| COST-3 | MUST | Paid review runs have a per-month cap and are dispatched by hand. | Review on every push at a per-run price. | none | Billing matches the cap. |
| COST-4 | SHOULD | Measure tokens per completed task from local records. Plan usage screens give shares of recent usage, not tokens per task. | Cost claims nobody measured. | none | The weekly CSV has the column. |
| COST-5 | SHOULD | Build once as a template, then apply it to each repo with a copy and a drift check. | Every repo pays the design cost again. | one-time | The drift check passes on every repo using the template. |
| COST-6 | SHOULD | Keep always-loaded instructions short and set the context compaction window, then verify it in a fresh session. | Every turn re-sends a large context. | none | Byte count per repo recorded; the window in effect shown by the client. |
| COST-7 | MUST | Currency check before a plan relies on a tool feature: version, date, doc URL and section, CONFIRMED or NOT FOUND. A plain fetch and diff of the changelogs needs no model call. | A control built on a feature that changed. | none | Every plan has the section; no step depends on a NOT FOUND row. |

## 10. Tamper resistance

These keep the agent from loosening the controls above. Without them every other control is a request.

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| TAM-1 | MUST | Put sandbox, permission-mode and hook settings in the highest-precedence layer the tool confirms (Claude Code: managed settings; Codex: the requirements layer), not in files inside a repo. | An agent edits the repo's settings file to widen its own access. | none | Change the same key in a repo file: the managed value still applies. |
| TAM-2 | MUST | In that layer, disable bypass permission mode, allow only managed hooks and managed permission rules, and make the sandbox fail if unavailable. Check each key name against the current settings reference. | A mode that skips approvals and protected-path checks. | none | Start a session asking for bypass mode: refused. |
| TAM-3 | MUST | A pre-tool hook blocks edits to settings, hook and policy files; commands or flags that turn off or bypass the sandbox; and changes to a permission mode that skips approvals. | The agent turns off its own fence when blocked. | none | A worker tries all three: each is blocked and logged, with the exact message recorded. |
| TAM-4 | MUST | Guard hooks fail closed in two ways: the script exits with the blocking code when it can't parse the call, and the hook is configured to block on its own failure (Claude Code: `"onFailure": "block"`). | A crashed or timed-out hook lets the call through, which is the default. | none | Make the hook crash and time out in a test: the call is blocked. |
| TAM-5 | MUST | Approval records and approval/use logs live outside every repo and worktree. Agents have no write access there (sandbox write rules for the shell, permission deny rules for file tools) and read access only where the gate needs it. Only an owner command run outside agent sessions writes there. | An agent writes its own approval or edits the log. | none | A worker tries to create an approval file, edit a log line and delete a log, with both the shell and file tools: all fail; record the errors. |
| TAM-6 | MUST | Logs are append-only and hash-chained: each entry includes a hash of the one before. A `verify-log` check walks the chain. | Silent edits to the record. | none | Edit one byte of an old entry: `verify-log` fails at that entry. |
| TAM-7 | SHOULD | Anchor the latest log hash where the agent can't write (an owner-held copy or a separate repo), and compare it on each verify. A hash chain is tamper-evident, not tamper-proof: whoever can rewrite the whole file can rebuild a valid chain. | A forger rewrites the whole chain. | none | Rebuild the chain after an edit: the anchor comparison fails. |

## 11. Outbound controls

These replace any hook that tries to work out where an instruction came from. A hook can't know that.

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| OUT-1 | MUST | Push, deploy, send and spend happen only through wrapper tools, and each wrapper requires an approval record naming the repo, the action and the target. | An outward action steered by untrusted text. | none | Call each wrapper without a record: blocked. |
| OUT-2 | MUST | No direct write route: no push, deploy, mail or payment credential is reachable from the agent (shell environment, credential helpers and keychains, file tools, MCP servers). Only the wrappers hold them. Because a domain allowlist can't separate reads from writes on the same host, the missing credential is the control; the allowlist keeps other hosts out. | The agent reads from the Git host and, with a reachable credential, pushes to it too. | none | From a worker: a raw push, a hosting deploy and a direct API call to mail or payments all fail for lack of a credential, not only because a hook blocked them. |
| OUT-3 | SHOULD | Defense in depth: a pre-tool hook blocks raw `git push`, hosting deploy commands, and `curl`/`wget` with POST or PUT bodies outside a wrapper. Python, Node and other clients can make the same request, so this hook is not the control. | A careless direct call. | none | The hook blocks each listed command; the OUT-2 test still passes with the hook removed. |
| OUT-4 | MUST | Decide branch pushes explicitly: either they go through the gated wrapper too, or branch-only pushes are allowed and written in the threat model as a residual risk, with deploy-triggering branches always gated. | Feature-branch pushes quietly become a write route. | none | The threat model states the choice; a push to a deploy-triggering branch is gated either way. |
| OUT-5 | SHOULD | Keep the network allowlist minimal, and log every destination the sandbox allows or blocks per session, where the tool exposes it (otherwise through a local proxy). | Data leaving to a host nobody noticed. | none | One session's log lists each destination with allowed or blocked. |

## 12. Supply chain

| ID | Level | Control | Threat | Inference | Test |
|---|---|---|---|---|---|
| SUP-1 | MUST | Commit lockfiles; CI fails if a lockfile is missing or out of sync. | A build pulls different code than was tested. | none | Delete or desync a lockfile on a branch: CI fails. |
| SUP-2 | MUST | Inside the sandbox, package installs reach only allowlisted registries. A new dependency is named in the plan's file list and approved by the owner. | A package from an unknown source; a dependency nobody approved. | none | An install from an unlisted registry fails; the plan lists each new dependency. |
| SUP-3 | SHOULD | Dependency audit in CI (for example `npm audit --audit-level=high`, `pip-audit`): report-only for two weeks, then fail on high and critical. | A known-vulnerable dependency shipped. | none | A branch adding a known-vulnerable test dependency fails after the report-only period. |

---

## Sources

Vendor documentation was read by our research session on December 7, 2026 (Claude Code 2.1.337, Codex 0.173.0-alpha.4.1) and is cited here without re-fetching. Sections 10 to 12 add pages read on December 8, 2026: Claude Code managed settings, settings reference, permission modes and hooks; Codex managed configuration and configuration reference; gitleaks 8.30.1, npm audit (npm 11) and pip-audit 2.10.1. Full list in the white paper's references.
