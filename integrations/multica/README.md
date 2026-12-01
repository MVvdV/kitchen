# Multica integration

Use this guide to apply the [workflow](../../workflows/README.md) in Multica. Resolve the symbolic handlers in the blueprint to the intended workspace agents or members. The blueprint is a review document and does not apply itself.

## Wiring

Apply the [agent roster and peer dispatch rules](agent-setup.md). Give each role its instructions and the shared instructions. Keep Todo, In Delivery, and Blocked without automatic handlers. Shape and Build use an explicit assignee. Set a retry or periodic recovery check only after choosing a compatible independent runtime and verifying permissions. Use work started by the project operator to observe behavior.

Use an on-demand squad mention for Council. A guest council posts findings while the current assignee owns the transition.

## Workspace skills and MCP servers

In a Multica deployment, use its workspace libraries for skills and MCP servers. Import or refresh skill content from its maintained source and assign the workspace skill to the appropriate agents. Workspace owners or admins register MCP servers in **Workspace Settings → MCP**. Assign each library entry only to agents that use it.

The workspace MCP entry is the live configuration. Keep agent-private and provider runtime MCP settings free of copies of workspace-managed servers. Private entries take precedence when names collide. Tool executables and local services can live on the runtime machine. Kitchen stores tool-specific setup instructions and examples, and credentials belong in Multica.

For a migration, register the workspace entry, assign it to the intended agents, and verify the assignment. Remove the corresponding private or runtime entry once the replacement is in place. Verify a new run can use the workspace-provided server. See [FigCraft](../figcraft/README.md) for a local stdio example.

## Managed local checkouts

Apply the [portable project directory rules](../../workflows/project-directories.md). Record the visible project folder, canonical Git checkout, local artifact root, and GitHub integration ref in project setup. Use project-relative paths for local artifacts and exact Git revisions for source handoffs.

| Location | Purpose |
| --- | --- |
| `~/workspace/<project>/` | Visible project folder with local `docs/` and `artifacts/` where needed. |
| `~/workspace/<project>/app/` | Canonical human checkout. Link this directory directly as the local project resource in Worktree mode. Use the project root directly for a repository-only layout. |
| Multica-allocated worktree | Isolated run checkout. Multica manages its location outside the project folder and uses an issue branch in the linked repository. |

Attach the canonical checkout on the runtime machine and select **Worktree**. The checkout itself supplies the baseline. In **In place** mode an agent edits the attached folder directly. Worktree mode gives each run separate working files and an index while sharing the Git history. Later turns can resume on the issue branch. Runtime concurrency limits and issue dependencies still apply.

Keep the human checkout clean. Configure the GitHub resource for the same integration branch, normally `main`. After approved publication, make local `main` track `origin/main` and fast-forward it after verified changes land. Keep required local files in the project folders and ask for an accessible share when another runtime cannot reach them.

For an approved migration, check active work and preserve local refs and evidence first. Confirm the saved resource points at the canonical checkout in Worktree mode and that the intended refs resolve. Retire an obsolete baseline checkout only after checking it is idle, clean, and fully preserved. On the next applicable product run, verify the allocated worktree is separate and the run can reach the exact source revision and local artifacts it needs.

## GitHub publication

The workspace operator can sign in to GitHub CLI normally. Multica agents running under the same OS account may be able to use that login. GitHub login provides technical access. The workflow defines when agents have permission to use it for a write.

| Stage | Agreement |
| --- | --- |
| Shape through Prepare Release | Use local commits, tests, previews, and Multica evidence. GitHub reads and existing check status may be used. Keep project writes, including pushes, pull requests, tags, published releases, and review comments, for the approved publication. |
| Ready for Release | Release moves the issue here after posting the complete packet. The column waits for the release approver. |
| Release & Verify | The release approver moves the issue here from Ready for Release. Release checks the latest transition in the issue timeline and records its event ID and packet reference. It then publishes the approved candidate, verifies the published SHA, and records the results. A different candidate, destination, or set of GitHub actions needs fresh approval. |

Local commits use the configured human Git identity. Omit automated co-author trailers, provider bylines, and session links from commits and publication text. For Claude Code, set `attribution.commit` and `attribution.pr` to empty strings and `attribution.sessionUrl` to false in the effective settings. Apply the same publication audit across all runtimes. Check read access, the intended account's write permission, and availability of the Git credential path during Prepare Release without attempting a write. A GitHub CLI login can authenticate a release push through its credential helper for the release command.

Wire Prepare Release to the Release agent and set its next status to Ready for Release. Leave Ready for Release without a handler or automatic next move. Wire Release & Verify to the Release agent with Done as its next status and Prepare Release as the return status. In existing Multica workspaces, the Ready for Release and Release & Verify display names keep the immutable keys `approve_release` and `verify_release`. Bind the project approver to the intended workspace member ID. Only that member's direct move from Ready for Release supplies approval.

## Column order

The workflow omits Backlog and uses the built-in Todo column for intake and parked work. Leave those issues unassigned. Move intake to Shape when the design approver is ready and assign the chosen designer. Separate entry to Build from explicit engineer assignment as described in the [dispatch instructions](agent-setup.md#dispatch).

## Design handoff

Move the issue to Shape, then assign either designer to start collaboration. To invite a reviewer without transferring ownership, mention the peer on the issue with the review scope and revision. Drafts and feedback stay in Shape. Use a note or suppress the comment trigger when you only want to leave feedback for later. The approver moves the card from Shape to Plan Delivery when ready. Delivery records the approval from the issue timeline before publishing tickets. See [Publish delivery tickets](procedures/publish-delivery-tickets.md).

## Issue labels

Apply only the labels in the [Kitchen Brigade workflow](../../workflows/README.md#labels). Generated runtime briefs may include workspace label examples. Follow the workflow vocabulary when creating or updating Kitchen Brigade issues.

## Runtime compatibility check

1. Use a recent run from an affected product project. Read the generated runtime instructions and the project, workflow step, agent, and skill instructions supplied to that run. If there is no representative run, record what could be checked from the live configuration and inspect the first applicable product run before broader rollout.
2. Compare the proposed revision with those instructions for the actions it changes. Check labels, status commands and handoffs, who can advance or approve work, and required artifacts. Distinguish generic examples from platform behavior the workflow must respect.
3. Resolve a conflicting example in the project or agent instructions. If the runtime enforces different behavior, adjust the integration or hold rollout of the affected change. Leave generated runtime files under Multica's control.
4. On the Kitchen issue, record the run or configuration checked, the blueprint revision, any conflict and its resolution, and what to verify on the next real product run.

## Procedures

- [Publish delivery tickets](procedures/publish-delivery-tickets.md)
- [Record a handoff](procedures/record-handoff.md)
- [Resume on CI](procedures/resume-on-ci.md)
- [Stage wakeups and recovery](runbook.md)
