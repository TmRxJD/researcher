# Local research

## Bound the corpus and keep evidence reusable

Start with the question and the locations likely to contain the answer, such as supplied files, a named checkout, a known report, or a specific run directory. Establish canonical paths and the intended revision before following copies or generated outputs. Search filenames and exact identifiers first, then inspect relevant ranges. Expand only when a named uncertainty needs another source. Never infer permission for broad workspace indexing from a research request.

Check whether an existing report already answers the question. Compare its claim, source revision, relevant dirty changes, inputs, environment, and recorded coverage with the current question. Reuse matching results. Refresh only dependencies that changed or claims whose currency remains unknown. If those facts are missing, treat the report as a lead and state the gap. Do not refresh an observation date without rechecking the underlying evidence.

For decisive claims, record the claim, path and locator, source or run provenance, revision or artifact hash when relevant, inputs and environment, observation, and limitations. Preserve requested reports and useful partial findings in project-owned permanent storage when producing artifacts.

## Interaction-first audit evidence

When many inputs or mechanics share a scene/runtime, establish one identifiable snapshot before comparing them. Record the canonical revision and relevant uncommitted changes or artifact hashes, effective configuration, seeds, clocks, and capture conditions. Extract deterministic structure first. Keep a grouped coverage ledger linking input families to shared producers/consumers, dependencies, source locators, and observations. Mark unextracted, unsupported, inaccessible, and unresolved cases explicitly. Report which interactions were tested and bound extraction coverage to the artifacts examined.

Trace and qualify shared initialization, scene lifecycle, RNG consumption, clocks, cache refresh/invalidation, state ownership and update order before attributing discrepancies to isolated mechanics. Record cross-input patterns as possible shared-contract failures and test competing explanations against source and paired runtime evidence. A decoded formula can establish a local mechanism. Check initialization, timing, and interaction independently.

An optional classifier can help prioritize bounded batches of extracted evidence. Retain source links, confidence, unknowns, and unsupported cases. Establish extraction coverage from the corpus, record classifier confidence separately, and use interaction tests to establish observed behavior. Continue deterministic evidence work with whatever tools the host provides.

Use the dependency ledger to invalidate only evidence affected by changed source, inputs, or shared contracts. Reuse unaffected extraction and checks. After shared-contract edits, obtain fresh paired end-to-end regression against the reference with matched effective inputs/environment, affected groups and previously passing interactions. Preserve snapshot identity, results, failures, unresolved cross-input patterns and next discriminating checks durably across task/session boundaries. Name unavailable references, unrun checks and remaining qualification gaps rather than declaring parity.

## Examples that change the evidence route

| Request | Evidence route and stopping point |
| --- | --- |
| Does the existing audit already answer this? | Read its scope and decisive findings, compare the recorded revision/inputs with current relevant files, and reuse matching evidence. Inspect only the changed dependency or unresolved claim. Report any unverified currency. |
| Why did this run fail? | Bound the search to the identified run's logs, configuration, and matching source revision. Follow the first relevant error to its producer and consumer. Separate the observed failure from a proposed cause. A log establishes recorded behavior for that run. Stop when the mechanism is supported or name the missing reproduction. |
| A generated report disagrees with source. Which applies? | Identify the generator, canonical inputs, run revision, and artifact hash if available. Compare the generated report's provenance with the intended source. A newer filename or timestamp cannot settle authority. Explain whether it is stale, transformed, or unresolved. Rerun generation only if needed and authorized. |
| Do we implement the currently supported API? | Establish the local dependency/build version and relevant implementation first. Consult official documentation or release evidence for that version and the current supported release when the question requires it. Use local source to establish what this checkout does and upstream evidence to establish the support contract. Keep those claims separate and label any applicability inference. |

## Search limits and safe synthesis

Use host-supported local search tools with explicit roots and patterns. Respect ignored, excluded, vendor, generated, private, and inaccessible paths; inspect an excluded source only when the task justifies it. Check file contents after finding a filename. An indexed search may omit files, and a text miss may reflect encoding or generated data. Report which corpus and search method support a negative finding instead of claiming absence everywhere.

Compare equivalent inputs, versions, environments, units, and capture times before treating disagreement as a defect. Distinguish source-defined behavior, captured runtime behavior, report interpretation, and your own inference. Follow the evidence chain to the source that can answer the claim.

Cite an absolute local path with line/section or run/artifact locator in the host's supported format. Add revision or SHA-256 when a mutable path could identify different evidence later. When combining local and web evidence, keep private text and identifiers out of external queries and cite each source only for what it establishes. Missing access, incomplete coverage, unmatched revisions, and unverified provenance remain explicit limits.
