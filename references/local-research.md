# Local research

## Bound the corpus and keep evidence reusable

Start with the question and the locations likely to own its answer: supplied files, a named checkout, a known report, or a specific run directory. Establish canonical paths and the intended revision before following copies or generated outputs. Search filenames and exact identifiers first, then inspect relevant ranges. Expand only when a named uncertainty needs another source. Never infer permission for broad workspace indexing from a research request.

An existing report is useful evidence, not a command to repeat its work. Compare its claim, source revision, relevant dirty changes, inputs, environment, and recorded coverage with the current question. Reuse matching results; refresh only dependencies that changed or claims whose currency remains unknown. If those facts are missing, treat the report as a lead and state the gap. Do not refresh an observation date without rechecking the underlying evidence.

For decisive claims retain a compact ledger: claim; path and locator; source/run provenance; revision or artifact hash when relevant; inputs/environment; what was observed; and limitations. Preserve requested reports and useful partial findings in project-owned permanent storage when producing artifacts.

## Examples that change the evidence route

| Request | Evidence route and stopping point |
| --- | --- |
| Does the existing audit already answer this? | Read its scope and decisive findings, compare the recorded revision/inputs with current relevant files, and reuse matching evidence. Inspect only the changed dependency or unresolved claim. Report any unverified currency. |
| Why did this run fail? | Bound the search to the identified run's logs, configuration, and matching source revision. Follow the first relevant error to its producer and consumer; separate the observed failure from a proposed cause. A log proves recorded behavior for that run, not a universal cause. Stop when the mechanism is supported or name the missing reproduction. |
| A generated report disagrees with source. Which applies? | Identify the generator, canonical inputs, run revision, and artifact hash if available. Compare the generated report's provenance with the intended source. A newer filename or timestamp cannot settle authority. Explain whether it is stale, transformed, or unresolved; rerun generation only if needed and authorized. |
| Do we implement the currently supported API? | Establish the local dependency/build version and relevant implementation first. Consult official documentation or release evidence for that version and the current supported release when the question requires it. Local source establishes what this checkout does; upstream evidence establishes the support contract. Keep those claims separate and label any applicability inference. |

## Search limits and safe synthesis

Use host-supported local search tools with explicit roots and patterns. Respect ignored, excluded, vendor, generated, private, and inaccessible paths; inspect an excluded source only when the task justifies it. A filename search does not establish file contents, an indexed search may omit files, and a text miss may reflect encoding or generated data. Report which corpus and search method support a negative finding instead of claiming absence everywhere.

Compare equivalent inputs, versions, environments, units, and capture times before treating disagreement as a defect. Distinguish source-defined behavior, captured runtime behavior, report interpretation, and your own inference. Follow the evidence chain to the claim's actual authority; source, logs, and reports answer different questions.

Cite an absolute local path with line/section or run/artifact locator in the host's supported format. Add revision or SHA-256 when a mutable path could identify different evidence later. When combining local and web evidence, keep private text and identifiers out of external queries and cite each source only for what it establishes. Missing access, incomplete coverage, unmatched revisions, and unverified provenance remain explicit limits.
