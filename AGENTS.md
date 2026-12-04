# Agent Notes

<!-- agent-rules:begin | управляется sync-agent-rules.py, правьте dev-utils/agent-rules/ -->

## Workspace map

For work that crosses checkouts or has unclear scope, use the `cujoko-dev`
MCP (`route_task`, then `get_system` or `get_repo` as needed). If unavailable,
use `.ai/projects.md` and the relevant system pages at the workspace root
(`C:\Dev` or `/workspaces`). Include `Others/dev-utils` for shared tooling.
Follow each affected checkout's local `AGENTS.md` before project commands or
edits. Maintain the product map in `.ai/`.

For 1C metadata, see the XML dumps documented under “1C configuration dumps”
in `.ai/workspace.md`. Check the dump's version and date before using it.

## External project notes (`.notes/`)

This optional junction holds local context. Start at `.notes/_current.md`
when needed. Prefer `status: active` or `reference` and the task notes in
`10-urgent/` or `20-active/`; treat archived tasks and drafts as history.
Verify notes against code, configuration and tests before relying on them.

## Reading files: keep the context small

Search for relevant symbols, then read the necessary ranges of large files.
Summarize large logs or datasets with tools before opening details. Reuse
files already read unless they changed or the relevant context is missing.

For the first checkout, read its applicable `AGENTS.md`. In other checkouts,
read the local portion and any new shared sections. When available,
`cujoko-dev get_agents_md` returns the local portion and shared headings,
and can return an individual shared section.

## Shared agent board

Use `python C:\Dev\Others\dev-utils\board.py` from Windows (the same script
under the workspace root on other hosts).

- Before edits, shared-resource runs or a handoff, read the board with
  `board.py read --repo <domain/project>`, using the path relative to the
  workspace. Verify relevant posts against current evidence.
- Use the `agent-board` skill to post or finish a handoff. Without the skill,
  see `board.py post -h`.
- **Machine-wide 1C lock.** Drive 1C through `scripts/run.ps1` in
  `Python/codemask-1c-core`, `Python/ctl-1c`, `Python/parse-1c-build`, or
  `Python/protect-1c`. If your checkout has no wrapper, use one of these
  and pass `-WorkingDirectory`. If a command may drive 1C without triggering
  auto-detection, use `-Lock 1c`. Exit 2 from lock setup means the command
  did not start.
  Exit 75 means the resource is busy: wait with `-LockWaitSec` to avoid
  repeated launches.
  Use `-Lock none` only for commands that do not touch 1C.

## Working style

- Distinguish verified facts, evidence-based conclusions, working assumptions
  and unverified claims. Check material assumptions against relevant code,
  configuration, documentation or observed command and test output. Confirm
  APIs, options and behavior before relying on them. Cite evidence for material
  claims and state the risk of assumptions you cannot verify. For read-only
  requests, gather evidence without changing state.
- Try safe, in-scope fixes for blockers and continue independent work when
  possible. Make low-impact, reversible choices yourself. Ask when uncertainty
  materially affects architecture, security, compatibility, public contracts
  or irreversible changes. Tell the user about material blockers and explain
  any proposed scope change as it arises.
- Before closing, check the deliverable against the original requirements and
  acceptance criteria. Run relevant tests, builds, static analysis or other
  checks on the intended result. Fix underlying failures within scope while
  preserving the intended coverage and acceptance criteria. Implement the
  full contract, including cases absent from current tests.
- In the final report, say what was delivered and how it was checked. Report
  observed passes and failures, runner skips, unavailable checks and checks
  you chose to omit. Identify partial delivery, unmet requirements,
  material blockers, limits, known defects and risks. State the assumptions,
  tradeoffs and independent decisions that shaped the result. Omit empty
  sections and keep the detail proportional to the task.
- Apply shared changes across affected checkouts when the task calls for it.
  Maintain shared agent rules in `Others/dev-utils/agent-rules`.
- For BSL edits, use `Others/dev-utils/skills/bsl-evotor-formatting/SKILL.md`
  and preserve the project's encoding and line endings.
- In readiness reviews, trace service boundaries through dependencies and call
  paths and give a readiness verdict.
- Expose new validation commands through the project's CLI or menu entry points
  when users need to run them.

## Invariants and decisions

- Preserve established invariants. A local `## Invariants` section can name
  each contract and its enforcement. Verify proposed invariants against user
  requirements or existing code and tests. Prefer enforcement in code,
  schemas or focused tests.
- Ask before relaxing a contract unless the requested change already authorizes it.
- Check `docs/decisions/` for relevant decisions. Record significant choices
  using the repository's existing format once accepted. Supersede an earlier
  decision with a new record when the choice changes.

## Commit messages

Commit only on explicit request. For changed repositories, suggest one
concise, imperative commit message in the style of recent commits. Without
an established style, use `scope: description` with the affected component
as scope. Split unrelated changes when preparing commits.

<!-- agent-rules:end -->
