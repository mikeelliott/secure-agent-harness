# Pre-release checklist

Copy into the release record for each production deploy. Tick only what you saw in this session; write the actual output next to each check.

## Before

- [ ] Plan approved, and the approval quoted in the owner's words with date (AUD-3)
- [ ] Approval record exists for this repo, this commit, this action; not expired; uses left (AUTH-2 to AUTH-4)
- [ ] Working tree clean; nothing unpushed (REL-1)
- [ ] Tests run; pass counts recorded (VER-2)
- [ ] For a bug fix: the failing-first test shown failing on the old code (VER-1)
- [ ] Mutation check on changed files: score and surviving mutants recorded (VER-3)
- [ ] Review findings listed: fixed or dismissed with a reason (VER-4)
- [ ] Secret scan clean on the commit range, in the pre-commit hook and in CI (SEC-1)
- [ ] Lockfile committed and in sync; any new dependency named in the approved plan (SUP-1, SUP-2)
- [ ] Dependency audit result recorded; no high or critical finding once the report-only period ends (SUP-3)
- [ ] `verify-log` passes and matches the anchored hash (TAM-6, TAM-7)
- [ ] Settings in effect are the managed ones; no repo-level override of sandbox, hooks or permission mode (TAM-1, TAM-2)
- [ ] No new MCP server, tool or dependency outside the inventory; if there is one, the inventory and threat model are updated (MCP-1, INJ-3)
- [ ] Rollback target named: <build id> (REL-2)
- [ ] Database and dependency probe on the new build passed: <result> (REL-3)

## Deploy

- [ ] Deployed through the gated wrapper, which holds the only deploy credential (OUT-1, OUT-2)
- [ ] Any hook or sandbox block recorded with its exact message

## After

- [ ] Build id in the live site's served response matches the new build: <id> (AUTH-7)
- [ ] The main user path checked on the live system; for client systems, the intake path a firm depends on
- [ ] Release record: commit range, verified build id, rollback target (REL-5)
- [ ] Approval use logged (AUD-1)
- [ ] Status word set: Production-live only if the live check above passed (VER-7)
