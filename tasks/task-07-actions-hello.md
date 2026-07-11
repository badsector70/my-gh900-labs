# Task 07 - Run a GitHub Actions workflow

**Exam domain:** 4.0 Apply modern development practices
**Time:** about 15 minutes

## Goal

See automation in action: trigger the sample workflow, read its logs, then extend
it.

## Steps

1. Look at the workflow file at `.github/workflows/hello.yml`. Notice:
   - Workflows live in `.github/workflows/`.
   - The `on:` block lists the events that trigger it (push, pull request,
     manual).
   - A `job` runs on a runner (`ubuntu-latest`) and contains `steps`.
2. Trigger a run by pushing any commit, or use the **Run workflow** button on the
   **Actions** tab (the `workflow_dispatch` trigger).
3. Open the **Actions** tab, click the run, and read the step logs.
4. Edit `hello.yml` to add a second step, for example:
   ```yaml
   - name: Show the date
     run: date
   ```
5. Commit and push, then confirm the new run passes with both steps.

## Done when

- [ ] You triggered the workflow and read its logs
- [ ] You added a second step
- [ ] The new run completed successfully

## Exam tie-in

**GitHub Actions** automates building, testing, scanning, and deploying. Workflows
are YAML files in `.github/workflows/` that run on events. **Secrets** store
sensitive values for workflows, and a **matrix** runs the same job across several
configurations.
