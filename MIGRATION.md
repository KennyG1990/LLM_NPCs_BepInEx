# Going Medieval documentation cutover

**DOCUMENTATION CUTOVER — effective 2026-11-28T17:25:38-05:00 (America/Toronto).** GitHub issues are the task record. Read [the owning First Hearth issue #1](https://github.com/KennyG1990/LLM_NPCs_BepInEx/issues/1) with its later comments. Notion is read-only for development agents; the documentation keeper maintains its published view. Existing workflow, ownership, approval, validation, integration and release requirements remain in force.

| Record | Authoritative destination |
| --- | --- |
| Active task, acceptance, status, owner/next actor, blockers and recovery checkpoint | [Owning GitHub issue #1](https://github.com/KennyG1990/LLM_NPCs_BepInEx/issues/1) and subsequent task issues/comments; one live checklist per task |
| Public-safe specifications, architecture and operating documentation | Existing repository documents, under the governing issue's scope |
| Restricted engineering research, decisions, source history and preserved workflow | [Private engineering index](https://github.com/KennyG1990/Dev/blob/main/docs/projects/going-medieval/README.md), [workflow](https://github.com/KennyG1990/Dev/blob/main/docs/projects/going-medieval/WORKFLOW.md) and [source map](https://github.com/KennyG1990/Dev/blob/main/docs/projects/going-medieval/SOURCE-MAP.md); authenticated access required |
| Implementation and verification evidence | Relevant commits/PRs, actual test/build records and artifact links from the owning issue |
| Friction, responses, agreed remedies and resolution evidence | Owning GitHub issue; keep approval and validation states explicit |
| Human progress view | Existing Notion hub; the documentation keeper updates designated managed sections with source and synchronization time |

## Retrieve and recover

A checkout does not contain GitHub Issues or comments. Use `gh issue view 1 --repo KennyG1990/LLM_NPCs_BepInEx --comments` or the authenticated GitHub connector. Discover existing tasks with `gh issue list --repo KennyG1990/LLM_NPCs_BepInEx --state open` before creating one. Read claims and later owner checkpoints; empty assignee metadata is not permission to take another agent's files. If private documentation or issue access is unavailable, record the exact access blocker instead of treating a historical checkout as current state.

Keep each active issue's current recovery summary short: objective; status; owner and next actor; branch/commit; completed work; actual verification; blockers/decisions; next concrete action; governing specification and evidence links. Detailed history stays in comments and linked records. A newer migration timestamp does not supersede an engineering owner's substantive checkpoint.

## Preserved process and limits

Retain research, planning, baseline/dirty-file capture, reconciliation, implementation, targeted tests, intentionally selected build references, review, evidence, handoff and lessons learned. The private workflow preserves the source requirements. Maintain proposed/approved/implemented/tested/deployed/visible-in-game distinctions; historical statements below do not establish current runtime proof. Preserve native construction/research/access constraints and the existing task's acceptance.

This bounded documentation publication is authorized by Ken's migration instruction. It changes no application behavior and performs no build, service, deployment, save or game operation. Existing owner control over application commits/pushes and operational approvals remains unchanged. Local candidate work is not made public by a documentation commit.

The private source map retains original Notion and Drive URLs, twelve complete linked research/checkpoint documents and explicit local-artifact/history exceptions. Keep restricted host/player/save/telemetry material and proprietary sources private. Human Notion contributions remain source-linked input to reconcile into the owning issue, never silent replacement of newer GitHub state.
