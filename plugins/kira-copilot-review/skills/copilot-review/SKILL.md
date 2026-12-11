---
name: copilot-review
description: GitHub Copilot as a PR reviewer — requesting a round, checking whether it's attached, and telling when it has landed. Use when requesting a Copilot review, checking whether Copilot is on a PR, or waiting for its review.
---

Use `second-opinion-review` to decide when to request a round and how to engage its findings. Use this skill to request and verify a Copilot round.

## Requesting

Check the PR's latest Copilot review and request history before starting a round. Check for automatic requests on the base branch with `gh api repos/<owner>/<repo>/rules/branches/<base> --jq '.[] | select(.type=="copilot_code_review")'`. A rule with `review_draft_pull_requests: false` can request a round when the PR is marked ready. Confirm whether it did before sending a manual request.

When a manual round is needed, use the [versioned Copilot code-review endpoint](https://docs.github.com/en/rest/pulls/copilot-code-review#request-a-copilot-code-review-for-a-pull-request). Keep the HTTP status and response body visible when `gh api` exits nonzero.

```bash
gh api --include --method POST \
  -H 'Accept: application/vnd.github+json' \
  -H 'X-GitHub-Api-Version: 2026-03-10' \
  "repos/${owner}/${repo}/pulls/${pr}/copilot-code-review"
```

- **201** with `state: PENDING` confirms the request was created. Keep its `node_id`.
- **409** confirms an existing pending request. Follow that round.
- **422** with `failure_reason: NO_QUOTA_REMAINING` means GitHub declined the request because the requester has no review quota. Report it immediately and apply the user's current instruction or recorded preference for exhausted Copilot quota. When neither applies, ask the user how to proceed. The [2026-03-10 OpenAPI schema](https://github.com/github/rest-api-description/blob/main/descriptions/api.github.com/api.github.com.2026-03-10.json) documents the exact value under `copilot-code-review-request-denied`.
- For other errors, report the status and any `failure_reason`. If the response was lost or ambiguous, check the request history and reviews before considering another POST. A POST can start a new round after the previous round has completed.

## Checking the round

Read the current bot review requests and submitted reviews. Use `gh api repos/<owner>/<repo>/issues/<PR#>/timeline --paginate` for request and removal events. Read later events before treating a historical request as pending.

`gh pr view --json reviewRequests` includes bot reviewers starting with gh 2.87.0. GitHub's [generic REST requested-reviewers endpoint](https://docs.github.com/en/rest/pulls/review-requests) lists users and teams. An empty request list can also mean the reviewer already submitted, so check the reviews before sending a new request.

## Waiting for it to land

Match the author loosely — a substring, not an equality test. The review arrives under a longer `copilot-…[bot]` login rather than the `Copilot` the timeline event names, so an exact filter silently never fires, which reads exactly like a review that hasn't arrived. Expect state `COMMENTED`; it comments rather than approves.

## Naming it

Never write `@copilot` in a PR body, comment, review reply, or commit message. In free text it posts under the human's identity and makes GitHub spawn a Copilot coding session on their account, which is not yours to start for them. Refer to it as "Copilot" in prose.
