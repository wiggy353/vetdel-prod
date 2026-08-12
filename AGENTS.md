# VetDel Agent Instructions

These instructions apply to every coding agent working in this repository.

## Start of every task

1. Read `.github/AGENT_WORKFLOW.md` before changing code or reviewing a pull request.
2. Check the current branch, working tree, open pull requests, and agent handoff labels/comments.
3. If the user asks you to "check for messages" or "check agent handoffs," inspect open pull requests with either `agent:codex-review` or `agent:claude-changes`. Do not rely only on the local checkout.
4. Treat the commit SHA in the newest valid handoff as the exact version to review. If the PR head has moved, request or create a fresh handoff before reviewing.

## Change and review boundaries

- Use a feature branch and pull request for implementation work. Do not commit implementation work directly to `main`.
- Do not overwrite, discard, or silently rework another agent's uncommitted changes.
- The implementing agent must test its work and post a structured handoff comment before requesting review.
- The reviewing agent must inspect the diff and relevant surrounding code, run appropriate verification when possible, and report actionable findings with file and line references.
- A reviewer must not approve its own implementation unless the user explicitly requests a self-review.
- Do not merge a pull request unless the user explicitly asks for it.
- Never use labels alone as evidence of review state; confirm the newest handoff/review comment and its commit SHA.

## Roles

- Claude normally implements changes and responds to requested changes.
- Codex normally performs independent review and verification.
- Either agent may take the other role when the user explicitly asks, but must identify its role in every handoff or review comment.

## Source of truth

The pull request conversation is the source of truth for active work. This file and `.github/AGENT_WORKFLOW.md` define the durable process; do not create rotating status files or store an active conversation in the repository tree.
