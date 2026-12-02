# Researcher

Researcher is a standalone, text-only agent skill for investigating local evidence, researching online sources, fact-checking, and reviewing evidence. It teaches agents how to frame a question, choose where to search, verify claims against original evidence, and explain what remains uncertain.

## Install in Codex

Clone the repository into your personal skills directory. This example uses the default Codex home.

```sh
git clone https://github.com/TmRxJD/researcher.git ~/.codex/skills/researcher
```

If you use a custom Codex home, clone into its `skills/researcher` directory instead. Open a new session and invoke `$researcher` with your research question. The skill uses the search and source tools available in your agent host. It has no runtime dependencies.

## Use it

> $researcher Verify what npm audit checks, using current npm documentation. Explain what a clean result can establish.

> $researcher Check whether the existing audit covers the current checkout. Cite the report, its recorded revision, and any changed source that affects its findings.

The [main workflow](SKILL.md) covers quick verification, deep investigations, and systematic reviews. Agents load the relevant guide when a task needs more depth.

- [Local research](references/local-research.md) covers repositories, reports, logs, artifact provenance, and shared-runtime audits.
- [Search techniques](references/search.md) covers focused queries, source discovery, citation chaining, and formal database strategies.
- [Source verification and synthesis](references/evidence.md) covers provenance, conflicting evidence, quantitative claims, and uncertainty.
- [Evidence review and reproducibility](references/evidence-review.md) covers eligibility criteria, search logs, screening, and synthesis.
