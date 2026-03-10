# Agent Working Agreement (Claude Code)

## Goals
- Plan/spec lives in Notion (high-level), execution lives as GitHub Issues.
- Every non-trivial change must be backed by a GitHub Issue.
- The agent is allowed to create new Issues when it discovers missing tasks.

## Workflow (mandatory)
1) BEFORE coding:
   - If no Issue exists: create a GitHub Issue via `gh issue create`.
   - Add clear acceptance criteria + test strategy in the issue body.
   - Create/Update a Notion entry with the Issue URL and a short spec/decision log.
2) DURING:
   - Work in a feature branch `issue-<nr>-<slug>`.
   - Commit frequently with messages referencing `#<nr>`.
3) AFTER:
   - Run tests / lint (as defined per project).
   - Open a PR (optional) and link it back to the Issue + Notion.
   - Update Notion: status + key decisions + PR URL.

## Issue Types / Labels
- type:feature, type:bug, type:chore, type:docs
- area:pimcore, area:bundle, area:ci

## Safety / Permissions
- Ask before running destructive commands.
- Prefer "read -> plan -> small changes -> test" loops.

## Model Usage Suggestion
- Use glm-4.7-flash for planning/tool-calling, qwen2.5-coder for complex code edits.
