---
name: peer-review
description: Independently review a pinned design revision or implementation candidate against stated criteria. Use for a peer or Council review of work owned by someone else.
---

# Peer review

Confirm the review question, exact revision, acceptance criteria, and accessible evidence. Ask the owner for missing inputs. Inspect the candidate independently before reading other reviewers’ conclusions when practical. If you own or materially edited the candidate, disclose that and provide context so another qualified reviewer can give the independent assessment.

- **Product** Check the intended outcome, assumptions, user trade-offs, and unresolved choices against the approved brief or review question.
- **Engineering** Inspect the exact diff and relevant tests. Check acceptance criteria, regressions, failure paths, interfaces, migrations, dependencies, and evidence gaps. Reference the affected code or behavior and report any checks actually run.

## Design review

Start from the pinned candidate, the review question, and the intended user task. When practical, inspect the design before reading the maker's rationale or other reviewers' findings. For a before-and-after review, compare the same task, content, state, and viewport on both revisions. Use the requested scope to choose representative views. Check these criteria where relevant:

- **Orientation and hierarchy** Identify where you are, what matters first, and how to start the task from the visible cues.
- **Visual craft and resilience** Check type roles, spacing rhythm, alignment, contrast, and density. Use realistic content and inspect a demanding state where it could change the verdict.
- **Components and states** Compare equivalent controls across screens. Inspect relevant default, selected, disabled, focus, or error states against the project's visual direction.
- **Interaction and access** Exercise the relevant task with the input methods and viewports in scope when a runnable artifact is available. Record what you actually exercised. Static evidence can support a judgment about hierarchy or an illustrated state. A keyboard flow or live interaction remains untested until exercised.

Report each criterion as **Met**, **Needs work**, or **Untested**. Cite the revision and frame, state, viewport, or observed interaction. Rank findings by effect on the user's task. Separate unmet requirements from optional craft improvements. For a correction, describe what should be observable after it is made. Keep untested checks visible alongside the findings.

For each finding give its impact, evidence, and expected correction. Note unresolved questions and checks you could not complete. Leave the report with the issue owner. During review, keep the candidate, issue assignment, and stage intact. If asked to take ownership, get an explicit handoff before editing. Review the next pinned revision when findings remain open or the change affects the agreed criteria.
