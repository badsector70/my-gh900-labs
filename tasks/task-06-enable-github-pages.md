# Task 06 - Enable GitHub Pages

**Exam domain:** 2.0 Work with GitHub repositories
**Time:** about 15 minutes

## Goal

Publish the starter site in `portfolio/` as a live website using GitHub Pages.

## Steps

1. Personalise `portfolio/index.html`: change the name, tagline, about text, and
   links to your own. Commit and push the change.
2. On GitHub, go to **Settings** then **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the `main` branch and the `/docs` or root folder. Because this site
   lives in `portfolio/`, the simplest path is to either:
   - move `index.html` to the repository root, or
   - copy the `portfolio/` contents into a `docs/` folder and select `/docs`.
   Pick one, commit, and push.
5. Wait a minute, then open the published URL GitHub shows you, in the form
   `https://<your-username>.github.io/<repository>/`.

## Done when

- [ ] `portfolio/index.html` shows your own details
- [ ] GitHub Pages is enabled in Settings
- [ ] Your site loads at the published URL

## Exam tie-in

**GitHub Pages** publishes a static site from a repository branch and folder. It
is one of several sharing tools alongside **Gists** (snippets) and **Wikis**
(documentation).
