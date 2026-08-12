# HANDOFF — proj-template

_Snapshot taken 2026-08-12, before returning the lab laptop._

## What this is
A directory-layout convention for research projects, not code. Empty subdirectories each
holding a `README.md` that explains what belongs there: `analysis`, `data`, `experiments`,
`feedback`, `figures`, `model`, `products`. The top-level README also documents the lab's
process norms — keep a Notion or Google Doc project log, preregister on OSF before the
first pilot ("a plan, not a prison"), write manuscripts in Typst or Overleaf, and
triple-check that any behavioral CSV pushed to a public repo is anonymized with no bare
Worker IDs. `contributions.md` is a CRediT-style contributor template.

## Where it stands
Branch `main`, clean working tree, in sync with `origin`
(`github.com/wasita/proj-template`). Three commits, last one 2026-06-19 (`add other
subdirs`). Not dormant so much as finished — a template like this does not need ongoing
work.

## Uncommitted work on the old laptop
None. Nothing at risk.

## Worth re-cloning?
Only when you start a new project and want the scaffold, and even then "Use this template"
on GitHub is the right move rather than keeping a working copy around. Nothing here is
laptop-specific.

## Landmines
None. No code, no credentials, no data — only READMEs, a LICENSE, and a `.gitignore`.
Minor cosmetic bug worth a one-line fix someday: the `figures` and `model` bullets in the
README have malformed markdown (a stray backtick and a doubled list marker).
