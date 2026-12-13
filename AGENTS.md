# AGENTS.md: profile README

This is a GitHub profile repository. `README.md` is the public profile page. Its
content is public-facing copy: plain words, American English, nothing private.

## Commands

There is no build or test suite. Only the values between the `ce-apps`, `npm-dl`,
`jira` and `checked` markers are rewritten by a daily workflow. Every other number in the
README (for example years of experience) is kept by hand:

```bash
python3 scripts/refresh-readme.py   # rewrites the generated spans; needs network
```

Run it before saying a change to the script works, and show the real output. If it
cannot read the app count or the download count it fails and leaves the README as it
was, not a guess. The Jira count is optional: without its credentials the sentence is
written without a number.

## Rules

- Never hand-edit text between `<!--auto:...-->` and `<!--/auto-->` markers. The
  workflow `.github/workflows/refresh-readme.yml` owns it.
- A number needs a checkable source. If there is none, leave the number out.
- Everything in this repo is public. Add no new addresses, logins, keys or tokens, and
  no private product or customer details. The public contact links already in
  `README.md` stay as they are.
- Workflow secrets live in the repository settings. Never write one into a file.
- Keep the page light and plain. No hype, no claims that cannot be checked.

## Branches and pull requests

- The default branch is `master`. The workflow pushes its daily refresh there.
- One change per branch and pull request: `type/short-slug`, title `type: subject`.
- No `Co-Authored-By` lines. Never push to `master` without the owner's yes.

## Forbidden outright

- Any recursive force delete, in any spelling.
- `git stash`, or any git command that throws away uncommitted work.

## Read when

| When you are about to...             | Read                                  |
|--------------------------------------|---------------------------------------|
| Change how numbers are refreshed     | scripts/refresh-readme.py             |
| Change when the refresh runs         | .github/workflows/refresh-readme.yml  |
