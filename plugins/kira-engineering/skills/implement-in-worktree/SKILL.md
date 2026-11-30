---
name: implement-in-worktree
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Create a dedicated worktree using the current harness’s worktree command when available and follow the repository’s setup guidance.

Implement the work described by the user in the spec or tickets.

Consult the `tdd` skill where possible, at pre-agreed seams.

Run typechecking and focused tests as you work. Follow the repository’s guidance for final verification.

Once done, consult the `spec-review` skill.

Commit your work to the current branch.

Open a pr (draft, if not otherwise agreed) after finishing the work, and watch for ci if applicable.
