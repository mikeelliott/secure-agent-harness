# MCP and connector inventory

Owner: <person>    Updated: <date>    Client tool versions: <Claude Code x.y.z, Codex x.y.z>

One row per server or connector, in every tool you use. A server with no owner and no current use gets removed. Never write a credential value here; name where it comes from.

| Server | Tool(s) | Scope (user / project / local / account) | Repos | Source (package, URL) | Version pin | Tools allowed | Tools denied | Credential source | Data it can reach | Provider data terms reviewed | Trust (first-party / vendor / local / other business) | Owner | Last reviewed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| <db-server> | Claude Code | local | <one repo> | `npx -y <pkg>@1.2.3` | 1.2.3 | read queries | schema changes, deletes | credential store, per process | <tables> | <yes/no, date> | vendor | <name> | <date> |
| <mail connector> | Claude Code | account | all | account connector | n/a | search, read, draft | send, forward, trash | account sign-in | mailbox | <yes/no> | first-party | <name> | <date> |

## Checks

- [ ] Every locally run server has an exact version in its package spec.
- [ ] No credential appears in server arguments or config files (scan for key patterns).
- [ ] Each server is scoped to the repos that use it; none is user-wide without a reason written here.
- [ ] Send, delete and payment-write tools are denied by permission rule except where a repo needs them, and gated there.
- [ ] Account-level connectors are listed, because they load in every session.
- [ ] Each server that sees client data has its provider's data terms reviewed.
- [ ] The inventory matches what each client lists (for example `/mcp` in each repo) on the date above.
