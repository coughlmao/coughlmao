# README variants

Three README versions for different audiences. The live profile uses `README.md`
(the job-application version). The others are ready to swap in.

| File | Use case | Banner |
| --- | --- | --- |
| [`../README.md`](../README.md) | First job at startups: ownership, shipping, AI/full-stack proof | Blue "first-role" banner |
| [`oss-maintainer.md`](oss-maintainer.md) | Maintainer / maintainer-track roles: docs, CI, i18n, policy, triage | Green/purple "maintainership" banner |
| [`freelance.md`](freelance.md) | Freelance/contract work: scoped features, integrations, hardening | Orange "freelance" banner |

## Switching

To use a variant as the live profile README:

```bash
cp variants/oss-maintainer.md README.md
git add README.md
git commit -m "Use OSS maintainer README"
git push
```

Or preview a file without changing the profile:

```text
https://github.com/coughlmao/coughlmao/blob/variants/oss-maintainer.md
```

To keep permanent branches, create a branch from `main`, copy the variant to
`README.md`, and push that branch. GitHub serves the profile from the default
branch, so switch the default branch or copy the file when you want it live.

## About the numbers

The metrics come from the private **OSS Contributions** GitHub Project (project #2,
created 24 Nov 2026): 30 items, 25 in Done, 5 in In Review, across 13 repositories.
The board is a tracking board, not a strict authorship log: a few linked PRs were
written by other contributors (for example Tracekit #1029 by John Costa and
pubchem-finder #139 by Amal Saidov). The README's "Selected merged PRs" list only
includes pull requests authored by `coughlmao`.

## Keeping it synced

Automatic sync needs read access to the private project. The current `gh` token
has `repo`, `workflow`, `read:org`, and `gist` scopes but not project read access,
so a GitHub Action would need a fine-grained PAT or GitHub App with project read
permissions stored as a repository secret. The workflow can read the board's
column counts and selected items, then update the metrics and table. I can scaffold
that workflow once you decide whether the board or the merged-PR list is the source
of truth.
