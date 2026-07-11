# Task 01 - Create your profile and first commit

**Exam domain:** 1.0 Understand Git and GitHub basics
**Time:** about 15 minutes

## Goal

Make your first real commit by editing `about-me.md`, then push it to GitHub.

## Before you start

You should already have created your own repository from this template using the
**Use this template** button, and cloned it to your machine.

## Steps

1. Open `about-me.md` in your editor and replace the prompts with your own words.
2. Check what changed:
   ```bash
   git status
   git diff
   ```
3. Stage the file. Staging chooses exactly what goes into the next snapshot:
   ```bash
   git add about-me.md
   ```
4. Commit the snapshot with a clear message:
   ```bash
   git commit -m "Introduce myself in about-me"
   ```
5. Push it to GitHub:
   ```bash
   git push
   ```
6. Open your repository on GitHub and confirm the commit appears in the history.

## Done when

- [ ] `about-me.md` describes you
- [ ] You ran `git add` then `git commit`
- [ ] The commit is visible in the repository history on GitHub

## Exam tie-in

`git add` only **stages** changes. The durable snapshot is created by
`git commit`. A clone contains the full history, not just the latest files, which
is what makes Git **distributed**.
