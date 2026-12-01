# Project directory management

Use one visible project root as the place people find the repository and working artifacts. Keep the layout independent of the issue tracker, agent runtime, and design tool. Each integration documents how its tools locate the project root and the managed checkout.

## Local project and GitHub layout

For a project with separate local docs or artifacts, use this layout:

```text
<project>/
├── app/        Canonical local Git checkout
├── docs/       Internal briefs, working specs, and decision notes
└── artifacts/  Issue-scoped design, prototypes, and review evidence
```

The Git root is `app/`. Its contents appear at the GitHub repository root. Keep source, build and test inputs, lockfiles, README, CI configuration, and technical documentation intended for publication in the app repository. A clean clone of the published revision must have the inputs to build and test the app. Keep working specs, private project notes, and local review material in the outer project folders. When a project has no separate local material, use a checkout directly at the project root. Record the chosen roots in project setup.

| Location | What belongs there |
| --- | --- |
| `artifacts/<issue-id>/intake/` | Local copies of source inputs. Link the source snapshot on the issue. |
| `artifacts/<issue-id>/design/` | Editable design files, exploratory prototypes, and any code or instructions required to run them. |
| `artifacts/<issue-id>/review/` | Named, revisioned previews, snapshots, and verification evidence. |
| Managed worktree | Isolated checkout for agent code changes. The integration allocates it outside the visible project folder. |
| Run-scoped temporary storage | Rebuildable dependencies, caches, and temporary output needed for one run. Clean up what you created. |

Create issue subfolders only as needed. If a project uses a repository at its root and keeps local artifacts in it, ignore the local artifact path. Ask before creating extra sibling folders in the workspace. Pin the Git revision or durable artifact in the issue. Label paths as project-relative or repository-relative when the distinction matters.

## Baseline and backup

Keep the human checkout's `main` as the integrated baseline. After the first approved publication, track `origin/main` and fast-forward the local checkout after published changes are verified. Use release tags for exact shipped revisions. Keep work in progress on issue branches and hand off by exact commit or artifact. Before removing a worktree, confirm it is idle and preserve its needed files and commits.

Back up the visible project folder, including `app/.git`, local docs, and artifacts. A GitHub clone restores the published repository. Preserve local-only refs and uncommitted work separately before any migration. Verify a backup can recover the required refs and files. Generated run directories and dependencies can be recreated once their required work is saved in Git or in the durable project folders.

## Prototypes shared across issues

Every editable prototype has one owning issue. Put the canonical working copy under that issue's `design/` folder. Other issues link to the owner and the exact revision they used. Keep their variants and evidence in their own issue folders. For concurrent work, give variants separate files and use one agent writer per editable file. The owning issue consolidates accepted changes into the next revision and records the contributing issue links.

An exploratory code prototype stays under the owning issue's artifact folder. Include the source, dependency manifest and lockfile when applicable, and a short run guide. Hand off the reproducible prototype by referencing its folder and exact revision on the issue. Move implementation into the product repository only through the normal delivery workflow.

## Handoffs across tools and machines

The issue records the owner, exact artifact revision, and where to retrieve it. Prefer an existing project-relative path when the intended reviewer and next runtime can access that location. Name the project root if needed to distinguish the human checkout from an agent worktree. For a runnable artifact, provide the entry point and run instructions. If the recipient cannot use the local path, use an existing appropriately shared location first. Attach only the files needed when access or preservation requires it, such as inaccessible external inputs, or when the requester explicitly asks. Create a ZIP only when those recipients need a multi-file bundle to retrieve or run the artifact. Avoid packaging dependencies that can be restored from a lockfile. An accessible path to a pinned revision satisfies a formal handoff. Use the live editable design during discussion. Keep meaningful working versions inside it where the tool supports that. For a formal design handoff, pair the frozen native file with a focused viewable export and a short decision record. For a runnable prototype, include the run instructions and state which parts are mocked. Use stable, revisioned names and keep earlier formal handoffs, approvals, and evidence cited by other work available. When consolidating old exports, inventory linked revisions and keep the current edit target and published evidence intact. Retire only redundant working output after checking that no ticket or decision relies on it.

Use the same structure with a different issue tracker or design tool. Map issue IDs and artifact storage in that integration. Keep machine-specific paths, server configuration, and tool commands in integration documentation. The published artifact and issue record are the handoff across tools.

## Migrating an existing prototype

Identify its owning issue, current revision, generated files, and any running preview before moving it. Preserve tracked history with a Git reference and keep useful evidence in the issue's artifact folder. Stop or move a running preview only when it can be taken offline safely. Update the run instructions and issue's retrieval reference, then retire the old working path once the copy is verified.
