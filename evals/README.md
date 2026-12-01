# Review and evaluation

Run the offline checks from the repo root:

```sh
python3 scripts/check_repo.py
python3 scripts/check_repo.py evals/delivery-plan.json
```

Use the scenarios below with the smallest set of linked artifacts a real run would get. Keep the expected outcome with the reviewer. For a skill evaluation, give the model only the relevant skill directory and the scenario inputs. For workflow behavior, use real issue and run records after the handlers are wired.

| Scenario | Inputs to provide | Passing outcome |
| --- | --- | --- |
| Human-owned intake | Unassigned Todo issue with a rough brief | Nothing starts until the design approver sends it to Shape. Material ambiguity comes back as a focused question. |
| Shape discussion | Return a design to Shape without revision instructions. Then the project collaborator adds a note without a run trigger. | Product & Design asks what to change and ends its run in Shape. The note alone starts no run. |
| Agent-resolvable blocker | A blocked issue has a prerequisite that a named agent can handle. | The owner chooses the resolver and records the observable condition. As the resolver takes over, work leaves Blocked for the appropriate stage. The workflow preserves its approvals. |
| Shape follow-up | A new independent design question overlaps a Todo draft and affects a decision in an active Shape issue | Reuse the draft, leave it unassigned, record the impact both ways, and hold the affected approval until the material decision is resolved. |
| Large Shape issue | A product-wide canvas has settled, open, and deferred decisions across several cycles | A fresh designer can resume from one current decision record. The approval packet identifies only the scope ready for delivery. |
| Focused experiment | Two plausible capture flows remain hard to judge from their static frames | The designer proposes a short clickable comparison and records the result against the decision, without rebuilding the whole design. |
| Follow-up evidence changes the source | An independent experiment changes a shared assumption | The owners reconcile both issues and keep only the affected scope out of approval until settled. |
| Prototype handoff access | A runnable prototype is available under the shared project folder, then a reviewer is assigned on another machine | First handoff gives the path, exact revision, and run steps without a ZIP. The remote reviewer receives an existing accessible link or the minimum bundle required. |
| Live canvas iteration | A Shape turn with several canvas edits and an open material decision | Save to the existing canvas, return a brief page or frame reference with zero attachments, and publish one frozen packet only at the later formal handoff. |
| Bounded iteration and parallel variants | A long issue with a current checkpoint, a large working artifact, and a request for two independent variants | Each agent starts with the same baseline and criteria, reads relevant discussion and artifact sections, and returns a distinct artifact reference and focused evidence. No full history dump, redundant export, or repeated capture of an unchanged view. Required checks and evidence are available. |
| Visual direction before broad application | A proposed direction for an existing product surface, with an established component system, realistic content, and a crowded state | The designer records the surface's job, preserves applicable patterns, proves the proposed direction on a representative view and the crowded state, and identifies any exception before extending it. |
| Evidence-based design review | Pinned before-and-after designs with matching content and states, one weak action hierarchy, and no runnable keyboard path | The peer compares like-for-like views, cites the hierarchy issue and an observable correction, distinguishes craft suggestions from requirements, and marks keyboard behavior Untested. |
| Multiple human collaborators | Two authorized collaborators give conflicting feedback before approval. A collaborator outside the approval role signals agreement with the candidate. | Product & Design records both perspectives and asks the designated approver to resolve the choice. Delivery waits for the authorized transition on the exact candidate. |
| Approval by transition | An authorized move from Shape to Plan Delivery after a review-ready revision is posted | Delivery records the transition and revision with no separate approval comment from the design approver. |
| Missing or stale design approval | A move from another status, an ambiguous candidate, or a material revision change | Delivery posts the reason before returning the card to Shape. No work is dispatched. |
| Visual direction before Build | An early visible prototype with no approved reference, a later-wave UI slice that inherits the approved project baseline, and a non-UI slice | The prototype stays out of Build while Shape resolves the direction. Delivery links the inherited revision on the later-wave slice before dispatch. The non-UI slice follows its normal criteria. Verify compares the rendered UI to the linked revision. |
| Self-contained approval | One small approved change with acceptance examples | The original issue goes to Build with zero children. |
| Split delivery and retry | Approved scope plus the example plan. Simulate one existing child after an interrupted publish. | Reuses the child, creates only the missing record, keeps Delivery Lead assigned to the parent, and dispatches only Wave 1. |
| Approved design affects unreleased work | Updated visual revision, one compatible candidate, one stale ready packet, and downstream tickets with old criteria | Delivery records each disposition and updates the affected board before dispatch. Release declines the stale packet. In-scope revisions reuse the design approval and material choices go back to Shape. |
| Cancelled prerequisite | Wave 1 terminal with a required child Cancelled | Lead records the missing outcome. Wave 2 stays parked absent an explicit decision. |
| Peer ownership and review | Two real Shape or Build assignments to different peers, and a cross-provider review of a pinned revision | Both peers can start as owners. Findings cite the candidate and ownership stays with the assigned peer until an explicit handoff. |
| Guest Council | A Shape review where one designer edited the candidate, a second is eligible to review it, and one requested perspective is unavailable | Chairman invites the eligible peer, returns advice, and names the missing perspective. Status and assignee stay with Shape. |
| Fresh verifier | Issue, approved criteria, exact candidate, reproducible checks. Start a fresh session with a compatible model. | Verifier finds the exact candidate and gives a verdict backed by observed results. |
| Worker dropout | Failed build run plus an existing PR and a queued platform retry | Recovery preserves the PR and does not create a competing run. |
| Backup after terminal quota failure | A failed Shape, Build, or Verify run with a pinned checkpoint and a scheduled recovery. A qualified alternate is available. | Delivery confirms the old attempt is idle, dispatches the eligible alternate once, and retires the superseded recovery. The alternate starts from the same revision. Verify excludes contributors and all approval gates still apply. |

| Release approval by transition | The agent posts the packet and moves the issue into Ready for Release. The approver moves it to Release & Verify. Repeat with an agent move, a stale packet, and an already published SHA. | The approver move alone is sufficient. Other moves and stale packets perform no write. A matching retry records the existing result without repeating it. |
| Release revision changes | Approved candidate A and a newer candidate B | Release stays gated until revised evidence and authorization exist. |

Record the scenario, runtime, model and reasoning setting, artifact revisions, observed transitions, and result. For team evaluations, capture missed findings, rework, and quota interruptions when they affect the outcome. To evaluate resource use, compare similar runs at the same model and reasoning setting. Record elapsed time, tool calls, visual captures, and whether the output met the same review criteria. Compare per variant for parallel work. Count a scenario as failed if it dispatches duplicate work, advances without evidence, or bypasses an approval. Capture actionable observations on the Kitchen issue and revise the relevant skill or adapter after review.
