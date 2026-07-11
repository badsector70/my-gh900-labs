# Task 04 - Open a pull request

**Exam domain:** 3.0 Collaborate using GitHub
**Time:** about 20 minutes

## Goal

Propose your branch for merging by opening a pull request, link an issue so it
closes automatically, then merge it.

## Steps

1. First create an issue to link to. Go to the **Issues** tab, click **New
   issue**, choose the **Task** template, and describe the change from Task 03.
   Note its number, for example `#1`.
2. Open a pull request from your branch:
   - On GitHub you will see a prompt to **Compare & pull request** after pushing.
   - Or go to the **Pull requests** tab and click **New pull request**, with
     `main` as the base and `add-favourite-tool` as the compare branch.
3. Fill in the pull request template. In the description add a closing keyword:
   ```text
   Closes #1
   ```
4. Request a review if you are working with someone, then **Merge pull request**.
5. Confirm the linked issue closed automatically when the pull request merged.
6. Tidy up by deleting the merged branch when GitHub offers to.

## Done when

- [ ] An issue exists and is linked from the pull request
- [ ] The pull request used the template and a `Closes #n` keyword
- [ ] The pull request is merged and the issue closed automatically

## Exam tie-in

A **pull request** proposes branch changes, runs checks, and collects review
before merge. A **draft pull request** gives early visibility before it is ready.
Closing keywords such as `Closes`, `Fixes`, and `Resolves` link and close issues
on merge.
