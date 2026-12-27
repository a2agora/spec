# CLAUDE.md — a2agora/spec

@AGENTS.md

The rest of this file is for maintainers.

## Good first issues — relevance check after refactors

The `good first issue` label is used on issues that point at a specific `[OPEN]`
marker inside a `layers/NN-*.md` file (see [CONTRIBUTING.md](CONTRIBUTING.md)).
These go stale silently: a merge can answer, remove, or renumber the referenced
question without anyone touching the issue.

**Run this check after merging any PR that touches `layers/*.md`, `RFC-0001-vision.md`,
or `A2A-MAPPING.md` — and after any merge in the sibling `sdk-reference` repo that
implements a layer these issues reference (e.g. an escrow-agent PR can retire a
Layer 4 open question even though no file in this repo changed):**

CI helps but does not decide: `.github/workflows/spec-checks.yml` prints the
open `good first issue` list on any PR that edits spec text, so the list is in
front of you at review time. Judging whether a marker went stale is still
yours.

1. `gh issue list --repo a2agora/spec --label "good first issue" --state open`
2. For each issue, open it and find the `[OPEN]` question(s) it points at
   (usually linked as `layers/NN-*.md#open-questions`).
3. Check the current file: does that exact `[OPEN]` bullet still exist?
   - Still there, unanswered → issue stays open, no action.
   - Answered, removed, or folded into normative text → close the issue with a
     comment linking the commit/PR that resolved it.
   - Section renumbered/renamed → update the issue body's link, don't close it.
4. If a merge added *new* `[OPEN]` bullets that are good newcomer-sized questions,
   consider filing new `good first issue` entries rather than leaving them
   undiscoverable. Write them in the house form the existing ones use —
   **Context** (quote the `[OPEN]`, link the layer file), **Your task** (two to
   four concrete angles), **Done =** (what a mergeable answer looks like).
   Use absolute links (`https://github.com/a2agora/spec/blob/main/…`): GitHub
   does not resolve relative links in issues.
   The forms in `.github/ISSUE_TEMPLATE/` are for contributions arriving *from
   outside* and are not the shape a maintainer-filed issue takes.

Never assume an issue is still valid just because it's open — the label is a
promise to newcomers that the task is real and doable; a stale one wastes their
first contribution.
