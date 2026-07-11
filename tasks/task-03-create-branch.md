# Task 03 - Create a branch

**Exam domain:** 1.0 Understand Git and GitHub basics
**Time:** about 10 minutes

## Goal

Isolate a change on its own branch, then push that branch to GitHub. Every change
in GitHub flow starts this way.

## Steps

1. Make sure you are on `main` and up to date:
   ```bash
   git switch main
   git pull
   ```
2. Create and switch to a new branch in one step:
   ```bash
   git switch -c add-favourite-tool
   ```
3. Make a small change, for example add a line to `about-me.md` naming a tool you
   like. Then commit it:
   ```bash
   git add about-me.md
   git commit -m "Add my favourite tool"
   ```
4. Push the branch and set its upstream:
   ```bash
   git push -u origin add-favourite-tool
   ```
5. On GitHub, open the branch selector and confirm your branch is listed and
   `main` is unchanged.

## Done when

- [ ] You created a branch with `git switch -c`
- [ ] The branch has at least one commit
- [ ] The branch is visible on GitHub and `main` is untouched

## Exam tie-in

A **branch** lets you work without affecting the **default branch**. You will turn
this branch into a pull request in Task 04. Remember the GitHub flow order:
branch, commit, open a pull request, review, merge.
