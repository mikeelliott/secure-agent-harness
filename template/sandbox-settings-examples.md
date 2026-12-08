# Sandbox and permission settings: examples

**Checked against:** Claude Code 2.1.337 and Codex 0.173.0-alpha.4.1, using these documentation pages as read on December 7, 2026:

- Claude Code: `code.claude.com/docs/en/sandboxing` ("What the sandbox restricts", "What runs outside the sandbox", "Configure sandboxing", "Turn off the retry with strict sandbox mode", "Protect credentials"); `…/permissions` ("MCP"); `…/hooks`; `…/mcp` ("MCP installation scopes").
- Codex: `developers.openai.com/codex/sandboxing` ("Configure defaults"); `…/codex/config-reference` (`sandbox_workspace_write.*`, `features.network_proxy`); `…/codex/hooks` ("Tool coverage").

The managed-settings, guard-hook and Codex requirements sections below were checked on December 8, 2026 against: `code.claude.com/docs/en/managed-settings` ("Deploy a managed settings file", "Compose every managed source"); `…/settings-reference` (key index); `…/permission-modes` ("Protected paths"); `…/hooks` ("Exit code output", "Block the action when a hook fails"); Codex "Managed configuration" and the configuration reference (served from learn.chatgpt.com after a redirect).

These are starting points, not tested configurations. Key names were taken from the docs on that date and have not been run on a machine in this form. Check every key against the current page before use, then run the tests in the spec (ISO-1 to ISO-6, SEC-3, MCP-4). Settings files are strict JSON, so the notes are outside the code blocks.

## Claude Code: `settings.json` (user level, or a repo's `.claude/settings.json`)

```json
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false,
    "network": {
      "allowedDomains": [
        "registry.npmjs.org",
        "pypi.org",
        "files.pythonhosted.org",
        "github.com",
        "api.github.com",
        "*.githubusercontent.com"
      ]
    },
    "filesystem": {
      "denyRead": ["~/.ssh", "~/.aws", "~/.config/gcloud"]
    }
  },
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)",
      "Edit(~/.claude/settings.json)",
      "Edit(./.claude/settings.json)",
      "mcp__<mail-server>__send_message",
      "mcp__<mail-server>__forward",
      "mcp__<payments-server>__<write-tool>"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "python3 <path>/action-gate.py" }]
      },
      {
        "matcher": "mcp__.*",
        "hooks": [{ "type": "command", "command": "python3 <path>/action-gate.py" }]
      }
    ]
  }
}
```

Notes:

- **The sandbox wraps shell commands only.** File tools (Read, Edit, Write), web fetch, hooks and local MCP servers run outside it. The `permissions.deny` rules carry the file-tool side (spec ISO-3, SEC-3). Hooks and local servers run with your full access, so review them as code.
- **Network starts empty.** Add only the hosts your work needs: your hosting API, your database provider's API, your package registries. Test each one.
- **Reads default to most of the machine.** `denyRead` narrows that. If your credential wrapper reads a folder of env files, decide whether the sandbox may read it (the wrapper works inside the sandbox) or not (run the wrapper outside, which is weaker). Write the choice in the threat model.
- **`allowUnsandboxedCommands: false`** is the strict profile for client systems: no "retry outside the sandbox" prompt. For an internal repo you may leave it on at first and watch what gets blocked.
- **Do not add `excludedCommands` on client systems.** Each exclusion runs that command unsandboxed.
- The deny entries on the settings files stop the agent from loosening its own fence with its file tools (ISO-6). Pair them with a hook that blocks shell edits to the same files.
- `action-gate.py` is your pre-tool hook for push, deploy, send and spend. It must fail closed and pass only with an unused approval record created outside the agent (AUTH-2 to AUTH-4). Exit code and output format: see the hooks page.
- Version-pin local MCP servers in their own command line (`npx -y <pkg>@1.2.3`); there is no client setting for it.

## Claude Code: managed settings (the layer agents can't edit)

Put the sandbox, permission-mode and hook settings here rather than in a repo (spec TAM-1, TAM-2). On macOS the file is `/Library/Application Support/ClaudeCode/managed-settings.json`, which needs administrator rights to change. The docs say managed settings apply above every other level.

```json
{
  "allowManagedHooksOnly": true,
  "allowManagedPermissionRulesOnly": true,
  "permissions": {
    "disableBypassPermissionsMode": "disable",
    "deny": [
      "Edit(<approvals-folder>/**)",
      "Write(<approvals-folder>/**)",
      "Edit(<logs-folder>/**)",
      "Write(<logs-folder>/**)"
    ]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write|Bash",
        "hooks": [{
          "type": "command",
          "command": "<owner-path>/guard-hook",
          "onFailure": "block"
        }]
      },
      {
        "matcher": "Bash|mcp__.*",
        "hooks": [{
          "type": "command",
          "command": "<owner-path>/action-gate",
          "onFailure": "block"
        }]
      }
    ]
  }
}
```

Notes:

- The docs list `allowManagedHooksOnly` and `allowManagedPermissionRulesOnly` as managed-scope keys. With them on, the hooks and permission rules in this file are the only ones that count, so put the full deny list and hook list here, not in repo files.
- `disableBypassPermissionsMode`: the key name is confirmed; the value shown (`"disable"`) was not confirmed in this check and must be checked against the current settings reference. Bypass mode allows writes to protected paths (`.claude`, `.git`, `.mcp.json` and others) without a prompt, so it must be off.
- `failIfUnavailable` and `sandbox.network.strictAllowlist` are listed in the settings reference; read their entries before relying on them.
- **`onFailure: "block"` matters.** By default a command hook that crashes, times out or exits with a code other than 2 does not block, and the tool call goes ahead. `onFailure: "block"` (Claude Code 2.1.295 or later) makes a failure block. The script must also exit 2 itself when it can't parse a call.
- Approvals and logs live in folders outside every repo. Deny file-tool writes there (above) and leave them out of the sandbox's write paths, so the shell can't write them either (TAM-5).

### What the guard hook blocks (outline, not code)

On each call, read the tool name and input. If anything can't be parsed, exit 2. Block (exit 2, with a reason on stderr) when:

- an Edit or Write targets a settings, hook, policy, approval or log file;
- a Bash command edits, moves or deletes those files, or contains a flag or setting that turns the sandbox off, skips permissions or changes permission mode;
- a Bash command is a raw `git push`, a hosting deploy command, or `curl`/`wget` sending a body (POST, PUT), outside the wrapper tools.

The last item is defense in depth. Python, Node and other clients can send the same request, so the real control is that no push, deploy, mail or payment credential is reachable from the agent (spec OUT-2). Log every block with the time, session, tool and reason, and never log values.

## Codex: `config.toml`

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"

[sandbox_workspace_write]
network_access = false
# writable_roots = []   # add only folders the task must write outside the workspace

# Experimental and off by default as of the docs above. Trial only with
# the owner's yes, on an internal repo first:
# [features]
# network_proxy = true
```

Notes:

- `network_access` is on or off. With it off, commands that need a registry fail; run installs in a separate, deliberate step rather than turning network on for the whole session.
- A domain allowlist (`features.network_proxy`) was experimental and off by default on the date checked. Don't rely on it for a client system until it isn't.
- Codex PreToolUse hooks cover shell, apply_patch and MCP calls, not hosted tools such as web search. List that gap in the threat model.
- Gate send and deploy tools: connectors that can send or deploy should require approval (`approve`) or be removed from the profile used for client repos. An approval prompt is a click, not an approval record. The stronger control is that the connector isn't in the client-repo profile at all.

## Codex: the admin layer

The Codex docs describe `requirements.toml` as "admin-enforced constraints that users can't override," and `managed_config.toml` as managed defaults (on macOS and Linux, `/etc/codex/`). Put the sandbox and approval policy in the requirements layer (spec TAM-1).

```toml
# /etc/codex/requirements.toml  (key names to verify; see notes)
allowed_sandbox_modes = ["read-only", "workspace-write"]
allowed_approval_policies = ["on-request", "untrusted"]
```

Notes:

- **Check before use.** The managed-configuration page we read lists `allowed_sandbox_modes` (marked as intended for legacy deployments) and `allowed_approval_policies`, alongside newer keys such as `allowed_permission_profiles` and `default_permissions`. The sandboxing page didn't mention them. Read the current requirements reference and use the keys it recommends.
- **NOT FOUND:** whether a session or a `-c` flag can override a value set only in the user's `config.toml`. The docs we read didn't say. Until it's confirmed, don't count on `config.toml` alone to hold a policy.
- Test it: start a session with `-c sandbox_mode="danger-full-access"` (or the equivalent flag) and confirm the requirements layer refuses it.
