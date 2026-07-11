# Task 08 - Secure your account and repository

**Exam domain:** 6.0 Privacy, security, and administration
**Time:** about 20 minutes

## Goal

Turn on two-factor authentication, write a security policy, and understand the
controls that protect a repository.

## Steps

1. **Enable two-factor authentication (2FA)** on your GitHub account:
   - Go to your account **Settings**, then **Password and authentication**.
   - Set up 2FA with an authenticator app or a passkey, and save your recovery
     codes somewhere safe.
2. **Complete `SECURITY.md`** in this repository. Replace the prompts with how you
   would like vulnerabilities reported privately.
3. **Explore branch protection**. In **Settings** then **Branches** (or **Rules**),
   look at the options to require a pull request, require review, or require status
   checks before merging to `main`. You do not have to enable them here; the goal
   is to know what each one prevents.
4. Commit and push your `SECURITY.md` change.

## Done when

- [ ] 2FA is enabled on your account
- [ ] `SECURITY.md` describes private reporting in your own words
- [ ] You can explain what branch protection prevents

## Exam tie-in

Match the control to the risk: **2FA and passkeys** reduce account takeover.
**Branch protection** prevents unwanted merges. **Repository roles** grant least
privilege. **Dependabot** raises pull requests for vulnerable dependencies.
**Secret scanning push protection** blocks supported secrets before they enter a
repository.
