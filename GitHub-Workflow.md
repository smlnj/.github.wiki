There are two protected branches in the `repo`:
- `main`: the "development" branch that contains all completed updates, _and_
- `stable`: the "production" branch whose `HEAD` is the most recent release.

Additionally, the `main` branch has one commit per pull request, and should at
a minimum self-compile. All other branches are assumed to be work-in-progress.

To add a new feature or fix an existing bug:
1. Create a new branch from `main`, with one's initial and a descriptive name
   (e.g., `bz-issue123`, `jhr-new-backend`)
   ```console
   # Create a new branch from main named <branch> and switch to it
   git switch -c <branch> main
   # Create the branch on GitHub
   git push --set-upstream origin <branch>
   ```
2. Implement and test the new code. If the `main` branch has been updated,
   synchronize with `main` by rebasing the development branch:
   ```console
   # Reset the branching point to the current HEAD of main (--autostash
   # automatically stashes the dirty files before the rebase and pops the stash
   # afterward)
   git fetch origin main
   git rebase --autostash origin/main
   git push --force-with-lease
   ```
3. When the feature is relatively complete, make a pull request (PR) against
   `main`:
   - Using [github.com](https://github.com/smlnj/smlnj/pulls),
     `New pull request -> base: main, compare: <branch>`
   - Using the CLI, `gh pr create`.

4. A PR can be updated by making changes to the branch and then pushing them
   to GitHub.  The PR is automatically updated.

If one accidentally commits to `main`, the following commands can be used to
move the commits to a new branch and restore `main`.
```console
git switch -c <branch>
git branch -f main origin/main
```
