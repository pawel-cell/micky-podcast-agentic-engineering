# Skill: Grep Loop Review Workflow

## Use this when

You have a small PR/feature and want an agent to keep fixing review feedback until the PR is merge-ready.

## The concept

Michael described this like an auto-research loop for code:

1. Create a small PR.
2. Let a review tool or AI reviewer inspect it.
3. Feed the review back to the coding agent.
4. Agent fixes the feedback.
5. Review again.
6. Repeat until the review is clean and tests pass.

## Copy-paste prompt

```md
Run a review-fix loop for this PR.

Inputs:
- Current branch: <branch-name>
- Review feedback: <paste feedback or point to reviewer output>
- Required end state: tests pass, reviewer issues resolved, no unrelated rewrites.

Rules:
1. Read the PR diff first.
2. Read the review feedback.
3. Fix only issues that are real and relevant to this PR.
4. Add or update tests for each bug fix when possible.
5. Run the relevant tests/typechecks.
6. Commit/push the fix if this workflow is allowed to push.
7. Stop only when the PR is clean or when blocked by a decision that needs a human.
```

## Human guardrails

Use the loop on **small PRs**. If the PR is thousands of lines, the reviewer and the coding agent both lose accuracy.

Before starting the loop, ask the agent:

```md
Is this PR too large for a reliable review loop? If yes, suggest how to split it.
```

## What to watch for

- The agent may over-fix and rewrite unrelated code.
- The reviewer may flag false positives.
- A loop is not a replacement for human judgment.
- A 5/5 review is not proof the product is valuable; it only means this PR looks clean.
