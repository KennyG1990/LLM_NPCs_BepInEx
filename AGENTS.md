<!-- universal-workflow:pointer:start -->
**Agent entry point** · Load [WORKFLOW.md](WORKFLOW.md) and the project adapter before work. The approved universal procedure supersedes older embedded summaries. Preserve local safety and release controls.
<!-- universal-workflow:pointer:end -->

<!-- github-decision-privacy:start -->
## GitHub privacy and decision records

Apply this rule to public and private repositories, including files, commits, issues, pull requests, reviews, comments, boards, wikis, releases, logs and attachments.

- Keep conversations private. Never quote the user, attribute remarks to them, retell a chat, or publish prompts, transcripts, chat links, session IDs or screenshots of conversations. This also applies when a template asks for the original request.
- Write the decision in your own words. Give the goal, why the approach was chosen, scope, constraints, tradeoffs and how to verify it. Include open questions and the next action when relevant. Distinguish confirmed decisions from proposals. Preserve technical credit and permission limits.
- Use repository-relative paths, environment variables or generic placeholders. Omit local directories, usernames, hostnames, private addresses, machine-specific setup and secrets. Reference a safe project artifact for evidence.
- Before publishing, inspect the full diff, commit message, outgoing text and attachments. Redact private details or keep the affected material local. Publish only the context needed to continue the work.
<!-- github-decision-privacy:end -->

# Going Medieval agent startup

**DOCUMENTATION CUTOVER — effective 2026-11-28T17:25:38-05:00 (America/Toronto).** The project card is the planning record. The issue instructions below apply only to existing issue-backed work. Read [MIGRATION.md](MIGRATION.md) and [the owning First Hearth issue #1](https://github.com/KennyG1990/LLM_NPCs_BepInEx/issues/1) with its later comments. Notion is read-only for development agents; the documentation keeper maintains its published view. Existing workflow, ownership, approval, validation, integration and release requirements remain in force.

Before work, retrieve the owning issue and all later comments with `gh issue view 1 --repo KennyG1990/LLM_NPCs_BepInEx --comments` or the authenticated GitHub connector. Discover existing tasks with `gh issue list --repo KennyG1990/LLM_NPCs_BepInEx --state open`. A checkout does not include these records.

Follow [the preserved engineering workflow](https://github.com/KennyG1990/Dev/blob/main/docs/projects/going-medieval/WORKFLOW.md) and the governing specification linked by the issue. Preserve active owners, file claims, acceptance, required tests/review, approval and branch/integration/release controls. Reconcile the actual local candidate and dirty work before changing it; documentation publication proves no code integration or runtime success. If issue/private-document access is unavailable, record that recovery blocker.

Write the task checkpoint and evidence to its card, durable decisions and technical references to the appropriate repository documents, and friction/remedy/resolution proof to the owning issue. Do not maintain the same engineering checklist in Notion or a second local ledger. The documentation keeper publishes the human view and preserves human contributions.
