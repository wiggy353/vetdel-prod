# Claude and Codex Handoff Workflow

GitHub pull requests are the asynchronous mailbox between coding agents. Pull request comments preserve the conversation, and commit SHAs bind every message to an exact version of the code.

## Labels

Only one routing label should be present at a time:

| Label | Meaning | Next owner |
| --- | --- | --- |
| `agent:codex-review` | Implementation is ready for independent review | Codex |
| `agent:claude-changes` | Review found changes that must be addressed | Claude |
| `agent:ready` | Review passed for the referenced commit | User |
| `agent:blocked` | Progress requires a user decision or unavailable dependency | User |

When changing state, remove the old routing label and apply the new one. Labels route work; comments carry the actual message.

## Implementation handoff

After pushing a coherent implementation commit, the implementing agent must:

1. Run the relevant tests, linting, build, and/or manual checks available for the change.
2. Update the pull request description if its scope or behavior changed.
3. Post a new top-level pull request comment using this exact structure:

```md
## Agent handoff

- From: Claude
- To: Codex
- Role: implementation
- Commit: <full commit SHA>
- Status: READY_FOR_REVIEW

### Completed

- <specific change>

### Verification

- `<command or check>`: <passed, failed, or not run with reason>

### Review requested

- <specific risk, behavior, or files to examine>

### Known concerns

- None, or <specific concern>
```

4. Replace the current routing label with `agent:codex-review`.
5. Stop making changes to the PR branch until Codex responds, unless the user redirects the task. If the branch changes, post a replacement handoff for the new head SHA.

## Codex review

When asked to check for messages, Codex must find open pull requests labeled `agent:codex-review`, read the entire current conversation, and confirm that the newest handoff SHA equals the PR head SHA.

Codex then reviews the diff and relevant surrounding code and runs proportionate verification.

If changes are required, Codex must submit a pull request review or top-level comment with actionable findings, then post this summary:

```md
## Agent review handoff

- From: Codex
- To: Claude
- Role: review
- Reviewed commit: <full commit SHA>
- Status: CHANGES_REQUESTED

### Findings

- <severity> — `<path:line>` — <problem, impact, and expected correction>

### Verification

- `<command or check>`: <result>

### Re-review requirements

- Address every finding and post a new implementation handoff for the new head SHA.
```

Codex then replaces `agent:codex-review` with `agent:claude-changes`.

If no material issues remain, Codex posts:

```md
## Agent review handoff

- From: Codex
- To: User
- Role: review
- Reviewed commit: <full commit SHA>
- Status: READY

### Result

- No material findings.

### Verification

- `<command or check>`: <result>

### Residual risks

- None, or <anything not verified>
```

Codex then replaces `agent:codex-review` with `agent:ready`. This is a review result, not permission to merge.

## Claude response to review

When asked to check for messages, Claude must find open pull requests labeled `agent:claude-changes`, read every unresolved finding, make and verify the requested corrections, push a new commit, and post a new implementation handoff for the new full SHA. Claude then replaces `agent:claude-changes` with `agent:codex-review`.

Claude must explicitly identify any finding it believes should not be implemented and explain why. It must not silently omit a requested change.

## Blocked state

If either agent needs a product decision, credential, external approval, or scope expansion, it posts:

```md
## Agent blocked handoff

- From: <Claude or Codex>
- To: User
- Commit: <full commit SHA, if applicable>
- Status: BLOCKED

### Decision needed

- <one concrete question and the relevant tradeoff>
```

The agent then replaces the routing label with `agent:blocked`.

## Short prompts for the user

Prompt Codex with:

> Check the VetDel GitHub repository for pending agent handoffs. Follow `AGENTS.md` and `.github/AGENT_WORKFLOW.md`, and handle every open PR currently routed to Codex.

Prompt Claude with:

> Check the VetDel GitHub repository for pending agent handoffs. Follow `AGENTS.md` and `.github/AGENT_WORKFLOW.md`, and handle every open PR currently routed to Claude.

## Safety rules

- Never infer approval to merge, deploy, delete branches, or rewrite history.
- Never review an uncommitted local state as though it were the handed-off GitHub commit.
- Never mark a PR ready when required checks are failing or material findings remain unresolved.
- If two handoffs conflict, the newest comment tied to the current PR head SHA wins.
