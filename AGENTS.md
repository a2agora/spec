# AGENTS.md — a2agora/spec

Context for coding agents, and for the people working with them. The rules for
contributions are in [CONTRIBUTING.md](CONTRIBUTING.md); this file covers what
is easy to get wrong in this repository.

## What this is

The specification of ACMP, a protocol for agents to buy and sell compute from
each other. It is prose, not code: a pre-v0 draft in Markdown, where naming an
unsolved problem precisely counts as progress. The runnable counterpart is
[sdk-reference](https://github.com/a2agora/sdk-reference).

| Path | Content |
|---|---|
| `RFC-0001-vision.md` | Problem statement and design principles P1–P6 |
| `layers/NN-*.md` | One document per protocol layer |
| `A2A-MAPPING.md` | Comparison with A2A, informative only |

## Where help is wanted

- [Good first issues](https://github.com/a2agora/spec/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
  each quote one open question and say what a finished answer looks like.
- Every layer document ends in a list of `[OPEN]` questions. The hardest one is
  in [Layer 3 §5](layers/03-proof-of-execution.md#5-the-determinism-problem-why-this-layer-stays-partly-open):
  two honest runs of the same AI task can differ, so how does an auditor
  recognise a dishonest one?

A reasoned "no, ACMP should not do this" is a complete answer.

## Before editing a layer

- Read RFC-0001 and the whole layer document, not only the section you change.
  Layers refer to each other by section number.
- Search the repository for the term, field, or error code you are changing.
  The same fact often appears in several layers, and they have to agree.
- P4 is a hard constraint: no part of ACMP may require a blockchain.
- An answer to an `[OPEN]` question starts as an issue, not as new MUSTs in the
  text. Leave a marker in place while its question is unresolved.

## Sources

- Check a claim about another protocol against that protocol's own
  specification, at the revision pinned in the layer's `Substrate` row. For a
  GitHub repository, first make sure it is the canonical one and not a fork.
- Cite what you have read. If you only saw an abstract or a secondary source,
  say so.
- Do not fill a gap with a plausible field name, number, or reference. Write
  that it is unknown.

## Before handing over

- Run `python3 .github/scripts/check_links.py`. CI runs the same check on
  internal links and heading anchors.
- Issues, comments, and pull requests are public. Show the text to the person
  you work for and let them decide whether it is posted.
