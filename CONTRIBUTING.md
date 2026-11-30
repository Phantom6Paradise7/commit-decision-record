# Contributing

This file gives the rules for commits, pull requests (PRs) and issues. People and AI assistants follow the same rules.

- Setup, build, test and CI: [docs/development.md](docs/development.md).
- How to write docs and comments: [docs/doc-rules.md](docs/doc-rules.md).
- The design rules that no change can break: Rules in [docs/design/overview.md](docs/design/overview.md#rules). Only the maintainer can change a rule.
- AI assistants also read [AGENTS.md](AGENTS.md).

## Branches and PRs

- Work on a feature branch. `main` accepts changes only through a PR (see [Branch protection](docs/development.md#branch-protection)).
- One PR holds one group of decisions that a reviewer can judge alone. If a PR holds two groups, split it into two PRs.
- The maintainer merges a PR with a merge commit.
- During the review, do not rewrite the commits of a PR branch. Fix a commit with a fixup commit (`git commit --fixup`), or with an `amend!` commit to also change its message, and push without force. Then the commits that the review comments cite stay in the branch. A fix of the commit structure, for example a new order or a split, waits for the rewrite before the merge. The reply gives the planned structure.
- Before the merge, rewrite the PR branch. Squash each fixup and `amend!` commit into its target commit, and make the planned structure changes. The CI job `no-fixup-commits` fails while the branch has a `fixup!`, `amend!` or `squash!` commit. The [`update-pr`](.agents/skills/update-pr/SKILL.md) skill gives the steps.
- A commit message, a doc or the PR description does not cite the hash of a commit of the same PR, because the rewrite changes the hash. Give the subject of the commit. A reply can cite the hash. The reply records the branch at its time, and nobody changes it after a rewrite.
- No two commits of a PR, other than fixup, `amend!` and `squash!` commits, have the same subject. The rewrite finds each commit by its subject.
- A rewrite of a PR branch must not remove a commit that somebody else pushed to the branch.
- Do not force-push `main`, and do not rewrite the commits that are in `main`.
- If your PR branch has a conflict with `main`, rebase the branch on the latest `main`, also during the review. Then force-push the PR branch. Do not merge `main` into the branch. The CI job `no-merge-commits` fails on a PR branch that has a merge commit.

## Commits

- **One decision per commit.** Then `git blame` and a search of the log point to the reason.
- **Moves and rewrites go in different commits.** A commit that renames a file, splits a file or moves a section does not change the content. Then `git log --follow` and `git log -L` can follow the text.
- **Write the reason when you make the decision.** After the conversation ends, nobody can find the reason again.
- **A decision to change nothing also gets a commit.** Use `git commit --allow-empty` with only a message.

### Message format

```text
<type>[!]: <imperative summary>

[- optional list of the changes, for large commits]

Why: <the reason>                           (only when the diff does not show the reason)
Rejected: <alternative> — <why not>         (one line for each alternative that you considered)
Cost: <a downside of the chosen option>     (one line for each known downside that you accept)
Evidence: <a fact that supports Why>        (only when a fact outside the diff and CI supports Why)
Supersedes: <the earlier decision>          (only when this commit overturns a decision)

BREAKING CHANGE: <what breaks and how to migrate>   (use with `!` after the type)
```

- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `ci`, `chore`.
- A `fixup!`, `amend!` or `squash!` commit is temporary (see [Branches and PRs](#branches-and-prs)). Its subject is the prefix and the subject of its target commit, and the format above does not apply to it. The message that stays after the squash follows the format. For an `amend!` commit, this is its message after the first two lines.
- Write the message in English. Keep doc and section names as they are (`architecture#modules`).
- `Evidence` gives facts that the diff and CI do not show. Examples are a measurement, an experiment or the behavior of an external program. Do not write build or test results, or the results of a grep or a link check. CI checks them.
- `Cost` gives a downside that the chosen option keeps. A later reader then knows that the downside was accepted and not missed. To remove an accepted downside, first overturn the decision.
- Write each fact in one field only. A common mistake is to give the reason against an alternative in `Why` and again in `Rejected`. Another is to give a downside of the chosen option in `Why` and not in `Cost`.

## Text for outside readers

The reader of a PR, an issue, a commit body, a comment or a design doc has only the repo and the text. The reader did not see the conversation that made the text. AI assistants often copy words from the conversation into the text. Obey these rules:

- **Do not point to the conversation.** Do not write "as you said", "earlier", "the one above", "option B" or "this time". To point to earlier work, link an issue, a commit or a doc section.
- **Do not use temporary names.** Names and abbreviations that the conversation made up do not go into the text. Write design terms as [docs/design/GLOSSARY.md](docs/design/GLOSSARY.md) gives them. Write other words in full the first time.
- **Make the text complete.** With only the text, the diff and the repo, the reader knows what changed and why.

## Pull requests

Fill every section of [.github/pull_request_template.md](.github/pull_request_template.md).

- **Title:** `<type>[!]: <imperative summary>`, with the types of [Message format](#message-format). The title becomes the subject of the merge commit. If the commits of the PR have different types, use the type of the main decision.
- **Body:** English. Keep doc and section names as they are.
- **Why:** State the problem and why it is a problem. Link the issue or the design section that holds the reason. The reason for each smaller decision goes in the `Why` of its commit.
- **Summary:** State what the PR does. Do not list every commit.
- **To reviewer:** Name the main files and the files that only follow the change. Name the commits that only move or rename.
- **Validations:** Write the commands that you ran and the results that you saw. Do not write a result that you did not see. For a visual change, attach a screenshot.

## Issues

Use a template in `.github/ISSUE_TEMPLATE/`. Complete all required fields. Complete optional fields only when they apply. Give the facts that a stranger needs to reproduce the problem or to judge the request.

## Before you commit

1. If you changed code, run the commands in [Build and test](docs/development.md#build-and-test).
2. Check these items:
   - Can a reader understand the outside text (PR, issue, commit body, comment) with only the diff and the repo? Does it point to the conversation or use a temporary name?
   - Does the change affect a behavior, parameter, setting or command that a doc describes? If yes, change the doc and the `--help` text in the same commit.
   - Does the change add or change a decision? If yes, does the commit body give the reason?
   - Does a doc tell how something changed? Docs give only the current state (see [Writing style](docs/doc-rules.md#writing-style)).

<!-- TEMPLATE: Add the checks that CI cannot do, for example a manual check of visuals on a real device. -->

## History

Docs give only the current state, so that old content does not go into the context of AI assistants. Git holds the history. Search it only when you need it.

AI assistants search history with the skill `trace-decision`. They use it only when somebody asks for the reason for a decision or for an earlier version, or before they overturn a decision.

## Rejected approaches

| Approach | Why not |
|---|---|
| Squash merge | The commits of a PR and their `Why` become one commit. Moves and rewrites can then not be traced apart |
| Rebase merge | It keeps the commits, but their hashes change, and the PR boundary disappears. A merge commit keeps the boundary and the hashes |
| Merge `main` into a PR branch to fix a conflict | The PR commits go into `main` as they are, so this merge commit stays in the history. It adds a branch that has no relation to a decision. A rebase changes hashes too, but those commits are not in `main` before the PR merges |
| Never rewrite pushed commits | A review can find a commit that breaks the rules in [Commits](#commits), for example a move and a rewrite in one commit. A new commit cannot split it. Only the commits in `main` must keep their hashes, and the commits of a PR branch are not in `main` before the merge |
| Rewrite the PR branch in each review round | Each rewrite changes the hashes of all later commits. Then the review comments cite commits that are not in the branch, and the reviewer cannot see what changed since the last round. Each rewrite can also lose a commit with no error |
| Replace the hashes in the PR description and the replies after the rewrite | A replaced hash can change the meaning of a sentence, for example "a fixup of" a commit that is now the same commit. Git keeps no record of the new commit of each old commit, and each way to find it had cases that it got wrong, for example a split or a commit that a conflict resolution emptied |
| Cite the commits of a PR by subject in the replies | An `amend!` commit can change the subject, and a split replaces it. Then the cited subject is not in the final history |
| Rewrite the PR branch during the review only for a finding about the commit structure | A finding about the commit structure can come in any round. Then each such round has the problems of a rewrite in each round |
| `Design: <doc>#<section>` line in the commit body | Nobody can change the line after the commit, but a heading can change, so the link breaks. A comment next to the code links the design section, and anybody can fix the comment when the heading changes. Without a comment link, the [`trace-decision`](.agents/skills/trace-decision/SKILL.md) skill goes from the lines to their commits |
| Do not repeat in the commit body a reason that a doc gives | A commit body is dated history and does not change. The doc gives the current reason, so the two do not compete. [Message format](#message-format) gives the commit body the `Rejected` and `Cost` fields, and the [`trace-decision`](.agents/skills/trace-decision/SKILL.md) skill reads them there |
