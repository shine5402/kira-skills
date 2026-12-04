---
name: copilot-review
description: GitHub Copilot as a PR reviewer — requesting a round, checking whether it's attached, and telling when it has landed. Use when requesting a Copilot review, checking whether Copilot is on a PR, or waiting for its review.
---

Copilot is one reviewer the second-opinion gate can use; the `second-opinion-review` skill decides when a round runs and how to engage what it finds. This skill is the GitHub mechanics, several of which fail silently.

## Requesting

Check whether the base branch already requests Copilot on its own: `gh api repos/<owner>/<repo>/rules/branches/<base> --jq '.[] | select(.type=="copilot_code_review")'`. A rule with `review_draft_pull_requests: false` requests a round when the PR is marked ready, and requesting by hand on top of it buys a second round.

Otherwise request it with `gh pr edit <PR#> --add-reviewer @copilot`. Nothing substitutes for that command when it looks like it isn't working. REST `POST /repos/<owner>/<repo>/pulls/<PR#>/requested_reviewers` returns 200 for this bot and registers nothing; `--add-reviewer copilot-swe-agent` returns the PR URL as if it worked, but that login is Copilot's coding agent, not the reviewer, and no review follows.

Copilot doesn't re-review on push, so a request is a deliberate round every time.

## Checking it's attached

The timeline is the one positive check that holds: `gh api repos/<owner>/<repo>/issues/<PR#>/timeline` records a `review_requested` event naming `Copilot` (`type: Bot`) for every real request. Read the events after it as well. A later `review_request_removed` naming Copilot means the request is gone and no review will run. A workflow that calls `gh pr edit --add-reviewer` near the same moment does this: gh reads the requested set, adds to it, and writes the whole set back (`union: false`), dropping a request made in between. When that happens, request again.

The other two checks mislead. REST lists only users and teams as requested reviewers ([review requests](https://docs.github.com/en/rest/pulls/review-requests)), so `gh api repos/<owner>/<repo>/pulls/<PR#> --jq '.requested_reviewers[].login'` never shows Copilot. GraphQL does return bot reviewers (`Bot` is in the [`RequestedReviewer`](https://docs.github.com/en/graphql/reference/unions#requestedreviewer) union), but `gh pr view --json reviewRequests` asked it for them only from gh 2.87.0 on. Older gh returns `[]` even when Copilot is requested. And once Copilot submits its review it leaves the requested set, so an empty list cannot tell "not yet" from "already done" in any of these.

## Waiting for it to land

Match the author loosely — a substring, not an equality test. The review arrives under a longer `copilot-…[bot]` login rather than the `Copilot` the timeline event names, so an exact filter silently never fires, which reads exactly like a review that hasn't arrived. Expect state `COMMENTED`; it comments rather than approves.

## Naming it

Never write `@copilot` in a PR body, comment, review reply, or commit message. In free text it posts under the human's identity and makes GitHub spawn a Copilot coding session on their account, which is not yours to start for them. Refer to it as "Copilot" in prose.
