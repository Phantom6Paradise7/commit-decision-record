---
name: update-pr
description: Use when you change an open PR branch - you answer a review, you rebase the branch on main, or you prepare the PR for the merge.
---

# Update a PR

The rules are in Branches and PRs in `CONTRIBUTING.md`. This skill gives the procedure. Make each commit with the `commit` skill.

## Answer a review

1. For each finding, find the commit that the fix belongs to: `git log --format='%h %s' origin/main..HEAD -- <path>`.
2. Search the PR for other instances of the same problem. Fix all instances in this round.
3. Fix the content in a fixup commit: stage the fix, then run `git commit --fixup=<commit>`.
4. If the fix also changes the message of the commit, make an `amend!` commit in place of the fixup commit. `git commit --fixup=amend:<commit>` opens an editor and does not accept `-m` or `-F`, so write the message yourself:

   ```sh
   git commit --allow-empty -F - <<'EOF'
   amend! <subject of the target commit>

   <the complete new message of the target commit>
   EOF
   ```

   The `amend!` commit holds the complete new message, so a reviewer cannot see what changed in it. Put the change of the message in the reply, in a `diff` code block:

   ```sh
   diff -u --label old --label new <(git log -1 --format=%B <current>) <(git log -1 --format=%B <amend> | sed 1,2d)
   ```

   `<amend>` is the new `amend!` commit. `<current>` is the commit that holds the message in effect before it: the latest earlier `amend!` commit of the same target, or else the target commit. If `<current>` is an `amend!` commit, add `| sed 1,2d` to its `git log` command too. `sed 1,2d` removes the `amend!` line and the empty line after it.

5. For a finding about the commit structure, for example the order of commits or a commit to split, do not rewrite the branch. Write the planned structure in the reply.
6. Push without force: `git push`.
7. In the reply to each finding, cite the fixup or `amend!` commit and describe the fix. Do not change the reply after a rewrite.

## Rewrite the branch

Rewrite the PR branch in these cases only. Ask the user before the rewrite.

- During the review, the branch has a conflict with `main`. Change the base, and keep the fixup and `amend!` commits.
- Before the merge. Squash the fixup and `amend!` commits, and make the planned structure changes. If the branch also has a conflict with `main`, change the base in the same rewrite. Rewrite after the review of the content ends, so that a later fix does not need one more rewrite. If a later finding needs a fix, fix it as in Answer a review, and do this rewrite again.

1. Record the inputs as hashes:

   ```sh
   git fetch origin
   git symbolic-ref --short HEAD
   git rev-parse refs/heads/<branch>
   git rev-parse origin/<branch>
   git merge-base origin/main refs/heads/<branch>
   git rev-parse origin/main
   mktemp -d
   ```

   - If `git symbolic-ref` does not print `<branch>`, the checkout is on a different branch, for example after a switch by a different session. Stop and ask the user.
   - Keep the other outputs as `<tip>`, `<remote>`, `<old-base>`, `<main>` and `<dir>`. `<tip>` is the backup: `git reset --hard <tip>` restores the branch.
   - `<new-base>` is `<main>` if you change the base. Otherwise it is `<old-base>`.
   - Use the hashes in the later steps, not `HEAD` or branch names. A different session can switch the checkout, and a branch can move during the rebase.
2. Check that the branch contains the remote branch: `git merge-base --is-ancestor <remote> <tip>`. If it exits with 1, the remote branch has commits that `<tip>` does not have, for example a push from a different session. Stop and ask the user.
3. Write the planned subjects, and check that the subjects are unique:
   - Run `git log --reverse --format=%s <old-base>..<tip> > <dir>/old`.
   - Write `<dir>/planned`: the subjects of the new branch, one on each line, in order.
   - To change only the base, `<dir>/planned` is a copy of `<dir>/old`.
   - To squash, start from `<dir>/old` and remove the fixup, `amend!` and `squash!` lines. If an `amend!` commit changes the subject, use the new subject: the first line of its message after the `amend!` line. Then apply the planned structure changes, for example a new order or the subjects of a split.
   - If the plan gives a commit a message that no old commit or `amend!` commit holds, for example a part of a split with a new body, run `mkdir -p <dir>/planned-msg` and write that message to a file in it. Write it as `git log -1 --format=%B` prints a message: the message, then one empty line. Step 5.4 compares the commit with it.
   - Check each list alone. Each line of output is a subject that two commits share:

     ```sh
     grep -vE '^(fixup|amend|squash)! ' <dir>/old | sort | uniq -d
     grep -vE '^(fixup|amend|squash)! ' <dir>/planned | sort | uniq -d
     ```

     Autosquash squashes a fixup commit into the earlier of two commits with its subject. If the old list has a shared subject, stop and ask the user. If only the plan has one, change the plan.
4. Run the rebase.
   - To change only the base, run `git rebase --no-autosquash --no-update-refs --onto <new-base> <old-base>`.
   - To squash, let Git write the todo list, and save it without a rebase. The editor copies the list and fails, so Git stops before it changes the branch:

     ```sh
     GIT_SEQUENCE_EDITOR="sh -c 'cp \"\$1\" <dir>/todo; exit 1' --" git rebase -i --autosquash --no-update-refs --onto <new-base> <old-base>
     ```

     The list puts each target commit first in its group, then its temporary commits: `fixup` for a fixup commit, `fixup -C` for an `amend!` commit, `squash` for a `squash!` commit. Answer a review makes no `squash!` commits. A `squash` line opens an editor to join the messages, and adds the body of the `squash!` commit after the end of the target message. If the list has a `squash` line, stop and ask the user.
   - For a planned structure change, edit `<dir>/todo`. For a new order, move each group as a whole. For a split, put a `break` line after the group of the target commit. Then the fixes are in the target commit before the split. Do not use `edit`, because it stops before the temporary commits run, and a fix for the first new commit then goes into the last one.
   - Run the rebase with the list: `GIT_SEQUENCE_EDITOR='cp <dir>/todo' git rebase -i --autosquash --no-update-refs --onto <new-base> <old-base>`.
   - At a `break` stop, run `git reset HEAD~`, make the commits with the planned subjects, and run `git rebase --continue`.
   - A fixup or `amend!` commit conflicts when a later commit of the PR also changed the same lines. Resolve the conflict so that each commit holds the text that is correct at that commit. Do not move the fix to the later commit, because then the earlier commit keeps the old text.
   - If a conflict resolution gives no change, `git rebase --continue` drops the commit and shows no error. The check in step 5 finds the lost commit.
   - When the rebase ends, run `git rev-parse HEAD` and keep the output as `<new-tip>`. The checks and the push use `<new-tip>`, so the push sends the commit that passed the checks.
5. Check the result:
   1. `git log --reverse --format=%s <new-base>..<new-tip> | diff <dir>/planned -` shows nothing. A line with `<` is a lost commit. A line with `>` is a commit that the plan does not have. Compare with `<tip>` and fix the branch.
   2. Check the content.
      - With the same base, `git diff <tip> <new-tip>` shows nothing. A squash, a new order and a split do not change the final content.
      - With a new base, run `diff <(git diff <old-base> <tip> | grep -v '^index ') <(git diff <new-base> <new-tip> | grep -v '^index ')`. The `index` lines hold blob IDs, which change when `main` changed a different part of the same file. Only the conflict resolutions, line numbers and context lines can differ.
   3. After a squash, run the checks of each commit: `git rebase --exec '<check>' --reschedule-failed-exec --no-update-refs <new-base>`. For each CI job that checks the content of the PR, use the command that CI in `docs/development.md` gives to reproduce the job. For example, a PR that changes `tools/trace-decision/` needs its tests. Do not use the jobs that check the PR history, for example `no-fixup-commits` and `no-merge-commits`. If all checks pass, the hashes do not change.
      - Skip this step after a change of base only. The branch then still has its temporary commits, and a commit can fail a check until the squash adds its fix. CI checks the tip.
      - Without `--reschedule-failed-exec`, `git rebase --continue` after a failed check does not run the check again, and the rebase ends with no error. Without `--no-update-refs`, `rebase.updateRefs=true` can move other local branches that point to the commits that the rebase replays.
      - This step runs on the checkout. Before it, check that `git rev-parse HEAD` prints `<new-tip>`. If not, stop and ask the user.
      - If a check fails, fix the commit, run `git commit --amend`, and run `git rebase --continue`. If the fix changes a message, write the new message to `<dir>/planned-msg`. When the rebase ends, keep `git rev-parse HEAD` as the new `<new-tip>`, and run steps 5.1, 5.2 and 5.4 again. Step 5.2 now shows your fixes. Check that it shows nothing else.
   4. After a squash, check the complete message of each new commit. A conflict of an `amend!` commit, resolved with no change, makes `git rebase --continue` skip the commit, and its message is lost with no error. Step 5.1 does not see it when the `amend!` commit keeps the subject. The script writes the expected message of each commit that is not temporary: the message of its latest `amend!` commit after the first two lines, or else its own message. A file in `<dir>/planned-msg` with the same subject replaces it. Then the script compares each new commit with the expected message that has the same subject:

      ```sh
      old_base=<old-base> tip=<tip> new_base=<new-base> new_tip=<new-tip> dir=<dir>
      mkdir -p "$dir/msg" "$dir/planned-msg"
      git log --reverse --format=%H "$old_base..$tip" | while read -r c; do
        s=$(git log -1 --format=%s "$c")
        case "$s" in 'fixup! '*|'amend! '*|'squash! '*) continue ;; esac
        a=$(git log --format='%H %s' "$old_base..$tip" | awk -v s="amend! $s" 'substr($0, 42) == s { print substr($0, 1, 40); exit }')
        if [ -n "$a" ]; then git log -1 --format=%B "$a" | sed 1,2d; else git log -1 --format=%B "$c"; fi > "$dir/msg/$c"
      done
      git log --reverse --format=%H "$new_base..$new_tip" | while read -r n; do
        s=$(git log -1 --format=%s "$n") f=
        for m in "$dir"/msg/* "$dir"/planned-msg/*; do [ -f "$m" ] && [ "$(head -n 1 "$m")" = "$s" ] && f=$m; done
        if [ -z "$f" ]; then echo "no expected message: $s"; continue; fi
        git log -1 --format=%B "$n" | diff -q "$f" - > /dev/null || echo "message differs: $s"
      done
      ```

      - "message differs" names a commit whose message is not the expected message. Compare it with the file, and fix the branch or, for a planned change, the file in `<dir>/planned-msg`.
      - "no expected message" names a commit that the plan adds with no file in `<dir>/planned-msg`. Check its message against Message format in `CONTRIBUTING.md` by hand.
6. Push `<new-tip>` to the PR branch, with the remote hash from step 1 as the lease on the same ref: `git push --force-with-lease=refs/heads/<branch>:<remote> origin <new-tip>:refs/heads/<branch>`. The explicit source and target push the checked commit to this branch, also if the checkout changed. If another push changed the remote branch after step 1, the push fails. Then stop and ask the user.
7. If the rewrite changed the commit structure, update the PR description: `gh pr view <N> --json body`, then `gh pr edit <N> --body-file <file>`.
8. Report to the user: the results of the checks, the structure changes, and each fix from step 5.3. The reviewer did not see these fixes before the rewrite.
