# Researcher — Follow the Claim to Its Source

The release notes say a feature shipped.

The run report has no trace of it.

Which source would you trust?

Open the run record. It turns out the run used an older build.

Now we have a better question. What did the feature do in a run that actually used the release?

Researcher is a standalone agent skill for tracing questions like this to evidence you can inspect. Use it to check a claim, investigate a discrepancy, or document a reproducible evidence review.

## Follow the claim

Start with the build, date, and environment that matter.

Find the narrowest source that owns the fact. Open the relevant passage, table, or artifact.

When two sources still disagree, record what each one covers. Then ask what single observation could change your answer.

### When another perspective helps

Is the next clue in a Rust repository? Use [Ungrep](https://github.com/TmRxJD/ungrep) to locate source sites and dependencies in the configured corpus. Verify the relevant code at the revision you're investigating.

Do both explanations still fit? Give [2MP](https://github.com/TmRxJD/2mp) the observations and ask what the rivals predict. Use the difference to narrow the next search or check.

If the inquiry stalls, ask [Jiminy](https://github.com/TmRxJD/jiminy) for one next action at the checkpoint. Give it the missing fact and the evidence you've already searched.

Maybe the remaining question needs a controlled run. Send [WSNH](https://github.com/TmRxJD/wsnh) the baseline, the allowed scope, and the observation that would settle the claim.

For a consequential software finding, bring [Kritic](https://github.com/TmRxJD/kritic) the exact artifact, completed checks, and the remaining review question. Verify material findings against their sources.

If the user asks to hand off the review, use [Session Discipline](https://github.com/TmRxJD/session-discipline) to pass along the source locators, search limits, and open question.

<details>
<summary>Install and try Researcher</summary>

1. Pick the install folder for your host. Here `~` means your home folder on Linux and your user profile folder on Windows.

   | Host | Install folder | Verify in a new session |
   | --- | --- | --- |
   | [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/researcher` | Find `researcher` in `/skills` or type `$researcher`. |
   | [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/researcher` | Find `researcher` in `/skills` or type `/researcher`. |
   | [Hermes](https://hermesagent.com/docs/user-guide/features/skills) | `<active Hermes home>/skills/researcher` | Check `hermes skills list`, then type `/researcher` in chat. |

   The [Hermes home](https://hermesagent.com/docs/user-guide/profiles) is usually `~/.hermes` for the default profile or `~/.hermes/profiles/<profile>` for a named profile. Use the profile's actual `HERMES_HOME` if customized. For a named profile, check with `hermes -p <profile> skills list`. If Hermes runs in WSL, use its Linux home.

2. Create the parent `skills` folder if needed. If the skill is already installed, keep your existing copy. For a fresh install, run this in your terminal and replace `INSTALL_FOLDER` with the full path from the table.

   ```sh
   git clone --branch main https://github.com/TmRxJD/researcher.git "INSTALL_FOLDER"
   ```

   You can also [download the repository as a ZIP](https://github.com/TmRxJD/researcher/archive/refs/heads/main.zip). Extract the repository contents directly into the install folder so `SKILL.md` sits directly in `skills/researcher/`. Keep `references/` next to `SKILL.md`.

3. Open a new session in the same host or profile and check the skill using the table.

To update an unmodified clone of this repository, run `git pull --ff-only origin main` from the installed folder. For a ZIP install or a customized copy, download the new version into a separate folder, compare the files, and merge any changes you want to keep.

The skill is text-only and uses your host's search and source tools. It has no runtime dependencies.

> $researcher Verify what npm audit checks, using current npm documentation. Explain what a clean result can establish.

</details>

<details>
<summary>Choose a research method</summary>

The [main workflow](SKILL.md) covers quick verification, deep investigations, and systematic reviews.

- [Local research](references/local-research.md) covers bounded repository and file searches, reuse of reports, provenance, and local and web authority.
- [Search techniques](references/search.md) covers focused queries, source discovery, citation chaining, and formal database strategies.
- [Source verification and synthesis](references/evidence.md) covers provenance, conflicting evidence, quantitative claims, and uncertainty.
- [Evidence review and reproducibility](references/evidence-review.md) covers eligibility criteria, search logs, screening, and synthesis.

</details>
