# Changelog

## 0.241.3

### Patch Changes

- 1fe0aa9: Check project verification commands against the starting fixture and complete control before native improvement trials. Recheck shared task failures before repeating a one-off loss when the screen shows no candidate gain.

## 0.241.2

### Patch Changes

- 7899aed: A proven correction of a static contradiction is also installed when the behavioural search ran out of budget, even with a weakness still pending; the behavioural ending is kept in `behavioural_result` beside the install, never reported as a measured gain.

## 0.241.1

### Patch Changes

- d47729b: When an installing run has already measured an attempt and a later evaluation author overruns its time box, the run ends `no_change` on the measured result (with `later_construction_failed`), and the verified-correction lane can still run, instead of `budget_exhausted`.
- 419d21b: An installing run that runs out of budget after measured attempts that showed no gain now ends `no_change` / `evaluation_no_improvement` (with `budget_exhausted_during_search`), and the verified-correction lane can run on those attempts. A run that ran out while a gain was pending (a confirmation, or a fixed task with nothing lost) still ends `budget_exhausted`.
- 558428d: A confirmed gain is no longer refused because the install review called an accompanying line unmeasured when that line is itself a verified correction: a cited line of a contradiction the candidate resolves, naming no new reference, with nothing introduced. The review records the accepted lines in `corrections_accepted`.

## 0.241.0

### Minor Changes

- 02d18fa: Old run outputs are deleted automatically. When `ahl improve` creates a run in its state directory, earlier `run-*` folders of that project are removed if they are older than `AHL_RUN_RETENTION_DAYS` (default 30). The newest `AHL_RUN_KEEP` (default 10) are kept, as is any run named by the incremental pointer or record. `AHL_RUN_RETENTION_DAYS=off` disables it, and an explicit `--output` is never touched. `scripts/isolated_project_check.py` now also removes its own leftover check folders older than a day and their registered worktrees before it starts.

### Patch Changes

- 39ca681: The verified-correction lane also runs for a plain `ahl improve` (without `--from-audit`): an installing run whose candidate corrects current static contradictions of the project, and passes every gate, installs that correction instead of ending `no_change`. A run whose candidates correct no contradiction is unchanged.
- 94422af: An installing run whose claims the baseline refuted no longer stops after the second one. Each refuted claim starts a fresh claim line with its own refinement, up to three refuted claims, within the budget, trial and attempt limits. The proposer sees the feedback of every refuted claim and is asked for a different weak outcome.

## 0.240.1

### Patch Changes

- f9f3fc2: After each Codex trial or preparation session, AHL deletes what Codex regenerates in the temporary `CODEX_HOME` it created (plugin downloads, caches, session databases) and keeps only the configuration, saving about 50 MB per session: a typical improve run drops from about 1.3 GB to about 0.3 GB. The user's own Codex home is never touched.

## 0.240.0

### Minor Changes

- 7134c07: `AHL_CODEX_EFFORT` pins the reasoning effort of AHL's Codex preparation sessions and trials, next to `AHL_CODEX_MODEL`, without editing the user's Codex `config.toml`.

## 0.239.1

### Patch Changes

- 4c21ea4: Before any grader runs, an evaluation whose control fixtures are shared between states or with the task's input fixture, or whose complete control lacks a declared artifact, goes back to the author once with every offending task named and the reminder never to loosen a grader to pass a control.
- 156e9b3: A grader control written as a single file instead of a workspace directory is named in the same up-front repair request as the other control defects.
- b4d5d36: A verified correction may only remove or reword a dead reference: a replaced line that names a command, path or link its original line did not is refused (`correction_adds_a_reference`), because an existing command named in place of a dead one can make a new false claim no gate verifies.
- 9ced744: When an installing run has already measured an attempt without a gain and a later evaluation cannot be built within the repair passes, the run now ends `no_change` on the measured result (recording `later_construction_failed`, and letting the verified-correction lane run) instead of `invalid_input`.
- 0aaaf5c: The recheck before an uninformative stop also runs when most trials are agent failures and a few are runtime or tool failures (`mixed`), instead of only when every trial is an agent failure.
- 31d6059: When an evaluation author rewrites the staged `harness_paths` or names a skill, the controller restores its own values before validation instead of spending a construction repair pass on them.

## 0.239.0

### Minor Changes

- f428581: `AHL_CODEX_MODEL` pins the model of AHL's Codex preparation sessions and trials without editing the user's Codex `config.toml`. Trials and preparation sessions now read the Codex defaults the same way.

### Patch Changes

- f18df47: The verified-correction lane also runs when a first-run gain was not confirmed by the repeats (`improvement_not_confirmed`), so a correct fix of a static contradiction is no longer dropped because a flaky task briefly favoured it.
- 93fcbce: A verified correction may also change the lines of other contradictions the same candidate resolves, so fixing two dead references at once is no longer refused as an edit beyond the cited lines.
- 32a3644: The evaluation author's contract now shows the grader argv shape (an interpreter first, such as `["python3", "graders/check.py", "{workspace}"]`), and a grader self-test repair asks the author to run every grader on its controls, not only the one reported, so a defect shared by several graders no longer exhausts the repair passes.
- e681c59: An installing run whose agents finished their turn but failed every task in both arms, controls included, with a stated grader reason now has the evaluation author rebuild the tasks (at most twice) before it ends `evaluation_uninformative`; a runtime failure still stops at once.

## 0.238.0

### Minor Changes

- 4bbbac2: `ahl improve` installs a verified correction of a static harness contradiction when the paired evaluation shows no gap to measure: the candidate must only replace or remove the lines the finding cites, the profile check must show the finding resolved and nothing introduced, no evaluated task may be lost, and the install review must be consistent. The result stays `evaluation_no_improvement`, and the receipt and report name `install_basis: verified_correction`; a measured install now names `measured_improvement`. Gap findings never use this lane.

## 0.237.0

### Minor Changes

- 645ff1d: `ahl improve --from-audit` can select a harness-profile finding from a saved audit report after a fresh recheck, and the controlled proposer receives the private `harness-profile.json` next to the analysis brief. A selected finding still goes through the paired evaluation, confirmation and install review.
- a63c684: The harness profile now reads the decision records a checkout keeps (adr-tools and MADR layouts, accepted and superseded statuses only) and the cheap architectural patterns of its tree (internal dependencies between workspace packages, generated-code and migration folders). A harness line that runs a tool an accepted decision ruled out, or that still states a superseded decision, becomes a contradiction; decision records or a pattern that no instruction file mentions become gaps. They carry stable ids and counted evidence, and reach the brief, the proposer and `ahl audit` like the other profile findings. Unclear records never produce a finding.
- e689e0e: The harness profile now also checks the commands and paths in skills, slash commands, agent definitions and hook handlers against the project, with the same findings, ids and rules as the instruction files; a hook command is judged only after `$CLAUDE_PROJECT_DIR` is expanded.
- 5fb79b9: The harness profile now flags a runtime version a root instruction file states (`Python 3.9`, `Node 16`, `Go 1.20`, `Rust 1.70`) below the minimum, or other than the exact pin, that `requires-python`, `engines.node`, `rust-version`, the `go` directive, `.python-version`, `.nvmrc` or `.node-version` declare, as a `version_contradicted` finding in `ahl audit`, the analysis brief and the proposer's citable claims.

### Patch Changes

- 17c639c: `ahl improve --agent codex` refuses an `--output` under `/dev` (such as `/dev/shm`) up front: Codex's sandbox mounts a private `/dev`, so its sessions could not read the run's inputs and the run ended inconclusive after the proposer found nothing to read.
- e08352b: The probe review also treats a task as leaking when it asks for an output field, column or file whose name or description is the claimed behaviour itself.
- 8ae9ed4: A manifest repair request for a per-task field (such as a grader written as one string) now asks the author to fix that field in every task, so a defect repeated across tasks no longer uses up the repair passes one task at a time.
- 1be8326: After a Codex trial, the git directory moved beside the workspace is put back as the workspace's own `.git` before grading, so graders and their self-tests see an ordinary repository.
- 18409eb: A skill's path reference that exists in one of its subfolders or a sibling skill, or a version token such as `x402/2.0`, is no longer reported as a missing path.

## 0.236.0

### Minor Changes

- a0c1393: An installing `ahl improve` run now has a fresh, independent session read the task texts of each newly built evaluation before any trial, seeing only the claim and those texts. A task whose text states the rule, names the document that states it, or tells the agent to follow the project's conventions for exactly that behaviour is sent back to the author once to be rewritten as a plain user request; a review that cannot be had never stops the run, and the verdicts are recorded as `probe_review`.

### Patch Changes

- 2a2d1cf: The evaluation author is told to state the deliverable and its format in a task and never the behaviour the claim is about; the earlier rule to state every end state the grader checks made authors spell the rule under test out as an outcome. A development task and its held-out task must be different situations.
- 2bef44c: Processes a trial or grader command leaves running, such as build daemons that detach into their own session, are killed when the command ends. They used to pile up over the trials of a run until the run was killed by the memory limit before reaching a verdict. On Linux with a systemd user manager, each agent session also runs in a memory-limited scope of its own (`AHL_SESSION_MEMORY_MAX`, default 8G, `off` to disable), so a session whose commands outgrow the limit is killed alone instead of taking the run down.
- 92b01a4: In an installing run, a trial the agent did not finish inside the per-trial limit counts as a failed trial (marked `timed_out`) instead of ending the whole run as `evaluation_failed`; a loss or a fix that rests on it still has to hold in the fresh repeats.

## 0.235.0

### Minor Changes

- 18aca87: `ahl analyze` and `ahl improve` now compare the repository with the instruction files and give the proposer the result. The analysis brief gains a bounded `harness_profile` section and a private `harness-profile.json`, `report.md` lists the findings, a mechanism may cite a finding id as evidence, and a first run with history but no verified outcome may be seeded with the best profile finding like any other static convention. Findings stay hypotheses: nothing installs without the existing evaluation, confirmation and review gates.
- 5af6a2b: `ahl analyze` and `ahl improve` now count the commands the agent ran in the native sessions they read, reduced to a closed vocabulary (declared scripts and targets, known verification tools, package managers) with no arguments, paths or secrets, counted per session with lineage left unknown. Commands run in several sessions that the harness never names, a package manager the sessions use instead of the one the harness names, and run-shaped rules the user repeats that the harness lacks become findings in the harness profile, with the same citable ids and the same evaluation gates as the static findings. The run receipt also lists which profile findings the candidate harness resolves or introduces, as an observation only.
- 3d99f08: `ahl audit` adds a read-only project profile (technologies, package managers, declared and CI commands, layout) and compares it with the instruction files. It lists harness lines the repository contradicts (a script, target or path that is not there, a contradicted package manager or test runner, instruction files that disagree) and facts it declares that the harness never states (a non-default toolchain, a verification command), each with a stable id, counted evidence and a proposed update. Nothing is executed or installed; the findings are hypotheses for `ahl improve`.

## 0.234.3

### Patch Changes

- 4c672e0: Pure Codex sessions and trials now disable every user-level skill, naming each `SKILL.md`: Codex ignores a disable entry that names the skill folder, so the user skills AHL meant to exclude had been loading all along.
- edc8566: The trim of unmeasured rules applies once per run on any measured attempt, so a candidate that already went through the prune and still carries a rule no task measured is trimmed instead of refused whole. A pruned, refined or trimmed candidate is judged on the evaluation that was last built, not on an earlier claim's tasks. Codex trials get a repository fixture's git directory outside the workspace and granted as writable, since the sandbox keeps a workspace's own `.git` read-only. An empty `.git` directory, which the Codex sandbox leaves in the temporary directory, no longer counts as a source checkout.

## 0.234.2

### Patch Changes

- 7fa917f: A run whose trials were refused for a usage limit of the agent account ends `blocked` with `provider_usage_limit_reached` and the provider message, instead of `evaluation_failed`.
- 1bb1082: The install review now runs before the confirmation repeats. When it finds rules that no task measured, the proposer removes exactly those and the remaining change is judged, confirmed and installed, instead of the whole confirmed improvement being refused; a change it finds contradictory or test-specific ends the run without spending the repeats. A consistent early review is reused at install.

## 0.234.1

### Patch Changes

- 9fe9dd6: After a recheck, a later proposal is no longer judged on the rebuilt tasks of the earlier claim: the prune and refinement reuse are cleared when the measured attempt moves. The install reviewer checks every added sentence, fallbacks included, against each remaining rule. The receipt records how many rechecks ran.
- 6f9738a: A run may recheck suspect tasks twice, since a rebuilt evaluation can carry a defect of its own. After a lost task is dismissed by its repeats, the before/after comparison in the receipt no longer calls the run regressed. The install reviewer works in a folder outside the run output. The evaluation author is told that a grader may only require names, strings or formats the task states. An installing run no longer ends blocked when a root instruction edit carries an optional instruction plan that does not validate; the plan is ignored and the evaluation decides. The install reviewer also sees the instructions of the tasks whose gain was confirmed and refuses a change that carries a rule no task measured (`unmeasured`).

## 0.234.0

### Minor Changes

- 53767dd: An installing `ahl improve` run now has a fresh, independent session review a confirmed candidate against the harness files it changes before installing it. A candidate the reviewer calls `contradicts` or `test_specific`, or one with no usable review, is not installed: the run ends `no_change` with `candidate_inconsistent`, and `install_review` in the receipt carries the verdict, reason and conflicts.

### Patch Changes

- 0323530: An installing `ahl improve` run now repeats a task the candidate lost (the baseline passed it, the candidate failed it) in both arms before that loss can end the run as `candidate_regressed`; a loss that does not repeat is not a regression, so a confirmed fix of the same attempt is still applied and otherwise the run ends `no_change`. The evidence is recorded as `regression_check`.

## 0.233.7

### Patch Changes

- aaf075f: The recheck of tasks both arms fail for the identical stated reason now runs on any measured attempt, not only the first: a declined proposal and a refuted first claim no longer leave a later grader defect unchecked.
- d57b266: The recheck of suspect tasks no longer needs the two arms to state the same reason: any claim task both arms fail with a stated grader reason goes back to the evaluation author once, since graders quote each arm's own output in their messages. A recheck lasts exactly one attempt: when its rebuilt evaluation refutes the claim, the next attempt asks the proposer again instead of rebuilding the same candidate a second time.
- f11357f: When both arms of an installing run fail a claim task with the identical stated grader reason, the evaluation author rechecks those tasks once, with the same candidate, before the result can steer a refinement; the trial ceiling of an unconfigured run rises to 100 to leave room for it. A refinement after a rejected first candidate now gets the measured feedback instead of the rejection prompt and a reset candidate. Fixtures may no longer name absolute paths outside the workspace.
- aaf075f: The complete control of every authored task is also graded in a workspace that holds the harness files a trial gets, so a grader that counts new or changed files in the tree is sent back to its author instead of failing every trial of both arms. The author is told to ignore those files. Two failure reasons count as the same when they differ only in the names, paths and numbers each arm put into them. A refining proposer is told never to write a rule whose only support is a failed check, nor one that contradicts another rule of the same file.
- 8abeb37: Claude trials no longer see the sandbox's root placeholder entries as untracked files, no longer fail `git checkout -b <branch> origin/main` on the read-only `.git/config`, and can no longer read the host's `/tmp` from commands.

## 0.233.6

### Patch Changes

- 226e655: When a Claude subscription login exists, a gateway address (`ANTHROPIC_BASE_URL`) and its model aliases are dropped together with the API key or token, instead of sending the login to a gateway that refuses it.
- 34838e5: A candidate that updates a project skill is blocked only by skill-bundle defects its edit introduces; one the baseline bundle already has, such as a project-relative link, no longer rejects every edit of that skill.
- 5e56008: Claude trial and stage sessions allow Bash commands, so the sandbox, not the permission parser, confines them (compound git commands and heredocs were refused). A task id that is not a simple directory name is now a repairable shape defect, and the author is told to replace such characters in mechanism ids. The evaluation author gets rules for graders that state every checked end state, report why they fail, match banned words on word boundaries, never poll with sleeps, and rebuild the situation before a correction.

## 0.233.5

### Patch Changes

- 2ed9ecf: Claude trials no longer leave the empty `.claude/.cc-writes` runtime markers in the graded workspace, and the evaluation author is told which git paths the trial sandbox makes read-only, so it never builds a task that needs a worktree, git config change, hook or submodule.

## 0.233.4

### Patch Changes

- fe001aa: In an installing run, a first candidate rejected by structural validation no longer uses up the refinement attempt, and a candidate that fixes the reproduced weakness but breaks a control is refined on the same frozen tasks instead of ending the run. An authored `grader_bundles` written as an empty list or null is read as no bundles instead of costing a repair pass. Held-out tasks of one evaluation may share a fixture; only held-out inputs an earlier evaluation used are rejected as stale. A fix that fails its confirmation is refined once on the frozen tasks while a weakness the baseline failed is still unfixed.

## 0.233.3

### Patch Changes

- 13cf1b9: In an installing run a regression control blocks only when the candidate breaks it (the baseline passed it and the candidate failed it); a control the baseline itself fails no longer withholds a gain. A pruned candidate that still passes the tasks attempt 0 showed fixed goes to the fresh-repeat confirmation instead of being decided by one more run of an intermittent baseline.
   A first proposer that declines no longer uses up the refinement attempt: the retry is the first measured attempt and keeps its own refinement. A pruning proposer that declines no longer discards a measured fix: the measured candidate is judged on the frozen tasks, and the prune prompt names the reproduced tasks to keep.

## 0.233.2

### Patch Changes

- b1e0cdb: The evaluation author is told to build only tasks one non-interactive trial session can complete with sequential tool calls inside the per-trial limit (no background or concurrent processes, wall-clock timing, network, credentials, human replies or other agents). A live task that required work done while a suite ran in the background failed both arms by construction. The task text must also never forbid a step its grader requires: a live task forbade installing packages while its grader required installed git hooks.
  
  A live installing run ended inconclusive because its first proposer declined before anything was measured; an installing run now asks one more proposer for its strongest candidate. A fixed held-out task now counts as a gain to confirm in an installing run (only development tasks counted, so a live candidate that fixed the reproduced weakness was discarded).

## 0.233.1

### Patch Changes

- 8a957a9: Pure Claude trials now read the `AGENTS.md` files of the harness under test: Claude Code loads `CLAUDE.md`, not `AGENTS.md`, so with user settings excluded both arms ran without those instructions and every comparison of an `AGENTS.md` project was a tie. A trial-only `CLAUDE.md` importing `@AGENTS.md` is staged beside each `AGENTS.md` that has none, identically in both arms, hidden from `git status` and recorded as `agents_md_bridge`.
- 4a8ef22: An installing `ahl improve` run whose final comparison was measured and not found worse ends with a verdict instead of `evaluation_failed`: `no_change` with `evaluation_no_improvement` (or `improvement_not_confirmed` when a fix showed but could not be confirmed), plus `baseline_at_least_as_good`, `candidate_lost` and `invalid_controls` where they apply.

## 0.233.0

### Minor Changes

- fbb4da0: Add `ahl trace-import --format atif --input FILE --output NEW_DIRECTORY`, a bounded offline importer that converts one named ATIF-v1.8 trajectory into content-free AHL telemetry events (`events.v2.jsonl`, source format `atif`) and a loss report (`conversion-report.json`) in a new private directory. A field-level mapping table (`agent_harness_lab/interop/mapping.py`, rendered in `docs/atif-import-reference.md`) decides what each field becomes: step order, timestamps, roles, token counts (uncached input is prompt minus cached, and is withheld when the cached share is absent), digested tool names, call identifiers, model and agent, and declared embedded-subagent parent links. Message bodies, reasoning, tool arguments and results, costs, `final_metrics` totals and every `extra` object are dropped and counted by path, never recorded. Imported evidence leaves the task outcome `unknown` and lineage unverified: nothing in a trajectory, including forged grade labels in `extra`, can create a verified result or independence. Unsupported schema versions, malformed or oversized structure, duplicate keys, nonfinite numbers, invalid timestamps and reference cycles are rejected with a typed reason and nothing is written; unmatched, duplicate or unreferenced calls and unsupported media, file-path subagent references and continuation references are represented as explicit incomplete evidence and never opened, fetched or followed. Part of #38; the OpenTelemetry serialization and any ATIF export remain follow-up slices.
- 8849174: Resume interrupted loop runs from verified frozen inputs and durable checkpoints without repeating unresolved requests. The built-in CLI cannot yet consume provider reconciliation results, and same-boot stale project locks require manual reconciliation.
- d1ece15: Select declared capability areas in `ahl evaluate` and report a per-area regression gate for configured paired runs. Both `evaluate` and `improve` accept comma-separated area IDs as well as repeated flags.
- fbb4da0: Export explicitly selected AHL metadata as private local OTLP JSON logs with a loss report.
- 1c609b0: AHL's own preparation sessions (the proposer and the evaluation author) now run as pure as the trials: Claude Code gets project-only setting sources, a strict empty MCP config, hooks disabled and a staged write grant with read access to the run directory and the project, plus only AHL's own plugin; Codex gets a temporary `CODEX_HOME` with `--ignore-user-config` and `--ignore-rules`. Codex sessions, preparation and trials, use your saved subscription login instead of requiring `CODEX_API_KEY`: `auth.json` is copied into the temporary home with mode `0600` for the length of the run and deleted after it, a token the run refreshed is written back atomically only when the real file is still what was copied, and receipts record only `subscription_login_copied`, `subscription_login_refreshed` or `not_staged`. A saved login takes precedence over `CODEX_API_KEY`, which is removed from the session environment so it cannot bill the API. New opt-in `--with-user-harness` on `ahl improve`, `ahl watch` and `ahl skills invoke` runs the trials of both arms under your installed harness (Claude Code keeps your settings, plugins, hooks and MCP servers; Codex keeps the real `CODEX_HOME`) for a more precise evaluation; preparation stays pure, and the run and every trial record `user_harness`.
- 4a8041f: Add `ahl hypothesis-probe` for bounded, synthetic baseline/candidate comparisons of supported shell recovery patterns. Results describe one cooperative synthetic pair and do not establish original session outcomes or authorize promotion.

### Patch Changes

- 3491ec0: Preserve evaluation preflight failures instead of reporting missing trials.
- b6a220d: Keep history index reads from creating a missing protected-access dependency lock.
  Report comparison eligibility as unknown when the index has not assessed the comparison gates.
- b146589: In an installing `ahl improve` run, each failed development or regression trial in the refinement feedback carries `agent_final_message`, what the trial agent said it did (bounded, untrusted), so a refining proposer can see why its change missed a reproduced weakness.A measured installing run whose candidate fixed nothing and whose refining proposer then declines ends `no_change` (`evaluation_no_improvement`, `baseline_at_least_as_good`) instead of `inconclusive`.

## 0.232.3

### Patch Changes

- ef6f039: The confirmation of an installing `ahl improve` run takes up to twelve fresh repeats per fixed task (was six), and the run has 80 trials (was 64): agents are noisy, and six repeats could not separate a candidate that always passed from a baseline that passed half the time. When a screening run prunes the claims the baseline did not show, the pruned candidate is now judged on the first attempt's frozen, validated tasks and controls instead of a newly built evaluation, so a clean first attempt can no longer end `evaluation_failed` over a control the second author broke; the receipt records `evaluation_reused`. A proposer's instruction plan whose runtime profile names only `task_cwd` is completed from the controller's pinned runtime, and an unusable plan beside a root-only instruction change is ignored instead of blocking the run. A candidate that misses a weakness attempt 0 reproduced is refined against attempt 0's frozen tasks instead of a fresh evaluation that might not reproduce it, and the decision binding names the evaluation it used (`bindings.manifest`).

## 0.232.2

### Patch Changes

- e4be794: An installing `ahl improve` run now sends a grader self-test failure (and other defects its own graders show) back to the evaluation author as a repair pass, naming the task, the control and the grader's bounded output, instead of ending `invalid_input`. An installing run builds its refinement evaluation afresh instead of reusing frozen tasks, so a control the baseline fails is not carried over and the refinement gets the same repairs. In a trial whose fixture is a git repository, the harness files AHL stages (instructions, skills, the trial plugin) are kept out of `git status`, so a grader that checks for a clean tree no longer fails both arms. When the first candidate of an installing run fixed a task and lost none while the authored regression controls failed in both arms, the second attempt keeps that candidate, does not propose again and builds the evaluation afresh with the invalid controls named (`controls_rebuilt`). An installing run no longer needs the same flip in two runs: it repeats up to two of the tasks the candidate fixed on up to six fresh repeats (the selected first run does not count) and installs when, for at least one task, the candidate's pass rate beats the baseline's by a one-sided exact test at 0.05 split across the tasks, so an intermittent baseline weakness no longer blocks a fix; `confirmation` now holds each task's pass counts and verdict instead of `fixed`, `fixed_once` and `lost`.

## 0.232.1

### Patch Changes

- 77f77f3: An installing `ahl improve` run may repair two defects of the authored evaluation manifest in turn (it was one), and the construction prompt now asks for exactly one broken, one partial and one complete control per task, so a model that writes a second defect after the first repair no longer ends the run `invalid_input`. The grader self-test now grades a throwaway copy of each control fixture, so a grader that inspects a git repository (which writes into it) no longer ends the run with `grader_input_changed_after_freeze`; a grader that writes into its own frozen program or bundle still does. Hardlinked files in the authored evaluation (what `git clone` of a local repository creates) are given their own inode after construction instead of ending the run `run_input_rejected`; the construction prompt now asks for `git clone --no-hardlinks`. The refinement prompt now says how many fresh held-out tasks fit in the five-task cap beside the reused ones (a refinement that wrote three beside four reused tasks was rejected).

## 0.232.0

### Minor Changes

- ff012a9: `ahl improve` now installs the evaluated winning candidate into the project through the rollback journal and ends `applied`, instead of always ending `inconclusive` with a recommendation. A candidate that fixes a task and loses none counts as a winner even when other tasks still fail. A project `ahl.json`, a user-level scope and `ahl watch` keep the recommendation.

### Patch Changes

- 574a996: `ahl improve --correction-excerpts` (off by default) gives the proposer session up to 12 bounded, scrubbed excerpts of your own recorded user messages from this project in which you corrected the agent, written to the private `user-corrections.json`, and also reads sessions of unverified runtime versions for them. Without the flag no user text reaches any run artifact.
- 143569b: `ahl improve --history` no longer ends `blocked` with `no_outcome_evidence` before any model call when the history has findings and no verified outcome: an installing run goes on to propose and evaluate a candidate itself. Runs that keep the candidate a recommendation are unchanged.
- 573668c: `ahl improve` installs only a measured, repeated improvement. The evaluation author now receives the proposer's claim (never the candidate) and builds tasks to reproduce it from the project's own sources; the tasks a candidate fixed are run again and must be fixed twice; a tie installs nothing and one different claim is tried instead.
- 574a996: The analysis brief gains a `user_reactions` section: where users intervened (steering mid-work, a follow-up after the agent stopped, a revert, reopen or restated instruction), located by the agent's last tool, command family and file extensions, as closed-vocabulary tokens and counts only. The proposer of an installing `ahl improve` run is told to start from those rows. A session capture over the remaining byte budget is now skipped instead of ending the read, so a few large recent sessions no longer hide every older one.

## 0.231.3

### Patch Changes

- 61efca8: Claude Code trials can now change their workspace. A cooperative trial ran in permission mode `default` with project-only settings, so every edit and command was denied, the baseline could not pass a task that needs a change, and no candidate could score better; trials now request `acceptEdits` and the runtime's command sandbox with no unsandboxed fallback, the counterpart of Codex's `workspace-write`. The cooperative construction prompt now states the two grader result forms, because a declared `grader_bundles` entry switches trial grading to the typed JSON result.

## 0.231.2

### Patch Changes

- 8c2d6f8: Bound cooperative process output and fail closed when the limit is exceeded.

## 0.231.1

### Patch Changes

- c5b62a6: Recognize Codex user-input tools and replies in instruction adherence and telemetry analysis.

## 0.231.0

### Minor Changes

- e5d8066: Include GitHub and GitLab CI configuration filenames in the private feedback sensor inventory.

## 0.230.0

### Minor Changes

- 46dc5b8: Add an opt-in private audit observation for literal Taskfile targets and instruction mentions.

## 0.229.0

### Minor Changes

- d2ea97e: Allow local memory sources to opt in to keyed identity fingerprints while retaining access to legacy journals.

## 0.228.0

### Minor Changes

- e0c13db: Allow interaction contracts to declare permitted reads and preserve unknown results when read capture is incomplete.

## 0.227.0

### Minor Changes

- a95ced1: Inspect bounded offline Graphiti entity-edge declarations with scoped reference fingerprints and unverified validity times.
- 6828cf9: Project explicitly scoped offline Graphiti entity-node declarations as private contextual evidence without verifying graph links.
- 38a8e19: Add an experimental offline projection for explicitly scoped Graphiti episode responses; completeness and provider identity remain unverified.
- 4a9a888: Project bounded, caller-supplied Langfuse observation pages into private metadata and candidate parent links.
- 38a8e19: Add an experimental offline projection of explicitly scoped LangGraph item rows; provider identity and completeness remain unverified.
- 9847e48: Report offline fixture coverage for pinned runtime surface rules and capture parsers, with unsupported versions and untested behavior explicit.

### Patch Changes

- a8ea480: Name the migration required for intact legacy diagnostic corpus exports that lack newer evidence fields.
- 6ea64fe: Give improvement proposers the private ranked mechanism summaries, route pre-edit review checks by the Git remote, and return an inconclusive exit when no candidate was evaluated and evidence is insufficient.
- a8ea480: Reject unsupported or missing text-bank reference profiles in newly generated graders.
- 1f277f8: Preserve case lineage when recording or replaying truncated event stores, while keeping capture coverage incomplete.

## 0.226.0

### Minor Changes

- 539456f: Add script-free filters to the offline comparison task table and show privately imported required-assertion claims as unverified, without changing the supplied analysis or decision.
- c2ec2a4: Export advisory, content-free session signals from explicitly selected pinned native Claude and Codex captures for `ahl score --sessions`. Missing or ambiguous tool input stays unclassified.

## 0.225.1

### Patch Changes

- c3ff25f: Point execution-error guidance to private stage logs and reconciliation before retrying.
- cd4fd5c: Document verified observability API boundaries and unimplemented ingestion capabilities.

## 0.225.0

### Minor Changes

- 007460a: Add an explicitly scoped, bounded offline JSON and JSONL memory export reader with caller-declared identity mappings. Imported rows remain private contextual claims, and provider support and capture completeness are not inferred.
- 007460a: Inspect explicitly declared offline memory links against exact captured revisions, preserving scoped missing-target fingerprints as unverified private claims.
- 007460a: Project explicitly mapped memory validity declarations into revision-bound temporal facets while retaining unknown end times and unverified source claims.
- 73294f7: Identify the forge of a selected Git remote and use it to select the matching configured source reader.

### Patch Changes

- 14cfdd9: Reject configured evaluation manifests whose task area tags differ from their pinned bank.
- 8245f0a: Defer source-provider imports for source help, delegated source commands and the empty default probe.
- f7bd29a: Reduce buffered diagnostic replay memory by reusing event references already held for sequence analysis.
- ff8c732: Coordinate concurrent forge requests using the same quota identity so each response updates the shared reserve before the next request starts.
- 0ea41ad: Prefer a GraphQL comment batch when the selected REST comment pages do not all have validators, preserving conditional refreshes for fully cached pages.
- b2836de: Document objective area graders and a reproducible synthetic two-area scoring example.
- 9385244: Prevent ambiguous proposal retries, preserve recorded area regressions, verify stored loop specs and receipt evidence when resuming, and reject non-integer schema versions.
  
  Record proposal dispatch before entering the built-in proposer, allowing a verified pre-dispatch interruption to be distinguished from an unresolved request.

## 0.224.0

### Minor Changes

- ebb14e3: Aim `ahl improve` at declared capability areas and gate adoption per area. `ahl improve --area ID` (repeatable) runs only the pinned-bank tasks that carry a selected area, sizes the shared trial budget to them and checks the selection before any model call (`area_selection_undeclared`, `area_duplicate`, `area_selection_empty`, `area_selection_requires_pinned_bank`, `area_selection_requires_development_regression_and_heldout`). A project that declares areas now gets an `area_gate` block (schema `ahl-area-gate-v1`) beside the before/after guard: each area is `scored`, `provisional` or `no_evidence`, only a scored area can pass or regress, and a scored area whose paired delta falls below the negative regression margin ends a `--single-pass` run `blocked` with the new typed reason `area_regressed`, one remediation step and an `investigation.json`, even when the pooled result did not fall; an unmeasured area is listed in `not_measured` and never counts as a pass or a regression. The loop, which is the default of `ahl improve`, gates every paired evaluation the same way (`Evaluation.regressed_areas` is the `area` regression): it stops with `loop_regression` and a remediation that names `regressed_areas` and the `area_gates` entries of the receipt, never `area_regressed`. The block, and `ahl score --area` when it narrows the report, carry a `multiplicity` note with the number of areas examined, because no interval is corrected across areas. The exported evaluation manifest keeps a tagged task's `areas`. No statistic is added: the numbers are the guard's paired root means and interval over each area's pairs. Documented in `docs/gate-adoption-per-area.md` and `docs/area-gate-reference.md`.
- e788f7f: Add an opt-in whole-cluster audit design, `diagnostics.audit_cluster`, for units that share a lineage and so cannot be declared independent. An `audit-cluster-map-v1` bound to the frame by hash must give every captured eligible unit exactly one cluster; a unit in two clusters, a unit repeated in one, an excluded, missing or foreign unit, a repeated cluster identifier, an empty cluster and an unassigned unit (unknown lineage is never a singleton) are refused. `draw` takes a declared number of whole clusters by hash rank without replacement under a hard unit budget checked against the largest clusters, so no seed can exceed it and no cluster is truncated or redrawn. `estimate` needs every unit of every drawn cluster reviewed, gives cluster-total estimates of prevalence, missed-incident rate and triage recall, and bounds them with a cluster-level Hoeffding interval, wider than an independent-unit interval by the square root of the cluster size. A missing or nonresponding review makes the result inconclusive. Receipts and reports carry hashes only, forbid publication and update no policy. The cluster design is not yet linked to corpus review, monitoring or the audit summary. Part of #75.
- 821d4a6: Show a supplied precision-feasibility preflight in the `ahl compare` page. An experiment record may now carry a `precision_preflight` (the `fixed-root-precision-v1` result): the page adds a "Precision-feasibility preflight" section with the distinct task, root and repeat counts, the trial ceiling, the half-width target, per-endpoint precision, the solver's sample-size plan and a "Why not feasible" row built only from the supplied flags. Nothing is recomputed or coloured, an unknown value is never zero, a malformed or self-contradicting block or one that claims promotion, budget or publication authority refuses the input, and a public export refuses it.
- 4329775: Let the as-of resolver select a knowledge statement only for the scope it declares. A rule declared for versions A and B and superseded by a correction declared for B alone was reported `superseded` for every query, and a page's declared scope was not read at all. `TemporalFacet` now carries `scopes` (SHA-256 fingerprints, at most 32, never names), `temporal.resolve` and `resolve_store` take `scope=`, and `knowledge_facets.facets` maps a page's `scope` text or list through `scope_ref`. For the requested scope a record that declares other scopes is listed under `out_of_scope` and its supersessions do not apply, a record that declares none is `unknown` (`scope_undeclared`), a scoped record read without a requested scope is `unknown` (`scope_not_requested`), and an edit that leaves the scope makes the earlier revision `unknown` (`revision_scope_changed`). Knowledge time still wins: a scoped correction first known after the instant never reaches a historical replay. Adding the field changes `inputs_sha256` for the same facets. Part of #47.
- 27f91b9: Read a saved fixed paired history that carries managed protected access or a controlled derivation binding through `ahl analyze` and the `ahl improve` evidence stage with `--history-store` and `--history-run` (part of #190). The route re-checks the frozen receipt against the existing protected-access ledger under its existing dependency lock, never creating that lock or the ledger: a missing lock or ledger, a reopened or removed reservation or a changed derivation link fails explicitly and the store stays byte-identical. Results keep `qualification=unverified`, `independence=unverified`, no promotion and no publication. Behavior-policy, cohort, sequential and responses-bound histories still fail before their validators run.
- 0c6f6e4: Let a strategy run or comparison require a frozen prediction for every proposal. With a `PredictionGate`, the proposer returns a candidate and a `PredictionRecord`; the prediction is checked against the candidate hash, mechanism, baseline, bank and grader versions, protected task identities and the evidence allowlist, and frozen in the ledger before the candidate is charged, scored or dispatched on either route. A missing, mismatched or invalid prediction is a retained rejection that never runs, and the result lists the receipts and rejections (unknown, not empty, on a resumed run). Default-off and API-only: without a gate nothing changes, and the proposal request now also names its `strategy`.

### Patch Changes

- 5048568: Accept escaped lone surrogates in captured case identifiers and tool names without crashing while hashing them into opaque labels.

## 0.223.0

### Minor Changes

- fdb2db0: Read the pipelines GitLab reports for a selected merge request. An opt-in GitLab selection schema 10 adds `pipelines` to schema 9's capabilities (including its commit graph): each pipeline becomes a `gitlab_mr_pipeline` record with its global ID and project-scoped IID kept apart, its project identity (a fork's pipeline is `other_project` and is never followed), source, a documented status label and fingerprints of the ref, name and commit. A status GitLab does not document, or omits, is recorded as `unknown` and never as success or failure. `matches_mr_head` compares the pipeline commit with the merge request's reported head by equality only, so it never creates ancestry. A failed or successful pipeline is a server claim, not a task outcome; a retried pipeline reports only its current status; an empty listing does not show that CI did not run; a denied, rate-limited or incomplete listing blocks the checkpoint. Jobs, retry attempts, test reports and artifact metadata are not read yet. `join_merge_request_commit` now accepts a schema 10 selection that captured `commits`. Part of #54.

### Patch Changes

- add39c5: Publish the second-wave memory compatibility matrix for Graphiti and Zep, Supermemory, Letta, LangMem with the LangGraph store, and Basic Memory. Each finding cites a file at a pinned commit under a closed status vocabulary (`verified`, `unsupported`, `requires_authorized_export`, `not_researched`), and no system is reported as supported by AHL. A unit test keeps the structure, the pins and an SDK-free base install. No adapter ships in this change.

## 0.222.0

### Minor Changes

- 395d246: Add `ahl campaign --store STORE cancel --campaign ID`, an offline cancellation of a planned campaign that never dispatched anything, and the campaign lifecycle table `agent_harness_lab.campaigns.state` (`planned`, `ready`, `running`, `paused`, `blocked`, `interrupted`, `awaiting_review`, `budget_exhausted`, `completed`, `cancelled`, `failed`). Cancelling appends one `cancelled` event and retains the record and specification; a repeat returns the same record and writes nothing. `inspect` now reports the latest journal state and rejects an event bound to another specification, an unknown event kind, or a transition the table does not allow. The store still accepts only the `created` and `cancelled` events, so nothing is executed, reserved, reviewed or deployed. Documented in `docs/campaign-specification.md`.
- 4cfe59f: Add `agent_harness_lab.diagnostics.backend_envelope.evaluate`, the versioned prediction envelope for comparing diagnostic backends on frozen held-out roots (part of #14). Each backend answer records its backend identity, taxonomy revision, score meaning, fit roles, model-input fields, evidence window and truncation, a predicted, abstained or failed outcome, and a cold or warm resource receipt, with unmeasured values kept unknown rather than zero. The check rejects held-out fit roles, demonstrations drawn from evaluated roots, label or reward fields among the model inputs, a score claimed as a calibrated probability without support (only `tfidf`, `embeddings` and `local_encoder` backends may claim one, and only with a `calibration_ref`) and a backend whose identity changed midway, and keeps missing roots, zero coverage and unknown truncation visible. It computes no quality, selects no backend and grants no authority. Not yet done: the frozen benchmark runner, the backend comparison report and shadow integration.
- 00f4a8d: Add a manual, trusted-branch-only live evaluation gate workflow that validates runtime, provenance, trial, spend, time and pricing-date bounds without reading secrets or calling a model, a static workflow trust policy enforced by the offline suite, and a validation guide that separates deterministic, synthetic, public-task, private and unexecuted evidence with recommended protected-branch checks. Part of #16.
- 699054f: Add `--sessions FILE` to `ahl score`: an advisory, observed-only placement of recorded sessions into the built-in capability areas (coding, ux-ui, docs, review) beside the scored rows. A session is described by a content-free summary (an opaque id and counts of tool names, file extensions and command families); a fixed rule table places it, with no model call. A session with no recognized signal, fewer than three, a mixed signal (`ambiguous`) or a signal for an undeclared area stays `unclassified` with that reason and is never given the nearest area. The section never carries a `scored` state and never changes a row, an evidence state or the overall figure, so an area can show sessions while its row is `no_evidence`. Invalid summaries exit 2 with the position and never the value. Documented in `docs/score-by-capability-area.md` and `docs/score-reference.md`.

## 0.221.0

### Minor Changes

- 123659d: Add `ahl bank-interchange convert` (part of #838): a reviewed `task-text-cases-json-v1` case list of tasks with text expectations (`contains`, `not_contains`, `names`, `flag`) becomes a native, frozen private task bank with a deterministic offline text grader and four control fixtures per case, so a baseline and a candidate are scored on identical inputs by the existing before/after guard. A case that needs repository or hosting-service context, carries an unsupported assertion kind or unknown field, has an invalid value, would accept an empty response or contradicts itself is excluded with a typed reason in `conversion.json`, never dropped, graded or counted as a pass. No grader is generated without the operator review attestation, permission and license declarations. The bank keeps independence unverified with one root per case and is not certification eligible.
- 8dbd553: BREAKING: `ahl improve` and `ahl skills invoke` now run the evaluate, improve, evaluate loop by default whenever `ahl.json` pins a task bank, with no loop flag or declaration needed. The baseline is scored first, each round improves one mechanism and re-evaluates it on identical frozen inputs, and the receipt carries the typed `loop` block (`stop_criterion`, `acceptance_source: default` and mode `relative_supported_improvement` when no score is declared, `certification: unverified`, `automatic_promotion: false`); `--max-rounds 1` is exactly one evaluate, improve, evaluate pass. The previous improve-first single pass stays reachable for one release as `--single-pass`, which is deprecated and removed after that release; its receipt says `loop.status: not_used`, `loop.reason: single_pass_requested` and `loop.deprecated: true`, and it does not combine with the loop flags. A run that cannot use the loop (no pinned bank, a controlled runtime, or an `--experiment-request`, which needs the starter bank) keeps its single pass and now says so in a `loop.status: not_used` block with the reason and one next step, and a loop run that a gate stopped before its first evaluation says `loop.status: not_started`; a loop flag or declaration without a pinned bank is still `blocked` with `loop_requires_frozen_bank`. Every pinned-bank `ahl improve` result now has a `loop` block instead of the fixed-bank comparison receipt: pass `--single-pass` to keep the old one. Adds the how-to "Improve until an acceptance score is reached", the explanation "Why the loop evaluates, improves, then evaluates" and a completed loop reference, and the skill now routes an improve request to `ahl skills invoke` with `--accept-score X --max-rounds N` instead of describing a manual loop (the manual loop remains only as the assisted fallback). Part of #817: constructing a frozen bank on first use for the loop and driving an `--experiment-request` bank with it remain.
- 8dbd553: Make the evaluate, improve, evaluate loop resumable and incremental. `controller.resume()` continues a run from the last durable event of its round ledger: the chain, the state-machine order, the declaration digest and the newest event (kept in a new `head.json`) are verified first, a changed declaration is `resume_spec_changed`, other frozen inputs, baseline, mechanism queue or carried dispositions are `resume_inputs_changed`, and a run or resume that holds the case makes a second one `resume_busy`; none of them runs anything. A stopped run is returned as recorded with no evaluator or proposer call. An evaluation that was running when the run stopped is never counted: its round is recorded `abandoned` (no score, one round and one non-improving step counted, its mechanism back in the queue), the trials `evaluator.settle()` reports stay charged, the clock continues from the later of the caller's seconds and the last recorded time, and an evaluation whose requests cannot be settled is not repeated: the run ends `interrupted` with `stop_reason: unresolved_request` and a reconcile step. A new `resumed` ledger event records each resumption, and a resumed run reaches the stop an uninterrupted one reaches with the same charged trials and time.
  
  A later `ahl improve` loop run reads the previous run through the incremental detection (#806) and adds a bounded `carry_over` block to its `loop` receipt: the previous run's `rejected`, `inconclusive` and `deferred` mechanisms are not offered again, the earlier scores sit beside the fresh baseline evaluation as a labelled historical observation (never its replacement, never a trial, never an input to a decision), and a harness edited outside the earlier candidate, other frozen inputs or an unknown relation reopen the mechanisms, with no delta across other frozen inputs. Carried dispositions and history are capped at fifty and ten with `truncated` provenance. `ahl improve --resume RUN_ID` now also returns the receipt of a finished loop run, after checking it and its round ledger; an interrupted run is still not continued by the command. Without a resume or an earlier loop run every receipt, status and exit code is unchanged. Part of #815.
- d443d94: Make the observe-only promotion monitor report honest window states and accept a sealed drift receipt without gaining any rollback authority (part of #15). `promotion.monitor.monitor` now returns `observing` while the window is open, `insufficient_evidence` once it has closed with fewer verified outcomes than the minimum exposure, and `no_alert` once it has closed with the minimum exposure and no verified critical event. Earlier releases called the last condition `stable` and called a closed window below the minimum `observing`; every result now also says `stability_claim: false`, because a closed window is not evidence that the change is stable. The monitor result is not stored in the promotion journal, so no journal record changes meaning. The new `promotion.monitor.signal(deployment, plan, reference, receipt)` checks that a `drift-receipt-v1` is sealed over its frozen plan and reference (the check is now the public `diagnostics.drift.check_receipt`, shared with `describe_task_mix`) and returns a `promotion-monitor-signal-v1` with the detector identity, window, channel states, capture coverage, uncertainty and multiplicity state. A capture, task-mix or performance alert only adds a request to investigate, review or reproduce; the signal states `deployment_attribution: not_established`, `causal_attribution: unestablished`, `automatic_rollback: false`, `rollback_authorization: false` and `promotion_authority: none`, never creates a suspected-regression or rollback state, and refuses a receipt with an unknown state, a window outside the schedule or a changed digest. Open in #15: monitor-to-`watch` integration, a durable detector-history ledger across plan resets, authenticated outcome lineage, the suspected-regression, rollback-eligible and rolled-back states, and any explicitly configured automatic rollback policy.
- d818199: Show what the runtime itself reported for each owned preparation and evaluation-construction call. Every `ahl improve` receipt whose run called the model now lists those calls in `model_calls`, and when the runtime's closing transcript record carries figures the entry holds a `provider_reported` block (`ahl-provider-reported-v1`, `provider_reported_unverified`): `duration_ms`, `num_turns`, `reported_cost` in USD and the integer `usage` counters for Claude's `result` record, token usage only for Codex's `turn.completed` record. A figure the record lacks or reports malformed is absent rather than zero, a transcript without exactly one closing record gives the call no block, and nothing is converted, summed or used for a decision. The terminal prints one `ahl: provider-reported cost: preparation-0=... usd (unverified)` line before the `ahl: outcome=` line when a call reported a cost; the outcome line keeps `cost=unknown` because AHL measures no money. Covers the single-pass preparation and construction stages and the loop preparation stage; evaluation trials and the controlled inference stage are not part of this change.

## 0.220.0

### Minor Changes

- b244d26: Add `ahl score [PROJECT] --spec FILE --records FILE [--area ID ...] [--format json|md]`, a read-only per-area report over a bank and the recorded runs of one paired experiment (schema `ahl-score-v1`). Each area declared in `ahl.json` gets one row with its tasks, distinct roots, the success rate of each recorded arm with its interval, and, when a candidate was recorded, the paired delta, its fixed-analysis status and the critical regressions. The numbers reuse `statistics.analyze` (run on the area's tasks) and the loop's `absolute_score`; no statistic is added. Every row carries one evidence state: `scored`, `provisional` (an unknown outcome or fewer roots than the plan minimum; interval, no verdict), `no_evidence` (no experiment task or no graded outcome; no number, never a zero) or `blocked` (the bank or a grader is not qualified, or the plan cannot be scored per area; no number). A missing, ungraded or repeated trial is unknown and never a pass, a fail or an independence label. An overall figure is printed only when every declared area is scored and no `--area` narrows the report. An undeclared or repeated `--area` is a typed error (`score_area_undeclared`, `area_duplicate`) that names the position and never the value. `task_bank.inspect` now accepts the project area registry, as `validate` does. Documented in `docs/score-by-capability-area.md` and `docs/score-reference.md`.

### Patch Changes

- 9993e1f: Cut the peak memory of `ahl diagnose` by about a quarter (273 to 202 MB at 240,000 synthetic events, 109 to 82 MB at 80,000) by releasing analysis state that sequence mining no longer needs, keeping one stored copy of each case id and activity, and holding the suffix automaton in compact arrays. `findings.json` and `report.md` are byte-identical.

## 0.219.0

### Minor Changes

- 6b88388: Add `agent_harness_lab.memory.comparability`, a pure offline engine that decides whether two evaluations may be compared and names every gate that stops them (part of #637). From caller-supplied facts it checks the frozen endpoint and error control, task, root and family definitions, partition, grader, bank and fixture selection, baseline, design, runtime, model settings, metric, resource and missingness gates, plus live oracle, bank, evidence, held-out and fresh-execution authority and the declared root count, and returns `comparable`, `not_comparable` (a known stratum difference) or `insufficient_evidence` (an unknown, invalid or short gate) with `ahl-comparability-v1` named failures. Unknown values (missing, empty, non-finite, unserializable, nested deeper than 8 levels or over 1 MiB of canonical JSON) never match, repeated trials of one root count once, a changed grader, bank, model or uncontrolled environment never makes a regression claim eligible, an A/A check never makes history comparable, evaluations with different definitions are placed in separate strata, and the result is accepted as the comparability verdict of the harness degradation report, which then never reports a supported regression for a changed or unknown instrument. Deriving the facts from sealed histories, harness snapshots and metric contracts, and a command that runs the engine, remain open in #637.
- fe51639: Route a GitHub read between the REST and GraphQL buckets (part of #665). GitHub meters REST (`core`) and GraphQL separately, so `agent_harness_lab.sources.routing.choose` now picks, per logical read, the transport that can supply its complete field set and has headroom: a read only one API supports is never sent to the other, a cached refresh stays on REST conditional requests (a 304 costs no primary quota), a first or aggregate fetch uses one GraphQL query when its points are fewer than the REST requests it replaces, a preferred bucket at its reserve floor yields to the other, and when every supported bucket is at reserve the read halts as blocked access with the earliest reset. The GitHub reader opts in with the new `routing: "auto"` limit (default `"rest"`, unchanged behavior): issue and pull conversation comments of every selected number are then read through aliased GraphQL pages and normalized by the same code as the REST listing, so records and digests are identical; a number whose comment author GraphQL cannot name as REST does (a deleted account) is read from REST and never defaulted. GraphQL spend is charged from the response's reported `rateLimit` cost (new `points` per bucket in the receipt) and the reserve floor must survive a request's declared cost. The receipt gains a bounded `routes` list with each decision, its bucket and its reason. Bucket-aware routing of the other reads, resumable pagination cursors and cross-process serialization of in-flight requests remain open in #665.

### Patch Changes

- 17735be: Remove redundant per-event work from `ahl diagnose` ingestion (part of #751, closes #754): a nine-field order record built and discarded for every event, identity and observation-signature fields read through generators, a source-order tuple built for rows that declare none, an observation check repeated for a case that already qualified, and each timestamp parsed twice. `findings.json` and `report.md` are byte-identical on the 20,000, 80,000 and 240,000-event synthetic corpora and on the shipped examples and Claude contract fixtures. On the 80,000-event corpus the median paired difference was 0.20 s of 2.8 s wall time and 0.21 s of 2.7 s CPU time (15 interleaved pairs, the new code faster in 13 by wall time and in all 15 by CPU time), on a loaded machine; peak memory is unchanged.
- 6984d03: Make the `ahl skills` receipt say what happened. A first install that replaced nothing now prints `Linked skills.` and leaves no empty backup folder, instead of naming a new empty folder as "Previous directories". A foreign symlink or ordinary directory under the retired `harness-evaluation` name was left alone without a word; every run now names it (`Left untouched, not installed by this tool: PATH`), so a user can see that an old skill of that name still shadows the migration.

## 0.218.0

### Minor Changes

- 28cf1b8: Add the harness degradation report as a pure, offline module (`agent_harness_lab.memory.degradation`, schema `ahl-harness-degradation-v1`). It places each candidate-versus-baseline metric on the claim ladder (`not_observed`, `observed_difference`, `possible_regression`, `supported_regression_under_test`, with `causally_attributed` reserved and never produced), keeps `not_comparable` and `insufficient_evidence` as separate outcomes, and reuses the existing weighted-root Hoeffding interval and frozen worsening margin unchanged: a reduced success rate without enough independent roots stays an observed difference, a changed grader, bank or environment can never be reported as a regression, a changed cache state, timing or token boundary blocks an efficiency comparison, and a regression bound is never recomputed or replaced by a t-test or an invented probability. Metric contracts cover paired task success, preserved capability pass (naming the lost capability), agent error rate (infrastructure and unknown errors kept apart), time per assigned task, measured tokens (quality-gated), and descriptive duplicate, surface-presence and finding-coverage metrics, with no combined health rating. `check` rejects a claim whose typed numerics are null, and `trend` stays descriptive: repeated fixed-sample looks never produce a sequential claim. The `ahl history compare|trend` commands that load stored histories are not part of this change.

## 0.217.0

### Minor Changes

- 4545119: Give every harness a precise identity and a timeline. `ahl memory snapshot --checkout DIR --runtime R --version V` prints a path-free `snapshot_id` over the declared surface files (bytes, modes, surface class and scope), the refused entries, the declared runtime and the declared trust, so the same bytes give the same id in any directory and any relevant surface change gives a new one; `ahl memory diff --from-snapshot A --to-snapshot B` lists added, removed and modified surfaces by path hash with `cause: not_established`. A snapshot bound to a Git `HarnessSnapshot` records its commit only as an annotation (`files_match_commit`, `uncommitted_changes` or `unknown`, always `ignored_state: not_captured`), never as the identity. The new `agent_harness_lab.memory.harness_history` module adds closed-field timeline events (`harness_changed`, `evaluation_completed`, `evaluation_invalidated`, `source_gap`, `grader_quarantined`, `baseline_reselected`, `regression_retested`) with instant, origin and an authoritative pointer and no cause field, logical change-set associations, and baseline policies: a `predeclared_fixed_reference` is refused when an outcome of its subject was already recorded, `previous_valid` and `rolling_window` are descriptive, and reselecting a baseline records `baseline_reselected` and yields a descriptive policy that can never upgrade the original claim. Documents publish into the memory store as immutable artifacts and `timeline` refuses a truncated listing.
- 151aac7: Report interaction-contract outcomes when a saved comparison is analyzed (part of #123). A grader bundle that holds `interaction-contract.json` now adds an `interaction` section to the analysis: per family and arm, three-valued pass, interaction, whole-task and state-preservation counts, separate counts for unnecessary action, missed or unnecessary clarification, unauthorized stop (an observed stop event the contract does not authorize), missed required stop (a complete transcript with no stop event), abnormal termination, correct deliberate stop and valid non-action success, and unknowns by reason. The verdict is recomputed from the grader-declared evidence and the frozen contract; a stated outcome that contradicts it, or missing, partial or malformed evidence, leaves the observation unknown and blocks the recommendation as `interaction_observation_incomplete`, including a failure the grader states over missing evidence, which can no longer yield a statistical `rejected` (only a critical behavior-policy rejection still wins). Histories without a contract and every existing analysis result are unchanged. The evidence is a grader declaration, not an authenticated runtime capture; reply delivery and the comparison walkthrough remain open.
- 290d36f: Count retried, interrupted and resumed attempts in resource decisions. A paired row for `resource_decision.decide` or `success_cost` may now carry per-arm `attempts`; the arm's spend is their sum, so a resume can only add spend and a cheaper completed attempt cannot replace a dearer one. An attempt without a usable measurement, a malformed attempt list, a final status that differs from the supplied one, or a supplied total that is not the attempt sum makes the endpoint unknown (`attempt_measurement_missing`, `attempt_record_invalid`, `attempt_total_mismatch`), never zero or favorable. An optional row `trial` identifier must be a unique nonempty string; two rows for one trial are refused. The version 4 token cross-checks run on the sums. Rows without these fields behave as before. Part of #124.

### Patch Changes

- fe18035: Fix the instruction-adherence report never reaching `completed` on a project with many subagent transcripts. The 200-file and 512 MiB bounds of the native reader were charged to every file in path order, including subagent and foreign-project files that are turned away at their first row, so on real histories the bounds were used up before any main session was tried and the brief said `not_run` / `no_readable_native_session`. The bounds now charge only the captures that were really read (the skipped files are still counted by reason), and `ahl analyze` offers the most recently written captures first, so the bound keeps the recent sessions. `ahl analyze PROJECT --history-from CHECKOUT` now judges the sessions recorded under that checkout instead of calling every one of them `foreign_project`, which made the report impossible to complete for a linked worktree. A run that a bound stopped before any session was read now says `read_bound_reached` instead of `no_readable_native_session`.
- abcf352: Correct the one-call improvement guide: it no longer lists "unintegrated project banks" as a preflight stop or pinned target-bank integration as incomplete, and it now names the five reasons preflight returns for a pinned project bank that the run cannot use (`configured_bank_requires_cooperative_runtime`, `configured_bank_cannot_combine_with_managed_experiment`, `configured_managed_bank_requires_controlled_workflow`, `configured_bank_requires_development_regression_and_heldout`, `configured_bank_shared_trial_budget_exhausted`). Documentation only; no behavior change. Part of #142.
- 012ef7c: Fix `ahl skills` crashing with a raw `ValueError` traceback on an installer-managed layout. A link to `harness-self-improvement` that points into an older installer release is now treated as ours, like the stale `harness-evaluation` link, and is moved into the backup before the current link is created, so the two-skill to one-skill migration completes in one run. A link that points anywhere else, or a non-directory, is still refused, now as a single `ahl skills:` line that says nothing was changed instead of a traceback.
- 6c9f993: Pin the stale-plan checks of the deterministic skill-header repair through both entry routes. A user edit, an added harness file or a swapped candidate after staging, and an edit after the journal is prepared or at the last check before the replace, now each have a test on `ahl improve` and on `ahl skills invoke`: the repair stops with the user's bytes, an unrelated file and the project's other harness files intact, no deployment is committed, both routes print the same typed receipt and message (`invalid_input`, or `requires_intervention` for the edit caught inside the journal transaction), and a fresh run applies once and rolls back to the user's bytes. The checks and their outcomes are documented in the format-repair section of the one-call guide. No runtime behavior changes. Part of #143.

## 0.216.0

### Minor Changes

- fe7dfa2: Read one report from inside a caller-supplied CI artifact ZIP (part of #53). A `test-results` or `quality-reports` declaration may add `"member"` to name one entry of the archive at its `path`; the JUnit, pytest, TAP or SARIF report is decoded by the existing parser and bounds. The archive is parsed in memory and never extracted, fetched or run, and a member is never opened as a nested archive. An archive with an unsafe entry name anywhere (absolute, `..`, backslash, drive colon, empty segment, control character), an encrypted, linked, special or ZIP64 entry, an unsupported compression method, a duplicate name, or a member whose size or checksum disagrees with its headers or exceeds the byte bound is refused whole as `HostileReport`; a declared member the archive lacks is an error, never an empty report. A report is identified by its path and member and bound by the member's own bytes, a selection that uses a member adds `archive_origin_unverified`, and `join_ci_evidence` and `join_quality_evidence` origins name the member too. Plain-file selections are unchanged. Artifact download, coverage and lint reports, and live expired-artifact warnings remain open in #53.
- 0d18611: Read the Claude-Mem worker's tool-use index as separate `tool_use` claims, opt-in. A `claude-mem-worker` selection with `"tool_uses": true` also reads `GET /api/tool-uses` for the one named project: identity and sizes only, never a tool input or response body, with the POST body route never requested. The option is absent from a selection declared before it existed, which keeps its scope digest; declaring it changes the selection digest, so an unchanged manifest scope refuses it. The index has no cursor, so a page shorter than the limit ends it, a full page is followed by another request, and a full page at `max_rows` is `pagination_incomplete`. A tool use shares the namespace and session fingerprints of the other claims, is scoped on `project` alone, never becomes an independent case, evidence of use or a task outcome, and the summary warns `tool_events_unverified`. Part of #48.
- 93e69f9: Block a skill bundle update that deletes a file while a file left in the candidate state still names it (part of #78). Staged skill bundle review now reports `removed_file_referenced` when a remaining file, including the bundle's own `SKILL.md` and assets, another bundle or an instruction file such as `AGENTS.md`, links to a deleted file or names its path as a whole path (project-relative or relative to that file), under the same rules as `removed_bundle_referenced`; a reference the same candidate drops, a longer file name, a path in another folder and a scoped snapshot are not judged. The review is static, reads the staged bytes only, and claims no activation, utility or authorization.

## 0.215.0

### Minor Changes

- bbc59cc: Add a controller-side relay from the supported hook to the isolated adapter worker (`evaluation.adapter_relay.Relay`). A failed tool call is answered with one fixed controller sentence naming a category the project declared before the run, never tool or adapter text, and the original output is delivered unchanged; a successful call gets the empty identity reply without starting the worker. A worker failure stops a required run and is recorded under an optional one, a redelivered call gets its first reply, and the metadata ledger holds the digest of every reply. The worker now reports a host that cannot create its private run directory as `sandbox_unavailable` instead of raising. No hook is installed, no command calls the relay, and effectiveness and live-runtime application are not claimed.
- 9a3e14d: Expose the evaluate, improve, evaluate loop on `ahl improve` and `ahl skills invoke`, opt-in. `--accept-score X`, `--max-rounds N`, `--plateau-rounds N` and `--on-regression stop|rollback_continue`, or a `loop` object in the project `ahl.json` or the user file, run the loop controller over the pinned frozen bank: the baseline is scored first, each round offers one mechanism to the preparation stage, the candidate (validated like a single pass and frozen) is re-evaluated against the best snapshot on identical frozen inputs, and held-out tasks are never run. Every run ends with exactly one typed stop criterion in an additive `loop` block of `workflow.json` (`ahl-loop-receipt-v1`: the resolved spec with the source of each value, the frozen inputs, `before`, `after`, `rounds[]`, `best_round`, `stop_criterion`, looks and alpha per look, the stage budget, `certification: unverified`, `automatic_promotion: false` and one remediation step), checked by a fail-closed `validate_receipt()`. The coarse statuses and exit codes map each criterion: `accepted` (0) for `accepted_without_change` and `acceptance_score_reached`, `requires_intervention` (1) for `budget_exhausted`, `interrupted` and `comparison_invalid`, `not_accepted` (3) for `max_rounds`, `plateau`, `regression`, `no_actionable_mechanism` and `evidence_insufficient`; an invalid declaration is exit 2 with its own reason, and a loop declaration without a pinned bank is `blocked` with `loop_requires_frozen_bank`, never a silent single pass. The controller counts the seconds spent before it started against the time ceiling and turns a port that reaches the budget into the `budget_exhausted` stop. Without a loop flag or declaration, every receipt, status and exit code is unchanged. Part of #814.
- bc85672: Read recorded compactions as evidence for the `context_loss` repair candidate (part of #656). A sessions file may carry `compactions`, the turn positions where the runtime compacted the context; `ahl instruction-adherence --native` now records them from Claude Code compaction boundary and summary rows and from Codex `compacted` rows and `context_compacted` events (each compaction counted once, the rows checked like any other row of the capture). Every finding gains `compaction`: `in_window` when a recorded compaction fell after the instruction came into view (from launch when the violating call came before a recorded loading turn and the earlier loading is `unknown`) and by the last turn of the finding, `none_in_window`, or `not_recorded` when the session records none. `ahl instruction-repair plan` opens `context_loss` for an early violation with a compaction in the window and names the fact in `support` (`compaction_in_window`, `no_compaction_in_window`, `compaction_not_recorded`); the basis stays `not_excluded`, because whether the compaction removed the instruction is not read, and a report from before the field reads as not recorded. A finding's identity, status and counts do not change.
- 66e245f: Harden the default-off experience-to-skill hypothesis compiler `evaluation.skills.compile_procedure` (part of #11). It now rejects input that is not an object, undeclared fields (held-out tasks and grader feedback cannot reach it), non-text procedure fields, credential-shaped text (including environment-variable assignments such as `DB_PASSWORD=`), text that copies a caller-supplied held-out answer as a whole word, also when it spans lines, entries or fields (an answer too short to screen is rejected, not skipped), repeated entries and lines the target's existing instructions already hold, and records over a caller-set `max_bytes` (at most 16 KiB). The hypothesis reports which screens ran: a list that was not supplied is `not_run`, never a pass. It still installs nothing and needs an independent paired evaluation.

### Patch Changes

- d0aa93f: Let a second run of the real-project acceptance protocol find the first. `scripts/isolated_project_check.py` made a new random worktree path for every check, and the run store of `ahl improve` is keyed by the project path, so the incremental step could never see the earlier run: the second receipt carried no `incremental` block. Checks of one repository that run one after another now use the same worktree path (`ahl-isolated-<hash>-<slot>`; overlapping checks take the next slot, a leftover directory from an interrupted check is skipped and never followed, and the directory is still removed on exit). The synthetic equivalent behind `task test:isolated` (and the default `task test`) now runs a second `ahl improve` through the check and requires it to name the first run, to say what became of its candidate (`ignored`, `applied` or `edited`), to label the earlier score `historical_observation` beside its own `fresh_evaluation` trials (or alone when it evaluated nothing), and to end `blocked` with `candidate_already_regressed` without evaluating again when the first run measured the candidate worse; a second check that does not share `AHL_STATE_HOME` must not see the first. The how-to's incremental step states these criteria instead of the failure it recorded while the slice was open, and links the stress matrix instead of the open slice. Part of #808.

## 0.214.0

### Minor Changes

- 492ae28: Add append-only revision chains to the prediction ledger. A changed prediction is registered as a new record that names the one it `supersedes`; the chain is linear and stays on one mechanism, an unregistered, already-revised or unchanged parent is rejected, and the revision inherits no outcome or preregistration. The superseded prediction stays registered, reconciled and listed in the private mechanism coverage report with its revision number, `superseded_by` and a `superseded_predictions` count, so a contradicted prediction cannot be hidden by revising it.
- 6a79a90: Name the documented winner when a skill exists in both the user and project layers of `ahl improve --scope project+global`. The receipt's `precedence` now carries one `shared_skills` row per shared name with its `resolution`, `effective_layer`, `shadowed_layer`, `project_locations` and the documentation `source`: for `claude` the personal skill runs over a project skill in `.claude/skills`; for `codex` both skills stay available. A project copy outside the runtime's own project skill folder, or a user copy outside its user skill directory, keeps the winner `unknown`, and `precedence.same_name_skills` is now `none_shared`, `documented_rule` or `effective_layer_unknown` (it was always `effective_layer_unknown`). Attribution only: each file is still repaired in the layer that holds it. Part of #653.
- 6372b38: A refinement attempt on the controlled evaluation-store route (custody-sealed author outputs) now reuses the frozen development and regression tasks, their grader bundles and controls, and asks the evaluation author for fresh held-out tasks only, as the cooperative and direct controlled routes already do. The author's sealed output and its custody record hold only the fresh tasks; the controller merges the frozen parts into the consumer copy, checks every copied byte against the digest taken at freeze, and re-binds the consumer copy to the store's custody record only when it differs from the sealed output by nothing but the merged manifest and files that match the first author's consumer copy byte for byte. Otherwise the merge is refused before any trial. Trial feedback accepts the reused tasks with the splits their own sealed output recorded, and the receipt records `evaluation_reuse` as on the other routes. A run with a closed-input domain and a pinned task bank keep their current behavior. Part of #739.
- b5d51d2: Add `triage_policy.select_thresholds` (part of #74) and triage evaluation profile v9 (`diagnostic-triage-evaluation-v9`). The selector chooses each class threshold from declared `split: "tuning"` rows only. For each class it keeps the lowest observed threshold whose same-sample precision and end-to-end recall meet the policy's preregistered targets with at least one correct decision. A class with too few labeled tuning roots, or with no such threshold, stays unselected and no policy is issued. It refuses validation rows, roots declared for fitting or calibration, and rows from another model or corpus revision. Repeated rows of a root count once, and a root whose rows disagree never supports a threshold. The frozen policy declares every tuning root. `evaluate(..., report_version=9)` applies every v8 check unchanged and also accepts such a policy, refusing validation roots listed as tuning roots. Earlier profiles, `check_policy` by default and `ahl benchmark` still refuse selected thresholds. Results are private, descriptive and grant no certification, `accepted_for_shadow` path or promotion authority.
- bf1649b: Read revert requests, reopened tasks and steering messages as weak outcome signals in `ahl instruction-adherence` (part of #655). A later user turn that names an operand a user-prompt instruction constrained and asks to revert it, says the task is not done, or comes while the agent was still acting (the turn before it is a tool call) is listed under `corroboration` of an observed violation when it follows the first violating call. Where the capture cannot decide the rule, the reactions make one `possible_violation` per instruction, named by `revert_requested`, `task_reopened`, `steering_message` or `instruction_restated`, which the calibrated build holds back as an abstention. A reaction that names nothing the rule constrains, a reply straight after the agent's question, a reaction after a supersession and a reaction to a harness rule are not read. The synthetic calibration sample gains reactions the detector cannot tell apart. Not yet done: user-level (global) rule files and their loading evidence, `--source-root` discovery in the analysis wiring, a model-judge supplement and a calibration sample from reviewed real sessions.

## 0.213.0

### Minor Changes

- b88b6eb: Add `ahl adapters stage` and `ahl adapters rollback`, the first command that stages a reviewed presentation adapter version and restores the previous one. The only authority is a controller-owned `ahl.adapter-authorization.v1` manifest that must live outside the project, be bound to it and not be writable by group or others. A candidate spec and its bytes are reviewed against it without executing anything: stage writes nothing and prints the candidate spec digest, a candidate that adds a tool, network destination, path, credential, nested call or a larger limit is blocked, and only the exact digest deploys the two declared files through a private journal apart from the promotion journal. Rollback previews by default and restores only with `--execute`; a later edit, a newer deployment or a manifest that no longer covers the restored version is a conflict that keeps the files, and an unfinished or interrupted deployment returns to its previous state. No hook is installed, no runtime is called, nothing rolls out automatically and the runtime capability stays unsupported. `evaluation.adapter_deployment.check` exposes the refusals of `stage` without a journal.
- 1ee9d20: Add `ahl sources lineage near-duplicates`, an offline review queue of source records whose caller-supplied text is lexically near-identical (`cross-source-near-duplicate-queue-v1`). Each pair keeps its exact content relation, a `heuristic_candidate` evidence class and cautions when negation cues or digit-bearing identifiers differ. Pairs are marked pending, covered by a reviewed link, adjudicated independent or conflicting from the reviewed lineage components and independent-case assertions, without changing any component, link or `independent_roots`. Revisions of one record are skipped, the report holds counts, hashes and exact references but never text, and the command exits 3 while pairs await review.
- 6f6aa8c: Report whether corpus reviews carry stored key approvals. `CorpusStore.snapshot()` items and every `export_development` row now carry `review_approval` (`no_review_events`, `operator_attested`, `partial_key_approvals_recorded` or `key_approvals_recorded`), and `ahl benchmark --profile diagnostic-corpus` reports `review_approval_counts` per split with `review_approval_verification: not_performed`. The status counts approval records only: it does not re-run the signature check (`gold_label_policy` does), and it changes no label provenance, gold-label, certification, publication or classifier-selection authority. `development_export` rejects a row whose status is missing or outside the frozen states, so exports made before this change must be regenerated. Part of #73.

## 0.212.0

### Minor Changes

- 817b344: Show the frozen preservation cohorts in the static `ahl compare` review page. When the supplied analysis carries a `preservation` block, the page adds a "Preservation cohorts" section with the paired transition cells of all frozen pairs and of each cohort, each cohort's role, margin, disposition and interval with its independent roots, the trial coverage counts, the error allocation and the stated assumptions, all copied from the analysis and never recomputed. A protected loss stays visible beside an aggregate gain, an interval that was not computed shows `unknown` instead of zero, an incomplete analysis shows the possible outcomes with missing trials as not imputed, and a malformed block is shown as unknown or skipped. A page without the block is unchanged.
- 10066b5: Report declared staleness in the temporal resolver (part of #47). `TemporalFacet` takes an optional `stale_after` instant, `sources.knowledge_facets.facets` maps a page's `stale_after`, and each `temporal.resolve` row now carries `freshness` (`current`, `stale` or `unknown`) with a `freshness_reason`, plus a `freshness_counts` summary. The instant is stale from `stale_after` on, offsets compare as instants, and a missing, unparseable (a duration included) or timezone-less value is `unknown`, never `current`. Freshness never changes the validity status, reads only the revision's own declaration and ignores revisions first recorded after a historical replay's instant. The real clock is never consulted. Adding the field changes `inputs_sha256` for the same facets. Not yet done: claim identity across sources, project-scope compatibility, review provenance, binding link edges to `RecordRef`s, storing facets, contradiction detection, a CLI and the #43/#58/#11 integrations.
- fe184dd: Add `ahl skills report --results RESULTS` (part of #11), a private `ahl-skill-measurement-report-v1` that rolls the skill fields saved evaluator trials already record into one report. It separates staged change (created, updated, removed, unchanged or unknown), availability, observed activation, same-name shadowing, natural versus preload routing and graded outcome per arm. A trial without usable skill fields, a receipt without its own evidence and a shadowing scan that does not cover every staged skill stay `unknown`, never `not_observed` or `none_found`; only `passed` and `failed` are outcomes. It never crosses activation with outcome and reports no utility estimate or success flag.

## 0.211.0

### Minor Changes

- 0397337: Add `agent_harness_lab.loop.adapters.FrozenBankEvaluator`, the loop controller's evaluator port over the existing trial runner, so the evaluation can run before an improvement and again on identical frozen inputs. It freezes the development and regression tasks of a bank (held-out and certification tasks are never run, hashed or read) and hashes the bank, grader, seed schedule, per-arm budget share and runtime into `frozen_inputs_sha256`; it observes them again around every run, and a difference ends the loop `comparison_invalid` with no verdict and an investigation artifact that names the pipeline defect. The baseline is scored from one arm and every later evaluation is a fresh paired run, so the baseline declares a two-arm reserve. A score is the mean of per-root outcomes with a `statistics.bound` interval; an outcome that is not passed or failed leaves its root unscored and keeps the evaluation provisional, and fewer roots than the plan minimum can never be accepted. The five vacuity labels become the validity gate: a vacuous baseline stops `evidence_insufficient` before any improvement and a vacuous candidate is `inconclusive`. A regression is investigated through `before_after` and blamed on the candidate or the pipeline. `Evaluation` gains `reserve_trials` and `reserve_seconds`, the ledger's evaluation summaries record the `inputs` digest, and `run_evaluation` accepts an optional `arms` argument that runs one arm; `ahl improve`, its receipt keys and its exit codes are unchanged. Part of #813.
- 9ce1a1d: Add the equal-budget retry comparator to the guarded controller route of strategy comparisons. `compare_strategies(..., controller=context, retry_comparator=True)` now re-runs the unchanged baseline against itself through the actual controller, once per non-final controller run a strategy made, under a new `baseline_retry` stage that accepts only the empty patch. Each retry reports its observed primary effect (an effect that is missing or not finite stays unqualified, never zero), is re-verified from its controller receipt on the run and on every repeat, is charged before dispatch under its own budget, and is never redispatched after a failure or interruption. `exceeds_best_retry` is true only when the selected candidate beats every qualified retry and stays unknown otherwise; no advantage claim is made. The route was refused before this release.
- 47a7521: Add `ahl instruction-repair` (part of #656): `plan` turns the findings of an instruction-adherence report into recommendation-only candidates, each listing the mechanisms the evidence leaves open (instruction not in context, buried or duplicated, conflicting, hedged wording, prose-only rule, possible context loss, no self-check for a user instruction) with its repair class and competing explanations, and never naming a cause or editing a user's prompt; `judge` screens one repair against recorded baseline and candidate arms with the adherence detector, rejecting a repair that deletes a checkable rule or loses a preserved task and otherwise saying only whether the recorded pair separates the arms, never a validated improvement. `ahl analyze` and `ahl improve` write `instruction-repair-plan.json` beside `instruction-adherence.json` and add counts to the analysis brief. Not yet done: running the repaired harness through the controlled paired experiment gate, regression-ledger and loop integration, skill-activation evidence, and generating or applying the repair itself.
- 29553e2: `ahl improve` now takes `--memory-store`, `--incremental` and `--explain-reuse` with an explicit `--events` capture and reuses the verified process-mining output of an unchanged capture and harness, the same opt-in stage `ahl analyze --incremental` reuses. The receipt gains the `reuse` object, and the `evidence_collection` row of the `incremental` block becomes `reused` (`hit_verified`) only for a verified hit and otherwise `rerun` with the typed miss or invalid reason; an applied, partially applied or hand-edited harness and a changed capture are `miss_input_changed`. Preparation, evaluation construction and trials are never reused, and `--incremental` is refused with `--history`. Receipt parity between the CLI and skill routes ignores `reuse`, which follows the store like `incremental` follows the run order.
- 56c2d96: Add an offline `diagnostics.retrieval_leakage.evaluate` library check that rejects a lexical incident index holding a held-out probe's own declared root or a near copy of its text, marks which leaked incidents the probe would retrieve, and counts unknown-root probes, an empty index and paraphrase, project and time leakage as unverified instead of clean (part of #14).

### Patch Changes

- 140ea12: Bring the synthetic equivalent of the real-project acceptance protocol up to the before/after guard. The opt-in `task test:isolated` rehearsal (and the default `task test`) now runs a worse candidate through the isolated check and requires the receipt to end `blocked` with reason `candidate_regressed` (exit 3), to carry the `investigation.json` beside `workflow.json` under the private state directory with the digest the receipt names, and to leave the real checkout unchanged; a candidate that is not worse must never be blocked and must leave no investigation record. The how-to maps the two new tests to the `before-after` step. Test and documentation only; no product behavior changes. Part of #808.
- 3d2d9ef: Close two gaps that let an evaluation that proves nothing look like a result. The `before_after` block of an `ahl improve` receipt kept reporting `improved` with scores and a delta for a run to which a vacuity label applied (for example trials without a recorded grader execution); it is now `inconclusive` with `evaluation_vacuous` and the labels among its reasons, carries a `vacuity` block, reports `null` scores and delta, and never blocks adoption on a regression read from such a run. The improvement loop kept its own copy of the five vacuity labels; it now reads the one closed set in `agent_harness_lab.evaluation.vacuity`, so a label added or removed there changes the loop as well, as the loop epic asked in the issue. The vacuity label reference lists both surfaces in its audit. Part of #805.

## 0.210.0

### Minor Changes

- 64a9a90: Add an offline `sources.ci_join.join_quality_evidence` that relates one exact commit's imported SARIF quality findings to the GitHub Actions jobs captured for the same head. It keeps findings apart from test results under its own profile, links a finding to a job and step only through a caller-declared report origin, and keeps reruns correlated, causal status unknown and task outcomes unverified (part of #53).
- db75703: Add a capability-gated `hook` route to mechanism routing (part of #10). `hook` is a new responsible component, distinct from the presentation-only `tool_adapter`: a reviewed `hook` record is held as `deferred` with `hook_route_not_authorized` unless the caller passes `authorized_hooks=True` to `route`, `run_queue` or `dispositions`, and an authorized one still needs a successful control (`hook_route_requires_successful_control`). Both holds run before the evaluation callback and charge no budget, a proposer's `component: "hook"` claim is admitted only as an unreviewed `proposed_component`, and the coverage report counts `hook` among the responsible components. Not yet done: the native hook change itself (#80), composed-repair evaluation, append-only prediction revisions and live utility.

### Patch Changes

- 72a655c: Add the first-use stress matrix, a failure-injection suite that runs `ahl improve` against a fake runtime that times out, is killed, returns garbage, prints nothing or too much, crashes or is interrupted at each stage, against corrupt, duplicated and empty history, unusual, symlinked and read-only harness files, concurrent runs, `--resume` and per-stage budget exhaustion, and checks that every scenario ends with a typed receipt. It found and fixed five bugs. A runtime whose output was not UTF-8 ended as a rejected input (exit 2) instead of an execution error. A dangling or looping instruction symlink was ignored instead of refused as an unsupported layout. A read-only instruction file made the staged candidate read-only, so the preparation call was spent and its edit failed; the staged copy is now writable for the proposer and gets its modes back. Resuming an unknown run ID ended as an operating-system error with the raw errno text and is now a rejected input. A resume with no completed proposal now says to rerun the command.

## 0.209.0

### Minor Changes

- 92b25a6: Finish the before/after guard for the two lanes it did not reach. A sealed fixed repeated-bank comparison (`--experiment-request`) now carries the same `before_after` block, built from the controller's recorded graded trials with the request's own `family_margin` as the tolerated loss and `effect_margin` as the bar for `improved`; a candidate worse beyond the tolerated loss ends `blocked` with reason `candidate_regressed`, drops the `candidate_not_supported` recommendation and writes `investigation.json`, instead of ending `inconclusive`. `ahl improve --regression-margin FRACTION` declares the tolerated loss for the default lane (default `0`, any net loss); an out-of-range value is an input error and the option cannot be combined with `--experiment-request`.
- e65fbfb: A refinement attempt of a controlled (Responses) run on the direct construction route now reuses the frozen development and regression tasks, their grader bundles and controls, and asks the evaluation author for fresh held-out tasks only, instead of rebuilding the whole evaluation. The controller copies the frozen parts beside the fresh tasks, checks every copied byte against the digest taken when the first attempt froze it, and validates and freezes the merged evaluation again before any trial, so the freeze-before-trial rule and the fresh held-out rule are unchanged. A refinement author that writes a task that is not held out, repeats a reused id or writes a file at a reserved path gets the existing single repair pass, then a typed `evaluation_manifest_field_invalid` defect. The receipt records `evaluation_reuse` as on the cooperative path. The evaluation-store route (custody-sealed outputs) still rebuilds the whole evaluation on refinement, and a pinned task bank never refines, so it has nothing to reuse. Part of #739.
- 45ca986: Let the private diagnostic corpus record OpenSSH key approvals of submissions and adjudications (`CorpusStore.install_review_policy`, `prepare_review`, `submit_authenticated`), reusing the host reviewer-policy mechanism of the artifact and bank reviews under a new `diagnostic_corpus_review` purpose and signature namespace. An approval is bound to the exact case, current event, reviewer, label and reason, so a changed label, another key, namespace or store, or a stale event is rejected and records nothing; claims stay operator-declared and the queue works unchanged without the optional verifier. `CorpusStore.gold_label_policy()` re-verifies every review event of each current case under the frozen `diagnostic-gold-label-policy-v1` and reports `meets_policy` with blocker codes (unauthenticated review, invalid or revoked signature, reused key, unknown outcome, ineligible capture). A case that cannot be verified is `null`, never a pass or a fail. The report issues no gold label: a verified key does not show that reviewers are independent humans or that the declared outcome is true, and export, benchmark, protected-access and classifier-selection outputs are unchanged.
- 2d8cd15: A second `ahl improve` on the same project now reads the first and reports the delta. Each run records the harness files it saw and the candidate it froze (`harness-states.json`, private run store only), and a later run adds an `incremental` block to `workflow.json`: whether the earlier candidate was `applied`, `ignored`, `partially_applied` or `edited` (read from file bytes and modes, `unknown` when the harness scope changed), whether the earlier candidate was measured worse (`true`, `false` only for a measured pair bound to that candidate, `null` when it was never measured; read from the receipt, never inferred), the harness paths that changed, the earlier score as a labelled `historical_observation` beside this run's own `fresh_evaluation` (subtracted only when every frozen input is identical), and which stages were rerun or skipped. A candidate that an earlier run already measured worse, for a cause the candidate owns, on the same baseline, scope and runtime, now ends `blocked` with the new typed reason `candidate_already_regressed` (exit 3) before any evaluation is constructed or run; the measured regression is copied into the record of every later run, so the guard also fires on the third and later runs and after a run that proposed nothing. Earlier trials are never reused as fresh execution, and an unreadable record is reported as `unavailable`, never as a first run. The loop round ledger and the reuse of deterministic analysis stages are not part of this change.
- 7004e40: Wire `ahl instruction-adherence` to real sessions and to every analysis (part of #655). `--native claude|codex --project DIR FILE...` reads Claude Code and Codex session files of one project in memory, only for releases the telemetry adapters verify and only for user sessions of that project; a capture that cannot be attributed is refused by typed reason. Native sessions are partial with unknown lineage, Claude's memory attachment marks a root `AGENTS.md` or `CLAUDE.md` loaded from that turn only when the text it carries is exactly the judged file's text (a path alone or other text leaves loading unknown, as do the turns before the first attachment; a session `loaded` entry gains an optional `before` state for this), and Codex records no loading so its harness-rule violations stay abstentions. `ahl analyze` and `ahl improve` now run the report over the native sessions they selected, write the redacted `instruction-adherence.json` and add a counts-only `instruction_adherence` section to the analysis brief, which says `not_run` with a reason when no native session could be read. Not yet done: a model-judge supplement, revert and reopened-task signals, user-level rule files, and a calibration sample drawn from reviewed real sessions.

### Patch Changes

- 1a9ae8e: Pin what an interrupted behavioral evaluation leaves behind (part of #77). Tests interrupt a real cooperative `ahl improve` run while its paired trials run and after they finish but before the decision, and show that the target keeps its exact bytes, `workflow.json` reports `interrupted` with no automatic promotion, the trials that ended stay in an unfinished `results.json` (no `inputs_unchanged` or `elapsed_seconds`), no `change-plan.json` exists so `ahl apply` rejects the run with exit 2, `--resume` reports `resume_requires_intervention` without dispatching anything, and a plain rerun is a new run that leaves the interrupted one unchanged. No product code changes; the behavioral gate is unchanged.
- d6f5292: A loop declaration that names a key `ahl.json` should not (an unknown field, or an area that is not declared in a per-area `accept_score` map) no longer repeats that key in the `loop_field_unknown`, `loop_authority_refused` and `loop_area_undeclared` errors unless it is a plain identifier of at most 64 characters. Any other key, including one with an escape sequence, a newline or another control character, is reported as `<unknown>`, so a hostile project file cannot clear or recolor the terminal or forge an `ahl:` line through the message. Part of #810.
- 85bb102: The `harness-self-improvement` skill now runs `ahl skills invoke . --scope project` for a request that names no scope, instead of leaving the flag out (part of #653). With a saved default scope (`ahl config set-scope`), the omitted flag made the skill run on the user-level harness although the user had named none; the command line now states the scope the user's words mapped to. Behavior of `ahl improve` and `ahl skills invoke` is unchanged.

## 0.208.0

### Minor Changes

- fa32d7d: Judge a candidate against its baseline on identical frozen inputs and block a worse one. Every covered default `ahl improve` evaluation now carries a `before_after` block with both arm scores and intervals, the paired delta, and one frozen-inputs identity per arm (bank, grader, seed schedule, per-arm budget share and runtime hash) whose mismatch or unknown field is reported rather than read as a match. A candidate whose paired score falls below the margin ends `blocked` with reason `candidate_regressed` (exit 3, previously exit 1) instead of the bare `evaluation_failed`, and writes `investigation.json` with per-task and per-area deltas, the trials that flipped, whether the grader, frozen inputs or budget changed, and a `candidate_caused`, `pipeline_caused` or `undetermined` cause. A gain inside noise stays `inconclusive`, never `improved`, and an unknown outcome is never counted as a failure. The fixed repeated-bank lane is not wired yet.
- 545f555: Add `agent_harness_lab.diagnostics.localization`: `localize` turns the violated results of a case's constraint report into a private `constraint-localization-v1` report (part of #10). Each violated constraint lists its symptom events, the earliest visible ones, and a bounded candidate set with an enumerated basis and a relation that is `upstream` or `downstream` only where the capture declared the order, plus the competing causes, the controlled replay that could falsify it and the recovered-error and changing-state negative controls. Upstream evidence that was not captured stays `not_established`, an `unknown` result stays `unresolved`, and a broken grader is an `evaluator_or_label_defect` candidate rather than an instruction defect. `mechanism_records` drafts unverified `MechanismRecord` rows from an untampered report; they keep the `insufficient_evidence` component and need a reviewer's route.
- 2ca2a7d: Record a caller-declared Codex managed folder as read-only influences in the declared Codex instruction inventory (`capture(..., codex_managed_root=...)`). The folder is never discovered, defaulted or read from the environment, must be separate from the checkout and `CODEX_HOME`, and link, hard-link and `.git` paths fail closed. `managed_config.toml` and `requirements.toml` each get a path-free `codex_managed` node that is hashed but never decoded or parsed and stays `unknown` (they may override the caller-declared profile); missing files stay `unknown`, an unreadable file blocks the receipt, and project nodes, edges and the byte budget are unchanged. Observed loading stays unknown and nothing grants edit authority.
- da6eab1: The power-simulation outcome model (`synthetic-paired-outcome-model-v1`) accepts optional `root_ungraded_probability` (a whole root's grades in one arm are lost together), `failure_ungraded_probability` (extra loss for failed trials) and `deadline_trials` (the number of arm trials a parent deadline lets complete). A deadline cuts the fixed comparator into an `incomplete` run, ends a sequential run at a root boundary as `inconclusive` (`root_budget_not_reserved`) or inside a root as the engine's `incomplete` partial root, and keeps every sequential stop reached before it. The `completion` block names the loss pattern and counts unrun trials as ungraded. Models that omit the fields keep their model hash and simulated results; one sequential limitation line is reworded. The deadline counts arm trials, not seconds, and the report still runs no worker, model or grader and cannot authorize promotion.
- ba411c3: Add triage evaluation profile v8 (`diagnostic-triage-evaluation-v8`, part of #74). `evaluate(..., report_version=8)` applies every v7 check, decision and diagnostic unchanged and adds `population_metrics` over labeled declared roots: per-severity TP/FP/FN/TN, precision and end-to-end recall, plus alert precision, incident recall (abstained incident roots stay in the denominator) and the accepted-negative error rate. A metric with no root behind it is null. `metric_scopes` labels the per-class entries as class-conditional and the new block as population-level. The values are descriptive and feed no constraint, so a high population recall cannot rescue a failed class recall. The report stays private with no certification or promotion authority; earlier profiles and `ahl benchmark` are unchanged.
- e9c9e60: Let a user save a default harness scope for `ahl improve` and `ahl skills invoke` (part of #653): `ahl config set-scope global|project+global --agent codex|claude` writes an owner-only `user-scope.json` beside the remembered-runtime file (never in a project), `ahl config clear-scope` removes it and `ahl config show` reports it with the reason a file was ignored. A run that names no `--scope` uses the saved scope and, unless it passes `--agent`, the saved runtime; an explicit `--scope` (`project` included) always wins, and a corrupt, oversized, non-regular, foreign-owned or group/world-accessible file is ignored so the run stays on the project. Every receipt gains `scope_source` (`command_line`, `user_configuration` or `default`), and a blocked saved-default run names `--scope project` and `ahl config clear-scope` as the ways out. A project `ahl.json` still cannot select a scope, and the user-level layer is still changed only by `--repair-contracts`.

## 0.207.0

### Minor Changes

- ee24b6f: Report holdout group overlap in task-bank validation and inspection (part of #8): when a bank does not list `family`, `project_group` or `time_group` in `separate_by`, a certification or transfer task that shares one of those values with a construction, development or calibration task is now reported as an `independence_unverified` issue with reason `group_overlap_not_enforced`, naming the dimension, the partition pair and the task IDs. Previously the overlap passed silently. Overlap on a listed dimension is still rejected, root leakage is always rejected, and the absence of an overlap report is not verified independence. Banks with distinct groups, design-only banks and the bundled starter and adversarial banks are unchanged.
- bb6806f: Add `agent_harness_lab.sources.utility_study`: a preregistered offline study that scores a session-only baseline and a cross-source arm on one frozen case set (join precision and false-finding rate, contradiction identification, actionable-finding yield, source coverage and records-read overhead). Edited, dropped or extra cases are rejected against the recorded hash; the preregistered rule returns `supported_on_fixture`, `not_supported` or `inconclusive` and never claims agent success, production precision or independent roots. Part of #58.
- 0c9f952: The memory store can now hold the outputs the stage reuse planner decides on. `agent_harness_lab.memory.commit` is the one writer and verifier of the `ahl-stage-record-v1` record and its `stage_records` index, shared with `ahl analyze --incremental`: it publishes a deterministic stage's output and appends one record (stage, exact node key, components, status, output, per-stage `sequence`) under that key (idempotent; another output under a committed key is refused), keeps a typed diagnostic event for a failed or interrupted stage that is never returned as reusable, and stores a frozen `ahl-stage-reuse-v1` receipt only when it lists every stage and keeps `reused_live_trials: 0` and `publication_allowed: false`. Committers of one project serialize on a bounded per-project lock (256 lock files, busy timeout from the store), which also keeps `sequence` unique. Lookup re-verifies the record against its hash, key and index row on every read, and records survive `reindex`. A stage committed by either path is reused by the other. Loading the latest record of every stage for the whole graph remains. Part of #633; builds on #635.
- 21b3f05: Replace the `harness-evaluation` and `harness-self-improvement` skills with the single `harness-self-improvement` skill (#654). It keeps both activation descriptions and carries the evaluation methodology and runner in its `references/` and `scripts/`; the evaluator-author role still receives the evaluation methodology only. The release installer and `ahl skills` back up a `harness-evaluation` link they created, do not recreate it, and leave a foreign or ordinary entry of that name alone; `ahl rollback` restores a link an update moved. Because `ahl update` runs the installer of the release already installed, which requires that skill in the archive, the archive carries an empty `harness-evaluation` placeholder: the first `ahl update` from a two-skill release succeeds, and a second `ahl update` retires the placeholder link. The skill now maps the user's words to `--scope` (no scope word is `project`, "global" is `global`, "both" is `project+global`, an ambiguous request is one question or a `project` run), never edits a global file by hand once the CLI path exists, and keeps the manual fallback only for a CLI that is unavailable before any attempt. It requires `ahl` 0.198.0 or later, which includes 0.192.0, the release that added `--scope`.

## 0.206.0

### Minor Changes

- be61b13: Block the complete removal of a project skill bundle while a file that remains in the candidate still names it (part of #78). A root `AGENTS.md` or `CLAUDE.md`, or any file of another bundle, that links into the removed bundle or mentions its folder by whole path (project-relative, or relative to that file's folder) now gives the removal the reason `removed_bundle_referenced`, so `ahl improve` stops with `skill_bundle_validation_failed` and `workflow.adopt` refuses it. A reference the same candidate also deletes does not count, so a consolidation passes once the surviving files stop naming the removed bundle. Bare skill names in prose, files outside the snapshot and scoped snapshots are not checked, and the reason names no file. No activation, utility or authorization claim changes, and behavioral candidates stay inconclusive.

### Patch Changes

- f9976df: An interrupted `ahl apply` no longer ends in a Python traceback: a review says it wrote nothing, and an interrupted authorization says to repeat the same command and names any unfinished deployment to finish with `ahl promotion --action recover`; both exit 1. The bundled self-improvement skill now documents the review and apply step (the user confirms the exact plan hash; approval is not certification) and requires `ahl` 0.198.0, the first release with `ahl apply`. New tests interrupt a repair run while journaling and before the target write and show that the saved plan is then reviewed and applied exactly once, and that review and apply reach the same target bytes in the source, wheel and archive layouts.
- 9981507: Block a scoped instruction validation whose staged baseline or candidate tree holds a symlink instead of raising (part of #79). `instruction_validation.validate` documents that it never raises for a candidate defect, but a symlink in either staged tree escaped as a `ValueError`; it now returns a `blocked` validation with the reason `symlink_in_staged_tree` and no scope, and `current` reports a symlink that appears in the evaluated candidate as `candidate_changed`. The workflow already rejected a symlinked candidate earlier, so an `ahl improve` run behaves as before.

## 0.205.0

### Minor Changes

- 8cc8ea4: Add `agent_harness_lab.promotion.monitor.triage_audit_gate`, which recomputes a private triage-audit observation, summarizes it with an optional pre-label decision-log report and judges it against a preregistered `audit-gate-requirement-v1`. Monitoring, the versioned summary and the gate now read one policy, model and receipt identity; a foreign policy or an invalid requirement is refused and the result is observe-only, authorizes no promotion and updates no policy. Part of #75.
- 71f44bf: Read the `metadata.evidence` references of saved Cognee `recall` results by their pinned `kind`: a segment links its chunk and Data, a graph node its ID and a graph edge only its endpoints (the generated edge ID is in no export), all hashed under the declared dataset scope. References with the `supports_assertion` role are kept in a separate `supporting_node_refs` field, unknown kinds and roles are skipped and counted as `evidence_reference_unrecognized`, and a malformed reference or one naming another dataset refuses the file. A link is a candidate join, never proof. Part of #52.

## 0.204.0

### Minor Changes

- b373193: `ahl compare --public` adds a separate, explicit public export of the static review page. The input must declare `provenance` that the benchmark exporter's rule accepts (`source_kind` synthetic or public, `approved_publication` true, `derived_from_private` false, a short `source_ref`); a missing, private, unapproved or possibly private-derived declaration, a trial that carries a failing declaration of its own, a supplied analysis labelled private, or any resource decision or cost view refuses the whole input and creates no output directory. An export keeps every verdict, count and usage total but drops all event metadata and event mappings, leaving only counts, and its page and `report.json` say `explicit_public_export` with the declaration. The tool still publishes nothing: `publication_allowed` stays false, files keep private modes, and without `--public` a report is private as before. The private page's limitation line now points to `--public` instead of saying public export is unsupported.
- 2efebee: Add the opt-in `api/hindsight-rest/v1` source, an explicit read-only listing of one selected Hindsight v1.1.0 bank over HTTPS. It requests only `GET /version` (the server must report the pinned release before any bank is read) and the bank's `memories/list` for the live and the curated-out state, never `retain`, `recall`, `reflect`, an export, a per-memory read or the bank listing, so no other bank is discovered. Rows become the same hash-only `extracted_fact`, `consolidated_observation` and `invalidated_fact` claims as the offline archive, with recorded, mentioned, validity and invalidation times kept apart and the creation time left unknown because the pinned list view has none. A denied, rate-limited, truncated, moving or unsupported-release read is blocked or incomplete coverage that never checkpoints, scores and counts never become outcomes, and the profile is not public-exportable. The route eligibility rests on the pinned upstream source, not a live server, so the profile stays `unverified`. The shared validity-window judgement is now one helper used by both Hindsight readers, with unchanged offline results.
- d2066c4: Add `sources.knowledge_facets`, an offline mapper from the declared `status`, `valid_from`, `valid_until`, `open_ended`, `supersedes` and `superseded_by` fields of knowledge-bundle pages to the temporal facets `temporal.resolve` takes. Knowledge time comes only from the caller, a page with an unreadable field is withheld with a finding instead of being guessed, and a supersession naming a page the bundle lacks keeps the declaring page unknown rather than in force. Part of #47.

## 0.203.0

### Minor Changes

- e9ac13f: Stage a reviewed adapter version through the promotion journal and roll it back without overwriting later work (part of #13). `evaluation.adapter_deployment.stage` reviews the candidate against the authorized spec, rechecks the adapter bytes, requires the candidate to name the deployed bytes as its parent and prepares one journaled deployment of `.ahl/adapters/<id>/adapter.py` and `spec.json`; nothing is written until the caller applies it. `preview_rollback` changes nothing and `rollback` restores the exact previous state as a new journal event, replays idempotently and stops with a conflict when a file was edited, re-moded, replaced by a symlink or deleted, or a newer deployment exists. A rollback that would restore a version the current authorization no longer covers is refused. `AdapterJournal` owns only those two artifacts, never writes an execute bit and rejects unsafe adapter IDs. Nothing calls the module by default: no command, hook or runtime is touched, no behavioral rollout is automatic, and no effectiveness or runtime-support claim is made.
- 212f04c: Calibrate the paired Bayesian decision score with the seeded power simulator. The new `evaluation/bayes_calibration.py` freezes a protocol before any run (declared synthetic outcome models, tuning and held-out seeds, 300 simulations per cell, and the rule that the Wilson 95% upper bound of the `better` rate under a null model and under a true effect of half of `rope_epsilon` is at most .05), draws the records with the power simulator's own generator, judges each set with the unchanged `statistics.analyze` and the `bayesian_decision` block, and reports power under a beneficial model and the rates under dependent-root models without a pass or fail. The default `p_cut` of `bayes_decision` is raised once from .95 to .99, and its default `cross_check_alpha` follows to .01, because one required cell failed on the tuning seeds at .95; the held-out seeds confirm .99, and the root floor of 8 is unchanged. `task calibrate:bayes-decision SPLIT=tuning|held_out` reruns one split. The recorded synthetic results and a fast guard that fails when a change pushes the null false-recommendation rate over the bound ship as tests. The Hoeffding certification path, `promotion.policy.decide` and `automatic_promotion` are unchanged.
- 212f04c: Add a pure Bayesian decision function beside `statistics.py`: a seeded Dirichlet posterior over paired root differences with a region of practical equivalence, the score `S = P(delta > epsilon)`, the `better`, `equivalent`, `worse` or `insufficient_evidence` decision against the frozen `p_cut`, root and precision floors, worst-case and best-case bounds for ungraded outcomes that never count as failures, and the lexicographic gate. It is not wired into any command; the Hoeffding certification path and `automatic_promotion` are unchanged.
- 212f04c: Add the optional frozen `bayes_decision` field to `ExperimentSpec` for the planned paired Bayesian decision score: a region of practical equivalence, a Dirichlet prior, the posterior cut, a regression margin, draw count and cross-check level are pre-registered with strict validation, a JSON schema and typed errors that name the field. Defaults resolve at construction and are part of the plan digest and every trial id; a plan without the field serializes, hashes and schedules exactly as before. No score is computed yet and the Hoeffding certification path and `automatic_promotion` are unchanged.
- 212f04c: Report the paired Bayesian decision score where a plan declares `bayes_decision`: `ahl experiment --records` and the history-store analysis that `ahl improve` carries (including its decision receipt) add a `bayesian_decision` block beside the fixed analysis, built by the new `evaluation/bayes_analysis.py` from per-root paired differences, the exact or seeded sign-permutation cross-check, the critical veto, the family regression controls and the resource gate (a pinned contract with no computed resource decision reports `resource_gate_not_evaluated`), and `ahl compare` displays a supplied block as recommendation-only text with the evidence-status line. Missing or ungraded trials are unknown arms, never failures. A plan without the declaration prints byte-identical output, `statistics.analyze` and `promotion.policy.decide` are unchanged, and the score never sets `automatic_promotion` or recommends promotion.
- 212f04c: Add a descriptive desirability score and a Pareto epsilon-indicator report beside the `bayesian_decision` block (issue g of the paired Bayesian decision score). The new `evaluation/bayes_descriptive.py` puts the paired quality difference and each measured resource difference on one gain scale, prints the additive epsilon-indicator in both directions at the frozen `rope_epsilon`, the resulting relation (`candidate_dominates`, `baseline_dominates`, `epsilon_equivalent`, `trade_off` or `undetermined`) and a weighted geometric-mean desirability summary, and `ahl experiment`, the history-store analysis and `ahl compare` carry or show it as `descriptive_report` for a plan that declares `bayes_decision`. It is labelled `descriptive_only`, has no verdict or pass key and is never an input to the gate: the block is finished before it is computed, nothing in the decision path imports it, and tests show that changing a weight, the indicator or the whole report leaves the block, the fixed analysis and the promotion identical. Unmeasured usage, an undefined horizon or a decision for another contract is an unknown objective that spans the whole scale and is never read as zero. The Hoeffding certification path, `promotion.policy.decide` and `automatic_promotion` are unchanged; a plan without `bayes_decision` prints byte-identical output.
- 212f04c: Add `evaluation/sign_permutation.py`, the exact paired sign-permutation cross-check for the planned Bayesian decision score: a one-sided test on the per-root differences shifted by `rope_epsilon`, weighted by frozen family weights, exact up to 20 nonzero roots and a seeded Monte Carlo test above (labeled `monte_carlo`), plus a comparison that can only downgrade a `better` or `worse` quality verdict to `insufficient_evidence` with reason `cross_check_disagrees`. It is a pure module with no model call, no I/O and no new dependency; nothing is wired into `ahl experiment`, `ahl improve` or `ahl compare` yet, and the Hoeffding path and `automatic_promotion` are unchanged.
- 701e25e: Read one project from a Claude-Mem worker you already run, with `ahl sources preview|import` and a new `claude-mem-worker` API source (profile `claude-mem-worker-v1`, release 15.9.0). It sends only GET requests to an explicit HTTPS origin: `/api/version` and the paged `/api/observations`, `/api/summaries` and `/api/prompts` lists for the named project (and optional platform), at most 100 rows a request and `max_rows` per list. Rows become the same separate `observation`, `generated_summary` and `user_prompt` claims as the offline export, with the same native IDs, hash-only bodies and no task outcome, independence or use label; no `search_hit` or session claim is made, a row outside the project or platform is excluded and counted, and an unreported or unrecognized release stays caller-declared. A worker that reports another release, a malformed or repeated page, a spent budget or a denied list never commits a checkpoint. It never starts a worker, calls an MCP tool or opens the database, and the row shape is source-inferred from the pinned release, not verified against a real worker.
- d5a2936: Add `agent_harness_lab.diagnostics.judge.evaluate`, a library check of recorded pairwise diagnostic judge responses on held-out declared roots under a frozen human policy (`diagnostic-judge-evaluation-v1`). Every root is judged in both presentation orders, so a verdict that follows the position is an order disagreement, a single recorded order stays unchecked and an abstention is not a disagreement. Matched style, verbosity and wording controls must resolve to a tie, cited evidence is checked against the case's own spans (a fabricated or wrong-meaning reference is a failure, an unreviewed one stays existence-only), a judge that prefers or ties an arm an executable check flagged is rejected, self-reported confidence is ignored and an always-abstaining or self-consistent but mislabelled judge is rejected. A recorded response must state both its `verdict` and its `citations`: an omitted key is refused rather than read as an abstention or an uncited claim. It never calls a model and issues no diagnosis, beneficial claim or promotion authority. Part of #14.
- a63583b: Add the loop controller (`agent_harness_lab.loop.controller.run`), the third slice of the improvement loop. It drives the evaluate > improve > evaluate state machine over two injected ports, an evaluator and a proposer, and calls `decide()` for every decision. It keeps a best-so-far snapshot (the last candidate with a supported improvement) and always proposes the next round from it, so a regressed or inconclusive candidate stays in the ledger as evidence and never becomes the base. It offers one mechanism per round from the queue, keeps each mechanism's disposition for the run (`improved`, `accepted`, `rejected`, `inconclusive`, `deferred`) and stops `no_actionable_mechanism` when none is left. Before every improve step it reserves what re-evaluating needs, taken from the baseline evaluation's recorded usage, or the whole evaluation allotment when the usage is unknown, and otherwise stops `budget_exhausted` with the reason `reserve_for_evaluation_unavailable` before calling the proposer. A regression is investigated through an optional `investigate` port on the evaluator whose answer `candidate` alone lets `rollback_continue` go on; `other`, an unknown cause or any other answer stops the loop. A malformed score is recorded as incomplete and never accepts or improves, and a candidate or baseline run on other frozen inputs is `comparison_invalid`. Every move is recorded in a private round ledger (the `PrivateJournal` pattern used for campaigns: owner-only, one atomic file per event, at most `4 * max_rounds + 8` events, byte-identical for the same run and replayable through the state machine) kept outside the project, and the result states the number of looks and the per-look alpha. Three typed reasons are added, `loop_port_invalid`, `loop_ledger_invalid` and `loop_ledger_full`, each with a remediation in the exit reason table.
  
  Fix the decision table of the loop state machine so that `on_regression: rollback_continue` applies only to a regression beyond `regression_margin`: a candidate-caused critical or per-area regression with a mechanism and a round left used to roll back and continue, and now always stops `regression`.
  
  `ahl improve` still makes one pass and no command, receipt or exit code changes; nothing calls the controller yet. The reference is `docs/loop-reference.md`.
- ffbea5e: Add an equal-budget retry comparator to `compare_strategies` (part of #12). With `retry_comparator=True`, each strategy that selected a finalist also gets the unchanged baseline re-evaluated once per non-final stage unit it charged, under its own `Budget(ceiling, reserve)` with each retry charged before dispatch and saved so a repeat reports it without re-evaluating and an unfinished run stays `interrupted` instead of being redispatched. The count is fixed before the first retry and every retry runs, so retrying only failures or stopping early cannot bias it. The row reports every retry plus `exceeds_best_retry`: `True` only when the selected candidate dominates every feasible retry, `False` when one ties or beats it and `None` when retries are incomplete or any metric is missing, never a guess. The estimand is labelled as selection-inflated development observations, and `advantage_claim` stays `False`. The flag is off by default, leaves the default report unchanged and is refused before any state exists on the guarded controller route or when it is not a boolean. See `docs/optimization-strategies.md`.
- a42c2e6: Document the real-project acceptance protocol and run its synthetic equivalent in CI (FU-6, part of #802). The new how-to `docs/real-project-acceptance.md` runs the first-use, before/after, no-fake-results, incremental and stress steps through `scripts/isolated_project_check.py`, states the PASS, FAIL and KNOWN_GAP criteria per step, keeps every private output under one directory (including the AHL run directories, through `--pass-env AHL_STATE_HOME`) and says how to delete it, including the runtime's own session records. `tests/integration/tools/test_acceptance_protocol.py` runs the same steps on a synthetic repository, recorded sessions and a stub runtime, and `task test:isolated` without `REPO` now runs it as the opt-in rehearsal. No product behavior changes. Closes #808.
- 87c7517: Each native evaluator trial now records `skill_shadowing`: a read-only look at the runtime's user-level skills folder for same-name copies of the staged skills (`ambient_same_name`, `none_found` or `unknown`, with bundle hashes and `bundle_match`, the effective layer always `unknown`). It reads only the staged names, never lists or writes the folder and never turns an unscanned layer, or a skills folder, same-name folder or `SKILL.md` that cannot be inspected (a permission or other `stat` error, on any Python version), into `none_found`. `paired_transfer` counts records flagged `ambient_same_name` and returns `inconclusive` with reason `shadowed_skill_copy` rather than certify a contrast that a shadowing copy could confound; unknown shadowing never filters or labels a record.
- a42c2e6: Label evaluations that prove nothing and make sure none of them reports an improvement. The five labels `no_eligible_cases`, `all_outcomes_unknown`, `arms_identical`, `grader_not_executed` and `zero_trials` are one closed set in `agent_harness_lab.evaluation.vacuity`, derived from recorded trial rows and arm digests only (an unknown digest or lineage never applies a label). `ahl improve` now ends a vacuous evaluation as `inconclusive` / `evaluation_vacuous` with a `vacuity` block, before any refinement attempt, recommendation or change plan, and the `decision` block (`vacuous_evaluation`, `invalid_evidence`) and the `evidence_strength` label (`insufficient`) say so; an `evaluation_uninformative` or `missing_or_duplicate_trials` receipt carries the same block. Three bugs are fixed: a manifest with no declared task counted zero trials as complete coverage (`legacy_coverage`), an `ExperimentSpec` whose baseline and candidate hashes were equal produced a `supported` fixed, preservation or sequential analysis from noise (that positive result is now `blocked` as `arms_identical`; the plan still schedules and an A/A control with no effect keeps its analysis), and an experiment with equal arm hashes marked a side-by-side pair `improved` (it is now `not_comparable` with `arms_identical`). The new vacuity label reference (`docs/vacuity-labels.md`) lists each label, where every surface applies it and the audit of reported numbers; a mutation test per label breaks its producing rule and requires the matching case to fail. Part of #805.

### Patch Changes

- 212f04c: Document the paired Bayesian decision score in the Diataxis layout: the design page becomes an explanation, with a how-to for adding `bayes_decision` to a plan and reading the block, and a reference for the spec field, the output block (each field names the recorded input it traces to), the reasons, the verdict meanings and the fixtures. The pages state that no peer-reviewed work applies the method to agent harness scoring, that the source research report was not available, and the limits. Add six seeded synthetic fixtures (clear win, clear loss, tie, mixed with unknowns, critical regression veto and a six-root starter bank) with committed expected verdicts, built by `scripts/build_bayes_fixtures.py` and checked end to end through `ahl experiment`, plus docs tests that compare the output-block table with the produced block in both directions and run the documented commands. No behavior of the score, the fixed analysis or the promotion policy changes.
- 212f04c: Document a design for a paired Bayesian decision score with a region of practical equivalence: estimand, Dirichlet model, unknown-outcome bounds, lexicographic gate and pre-registered parameters. Design only; no code changes and the Hoeffding certification path is unchanged.
- d5a2936: Refuse an integer too large for a float with the usual `ValueError` instead of an `OverflowError` where diagnostics validate a number: a cascade cost, latency or cost limit, a drift reference window, window length or run start time, and an audit route rate or a sealed receipt's expected draws. `math.isfinite` raises on such an integer, so the check never reached its own refusal. Each case has a boundary test, a huge negative integer included. Part of #14.
- a63583b: Add a deterministic simulation test-bed for the improvement loop under `tests/support/loop_sim.py`: a scripted evaluator, proposer, injected clock and trial counter, and a `Script` builder with twelve named presets (already accepted, converges, regresses, critical area, plateau, noisy tie, vacuous baseline and candidate for each of the five vacuity labels, budget exhausted, no mechanism, grader changed and interrupted). Each preset replays through the `agent_harness_lab.loop` state machine to one outcome and exactly one stop criterion, every vacuity label ends `evidence_insufficient` and never accepted, and two replays of a script and seed are byte-identical with no model call, subprocess, sleep, clock or network access. This is test support only: no product code, command, receipt or exit code changes. How to write a scenario is in `docs/loop-reference.md`.

## 0.202.0

### Minor Changes

- fa11fc1: Run a declared presentation adapter's exact bytes in the offline sandbox and verify what it returns (part of #13). `evaluation.adapter_worker.present` rechecks the adapter digest, runs a controller-owned runner with no network, host home, environment, credentials or oracle and bounded time, memory and output, and accepts the answer only when it keeps the original tool envelope exactly, names the declared adapter and authorization, and adds nothing but a bounded `error_metadata` for an error result. Timeouts, output floods, crashes, malformed output, status laundering, payload edits, extra keys such as a nested call and modified inputs are failures with a code; an unavailable sandbox is a failure, never a pass. A `required` policy stops the call and `optional-identity` falls back to the identity envelope with the code recorded. Nothing calls the worker by default and no hook is installed: delivering a non-identity result to the model stays blocked, `runtime_capability` still reports `unsupported`, and no effectiveness claim is made.
- 05678d6: Add `agent_harness_lab.diagnostics.audit_gate`, a preregistered requirement gate over the versioned `audit-summary-v1`. A caller-declared minimum review count, maximum missed-incident rate and optional minimum triage recall yield `requirement_met`, `requirement_not_met`, `inconclusive` or `invalid`; a limit passes or fails only when the whole 95% interval does, and pending reviews, an undefined recall or a straddling interval stay inconclusive. The result is observe-only and private, and authorizes no promotion or policy update. Part of #75.
- 55cbe9c: Add blind lineage adjudication for task banks (part of #8). `ahl bank --manifest BANK --adjudication-packet PATH` writes a new owner-only packet of opaque aliases, prompts and fixture hashes that omits task IDs, roots, families, partitions, reviewers and labels. `ahl bank --manifest BANK --adjudications FILE...` compares two or more independent verdict files with the declared roots and partitions and reports cross-partition relations, undeclared relations, disputes and unsure tasks, and lists every `reviewed` task that no adjudicator quorum supports. Adjudicators must be distinct and must not be a reviewer named in the bank; a changed bank invalidates old verdicts. Adjudicator identities are operator-declared, so the report stays descriptive: `independence_verified` and `certification_eligible` remain false, and finding no relation is not verified independence. Existing `ahl bank` behavior is unchanged without the new flags.
- a48bbea: Import a Cognee COGX archive directory (`cognee.export(format="cogx")`) through the existing `cognee-export` source with `format: "cogx_archive"`. The reader opens only `manifest.json` and the four record files the pinned v1.6.5 writer emits, maps raw nodes, typed entities, chunk copies and facts onto the same dataset-scoped, hash-only claims a graph export gives, and keeps the archive's missing dataset ID as `caller_declared` or `unknown` lineage with cross-source joins disabled. An archive that carries `permissions.json` (account credentials from `include_permissions=True`) is refused before any file is opened, as are another producer or COGX release, a packed archive, symlinks, malformed lines and anything past the byte, row, field and entry bounds; manifest counts that disagree with the records are reported as `manifest_counts_mismatch`. The shape is read from code, not a real archive, so `compatibility` stays `unverified`.
- 6f61a82: Part of #739: finish two gaps in the stage budgets. Controlled (Responses) evaluation construction now gets the construction time box on both the direct route and the evaluation-store route: each author pass, including a manifest-shape repair pass, is stopped at the box or at the whole-run deadline, whichever is first, its prompt states the box in seconds, and a pass that ends at the box while the budget still has time ends the run `budget_exhausted` with the typed reason `evaluation_construction_timeout`, the contract violation and the per-stage breakdown (no second pass, because the controlled client is closed by the overrun; a pass that ends at the whole-run deadline stays the generic budget stop). `ahl.json` `limits` accepts an optional `construction_fraction` strictly between 0 and 1 as the default construction share; `--construction-fraction` wins when both are given, a missing key keeps the 25% default, and any other value (zero, one, negative, non-finite, boolean, string or null) is rejected when the configuration is read. Refinement reuse for controlled construction and pinned task banks, and hard enforcement of the preparation and trials allotments, remain open.
- 239e897: Record a caller-declared managed-policy and user `CLAUDE.md` as read-only influences in the declared Claude Code instruction inventory (`capture(..., claude_managed_root=..., claude_user_home=...)`). The folders are never discovered, defaulted or read from the environment, must be separate from the checkout and each other, and link, hard-link and `.git` paths fail closed. Each file gets a path-free `claude_managed` or `claude_user` node that is declared applicable only when non-empty, UTF-8, under the runtime size limit and not left out by a declared `managed-only` or `claude_md_excludes` setting (the managed file is never excluded), with `parent` edges managed, user, first project file; missing, empty, non-UTF-8, oversized and unreadable files stay unknown, and `@path` imports are never followed but leave an unknown marker. Observed loading stays unknown and nothing grants edit authority.
- e87542e: Add `agent_harness_lab.diagnostics.constraints`, versioned deterministic constraint definitions (`constraint-definition-v1`) evaluated over one case's normalized events into private `constraint-evaluation-v1` and `constraint-report-v1` observations (part of #10). Five reviewed kinds are supported: tool contract, temporal prerequisite, authorization scope, state consistency and outcome integrity. Each result is `satisfied`, `violated` or `unknown` with an enumerated reason, required and missing inputs and bounded event references. A violation holds under any capture, `satisfied` needs a declared-complete capture, and missing order, fields, tool names (of calls or results that could be the constrained one) or a final outcome stay `unknown`; state consistency skips error results and separates results by declared mutations; order is never inferred from timestamps. A result names no cause, component or route, so the earliest visible violation is never reported as the root cause.
- a4880ec: Let the private diagnostic corpus consume a reviewed source-lineage grouping (`CorpusStore.bind_lineage`, from the `ahl sources lineage` query receipt). All incidents of one reviewed component, matched by exact source revision, must share one effective partition: binding a grouping that already crosses partitions is refused and records nothing, and a later incident, review or exposure that makes a recorded component cross partitions makes export, protected inputs and protected evaluation fail. Receipts with conflicts, stale cases, tampered component digests, overlapping components or any claim of independent roots, verified outcomes, native freshness or authority are refused. Recorded groupings change the corpus revision, and development export manifests carry `lineage_groupings` that `development_export` re-checks, so older exports no longer validate. Operator-attested links stay unverified: incidents outside every component are unbound rather than independent, and components that span several declared roots are disclosed, not rejected.
- f59e6bf: Say what the preparation stage returned. Every `ahl improve` receipt whose preparation stage wrote a proposal now carries a bounded, typed `preparation` block: `outcome` (`hypothesis_supplied`, `no_change_supported`, `no_hypothesis` or `invalid_proposal`), the proposal's `reason_codes` and `missing_evidence` ids, and the `baseline_checks_passed` it reported as a count and class names, with `unrecognized` counting every entry outside the fixed vocabulary. The fields are the proposer's own declaration, matched to a closed vocabulary and not verified by AHL; free text of the proposal (reason, mechanisms, falsifiers) never reaches the receipt, `report.md` or the terminal. The terminal prints one `ahl: preparation outcome=...` line before the `ahl: outcome=` line, and `report.md` gains a "Preparation outcome" section. In native CLI-runtime preparation, a proposal that is missing, malformed JSON, not an object or without a `candidate`/`no_change` status now ends with the typed `invalid_proposal` status and the same label instead of an untyped input error; a controlled or configured-inference preparation stage still rejects such a proposal earlier and ends `invalid_input` with no `preparation` block. A candidate that carries the typed lists beside its mechanisms stays `admitted` in `mechanism_coverage`; the lists are no longer reported as an `unknown_field` rejection. A run that spent preparation and evaluated nothing keeps the single `spent_without_evaluation` label.
- 6fdac92: Add `ahl analyze --events FILE --memory-store DIR --incremental [--explain-reuse]`: the second run on an unchanged capture and project harness reuses the verified process-mining output from an opt-in private memory store instead of recomputing it, and `--explain-reuse` adds the typed `ahl-stage-reuse-v1` receipt. The reused output is hash-verified, must re-encode to itself and is cross-checked against the events counted in the same run; the capture is hashed before and while it is read, and any discrepancy stops the run with exit 2. A changed event, or a changed, added or removed instruction or skill file (a new harness identity), recomputes the stage; an interrupted run leaves a never-reusable `incomplete` record. Counters keep local stage reuse apart from provider caching and historical reuse, and billing savings stay `unknown`. The memory index schema moves to version 2 with a `stage_records` table (older indexes upgrade on their first write). Without the flags `ahl analyze` is unchanged. Part of #629.
- 271e6df: Add `ahl instruction-adherence` (part of #655): from explicit captured sessions and harness instruction files it reports where an agent ignored a harness rule or a user-prompt instruction. Checkable sentences (a backticked command or tool, or a path) become forbidden, required, ordered, approval-gated, scope or stop rules judged three-valued against tool calls (a required step only after a state-changing call, and a skipped step, a conflict or a restatement counts as one occurrence); a rule that was never loaded is reported as `not_loaded`, supersession and clarification are no findings, conflicting instructions are reported as a `conflict`, and unknown capture, loading or lineage never becomes a violation, a pass or an independent root. The report is deterministic, redacted by default and descriptive only, with precision, recall and abstention intervals on a fixed synthetic sample; findings below the calibrated threshold are abstentions. Not yet wired into `ahl improve`, and no native session adapter or model judge.
- f6c8a91: Record native loading evidence beside a scoped instruction review (part of #79). `instruction_validation.loading_evidence` joins one pinned Claude capture of the baseline and one of the candidate to the changed instruction and rule files of a valid validation: a file is `observed_pattern` in a version only when an attachment names its path and the attached text hashes to that version's file, and everything else stays `unknown` (no capture, a path-only match, a file the version lacks, a Codex run, or a file loaded at launch without an attachment event). The record keeps `effective`, `outcome` and `independence` at `unknown`, carries a content hash, and `instruction_validation.review(..., loading=record)` adds each operation's per-version observation and refuses a record of another validation or a changed one. The record selection shared with `harness_inventory.join_loading` moved to `harness_inventory.loading_records`; its results are unchanged. The improvement workflow still produces no native capture of its trials, so its saved reviews keep `loading` empty.
- e77bf96: Let a bank task store the identity of its interaction contract and scripted-reply oracle. A task may declare `interaction_contract_sha256` and, with it, `interaction_oracle_sha256`; both files live in the private grader bundle (`interaction-contract.json`, `interaction-oracle.json`). With contents verified, bank validation rejects a contract whose canonical digest or `task_id` differs, oracle bytes whose digest differs, an oracle written for another task or root, and a hidden reply that appears in the agent-visible fixture; a bank with bound tasks reports an `interaction` count. Tasks without the fields keep their declaration and result shape. This binds identity and separation only: it does not run the evaluator, deliver the reply or grade an episode.
- a4d6271: Add `sources.knowledge_bundle`, an offline reader for canonical OKF v0.2 bundles, Git-backed wikis, repository documentation and local wiki exports under an explicit allowlisting manifest. It reads an extracted directory or one supplied ZIP in memory with refusal of symlinks, hardlinks, traversal, duplicate members and compression bombs, reports malformed frontmatter and unknown OKF versions as findings, keeps `executor`/`attester` fields inert, and exposes claimed trust and lifecycle tiers without verifying them. `knowledge_links.links` gains `root_relative=True` to resolve OKF `/`-prefixed links against the bundle root. Part of #47.
- 1054e39: Add the acceptance-score declaration and the evaluate > improve > evaluate state machine as a pure library (`agent_harness_lab.loop`), the first slice of the improvement loop. A frozen `LoopSpec` declares `accept_score` (a number or a per-area map), `accept_basis`, `regression_margin`, `noise_margin`, `max_rounds` (default 3, cap 10), `plateau_rounds`, `on_regression` and `alpha`, resolved from the command line, the optional user file, a project `ahl.json` `loop` object and documented defaults, with the source of every value named and a canonical digest that freezes the per-look error level `alpha / max_rounds`. Without `accept_score` the mode is `relative_supported_improvement` labelled `acceptance_source: default`; an absolute score is never invented, a per-area map needs declared areas, and no source can declare apply, global scope, promotion or certification. A table-driven machine and a pure `decide()` over classified inputs give one outcome and at most one stop criterion from a closed set, resolve unknown, vacuous or incomplete evidence to `evidence_insufficient` and never to accepted or improved, and raise `loop_order_violation` when improving without a valid evaluation of the current best or reporting a result without a post-improvement evaluation. Every new reason has a one-step remediation in the exit reason table. `ahl improve` behavior is unchanged; nothing runs the loop yet. The reference is `docs/loop-reference.md`.
- b1142dc: Finish the last weak-outcome input of #666 (#766): pinned native Claude `Write` and `Edit` tool calls now carry content-free, case-salted edit fingerprints (`edit_target_fingerprint`, `edit_after_fingerprint` and, for an `Edit`, `edit_before_fingerprint`), so the `edit_then_revert` signal becomes computable on native histories instead of staying `unknown`. A write returning to an earlier content, or the reverse of an edit pair on the same target, is an `observed_pattern` with competing explanations (an edit pair covers a fragment, not the whole file). Only inputs that name a whole state are fingerprinted: a multi-edit, a patch, a file-creating edit, a shell command and every Codex call stay `unknown`. Paths and text are hashed and never stored; the fields stay out of duplicate checks and the body-insensitive metadata fingerprint, and at most 256 targets are tracked per case. See `docs/telemetry.md#edit-fingerprints`.
- 3b5c312: Route registered optimization strategies through the guarded controller route (part of #12): `run_strategy` and `compare_strategies` accept a `HistorySearchContext` as `controller` (with `evaluate` and `certify` left `None`), so the no-op, single-revision and reflective GEPA-inspired built-ins execute and verify every candidate and a fresh development confirmation through the actual controller instead of trusting callback `safe` and metric values. Comparison rows then report the durable stage charges, the invalid and duplicate attempts as rejections and `development_recommended_for_review` finalists only after a confirmation that passed; the report is labelled `controller_verified_development_only`, nothing is certified and no advantage is claimed. A raw callback beside a controller, a callback route without both callbacks and a deadline without a controller are refused before any state exists. See `docs/optimization-strategies.md`.
- ef411b2: `ahl compare` now accepts an optional `resource_decision` (a `resource_decision.decide` result) and `resource_success_cost` (a list of `success_cost` views) in the experiment record and shows them on the private review page: per endpoint the scope, horizon, margin, status, mean difference with lower and upper bound, independent roots, capped observations and unknown reasons, and per arm the all-assigned mean beside the success-conditional mean and the cost per success. Unknown values render as `unknown` or `not computed` and a zero-success arm as `undefined`, never zero. A block that would make an unverified input look favorable is refused with the whole input: a favorable decision without `supported` quality or with an unknown or regressed required endpoint, an unknown endpoint with a bound, promotion or publication authority, a gate-eligible cost view, or a zero-success cost. Nothing is recomputed, and records without these fields produce the same page as before.
- 31057b7: Read a saved fixed paired history that is bound to a bank revision through `ahl analyze` and the `ahl improve` evidence stage with `--history-store` and `--history-run`. The route re-checks that the bank revision is still current and eligible (a revoked or changed bank fails explicitly), keeps `independence=unverified`, no promotion and no publication, and writes nothing to the history or its bank store: signature-verification scratch for an authenticated bank review now lives in the private analysis output, and the output, state and temporary-directory checks also refuse paths inside the declared bank store. Protected, derived, behavior-policy, cohort, sequential and responses-bound histories still fail before their validators run.
- 00d55d6: The power-simulation outcome model (`synthetic-paired-outcome-model-v1`) accepts optional `baseline_ungraded_probability` and `candidate_ungraded_probability`. A hit trial becomes an unknown grade that is never imputed, so the fixed analysis returns `incomplete` for any simulation that lost one and the sequential controller ends at the first inspected root holding one; both profiles see the same lost grades. The private report adds a `completion` block (declared probabilities, mean ungraded trials, simulations that kept every grade with a Wilson 95% interval). Models and reports that omit the fields keep their bytes. Partial roots and time-budget exhaustion remain unsimulated, and the report still runs no worker, model or grader and cannot authorize promotion.
- 1dbb256: Every reviewed project skill bundle now carries its operation, an explicit `placement` and a before/after identity. `placement` is `claude-code` or `codex` when the bundle sits in that runtime's documented skills root (`.claude/skills` or `.agents/skills`, at the root or nested) and `unverified_location` for a bare `skills/` folder, so a bundle is never reported as discoverable by location alone and no activation is claimed. `before_sha256` and `after_sha256` digest the bundle's sorted relative path, content hash and mode rows (null for a side with no file and for a scoped review whose membership is unknown), so any file or mode change inside the bundle changes the identity. A blocked run lists the rows in `skill_review.findings`, and a behavioral candidate that stays `inconclusive` lists them as `skill_bundles` in `change-plan.json`. The docs also state that `ahl skills` links AHL's own skills and does not manage a target project's skill lifecycle. Part of #78.
- ec770dd: The offline `local_file/test-results/v1` source now also reads TAP 13 and 14 streams (`"format": "tap"`) bound to a declared commit. Each top-level test point becomes one case named by its description (`#N` by position when it has none): `ok` is `passed`, `not ok` is `failed`, `ok # SKIP` is `skipped`, and every result that cannot be read as a verdict stays `unknown` with its reason (`# TODO` in either direction, `not ok # SKIP`, a directive that continues the word such as `# skipped`). A plan that disagrees with the test points, a missing plan, a skipped plan, an out-of-sequence test number, indented subtest lines, unrecognized lines and a `Bail out!` (which ends the read) are warnings, never filled-in tests or failures; a stream with no plan, test point or bail out, a second plan, a plan not starting at 1 or a version other than 13 or 14 is refused. The reader is line oriented with no tree: NUL bytes, invalid UTF-8, a line over the new `max_line_length` limit (default and ceiling 4,096 bytes), a plan above `max_cases` and the first test point past `max_cases` are refused as `HostileReport`, and diagnostics, YAML and messages are never stored. Results carry the same declared-commit evidence labels as JUnit and pytest, are never task grades and still create no independent trials. Part of #53; coverage and lint reports, artifact download and zip handling, and expired-artifact warnings from a live read remain open.
- 145f332: Add triage evaluation profile v7 that rejects a declared calibrator when any class lists fewer declared calibration roots than the policy's preregistered per-class minimum, so a pooled calibration count cannot hide a rare class
- d6d799f: Withhold imported free-text activity names from the model-facing role views: a name that is not a short label appears as a `withheld-activity-<digest>` placeholder in every role's `analysis-summary.json` (counts and structure unchanged, `limitations` says how many were replaced), so instruction-shaped text in a normalized, ai-memory or descriptive native capture is data, never a prompt. Add a synthetic injection-canary sweep over every imported capture adapter and the role instruction strings. Part of #58 (O144); the full native chain, semantic derivation grouping and the diagnostic-utility study remain.

### Patch Changes

- 70ac7eb: Guard the `ahl compare` static viewer with a browser-free audit of the rendered page (hostile text in every displayed field stays text, allowlisted tags and attributes, in-page links only, keyboard structure, with a mutation that stops escaping failing it) and with installed-launcher and source/wheel/archive layout checks that render the golden report without remote assets. No runtime behavior changes. Part of #37.
- f8b8103: Raise the installer's release-archive member bound from 1000 to 4096. The shipped tree had grown to 1004 entries, so `install.py` refused the release it was built with (`invalid release archive size`) and every packaging test that installs the archive errored. A regression test now installs the archive built from the checkout and requires it to stay within three quarters of the bound, so growth is caught before the installer refuses a release.

## 0.201.0

### Minor Changes

- 78f274a: Give a first `ahl improve --history` run something to evaluate when the history has findings but no verified outcome. The run now audits the project itself (read-only, bounded, no model call) and stages the best eligible static convention (a truncated or oversized instruction chain, a skill routing collision, an instruction chain above the 200-line convention or a procedure-shaped section) as a hypothesis labelled `hypothesis_source: static_convention`, with its finding id and convention source, evaluated in the normal paired flow and never applied; `static_convention_candidates` lists the conventions left for a later run. When nothing is eligible the run ends with the first-use `no_outcome_evidence` block without a model call, and `findings_not_candidates.static_audit` states why; when the instruction chain cannot be settled (for example Codex without a Git project root or an unresolved Claude import) the cause is `instruction_totals_unsettled` with its reasons and lists only the conventions actually checked, never a clean result. The spend label is the single `spend_label`/`spent_without_evaluation` receipt of the first-use gate. Runs with a verified outcome, `--focus` or `--from-audit` keep their candidate path. The automatic seed is recorded in `provenance.agent_supplied_hypothesis` as `static_audit`, and no candidate of that run is independent corroboration.
- 4f26904: `ahl experiment --spec PLAN --power-model MODEL` now also accepts a frozen plan that declares the sequential profile. It draws synthetic potential outcomes under the declared model and judges each draw twice with the unchanged engines, `sequential.analyze` after every observed root block under the controller's own stopping rule and `statistics.analyze` over every declared task as the fixed comparator, then reports both profiles' disposition rates with Wilson 95% intervals, the roots and trials inspected before stopping with normal-approximation 95% intervals, the mean fraction of the fixed trials used, and false-support and false-harm-call rates against the drawn bank's realized root-block means (`sequential-root-power-simulation-v1`). Fixed plans keep the existing simulator; the report is private, runs no worker, model or grader, changes no plan or budget and cannot authorize promotion.

### Patch Changes

- c616a04: Audit the fixes merged after the first regression audit (the inventory skipping git-ignored trees, quarantined bank tasks, the first-use typed reasons, the typed exit receipts, and the review-found fixes inside the feature pull requests of that window) against the tests that guard them, and close the gaps found: boundary tests for the adapter bridge hook event name (null, empty, number, boolean, missing), a tool call whose name is null (an empty one is refused) and a nameless call beside observed ones in procedure compliance, a MemPalace tools listing whose `nextCursor` is empty, zero, false or an object, a bank review status outside the closed vocabulary, the CLI grader audit and export reporting of quarantined tasks, and a bank with only quarantined tasks. Re-point the strategy resume pin to a commit on `main` and drop the one that named an unmerged feature-branch commit, and add a test that every `fixed-in` pin names a commit in the history of HEAD. Five existing guard files gain a `# fixed-in:` pin that `task test:pins` proves non-vacuous, and the typed-exit budget helper gains boundary tests for a timeout that is not a positive number and an invalid construction fraction. No runtime behavior changes. Part of #781.

## 0.200.0

### Minor Changes

- ecd5722: Classify each tool error result of a pinned native Claude capture against a fixed, versioned catalog of runtime-generated messages (`ahl-tool-error-catalog-v1`: read before edit, edit target not unique or not found, file not found or changed, permission denied, user rejected or interrupted, command timeout or non-zero exit, unknown tool, input validation) and record only the class as `tool_error_class`; every other body, every look-alike text and every release outside the catalog's pinned runtime range is `unclassified`, and no message text or excerpt is stored. Mechanism summaries and the brief report `errors_by_error_class` and `cases_by_error_class` per tool group plus a `tool_error_classes` total, so a repair hypothesis such as a read-before-edit reminder can be tested and a probe can target it; errors from a source that records no class stay `not_captured`.

## 0.199.0

### Minor Changes

- f15b68a: Add capability areas (part of #785): a project declares `areas` in `ahl.json`, bank tasks may carry one to three `areas` tags, and every declaration defect is a typed project-declaration reason (`area_registry_invalid`, `area_duplicate`, `task_areas_empty`, `task_areas_too_many`, `task_areas_invalid`, `task_area_undeclared`) that names the file and field. `ahl bank` lists a per-area task count, and `ahl improve` and configured evaluations reject a tag the project does not declare before any trial. Existing banks and configurations are unchanged. No scoring yet.

## 0.198.0

### Minor Changes

- 0b381bd: First use of `ahl improve --history` on a project with findings but no verified outcome no longer launches a preparation model call that cannot succeed. Without a verified executable-grader outcome and without a hypothesis source (`--focus` or `--from-audit`) the run ends `blocked` with the typed reason `no_outcome_evidence`, a remediation and zero model spend. A `no_outcome_evidence` receipt and a `no_change` receipt after preparation (the proposer wrote `no_change`, or a candidate identical to the baseline) whose analysis has findings now carry `findings_not_candidates` with a count per cause (`findings_not_actionable`), and a run whose preparation called the model while no trial was evaluated carries `spend_label: spent_without_evaluation` with the provider-reported spend marked unverified, also shown as `label=` in the outcome line. Adds the first-use scenario matrix under `tests/integration/improve/`; runs with explicit `--events` or `--source-root` input and the closed input profile never read evaluation results, so they are not blocked; the static-convention candidate source stays with #332.
- 2ba15af: Add an offline `sources.ci_leads.merged_pull_failing_ci_leads` that lists merged pull requests whose exact head commit still has failing check runs, workflow runs or newest commit statuses in a GitHub capture. Each lead is a scoped investigation lead with no verdict, failure timing against the merge, explicit alternative explanations, and unevaluated closed-unmerged PRs, plain issues and missing CI kept visible (part of #58).
- 520a977: Add `ahl apply RUN [--project DIR] [--authorize-plan SHA256]`, a public review and application step for the change plan saved by an improvement run. Without an authorization it prints a read-only review packet with operation-level hashes, modes and line counts, binding checks against the project, configuration, policy, baseline and candidate, and the run's declared evaluation. With the exact plan hash it applies only a skill-header repair that it recomputes from the staged bytes, through the rollback journal and the target-state receipt. A changed input makes the plan stale, behavioral candidates stay blocked, and no approval or saved report becomes certification.
- 2402264: Add `evaluation.skills.procedure_compliance`, which grades a case against declared alternative procedures and separate safety requirements using observed tool calls and executable-grader artifact checks, so keyword imitation fails and a different valid procedure passes while partial captures, unnamed tool calls and ungraded checks stay unknown. Part of #11.
- 8960788: Every non-zero exit of `ahl improve` (and `ahl skills invoke`, `analyze`, `watch`, which share its entry point) now ends with a typed receipt: a closed-vocabulary `status` and `reason`, the `exit_receipt` stage and a content-free next step, plus the per-stage budget when one is known. A preparation cut off by `--timeout` ends `budget_exhausted` and names the stage instead of an unexplained `execution_error`; a symbolic-link instruction file ends `unsupported_instruction_layout`; `--resume` with execution options ends `usage_conflict` with the corrected command shape; a second invocation on one workspace ends `conflict` / `workspace_busy` (exit 1) instead of a usage error. Exit 2 stays reserved for usage and input errors, which carry a typed reason as well, and no path ends with a null status. `ahl watch` seals every result it prints, including a replayed non-zero disposition (`fresh_run: false`), and an operating-system or network error is always `system_error` rather than a free-text reason. See `docs/typed-exit-receipts.md`.

### Patch Changes

- 06832f8: Audit the fixes shipped since 0.153.0 against their regression tests and close the gaps found: direct boundary tests for the controller-owned digest drop in author normalization (refused by default, dropped only on request), bytecode caches in the controlled-construction role views, the unknown-coverage marker of a truncated event store (every written case, byte and time bounds, rows without a case ID, full detail), the no-change disposition for trials that are not verified successes, a killed publish retried with other dependencies in the memory store, the benchmark driver (a differing report hash, a failed or invalid run never reported as a measurement, the driver's own peak memory, digests streamed instead of read whole), and the improvement scope (a user-level change plan's authorization independent of the project's settings, a project directory that is any runtime's user-level location refused before any work on the model-driven path). Seven existing guard tests gain a `# fixed-in:` pin. No runtime behavior changes. Part of #781.

## 0.197.0

### Minor Changes

- bcce8f6: Part of #392: a composite GitHub Action (`action.yml`) runs the read-only `ahl audit --json` on a pull request checkout and prints `::warning file=` annotations for the findings, limited to changed files when two commits of history are available, bounded to 50 lines, with hostile file names and finding text escaped by `agent_harness_lab.audit.annotations`. The in-repo `harness-audit.yml` workflow uses `pull_request` only with `contents: read` and no secrets, and tests assert the permissions, the absence of `pull_request_target`/`workflow_run`, a reproducible no-write run, and the hostile-name converter. The Action is not yet published or tagged: that public-surface step needs maintainer authorization and the issue stays open for it.
- b0c57f2: Add `agent_harness_lab.diagnostics.audit_summary`, a versioned `audit-summary-v1` record that compacts a triage audit monitor observation and an optional pre-label decision-log report for monitoring and the triage gate, plus a `check` that rejects an altered summary or one bound to a different triage policy or model. A decision at or after the first label invalidates the summary's estimates. The summary is observe-only and private, and authorizes no promotion or policy update. Part of #75.
- 08a61f2: `ahl improve` now admits the mechanisms and falsifiers its proposer writes as unverified records and adds a private `mechanism_coverage` field to its receipt, with `mechanism-admission-<attempt>.json` and `mechanism-coverage.json`/`.md` beside it. The proposer is told the entry format and may cite the analysis brief's own mechanism IDs. Every admitted mechanism stays `proposed` and `open` after a tie or an accepted patch, refused entries are counted with their reasons, and capture stays `unknown`. Nothing here diagnoses, evaluates or validates a mechanism.
- 106558e: Add opt-in read-only Mem0 OSS REST and hosted Platform v3 source clients (`mem0-oss-rest`, `mem0-platform-api`) with an explicit HTTPS origin, a named credential file or variable, scoped filters that refuse wildcards, bounded pagination and 401/403/404/429 coverage stops. They reuse the offline Mem0 claim mapping, never call a write route, and never turn a memory into a verified task outcome. Part of #49.
- 1e38122: `ahl memory history --history-store DIR` (repeatable) lists the runs of explicitly selected evaluation HistoryStores as read-only JSON rows that reference the original store (path-free `authority_store_ref` plus `original_run_id`) with spec, bank, oracle, harness and runtime digests. Each read re-runs the HistoryStore's own validators, so an oracle quarantine or a bank revocation changes the next listing and an old result stays viewable as `invalidated_by_oracle_quarantine` or `authority_not_current`, never as current proof. Runs missing bank binding, snapshot, grader or runtime provenance are `legacy_unverified` with the field left null, and unreadable runs are listed as `unknown`. Nothing is written to or copied from any store, and isolated sandbox roles are denied. Part of #629. Closes #634.
- ac35d88: Add `compare_strategies` to the optimization strategy registry (part of #12): it runs the no-op, single-revision and reflective GEPA-inspired built-ins under one matched stage ceiling and reserve, with the same baseline, evaluator, development evidence and seed, and reports every evaluated candidate, retained rejection and actual stage charge per strategy instead of only the winner. Selected finalists are deferred to a protected evaluation, so a comparison never certifies or reuses an untouched set; a repeat that resumes saved charges the requested ceiling and reserve do not cover is refused instead of reported as matched; tokens and currency stay unmeasured (`None`) and no advantage is claimed. See `docs/optimization-strategies.md`.
- bdba44e: Add a descriptive `repeat_reliability` profile (`root-repeat-reliability-v1`) to the complete fixed-sample analysis printed by `ahl experiment --records` (and `statistics.analyze(..., include_reliability=True)`); sealed controller histories, decision receipts and `ahl improve` keep their pinned legacy analysis bytes. Beside the interval it counts, per arm and per frozen family, the roots whose recorded trials all passed, all failed or disagreed across repeats of a task, the lowest per-root pass fraction and the worst and best per-root paired difference, so two candidates with the same mean lift can be told apart and a harmed root is not averaged away. It counts roots only (repeats and related tasks never become samples), reports `not_measurable_single_repeat` when the plan does not repeat tasks, is absent when any trial is missing, ungraded or vetoed (nothing is imputed), and is not a decision input: statuses, intervals and `automatic_promotion=false` are unchanged. New docs describe the fields and state that an `inconclusive` result is the expected outcome for small banks.

### Patch Changes

- e8ded78: Part of #8: a task declared `review_status: quarantined` in a task bank no longer enters an executable manifest or a grader audit. `ahl bank` now lists such tasks in `quarantined_tasks` with a `task_quarantined` issue, `--export` leaves them out and reports `quarantined_excluded`, `--audit` skips their controls and reports `quarantined_skipped` (so a quarantined broken grader no longer blocks the audit of the rest), an explicit export selection naming one is refused, and a bank with no executable task is refused instead of exporting or auditing nothing. Quarantined tasks still count for leakage, content and root checks, and no certification or independence claim changes.

## 0.196.0

### Minor Changes

- 02df1dc: Link saved Cognee `recall` chunk, graph and code results to the graph-export claims they came from by hashing `metadata.data_id`, `metadata.chunk_id` and a code fact's pinned code-graph node ID (with its node type) under the declared dataset scope, keep names, paths and lines out of the claims, and refuse malformed provenance fields. Part of #52.
- 75e925f: Add `local_file/hindsight-model-references/v2`, which decodes a Hindsight mental model's `reflect_response` when the manifest declares `bank_rows_json_encoding: "serialized"`, the pinned exporter's default. Undeclared, mismatched, malformed or over-limit values stay unknown, nested decoding shares the archive's JSON budget, and references remain unverified claims. `v1` is unchanged. Part of #51.
- a9c00af: Add `ahl sources mempalace capabilities`, an offline report of the four MemPalace import profiles, the pinned read tools without a profile, the write tools AHL refuses and the unsupported live import, with an optional names-only comparison of a saved MCP `tools/list` result against the pinned input schemas. Part of #50.
- 692a29c: Add an offline `local_file/quality-reports/v1` source that imports selected SARIF 2.1.0 logs bound to a caller-declared full commit SHA. Each result becomes a hash-only `quality_finding` development-artifact record that keeps SARIF's own `level`, `kind` and suppression marker apart from test statuses and carries no outcome, so a static-analysis or security finding is never a test failure or a task grade. Absent, unrecognized or contradictory levels stay `unknown`, a log without findings or without a reported successful tool run is flagged as not clean, and a run with external property file references is refused. Messages, code flows and URIs are never stored, followed or fetched, and profile `ci-quality-reports-v1` is rejected by public export. `ahl sources preview` reports a `quality_reports_summary`. Part of #53: TAP, coverage and lint reports, artifact download and live expiry warnings remain open.
- d251233: Add `agent_harness_lab.memory.reuse`, a pure offline stage reuse planner: canonical domain-separated node keys, a cycle-checked stage dependency graph with transitive invalidation, typed hit/miss/invalid/blocked reason codes, and a frozen `ahl-stage-reuse-v1` receipt that lists reused, executed, excluded and unknown stages. Unverified freshness or an unchecked live authority is reported as unknown, never as a hit. Committing outputs to the store and a CLI are left to later slices.

### Patch Changes

- a533e60: The static comparison viewer tests now assert that an unknown usage total renders as `unknown` with a non-zero unknown-record count, so a regression that shows it as zero fails. Test-only change. Follow-up to #37.
- a9c00af: Make the MemPalace capability check treat a saved `tools/list` page with a `nextCursor` as incomplete: it adds `listing_incomplete` and reports `inconclusive`, not `incompatible`, when a profile tool is absent. Part of #50.
- a9c00af: Stop the MemPalace capability check from counting `mempalace_reconnect` in `advertised_write_tools`: the pinned server keeps it listed in read-only mode, so its presence is not evidence that the server was not read-only. It stays in the refused state-changing tools. Part of #50.
- fa6a95f: Correct the evidence reuse contract matrix: role projection also passes the operator-supplied `incident_retrieval` result, not only `paired_history_analysis`, and the projection test now covers it. Part of #631.

## 0.195.0

### Minor Changes

- 96fa616: Add `evaluation.adapter_bridge`, an identity-only JSON-envelope bridge for the one documented adapter runtime integration, the Claude Code `PostToolUse` and `PostToolUseFailure` hooks, and the decision record that investigated it. `probe_runtime` declares only the pinned Claude Code version and reports Codex and every other version as unsupported; it never reports a runtime as verified. `Bridge` binds each hook event to a run and call, keeps the original status and payload, answers with an empty reply so the runtime keeps the original output, and records a metadata-only ledger apart from private provenance. Malformed, oversized, unauthorized, other-run, duplicate-conflicting and cancelled events are handled without changing tool effects; a required bridge stops the execution and an optional one falls back to identity with a recorded error. `capability_receipt` and `verify_receipt` bind the bridge, adapter, spec and authorization digests and keep application evidence unknown unless observed; a fake runtime is never counted as supported-runtime evidence. `runtime_capability` still reports unsupported and now names the documented candidate and its blockers. Nothing calls the bridge by default and no hook is installed.
- 27036de: Add one-shot protected validation access to the private diagnostic corpus: `CorpusStore.protected_inputs()` lists label-free validation texts bound to the exact corpus revision, and `evaluate_protected()` scores frozen per-case class scores against the validation labels with the v5 multi-class triage policy, releasing no label. Each labeled case is then retired to development with an exposure event naming the access ID, so a validation label supports one evaluation, and an invalid policy, score or model digest retires nothing. Calibration, threshold and certification partitions stay unreachable, reviewer identities remain operator-attested and no gold label, acceptance or classifier-selection authority is issued. Part of #73.
- 762ee06: Add `agent_harness_lab.diagnostics.cascade.evaluate`, a library check for a second diagnostic stage on held-out declared roots (part of #14). It keeps the first prediction beside the final one and counts corrected errors, newly introduced errors (from correct and from abstained answers), resolved abstentions, severe misses, remaining review roots and measured cost and latency. A cascade that corrects some answers but breaks as many or more is rejected, as are net-error, severe-miss, review-capacity and cost limits supplied by a frozen policy. Unmeasured cost stays unknown, unknown labels are not negatives, and the report never claims a benefit or promotion authority. No existing command, schema or report changes.
- 8fab84c: Gitea selection schema 6 emits a candidate evidence graph of server-reported pull request commits, and `sources.commit_join.join_pull_request_commit` relates one exact local Git commit to that listing offline. A match is server-reported membership under a declared repository fingerprint and the server's repository and PR IDs; it is not ancestry, merge result or outcome, and it requires the graph's `commit_on` edge between the PR-commit and PR records, so a `pull_id` and `number` naming different selected PRs stay `unknown`. Part of #46.
- 6b11fc0: Add triage evaluation profile v6 that binds a policy to a corpus revision hash, refuses observations from another or unstated data revision, and rejects a declared calibrator listed with fewer calibration roots than the policy's preregistered minimum
- 6d22a02: Tell the user when session history is missing only because the project is a linked Git worktree. `ahl analyze` and `ahl improve` of a worktree whose own path has no captures now report `history_not_found_for_worktree` (a `capture_reasons` entry, an `ahl improve --history` blocked reason, and a one-step remediation) instead of an empty success; a path whose repository files cannot be read, or whose discovery was narrowed by `--since`, `--source`, `--session` or `--max-capture-scan`, stays unknown and gets no worktree claim. The new opt-in `--history-from CHECKOUT` reads the sessions recorded for another checkout of the same repository (same Git common directory, read from files without running Git; unrelated directories are refused) read-only and labels the receipt `source_project_path_differs`. Sessions are never merged silently and the option excludes `--events` and `--source-root`.

### Patch Changes

- c0944a6: Stop a long-lived checkout from blocking `ahl audit`. The harness inventory no longer counts or enters a directory that the checkout's own `.gitignore` files exclude (a conservative subset of git's rules; an ignore file it cannot model exactly is never used to skip anything), so a checkout with ignored dependency or build folders is audited like a fresh one. A root harness folder, the root `skills` tree and the task directory are still walked. When the entry bound is still exceeded, the report keeps `blocked_reason: entry_bound_exceeded` and adds `inventory_remedy` with the largest top-level directories by entry count (names and counts only); the human output prints it and `next_action` names the two ways out: ignore a directory that holds no harness files, or rerun with the new `ahl audit --max-inventory-entries N` (at most 200000). `ahl improve --from-audit` now returns `status: blocked`, `reason: inventory_entry_bound_exceeded` and the same ranking before staging anything or calling a model, instead of a generic input error. A plain `ahl improve` reads the inventory only to validate a nested instruction or rule edit, after the proposal call; it now stops with the same typed reason and ranking instead of `instruction_validation_blocked`.

## 0.194.0

### Minor Changes

- 7babe06: Extend the declared Claude Code compatibility set to the current release: add the `2.1.322` synthetic contract fixture (key names of real 2.1.322 captures read with `ahl sources claude pin-check`, invented values only) and declare `VERIFIED_RANGES` as `2.1.316` to `2.1.318` plus `2.1.322`. Sessions recorded by 2.1.322 are now read by the verified adapter and counted as `pin_compatibility: declared_range`. The `agent-name`, `fork-context-ref`, `permission-mode`, `pr-link` and `session-owner` records stay `unknown_entry_type` and the `image` content block stays one `unsupported_native_block` coverage event: counted, never parsed and never a success, failure or independence label. The reference now classifies every record kind in the fixtures as handled, ignored or unknown by design. `2.1.319` to `2.1.321` have no fixture and stay `capture_version_differs_from_pin`; `ahl doctor` and `history.runtime_lag` now also surface a recorded release that sits in such a gap (`recorded_runtime_outside_verified_set`) instead of only releases newer than the newest verified one.

## 0.193.0

### Minor Changes

- 54886c3: Add `task test:isolated` (scripts/isolated_project_check.py): run a command in a temporary detached worktree of a real repository and prove the repository did not change, with a reproducible receipt.

## 0.192.0

### Minor Changes

- fbb8cca: Add `ahl improve --scope project|global|project+global` (also through `ahl skills invoke`). The default `project` scope never reads or writes user-level files and refuses a project directory that is, or sits inside, a user-level location. `--scope global` and `project+global` need an explicit `--agent codex|claude`, name the runtime's user skill directory (`$CLAUDE_CONFIG_DIR/skills` or `~/.claude/skills`, `~/.agents/skills`), and with `--repair-contracts` apply the existing deterministic skill-header repair there through the guarded journal, backup and rollback, one layer after the other under one budget. A project `ahl.json` carrying a `scope` key is rejected as invalid input. Every scope now returns `scope`, `layers`, `layers_evaluated`, `layers_changed`, `changed_files`, `recommended_files` and `blocked`, attributes each file to its layer, reports blocked, exhausted or failed layers as such and, for `project+global`, the runtime's documented load order. Model-driven evaluation of a user-level layer returns `blocked` with `global_scope_model_evaluation_unavailable` and changes nothing.
  
  A user-level change plan no longer carries the project's configuration hash or settings, which never governed it.

## 0.191.1

### Patch Changes

- 943ddb0: Close the gap in the declared Claude Code compatibility range: add the `2.1.317` synthetic contract fixture (field names of a real 2.1.317 capture, invented values only) and widen `VERIFIED_RANGES` to the contiguous `2.1.316` to `2.1.318`. Sessions recorded by 2.1.317 are now read by the verified adapter and counted as `pin_compatibility: declared_range`, instead of falling back to the descriptive, unverified adapter with `capture_version_differs_from_pin`. The identity, pull-request link, permission-mode and agent-name records that 2.1.317 captures carry are counted per type as `unknown_entry_type`, never parsed. Releases outside the range stay unverified.

## 0.191.0

### Minor Changes

- f98da41: Finish the weak-outcome input slice of #666: pinned native Claude and Codex captures now add a content-free, case-salted `input_fingerprint` to tool calls (the Claude `tool_use` input, and the Codex `function_call` arguments, `custom_tool_call` input or `local_shell_call` action), so the `same_call_retries` weak-outcome signal and the `same_call_retry` next-action count become computable on real native histories instead of staying `unknown`. The input is hashed and never stored; the fingerprint compares only within one case and one tool, stays out of the body-insensitive metadata fingerprint and the duplicate-line check, and is absent when a call has no usable input. Edit-then-revert still needs state revisions that native captures do not record and stays `unknown` there (tracked in #766). See the comparison and privacy notes in `docs/telemetry.md`.

## 0.190.2

### Patch Changes

- 602b1f7: Document the rule that every bug found or fixed ships with an automated regression test that fails before the fix, placed by the native pytest layout and pinned with `fixed-in`.

## 0.190.1

### Patch Changes

- f1af182: Cut the peak memory of `ahl diagnose` by about half or more (46% at 20,000 events, 62% at 240,000 on synthetic traces) by streaming `findings.json` to disk instead of building the whole text first. The file is byte-identical, and a failed write no longer leaves a truncated file.

## 0.190.0

### Minor Changes

- 48b7579: Add `task bench`, a reproducible per-command startup, throughput and memory benchmark on seeded synthetic traces with opt-in regression budgets (`task bench:check`).

## 0.189.1

### Patch Changes

- 4fd3582: Start every command about 8 ms faster by resolving the package version, and importing importlib.metadata, only when --version is requested.

## 0.189.0

### Minor Changes

- 44abf09: Fix #739 (construction layer): `ahl improve` now splits its shared budget into preparation, construction, trials and refinement stages. Evaluation construction gets a time box (default 25% of `--timeout`, set with the new `--construction-fraction`) that the construction prompt states together with the seconds remaining; a pass that overruns it ends `budget_exhausted` with the typed reason `evaluation_construction_timeout`, and gets one more pass only when the remaining budget covers another box plus the trials allotment. The controller grades each task's `complete` control through the same grader invocation before any trial is charged and rejects a task that cannot finish inside the per-trial timeout (now an equal share of the remaining budget per planned trial, at most 180 seconds) with `evaluation_task_infeasible`. When no trial of either arm passes and both arms end every task alike, the run stops `inconclusive` with `evaluation_uninformative`, classified from execution facts only (timeouts, exit codes, tool-error records), with one exact next step and no second construction; a trial whose native trace was not read in full is `unclassified`, never `agent_failed`. A cooperative refinement reuses the frozen development and regression tasks, graders and controls (every copied byte checked against its frozen digest) and constructs only fresh held-out inputs; it starts only when the remaining budget covers its allotment (`refinement_budget_unavailable`). Every terminal receipt, including blocked, invalid and exhausted ones, carries `budget_stages` (seconds per stage, remaining budget and the options that raise it), and an exhausted run adds `budget_exhaustion` (evidence label, the stage that took the budget, what was and was not observed, `unknown` when the evaluation never reported its trials, no conclusion). Frozen graders, freeze-before-trial and the fresh held-out rule are unchanged. Controlled (Responses) construction does not yet get the time box or the refinement reuse.

## 0.188.2

### Patch Changes

- a650d83: Measure the traced-memory bounds of the JUnit and pytest JSON report tests in a fresh single-thread interpreter, so another thread's allocations (three default I/O buffers of a spawned child, 393,216 B, were the excess of two CI failures) and first-use caches no longer decide them; no bound changed, and each now has a deliberate-regression check. No runtime behavior changes. Closes #763.

## 0.188.1

### Patch Changes

- daa3026: Fix the CLI/skill receipt parity check that failed at random: the measured `evaluation_construction_seconds` (and each construction repair's `elapsed_seconds`, also stored in `recovery.json` and `evaluation-construction-N.json`) now joins the documented measured durations that may differ between `ahl improve` and `ahl skills invoke`, and a guard test derives every clock-derived receipt field from the code so a new timing field cannot reintroduce the flake. Parity still fails for every other difference. The private evaluation toolkit copy now skips `__pycache__` bytecode, which a concurrent process could add to the source tree between two runs and make their run directories differ. No receipt, status or exit code changes.

## 0.188.0

### Minor Changes

- 319780d: The installer and `ahl update` now keep one marked region (`<!-- agent-harness-lab:start ... -->` to `<!-- agent-harness-lab:end -->`) of the global instruction files in step with the release: `CLAUDE.md` in `CLAUDE_CONFIG_DIR` (default `~/.claude`), `AGENTS.md` in `CODEX_HOME` (default `~/.codex`) and an existing `~/.agents/AGENTS.md`, following `--agent`. The text is a compact project-agnostic template shipped in the verified archive; every byte outside the markers stays identical, a changed file is backed up first and written atomically with its mode and line endings, symlinks are followed only to files you own that are not world-writable, malformed markers are refused, and a hand-edited region is replaced with the typed note `region_edited_by_user_replaced`. `--no-instructions` is remembered in `installation.json` and `--instructions` re-enables it; a refused or failed file leaves the launcher and skill links complete and exits 3 with the exact fix. `ahl doctor` reports each target as current, stale, absent, skipped or refused, and `ahl rollback install-NAME` restores the previous files, launcher, links and receipt. Closes #744.

### Patch Changes

- 405c219: Allow an interrupted improvement to finalize a completed no-change proposal without repeating model actions.

## 0.187.0

### Minor Changes

- 598d76a: Show the runtime, scope, time and trial ceilings, authorization statement and an explicitly unknown model cost before any charged improvement work.

## 0.186.0

### Minor Changes

- fdf2fe0: `ahl memory init` now refuses a location inside any existing controller store (a directory with a `.store.json` marker) without needing `--exclude`, and a controlled evaluation store that overlaps the directory named by `AHL_MEMORY_STORE` is refused before any read. `ahl memory status` reports whether SQLite FTS5 is available (`null` when the probe failed). `gc` accepts `--dry-run` (planning stays the default) and every subcommand accepts `--json`. Part of #632.

## 0.185.0

### Minor Changes

- ac4c301: Add `ahl sources claude-mem tool-check --tools FILE`, an offline check that compares one saved Claude-Mem MCP `tools/list` result with the pinned v15.9.0 `search`, `timeline`, `get_observations` and `get_tool_uses` input schemas and read-only hints. It never contacts a worker, calls a tool or prints descriptions and unrecognized tool names, and a `compatible` verdict does not authorize a read. Part of #48.

## 0.184.0

### Minor Changes

- 54e5e50: Add a private, descriptive `resource_decision.success_cost` view that reports all-assigned and success-conditional means and spend per success for one endpoint, counts failed and timed-out spend, and makes a zero-success or unknown arm an undefined or unfavorable ratio that never passes a gate. Part of #124.

### Patch Changes

- 9d45d50: Keep a Claude session attributed to its project when later records change working directory. The launch directory decides attribution, later records are tagged with a content-free `cwd_class` and counted per class, registered worktrees are read from the repository without running git, and explicit and default discovery now both read such a capture with the verified adapter.
- 0690a07: Fix #726: authored grader-bundle and control digests are now dropped at the same early point on every construction path, including the controlled and evaluation-store paths where they used to cost a repair pass, so no later reader of the author output sees them. A host-run grader is started with bytecode writing disabled and checked right after its self-test, so a grader that imports a sibling module (or writes beside its inputs) can no longer change its frozen bundle and end the run with the bare integrity sentence; a frozen input found changed is the typed `grader_input_changed_after_freeze` naming the stage and field. Every terminal receipt, including blocked and invalid ones, records `authored_digest_ignored` (a count) and `evaluation_construction_seconds`. Bank and replay validation still reject a wrong declared digest, and a grader or fixture byte changed after freezing still invalidates the run.

## 0.183.0

### Minor Changes

- 3ca98f0: Add a private exact-response scripted interaction fixture and paired synthetic control families for clarification, stop and no-change grading.

## 0.182.0

### Minor Changes

- cb40e51: Part of #720: the native Claude Code profile now accepts a fixture-verified declared release range (2.1.316 and 2.1.318 today; a release is accepted only when `tests/fixtures/claude_contract/<version>.jsonl` exists) instead of one exact version, and default discovery reads in-range captures with the verified adapter so `ahl improve --history` gets ordered events, tool names, call ids and structured outcomes on the current release. Entry types the profile does not handle are skipped with a count and a typed reason per type (`declared_non_event_entry` or `unknown_entry_type`) and never change an event; unknown extra fields on known types are ignored by one documented rule. Sources report `pin_compatibility: declared_range`, the adapter that read each capture and recorded versions as counts. New read-only `ahl sources claude pin-check --events FILE [--emit-skeleton PATH]` compares a capture with the contract at the field-name level, prints a content-free diff and a verdict (`compatible`, `compatible_with_unknown_types`, `incompatible`) and can emit a names-only fixture skeleton. `ahl doctor` (`claude_runtime_lag`) and the improve history receipt (`history.runtime_lag`) warn once when recorded releases exceed the newest verified one, and the analysis brief names the adapter of each capture and how many cases lack a declared order or tool names because of the descriptive adapter. Remaining for #720: a fixture for 2.1.317, so the contiguous range 2.1.316 to 2.1.318 is not yet declared.
- 42e9a9a: Record an immutable operation-level review of validated instruction changes in `change-plan.json` (#79).

## 0.181.0

### Minor Changes

- 021f2d5: Staged skill bundle review blocks a newly created bundle that shadows, or is shadowed by, a same-named bundle in the same kind of skills folder (`.claude/skills`, `.agents/skills` or a bare `skills`) at the same, an enclosing or a nested directory, with the fixed reason `shadowed_name`. Updates, removals, sibling packages, cross-kind copies and scoped snapshots are not compared; this is static and claims no runtime activation. Part of #78.

### Patch Changes

- 76a4e02: Fix #713: the evaluation-construction agent can no longer fail a run by writing its own grader-bundle or control `digest`. The construction prompt now tells the agent to omit every digest, a host-grader run drops authored digests right after the agent writes `manifest.json` (receipt: `authored_digest_ignored`, a count only) so they never reach the late integrity comparison, and a controlled run classifies an authored digest as the fixable `authored_digest_not_accepted` defect that uses the one bounded repair pass. The controller-computed digest stays the only frozen value, a grader or fixture changed after freezing still invalidates the run, and bank and replay validation still reject a wrong declared digest. The receipt records `evaluation_construction_seconds` and the `elapsed_seconds` of a rejected attempt.
- 52f081d: The shared test fixture now removes `AHL_STATE_HOME`, `AHL_MEMORY_STORE` and `AHL_MANAGED_PREPARATION` for the whole session, before module-scoped fixtures run, and from every test, so an exported override can no longer change a test result or receive writes from the suite; a guard test fails when product code reads an `AHL_*` variable the fixture does not neutralize. Test-only change. Closes #718.

## 0.180.0

### Minor Changes

- 757dcf3: Add an opt-in user-level remembered runtime and runtime-narrowed history evidence. `ahl improve` / `ahl skills invoke --agent codex|claude --remember-runtime` stores the choice atomically with owner-only permissions in a versioned, bounded user-level file (never a project file); `ahl config show|clear` inspects or deletes it. The runtime policy now reads explicit `--agent`, then project `ahl.json`, then the remembered choice, then a single installed runtime, then the invoking host marker, then asks once; a corrupt or unsafe file is ignored. `--history --source codex|claude` narrows discovery to that runtime and stops with the typed `history_runtime_has_no_captures` reason when it has none; `--source ai-memory` stays unsupported with a no-network next step.

## 0.179.0

### Minor Changes

- ccc3b2d: Bound the private analysis artifacts of long histories and finish the analysis-brief slice of #666. `analysis.json` is now capped at 64 MiB with at most 1000 rows per detail list and 50 evidence references per row, and `events.v2.jsonl` at 64 MiB and 300 seconds of writing; analysis still reads every event, the brief and mechanism summaries are cap-independent, and `artifact_bounds` records only counts of what was cut, never a success or independence label. `--full-detail` on `ahl analyze` and `ahl improve` writes everything. The controlled Responses proposer and evaluator-author views now receive `analysis-brief.json` and are told to start from it; their complete `analysis-summary.json` is unchanged. Pinned native Claude and Codex captures add a content-free, case-salted `message_fingerprint` to user messages of four or more words, so the `restated_instructions` weak-outcome signal becomes an `observed_pattern` count when fingerprints exist and stays `unknown` otherwise; see the collision and privacy analysis in `docs/telemetry.md`. Adds the `docs/hypothesis-probes.md` design explanation.
- 2f607cd: Add an opt-in private memory store (part of #629). `ahl memory init|status|verify|reindex|gc` manages a local directory whose authoritative objects are immutable, hash-addressed and re-verified on every read, with a derived SQLite index (versioned forward-only schema, enforced enums and foreign keys, per-project row ceilings) that `reindex` rebuilds from manifests. The store refuses relative, symlinked, checkout-internal and overlapping locations, opens a newer schema read-only, allows one writer at a time, and `gc` plans before it removes anything and never removes referenced objects. Nothing populates or reads the store yet, and the existing `HistoryStore` is untouched. See `docs/memory-store.md`.

### Patch Changes

- ccc3b2d: Mark a truncated `events.v2.jsonl` in-band. When the 64 MiB or 300 second store bound is reached, the file now ends with a content-free `capture_coverage` row per written case (`capture_complete=false`, `missing_reason=event_store_truncated`), reserved inside the byte bound. Skill activation receipts and other consumers of the file report `unknown` rather than `not_observed` for omitted events.

## 0.178.0

### Minor Changes

- 1b79325: Add `diagnostics.audit_decisions.check`, which verifies a hash-chained log of audit budget changes and adaptive sampling decisions against a sampling receipt and marks design-based estimates unsupported when a decision is logged at or after the first label (part of #75).

### Patch Changes

- e1e71ed: Fix `ahl improve` ending as `invalid_input` with a bare `'digest'` after evaluation construction. The controller now freezes grader-bundle digests whenever bundles are declared and computes control-fixture digests from the frozen author output; an authored digest is rejected and never overrides it. Manifest and contract violations are typed reasons naming stage, file and field with the exact next step, an unexpected `KeyError`/`TypeError` is reported as `internal_contract_error`, the manifest shape is checked right after the author writes it, and one bounded repair pass feeds the typed reason back to the author and is recorded in the receipt.

## 0.177.0

### Minor Changes

- 05b7651: Add an offline `sources.ci_join.join_ci_evidence` that relates one exact commit's imported JUnit/pytest results to the GitHub Actions jobs captured for the same head. It reports failed jobs with their failing step numbers and failed cases, links a case to a job and step only through a caller-declared report origin, and keeps reruns correlated, causal status unknown and task outcomes unverified (part of #53).
- d7744fe: Improvement receipts record seeded-run provenance (digest-only `agent_supplied_hypothesis`, `independent_corroboration: false`), a deterministic `evidence_strength` label with the controls not run, `grader_changed_after_trials` detection that voids adoption support, and a read-only `pre_edit_check`. `python -m agent_harness_lab.report_lint` fails a report number without a receipt source, and the self-improvement skill gains compact reporting and continuation rules. Closes #696.

### Patch Changes

- cf1fd26: Report a typed `capture_version_differs_from_pin` reason (observed and pinned versions, counts only) when an explicit native Claude or Codex selection meets a capture recorded by another runtime version, record `pin_compatibility` (`exact`, `declared_range`, `unverified`) per source, report selected, parsed and skipped capture counts with reasons, and accept `--session` for `ahl improve --history`. Closes #697.

## 0.176.0

### Minor Changes

- 189a2e9: Import a user-saved Cognee v1.6.5 `recall` result list (`format: "recall_results"`) as dataset-scoped, hash-only claims that keep source, session, evidence type, score semantics and graph-node origin links apart, refuse results naming another dataset, and never run recall or treat scores or generated answers as facts or outcomes. Part of #52.

## 0.175.0

### Minor Changes

- 2937d4d: Import offline MemPalace knowledge-graph query results (`local_file/mempalace-kg/v1`) as private, fingerprinted contextual assertions that keep ended and current facts distinct and never treat them as task outcomes. Part of #50.

## 0.174.0

### Minor Changes

- 7f3243d: Add the offline `mem0-platform-export` source for one selected Mem0 Platform v3 get-all page sequence plus per-memory history. It is a separate source version with its own profile and identity namespace. Pagination is bounded and flagged when truncated or inconsistent, `app_id` and `session_id` scopes, user-or-assistant OR listings and history scope fields are honoured, replaced and deleted memories stay in evidence but leave the currently-asserted count, and no memory becomes a task outcome. No hosted API, token or network is used.

## 0.173.0

### Minor Changes

- 346a585: `sources.claude_mem_correlation.correlate_native_sessions` offline counts one session once across an imported Claude-Mem export and native Claude or Codex journals. An exact content-session identifier under the runtime named by `platform_source` yields a candidate receipt; duplicates, cross-runtime matches, unstated platforms and stale exports stay separate, and nothing is matched by time or content. Worker/MCP reads, SQLite snapshots and `tool_uses` stay open. Part of #48.

## 0.172.0

### Minor Changes

- 97f065e: Verify the installed artifact, not only the source tree (part of #685). Tests now build the release archive with `scripts/build_release.py`, install it with the bundled installer into a temporary prefix and run the reported zero-config, `--history`, size-capped brief, no-change disposition and state-home scenarios through the installed launcher with stub runtimes; `task release:verify` runs the same scenarios against the downloaded published archive. `ahl doctor` reports, offline, where the launcher and global skill links resolve and warns with the exact fix (`ahl update`) when their releases differ or the launcher is older than the minimum `ahl` version a skill declares; `ahl update --check` compares with the latest published release without downloading or changing anything. `task test:pins` (`scripts/check_pins.py`) requires each `fixed-in:` regression pin to fail on the unfixed parent commit, and `task test:runtime-contracts` adds opt-in, zero-model-call probes of the real `claude` and `codex` CLIs that are reported as skipped by default.

## 0.171.1

### Patch Changes

- a72d032: Document the evidence reuse contract matrix with synthetic reuse and invalidation fixtures

## 0.171.0

### Minor Changes

- c93e0d1: Add `ahl compare --experiment FILE --output NEW_DIRECTORY`, a static offline HTML viewer for the private side-by-side experiment review model. It leads with the supplied backend analysis and counts, shows missing and unknown observations as such, escapes all input, carries no script or remote asset, and writes a new private directory without any public mode.

## 0.170.0

### Minor Changes

- 8e76c0d: Add a shared forge rate-limit limiter: parse limiter headers and classify primary, secondary and permission 403s, stop at a reserve floor or per-run budget as blocked access with the reset time, share quota state across processes in the private state root, report a quota receipt, add read-only `ahl sources github quota`, and use it from `scripts/sync_project.py` (part of #665).
- 04c2a88: Add an explicit, versioned optimization strategy registry (`agent_harness_lab.optimization.strategies`) with no-op, single-revision and GEPA-inspired reflective built-ins that run through the existing bounded search, budget and selection contracts. Strategies receive development evidence only and cannot invoke certification. Callback results stay unverified; no model-backed proposer, measured cost accounting or strategy comparison is included. Part of #12.

### Patch Changes

- b3b35f8: Publish every version commit from the release workflow even when other changesets are pending on main: an idempotent step after Changesets releases each version without a GitHub release, oldest first, from its own version commit, only with a matching CHANGELOG entry and a clean tree. Closes #677.
- 19febe7: Reset the release workflow checkout to the built commit before publishing unreleased version commits, because the Changesets step leaves its version edits in the tracked tree and the publisher refuses a dirty tree. Part of #677.

## 0.169.0

### Minor Changes

- fdf0366: Add a read-only `--history [--since DATE|first] [--source native]` evidence input to `ahl improve` and `ahl skills invoke` that reuses the existing session collection, reports captured and unknown evidence, and blocks unsupported or empty requests with typed reasons and exact next steps. Run directories now honor `AHL_STATE_HOME` (part of #663).

### Patch Changes

- cc5d038: Pin the reported zero-config runtime dead end (#663) and the non-actionable no-change analysis (#666) with synthetic regression tests, including strict expected failures for the undelivered `--history` input, user-level runtime persistence, restated-instruction fingerprints and artifact bounds. Closes #670.

## 0.168.0

### Minor Changes

- dc9122c: Add an optional prediction-to-outcome table to the private mechanism coverage JSON and Markdown report, so contradicted, untested and non-comparable predictions stay listed and a validated mechanism with a contradicted prediction stays open (part of #10).

## 0.167.0

### Minor Changes

- 228be46: Make historical analysis actionable: write a bounded, content-free `analysis-brief.json` (aggregated tool-error mechanism summaries, weak-outcome signals as observed patterns, missing evidence with commands) and a private `mechanism-summaries.json`; point cooperative preparation at the brief instead of `analysis.json`; and split `proposer_no_change` into `no_change_harness_supported` and `no_change_evidence_insufficient` with a ranked, command-bearing `next_steps` list. Part of #666.

## 0.166.0

### Minor Changes

- 18016c6: Record comparable `skill_availability` bundle provenance (entry and bundle hashes, route, present or absent) on every evaluator trial, whether a skill is delivered through `skills` or `harness_paths`, with activation left unknown. Part of #11.

### Patch Changes

- 69d4773: Resolve ambiguous runtimes without `ahl.json` by a declared policy (single installed runtime, else the invoking host, else one question). The preflight plan and invocation context record the selection and state what an explicit invocation authorizes. The skill may re-dispatch once after a zero-spend preflight block whose remediation is a user choice.

## 0.165.1

### Patch Changes

- fe32521: Add a target-state application receipt: after a journaled adoption, `adopt_with_receipt` re-reads every installed path and mode, records created/updated/removed operations with the deployment id and rollback eligibility, and states that activation and behavioral effect are not established.

## 0.165.0

### Minor Changes

- ff19c28: Add `ahl sources lineage coverage`, a bounded private evidence-coverage report listing source kinds, missing data, attempted joins, contradicted and unverified reports, conflicts and stale cases, with independence left unproven.

## 0.164.0

### Minor Changes

- 6550ad2: Add triage evaluation profile v5 with descriptive Brier, reliability and risk/coverage diagnostics

## 0.163.0

### Minor Changes

- 21fdb68: GitLab selection schema 9 emits a candidate evidence graph of server-reported merge request commits, and `sources.commit_join.join_merge_request_commit` relates one exact local Git commit to that listing offline. A match is server-reported membership under a declared project fingerprint; it is not ancestry, merge result or outcome. Gitea reconciliation stays open. Part of #46.

## 0.162.0

### Minor Changes

- 35e374b: Add `ahl annotation-plan`, a frozen per-class precision/recall interval plan that reports additional annotation needs and keeps sparse or unreported classes inconclusive.

## 0.161.0

### Minor Changes

- d415f64: `ahl benchmark` now discloses projects shared by train and heldout rows and normalized texts that appear in several splits, with `--reject-leakage` to fail on either. Per-split metrics add `positives` and `positive_misses` so high accuracy cannot hide missed rare positives. Exact-copy detection does not find paraphrases or establish independence. Part of #14.

## 0.160.0

### Minor Changes

- 2ac4a62: Analyze an explicitly selected saved controller comparison in `ahl analyze` and the `ahl improve` evidence stage through the existing authenticated history checks. The route supports unbound fixed history only, rejects output and state paths that overlap the store before creating anything, and preserves conditional results, privacy and incomplete or quarantined dispositions without dispatching trials.

## 0.159.0

### Minor Changes

- 9608885: Add `sources.knowledge_origins`, an offline reader that groups knowledge pages citing a common source into one correlated origin, leaves uncited pages with an unknown origin, and keeps `Attested Computation` `executor`/`attester` fields inert. Part of #47.

## 0.158.0

### Minor Changes

- db90db0: Add immutable `PredictionRecord` registration with an append-only freeze ledger and a pure reconciliation table, so a candidate's expected effect, regression risks and falsifier are fixed before outcomes are read and wrong, untested, late or non-comparable predictions stay visible (part of #10).

## 0.157.1

### Patch Changes

- b0ce8d6: Add a synthetic change matrix that pins the terminal state, journal receipt and rollback of each surface operation the journal can apply (skill create, update and remove, instruction rewrite and removal, Claude hook create and update) and of each case that must leave the target untouched. Part of #77.

## 0.157.0

### Minor Changes

- cc9ddfa: Add an opt-in strict triage evaluation profile that refuses overlapping declared role roots and out-of-scope model revisions.

## 0.156.0

### Minor Changes

- 386ea85: Require a recorded reviewer decision for lexically near-duplicate diagnostic corpus incidents that cross partitions, so a reworded copy of a training incident cannot enter a held-out split unnoticed. Corpus export manifests now carry `near_duplicate_decisions`, so older exports no longer validate.

## 0.155.0

### Minor Changes

- be70ce1: Add offline precision, recall and false-link scoring (`sources.link_study`) for cross-source join outcomes against an adjudicated synthetic fixture, with ambiguous controls counted as false links when promoted, and pin the commit join at zero false links on seven synthetic controls. Part of #58.

## 0.154.1

### Patch Changes

- 85c1b47: Pin missing-Git and oversized-diff controls for offline Git evidence and update the source contract to say which reconciliation work remains open.

## 0.154.0

### Minor Changes

- 07e6d33: Correlate ai-memory session pages, handoffs and native Claude or Codex journals offline so one session is counted once and ambiguous claims stay separate.

### Patch Changes

- d976aa8: Pin the GitHub task-linkage acceptance case: one synthetic PR, review decision, thread, commit and issue join in the selected repository while a same-numbered foreign issue stays unlinked.
- 2ed3695: Document a per-runtime capability matrix for the pinned Codex and Claude native capture profiles, checked against the adapters' declared constants.

## 0.153.1

### Patch Changes

- 5494772: Explain how to review changed evaluation manifests and mismatched trial partitions.
- 5494772: Reject fixed-comparison results if configuration or inference settings change during execution.

## 0.153.0

### Minor Changes

- 327aac2: Anchor the audit sampling seed commitment time in a hash-chain log proof verified offline (#417). A `seed_commitment` may carry an `anchor` whose first entry covers exactly the commitment hash and whose chain ends in a caller-supplied trusted head observed strictly before the window end. Only a verified anchor drops `commitment_time_unauthenticated`; unanchored or unverifiable receipts keep it, and anchors over another hash, broken chains, untrusted heads and late times are refused.
- 2443900: Expose offline planned-campaign creation and inspection through the CLI.
- 618ec99: Add an offline immutable specification for future local campaign orchestration.
- 05d0d75: Check supplied resource contracts against experiment plan declarations without claiming authority.
- 55355d7: Collect private live completed-trial usage against one frozen comparison schedule.
- d64c829: Optionally seal completed-trial provider-reported category coverage in a versioned private history.
- 27e3cf4: Expose a private live usage summary after comparison trial custody accepts completion.
- 5a58d07: Preserve reported and observed outcome claims separately across reviewed source links, and surface contradictions without promoting unverified reports to outcomes.
- 420fab6: Explain analysis and improvement exit paths, and suggest the offline audit first when no captured data exists.
- b0c3969: Add an opt-in resource contract that requires fresh-execution and cache-scope attestations.
- 5f2a7f7: Add an opt-in frozen provider token category and scope to resource comparisons.
- f23cb25: Add an opt-in frozen timing boundary to conditional resource comparisons.
- 1dc1f07: Add opt-in private Gitea inline review comment metadata capture.
- 262b725: Add opt-in Gitea pull request commit membership capture.
- b592820: Add opt-in private Gitea pull request changed-file metadata capture.
- 21139f4: Add an opt-in Gitea identity profile that distinguishes recreated repositories and objects.
- 5e0c928: Add opt-in bounded GitLab issue discussion metadata capture.
- cf30974: Add opt-in bounded GitLab merge request closing-issue reference capture.
- 183efc0: Add opt-in bounded GitLab merge request commit membership capture.
- 50d4e99: Add opt-in private GitLab merge request diff file metadata capture.
- 10c264b: Add opt-in bounded GitLab merge request discussion metadata capture.
- cfcb916: Add opt-in GitLab merge request related issue reference capture.
- bf1645a: Add opt-in private capture of GitLab merge request reviewer state claims.
- 3c9228e: Add a private conditional resource bound using frozen related-root grouping.
- e070b00: Add opt-in offline Hindsight knowledge-page metadata capture.
- 1bef870: Add an opt-in offline Hindsight synthesized model metadata profile.
- 0a9aa12: Add opt-in offline Hindsight model reference claims.
- b5dd5a9: Add bounded offline ingestion of explicitly selected Hindsight transfer ZIPs.
- bfeacf0: Expose a private live view of provider usage bound to the admitted comparison trial.
- 46f3a92: Report ai-memory session-observation analysis as incomplete source insufficiency in the analysis receipt, caveats and next action instead of a clean observation, and pin unsupported server version rejection (#172).
- 7585aac: Add an opt-in offline MemPalace drawer result metadata profile.
- a2ed0f5: Add an opt-in offline MemPalace drawer-list page metadata profile.
- bbecf28: Add an opt-in offline MemPalace search-result metadata profile.
- 02ad5e9: Add an opt-in profile for one selected OpenCode backup message metadata claim.
- db44247: Add an opt-in bounded OpenCode backup message-row count profile.
- 017fb2e: Add an opt-in bounded OpenCode backup part-row count profile.
- deab6d2: Add an opt-in bounded profile for OpenCode export message metadata claims.
- 886aa9b: Expose optional OpenCode parent and archive claims in a separate metadata profile.
- cb43e55: Add a scoped metadata-only reader for one pinned OpenCode session export shape.
- ad704a0: Add bounded metadata inspection of an explicitly selected OpenCode SQLite backup.
- 4a77177: Allow experiment plans to pin a resource contract digest before trial collection.
- 5269c1e: Give each blocked `ahl improve` preflight outcome (ambiguous runtime, missing runtime, exhausted trial budget, stale or unsuitable bank, non-cooperative profile, runtime mismatch) its own actionable `remediation` instead of one generic sentence (#142). Reasons and exit codes are unchanged; no authorization or setting is altered.
- e3f47cc: Prepare a private unsealed resource evidence candidate from a live pinned comparison.
- 2bb3de9: Optionally bind a private pretrial resource quality policy to a new experiment plan.
- e02e7da: Bind private caller cache-state attestations to the request scope of sealed resource history.
- 6b21981: Allow project owners to freeze AHL changes with a root marker while retaining read-only analysis and audit.
- bcbf71c: Retain provider-reported cached input token counts in Responses controller usage.
- aad5d55: Optionally seal a private plan-bound resource observation in a versioned controller history.
- 22631b2: Add private skill activation signal receipts that preserve missing capture as unknown and keep trial availability comparisons intent-to-treat.
- 9fccfb7: Expose the offline static harness convention audit through `ahl audit`, with a private report and explicit unchecked coverage.
  
  Keep private audit reports out of public benchmark exports even when publication metadata is relabeled.
- 9f49c82: Summarize private live trial provider usage without claiming final totals.
- 013c2b0: Add an opt-in, coverage-aware summary of provider-reported controller usage.

### Patch Changes

- 5269c1e: Preserve explicit abbreviated CLI options when resolving project configuration.
- 5269c1e: Report invalid configured task banks as actionable preflight blocks.
- abc84a8: Recognize additional common lint and format configuration names in the private metadata-only audit.
- e2f850e: Keep instruction validation and removal dispositions scoped to the final improvement attempt.
- a2ec9d9: Add an opt-in private recheck for ambiguous Codex instruction budget boundaries.
- 10408fd: Preserve certain audit draws at floating-point boundaries and report finite-resolution limits.
- a1dd8a2: Recognize narrow declared Codex patch-hook candidates without claiming loading or enforcement.
- 4f10e2d: Limit the procedure fence cue to explicitly shell-labelled blocks.
- b90bcec: Add private bounded lexical references to instruction constraints without claiming enforcement.
- e9cce8a: Show private, digest-checked lexical constraint references in the audit CLI without claiming hook enforcement.
- d9531d1: Keep ambiguous or ineligible corpus observations out of audit point estimates.
- 6f397b8: Link sampled audit units to private local corpus review lifecycle observations.
- bc0d242: Record local audit review nonresponse without imputing labels.
- 239d2c6: Add an opt-in fixed-size audit design with an explicit hard review budget.
- 87ed6b8: Optionally replay grid audit draws against a caller-supplied frame.
- 688d010: Add an opt-in grid-based audit sampling design with explicit effective probabilities.
- 9c2871d: Identify narrow lexical pre-tool hook candidates without claiming path enforcement or execution.
- 16a8300: List declared hook event names in the private static audit while leaving execution unknown.
- 2e61592: Recheck selected instruction-budget conventions before an explicit improvement run.
- 43af92d: Expose private unweighted sampled missed-class review composition on request.
- a5f1a33: Add an opt-in private root npm test declaration observation to static audit.
- 57376d0: Expose private exact lexical permission-deny candidates without claiming effective enforcement.
- 0f94f0c: Show private lexical permission candidates in the audit CLI while leaving enforcement unknown.
- 6d3bd89: Recheck a declared instruction procedure-shape hypothesis before an explicit improvement run.
- 20e6b29: Include private protected-path metadata candidates in the audit CLI output without claiming enforcement.
- 3921940: Inventory common protected-path candidates privately without reading file contents.
- 2c733d1: Expose realized sampling budget overruns without censoring audit draws.
- 7d9c70c: Recheck selected skill-description collisions before an explicit improvement run.
- bef062b: Recheck an explicitly declared soft instruction-line budget before an improvement run.
- 8e39cbf: Add an opt-in stratified hard-budget audit design.
- e2e0412: Recognize a bounded configuration constraint cue in private hook candidate reports.
- 8e22f26: Keep instruction totals unknown when whitespace budget cuts leave a chain truncated.
- e43df78: Refuse audit strata with zero inclusion probability after rounding.
- ecae663: Detect backticked variable renames with a versioned similarity algorithm while rechecking existing v1 evidence under v1.
- 566c4c1: Reject task graders that pass the unchanged frozen fixture during bank-control audits.
- 8f41a38: Reject out-of-range binary triage values without overflowing validation.
- 8a6d5a9: Add an opt-in binary triage report measuring coverage across all declared roots.
- 2251445: Bound drift input runs and reject over-limit streams without a partial receipt.
- b663813: Include campaign commands in recursive CLI help checks and describe their planned-only actions.
- 9dc92cb: Respect request-reply order when evaluating declared clarification episodes.
- 22fe0d3: Keep cleanup guard exceptions stable when unrelated lines move.
- a2d01ba: Strengthen CLI help regression checks for recommendation and structural repair boundaries.
- 5403d99: Exclude conflicting run identities and affected roots from drift summaries.
- 5269c1e: Use the documented trial limit for unconfigured one-call workflows.
- 67480fb: Keep construction refinement and feedback-tampering regression checks independent of host scheduling delays while retaining separate real-time deadline coverage.
- c316cca: Require live controller role issuance for trajectory grading and protect its action observations.
- c92e504: Keep returned controller usage snapshots independent of live accounting.
- 58d834a: Block exact summary-to-evidence aliases across diagnostic corpus partitions.
- 352f161: Check repeated-workflow prompt similarity by default and report incomplete bank inspection without hiding observed candidates.
- 7a2ba64: Organize documentation by reader purpose and separate workflow and lineage reference material.
- 0c38432: Offer a private descriptive task-mix distance with explicit insufficiency conditions.
- 008ba44: Keep explicit unknown identity placeholders out of precise drift strata and outcome counts.
- cad7db9: Keep hook event coverage unknown when embedded skill or agent hooks are uninspected.
- 5269c1e: Include configuration resolution and preflight in the improvement timeout, including repairs and the first watch attempt.
- 6aa2950: Escape imported labels in benchmark Markdown reports.
- 44d8f80: Explain how to review changed evaluation manifests and mismatched trial partitions.
- 3c00300: Report exact sequence coverage using only the compared positions.
- f05294e: List filename-only feedback sensor candidates in private static audits.
- f0a9ea2: Document and test fixed-interval coverage under independent and shared synthetic root draws.
- 2eaaf70: Reject fixed-comparison recommendations when the in-scope harness gains files during execution.
- 29f8741: Connect fixed-size audit samples to local corpus review assignments.
- f3ba50a: Report conservative fixed-analysis bounds for missing or ungraded paired outcomes while keeping decisions incomplete.
- 952dfd2: Surface cleanup failures in manually driven test fixtures and guard against bare unittest cleanup calls.
- 3b651db: Reject changed evaluation manifests and mismatched trial partitions before refinement feedback.
- ea51f6f: Reject Gitea issue and pull request captures with inconsistent repository IDs.
- f7b9a59: Preserve selected Gitea v2 coverage when parent issue or pull request reads fail.
- 6fc8d93: Keep missing Gitea v2 review listings unavailable rather than inferring endpoint support.
- 58f199a: Recheck selected bank-backed root similarity evidence for controller history and evaluator analysis.
- 5269c1e: Summarize improvement outcomes and explicitly unknown budget measurements.
- 3f6b13e: Keep missing request assertions unknown when controller response output may be incomplete.
- 4412f38: Report conditional instruction ordering in the private static audit.
- f48f2b1: Show whether fixed-plan precision checked root similarity, including an explicit warning for legacy unpinned plans.
- babb188: Exclude lineage links whose supporting cache revisions are stale or ambiguous.
- 7e22ab1: Retain bounded, private live response facts for future interaction evaluation.
- 5269c1e: Report measured improvement time budget while leaving unobserved spending unknown.
- 73ea582: Keep mechanism coverage open when records with the same key disagree on evidence or other record details.
- 5269c1e: Verify configured Codex and Claude first-run controller routes.
- 27e213c: Require native-shaped evidence before reporting cached pull-commit roles.
- 65db681: Limit cooperative native trial environments and record their names and digest; allow explicit full inheritance.
- 5269c1e: Verify ambiguous runtime selection stays noninteractive and blocked.
- 72e6b86: Preserve a verified critical trajectory observation when execution ends before artifact grading.
- da5d82f: Record a bounded kernel-observed worker executable digest when supported, without granting certification authority.
- 9fccfb7: Add a reproducible offline audit walkthrough using a deliberately flawed synthetic fixture.
- eb95f6b: Bound OpenCode backup worker output while it is read.
- 566c4c1: Track frozen oracle reference reuse across bundle changes and fail closed on incomplete coverage.
- 88c2420: Record unvalidated plugin manifest hook-key presence in private version 2 inventory metadata.
- 9235e92: Prepare an explicit private plan and bank similarity evidence without modifying existing inputs.
- eb4bc47: Report conservative incomplete outcome bounds for frozen preservation cohorts without granting promotion authority.
- a846afc: Show bounded action metadata in private controller history reports.
- b2ea08d: Use the selected output directory for analysis and ledger staging when the output path remains stable.
- 5bfcdea: Group private report task observations by recorded status.
- fce8baa: Show paired task observations in private controller history reports.
- 5269c1e: Document supported one-call profiles and platforms.
- 9fb3aee: Prepare the project lock token before creating its lock file so token failures leave no stale lock.
- c7a2424: Exercise journal recovery after abrupt process death at promotion write boundaries and document observed recovery limits.
- 4755560: Test that synthetic proposer authorization, policy, human-approval, foreign-reference and evidence-instruction claims cannot grant promotion or change review-plan authority.
- c77b6f9: Show private protected-path review guidance alongside narrow declared write-tool hook candidates.
- 96fb56f: Reject unknown fields and wrapped reports in public benchmark exports, retaining the documented flat runtime-pair format and caller-declared provenance checks.
- 77767ad: Convert surface, telemetry, trajectory, workflow, hook and source tests to pytest fixtures and parametrized cases. Share synthetic fixture helpers across consumers, preserve cleanup errors, and retain unittest compatibility for standard-library-only runners.
- 65bea7d: Explain read-only filesystem errors without changing application or sandbox permissions.
- e91f9ac: Reject regression-bank revisions that do not bind their own admitted task to the bank and admission catalog.
- 4a23e48: Allow repeated workflows to freeze and recheck private prompt-similarity evidence in stored analyses.
- da5d82f: Bind reviewed-bank reservation evidence to live controlled comparisons without granting promotion authority.
- 6c5f688: Flag local prompt-similarity candidates and apply frozen candidate groups to fixed-plan uncertainty bounds.
- 026a494: Report a conditional anytime envelope across possible completions of a partial sequential prefix.
- 9809285: Offer non-authorizing finite-bank completion ranges for partial sequential prefixes.
- 241fefa: Expose unverified sequential completion ranges for supplied records and preserve the full range for an empty prefix.
- 5269c1e: Share validated configuration resolution across onboarding and one-call routes.
- be33000: Treat task prompts with no lexical shingles as incomplete similarity evidence.
- ded92c2: Reject orphan skill assets hidden by unrelated filename substrings.
- 28841db: Inventory bounded private skill frontmatter hook key fingerprints with unvalidated declarations left unknown.
- 7623127: Record whether each evaluator trial requests an explicit skill preload prompt without inferring activation.
- 98fe8e0: Check used single-line reference-style links in staged skill bundles.
- 1ebb580: Keep the controller's public usage view independent of live accounting.
- c42888c: Reject stale improvement recommendations when the in-scope harness gains files during evaluation.
- 8f02ea0: Reject proposal results when the in-scope harness or project configuration changes during preparation.
- a8dfb77: Connect stratified audit samples to local corpus review assignments.
- 31412ec: Reject stale no-change results when the in-scope harness or governing instruction context changes during evaluation.
- 913de81: Keep trajectory receipt coverage incomplete when predicate fields are unavailable.
- a7370bd: Offer version 2 private trajectory receipts with bounded predicate kind and selected stage labels.
- c488975: Preserve bounded child assertion claims in private trajectory summaries.
- 159cbba: Add a private observe-only triage audit monitoring join.
- a8a42a8: Reject invalid triage values safely and report unrepresentable floating-point costs as unknown.
- c88e025: Offer versioned triage decision coverage that includes unlabeled roots.
- f9e3dd3: Keep declared hook event coverage unknown when an unsupported event has no handlers.
- 816cb18: Keep hook event coverage unknown when enabled plugin content has not been inspected.
- 5297c90: Keep unverified critical-regression claims incomplete and handle graded, executable-grader-labeled regressions consistently across record order in fixed paired analysis.
- 3d2ae6c: Preserve version 1 harness inventory output while binding newer audit evidence in version 2.

## 0.152.0

### Minor Changes

- dc160df: Extend the CLI and skill receipt parity contract to applied outcomes: the per-application deployment ID and rollback command may differ, and tests cover applied parity, dirty-change preservation through rollback and a blocked skill run that leaves the target unchanged.

## 0.151.0

### Minor Changes

- 6b3b537: Add an opt-in frozen resource contract and paired capped cost and latency decision that never accepts a saving while quality is unverified, keeps timeouts and unknown measurements visible, and stays recommendation-only.

## 0.150.0

### Minor Changes

- 0cdd7fc: Add skill metadata, disclosure and routing-collision checks to the static audit

## 0.149.4

### Patch Changes

- 216d00a: Move the memory capture and provenance, native compatibility, OKF, permission composition, plugin and workflow inventory, recheck, store, temporal, test results, transport and starter bank tests to pytest style. Each former `subTest` case is now its own parametrized test, `setUp` and temporary directories become fixtures, and no assertion site is dropped. `SourceStoreTests` keeps its `setUp()` and `addCleanup` interface for the lineage and chunked read fixtures, `Response` in the transport module is unchanged, the recheck tests run through `tests/support/github_case.py`, and the permission composition cases release their hand-driven `unittest.TestCase` hosts with `run_cleanups` and `run_class_cleanups`.

## 0.149.3

### Patch Changes

- 4fd4d7f: Move the Claude and Codex native source, Claude instruction, rule and Claude-Mem, Cognee, command, commit-join and config inventory tests to pytest fixtures, plain asserts and parametrized cases, keeping every assertion. `NativeSourceTests` keeps the interface the other source tests build on, and the Claude root and commit-join fixtures release their hand-driven TestCase helpers with `run_cleanups`, so a failed nested cleanup is no longer dropped. The fixture cleanup probe covers both new fixtures.

## 0.149.2

### Patch Changes

- 1ac7060: Move the source context, contract, controller, dispatch, Git, Gitea, GitHub (core, commits, details, threads, live), execution and frontmatter tests to pytest style. Each former `subTest` case is now its own parametrized test, `setUp` and temporary directories become fixtures, and the helpers that other test modules import keep their interfaces: `GitHubFixture` stays a plain mixin for the unittest-style GitHub modules, with `GitHubCase` as its pytest host, `SourceDispatchTests` keeps its `setUp()` and `doCleanups()` for the normalized export tests, and `metadata_for` and `Response` are unchanged. The Taskfile selectors follow the renamed `TestControllerSource` and `TestGitHubLive` classes.

## 0.149.1

### Patch Changes

- bb70abf: Move the GitHub window, GitLab, graph, content grouping, harness binding, Hindsight, hooks inventory, instruction, lineage, MCP and Mem0 source tests to pytest style. Each former `subTest` case is now its own parametrized test, `setUp` and temporary directories become fixtures, and no assertion site is dropped. `GitHubFixture` users in the window and graph modules run through the new `tests/support/github_case.py` host, `MCPReaderTests` keeps its `setUp()` and `doCleanups()` interface for the memory capture tests, `graph_for`, `SyntheticHarnessRepository` and `git_available` are unchanged, and the lineage and grouping fixtures that drive a `unittest.TestCase` by hand release it with `run_cleanups`.

## 0.149.0

### Minor Changes

- 98afa39: Add an opt-in interaction contract for grading the evaluated task agent's clarification, deliberate stop and no-change behavior (#123). `evaluation.interaction_contract` validates a versioned contract with a stored digest and grades observed evidence into separate three-valued `interaction_requirement_satisfied`, `whole_task_completed` and `state_preserved` results, so asking at a declared boundary no longer implies a finished task. Crashes, timeouts, missing transcripts or receipts and unsupported continuation stay unknown or failed, never a stop. Existing artifact-only tasks and graders are unchanged; the evaluator is not yet wired to the contract.

## 0.148.0

### Minor Changes

- 9a76891: Write a `hook-review.json` packet beside hook canary results: the semantic hook-entry and script delta, capability receipt, canary disposition and whole-run wall time, with task effect, the instruction-only comparison and post-apply verification stated as not performed (#80).

## 0.147.0

### Minor Changes

- c9db95c: Let audit sampling plans commit the seed by hash before the window closes. Receipts record the commitment and revealed seed, refuse a mismatched seed or a late commitment, and drop `seed_selection_unverified` only when the check passes.

## 0.146.1

### Patch Changes

- e657c9c: Move the plugin recommendation, precision solver, preservation, private and promotion journal, project sync, published release, refinement input and regression admission, control and proposal tests to pytest fixtures, plain asserts and parametrized cases, keeping every assertion. `PreservationCohortTests`, `PreservationHistoryTests`, `PreservationReceiptTests`, `RegressionAdmissionTests`, `RegressionControlTests` and `make_draft` keep the interface other test modules build on. `test_runners.py::test_unittest_bound_file_runs_fully_without_pytest` already runs the standard-library discovery of the unittest-bound files with pytest blocked, so a helper module they import that takes pytest directly fails the suite.

## 0.146.0

### Minor Changes

- e96a062: Let an `instruction_plan` justify each changed instruction or rule file with an `operations` list (#79). Each entry cites a mechanism id and evidence labels, states the expected change, the required behaviours it preserves and a falsifier, and declares one of `add`, `update`, `remove` or `consolidate`. Once a plan lists any entry, `instruction_validation.validate` blocks an unjustified change, an entry for an unchanged path, and a declared decision that differs from the computed one, and the report gains a `decisions` list that keeps text only as hashes. A plan without `operations` is unchanged. A justification is a declaration and grants no adoption authority.

## 0.145.1

### Patch Changes

- 0ad3374: Replace the normal (Wald) intervals in `diagnostics.audit_sampling` with intervals that keep nominal coverage when only a few incidents are sampled (#386). Each stratum now gets the exact binomial-index analogue of the Clopper-Pearson interval under the Poisson design. A stratum with no sampled case adds its zero-event upper bound instead of a certain zero, and the limits combine across strata by MOVER. Triage recall applies MOVER to the log ratio of missed to alerted incidents. Counts and rates are marked `interval: exact_binomial_mover` and recall `interval: exact_binomial_mover_log_ratio`. The zero-event bounds for estimates with no sampled case are unchanged. Receipts now list the `multi_stratum_intervals_approximate` limitation in place of `normal_approximation_intervals`. Exact-enumeration tests with 1 to 5 sampled incidents keep two-sided coverage within tolerance of 95%, where the Wald interval failed 11 of the 16 cases.

## 0.145.0

### Minor Changes

- e7965f9: Validate staged project skill bundles as a whole before evaluation and adoption, so a missing entry point, malformed metadata, dangling references and orphan assets block a skill create, update or removal (#78).

## 0.144.1

### Patch Changes

- 824df68: Move the sandbox kernel, resource, storage and working-state, scope receipt encoding, search history, sequential and sequential kernel, skill invocation, agent inventory and Claude source tests to pytest style. Each former `subTest` case is now its own parametrized test, `setUp` and temporary directories become fixtures, and the helpers that other test modules import keep their interfaces: `KernelFixture` and the unbound kernel test methods stay callable from the unittest-bound bank qualification tests and the permission composition tests, and `ClaudeSourceTests` keeps its `setUp()` and `doCleanups()`.

## 0.144.0

### Minor Changes

- 0cf5ba9: The static harness audit now follows the Codex project-doc budget over the `AGENTS.md` directory chain for `task_cwd`, as the pinned `openai/codex@d786ff91` source loads it: the file that crosses the default 32 KiB `project_doc_max_bytes` budget is `nonconformant` (`instruction_chain_truncated_at_default_project_doc_bytes`) and each later non-blank file is `nonconformant` (`instruction_chain_skipped_at_default_project_doc_bytes`). Findings gain `measures` with the budget, loaded and dropped byte counts, so the finding names the crossing file and what Codex drops. A chain that fits adds nothing, and the chain is not judged when the checkout root has no `.git`, the project is declared untrusted, `task_cwd` is unknown, or a candidate is refused or unparsed. A configured budget is never read. The Codex instruction parser records `codex_leading_blank_bytes` to follow Rust's blank-file rule.

## 0.143.1

### Patch Changes

- b1e245d: Move the regression replay and review, release install, repeated workflow, review authority, run-queue gate, runtime boundary and sandbox cgroup, construction, deadline, grader, image and inference tests to pytest fixtures, plain asserts and parametrized cases, keeping every assertion. `RegressionReplayTests`, `ReviewFixture`, `PublicFixture`, `ControlledWorkflowTests`, `SandboxedGraderTests`, `ControllerInferenceTests` and `ResponsesEvaluationTests` keep the interface other test modules build on, and now release their nested helpers with `run_cleanups`, so a failed nested cleanup is no longer dropped. `test_sandbox_inference` takes pytest from `tests/support/optional_pytest.py` because the unittest-run derivation falsifier imports it, and the fixture cleanup probe covers the new fixtures, including the repeated-workflow kernel scopes.

## 0.143.0

### Minor Changes

- 1cc4ac7: Add `agent_harness_lab.diagnostics.drift`, a library API for frozen `drift-plan-v1` monitoring plans, count-only `drift-reference-v1` references and `drift-receipt-v1` receipts for one non-overlapping fixed window. The receipt keeps capture, task-mix and verified-performance drift in separate channels. The capture channel alerts on schema mismatches, conflicting duplicates, cursor gaps or collisions, untimed runs and coverage below the frozen rule. Runs with partial or unknown capture, missing fields, or unknown task root or harness identity never enter the task-mix or performance counts. Retries of one task root count once, requested model aliases cannot become strata, and missing, unverified or mixed outcomes stay unknown. The task-mix and performance detectors are not implemented yet, so those channels report descriptive exposure as `insufficient_evidence`, and every receipt states `regression_label: not_established` with no rollback or promotion authority.

## 0.142.0

### Minor Changes

- 09fb934: Add `sources.knowledge_links`, an offline reader of the links between the Markdown pages of one selected knowledge bundle (OKF export, LLM wiki, Markdown knowledge graph or ADR directory). It turns `[[wikilinks]]`, embeds, inline links and images, reference definitions and autolinks into provenance-preserving edges with an explicit `resolved`, `missing`, `ambiguous`, `outside_bundle`, `remote`, `unknown` or `invalid` status, skips code, never opens files or fetches remote links, and refuses oversized bundles instead of truncating them. Its counts-only `knowledge-links-v1` summary is never publishable.

## 0.141.3

### Patch Changes

- b235f6e: Move the certification access, chunked read, Claude and Codex capture, CLI help, surface smoke, closed project input, cohort requalification, collection progress, commit message and configured execution tests to pytest style. Each former `subTest` case is now its own parametrized test, `setUp` and temporary directories become fixtures, and the capture builders that other test modules import keep their `setUp()` and `doCleanups()` interface.

## 0.141.2

### Patch Changes

- 57b9d2e: Move the offline evaluation, onboarding, one-call, optimization history, oracle and permission audit tests to pytest fixtures, plain asserts and parametrized cases, keeping every assertion. `OfflineFixture`, `OracleHistoryTests`, `OracleBankAuthorityTests`, `OraclePlanTests`, `OneCallTests` and the oracle behavior `fixture` keep the interface other test modules build on. Modules that the standard-library unittest runners import for helpers now take pytest from `tests/support/optional_pytest.py`, which stands in with pass-through decorators when pytest is not installed.

## 0.141.1

### Patch Changes

- 59732d1: Move the hook contract, installed layout, instruction context and improvement, contained-read integrity, interchange, isolated grading, skill linking, mechanism proposal, monitoring, native peak memory and normalized export tests to pytest fixtures, plain asserts and parametrized cases. Every assertion and every Taskfile selection stays in place. The `hooks` and `no_execution` helpers, `fingerprint` and `FixedNow` keep the interfaces that other test modules import.

## 0.141.0

### Minor Changes

- 57bbeeb: Add `diagnostics.audit_sampling`, an offline probability-sampled audit of alerted and non-alerted episodes (#75). A frozen frame records capture status and exclusions for one window and scope. A plan bound to its hash declares a mandatory random route plus optional alerted, severe, uncertain and out-of-distribution oversampling, and refuses zero or invalid rates and budget overruns. `draw` replays a seeded Poisson sample in which overlapping routes combine into one draw with a known inclusion probability, and seals a receipt before labels exist. `estimate` reports Horvitz-Thompson prevalence, missed-incident and triage-recall estimates with Poisson-design normal intervals. An estimate with no sampled case reports a zero-event upper bound instead of a zero-width interval. Pending or nonresponding reviews make the result inconclusive, with the outer 95% limits of the all-negative and all-incident fills instead of counting as negatives. Receipts record that the seed is chosen after the frame and is not verified. Alert-only counts and the unweighted review composition are kept separate and marked as non-population figures. Receipts and reports carry unit hashes only and are refused for public export.

## 0.140.0

### Minor Changes

- 84461b0: Add an opt-in `actions` detail to GitHub selection version 7 that reads workflow runs for each selected PR head and the jobs and steps of every attempt. Failed jobs and steps stay bound to the exact head and attempt, reruns stay correlated attempts rather than independent trials, unknown states reject the capture, and logs, artifacts and annotations are reported as not captured.

## 0.139.0

### Minor Changes

- e5e20d0: Add the model-free static harness audit library `agent_harness_lab.audit`. `audit.run(checkout, runtime)` reads the harness surface inventory at the pinned runtime version and reports one row per dimension (instructions, rules, hooks, workflows, agents, commands, plugins, config) as `conformant`, `nonconformant` or `unknown`, plus findings with fixed remediation labels ordered cheapest first. It reads only the facts the inventory parsers already recorded: nothing is executed, written, sent over the network or given to a model. Unread (`private_excluded`), unparsed, refused and unchecked surfaces stay `unknown` and never count as a pass, and a blocked or unsupported inventory leaves every dimension `unknown`. Plugin manifests and marketplaces are checked only when a selected plugin checkout's inventory is passed to `audit.audit()`. Each row is labelled a convention check, not performance evidence, and no aggregate score is emitted.

## 0.138.0

### Minor Changes

- d6db232: Add `evaluation.side_by_side.build`, a read-only private review model for one baseline/candidate experiment (`ahl-side-by-side-experiment-v1`). It pairs records by task, root, family and repeat, never by list position, and gives each pair an `improved`, `regressed`, `unchanged`, `unknown` or `not_comparable` verdict. Missing and ungraded arms are unknown, not failures. Duplicate, unplanned, invalid and hash- or runtime-mismatched pairs stay visible but are not comparable. Timelines align events only by a shared stable ID or an explicit mapping, and keep only allowlisted metadata, so message bodies, tool arguments and results and reasoning never reach the report. Unknown capture and usage stay unknown, a supplied analysis is copied verbatim and never recomputed, and the report is refused for public export. There is no CLI or HTML viewer yet.

## 0.137.1

### Patch Changes

- 18a97f3: Make the hook-validation tests for lingering processes independent of runner speed. The background child now holds a FIFO gate open and blocks on it until the test releases it, so the test checks at the post-run snapshot and after the trial whether any process the run left behind is still alive, instead of racing a one-second sleep. The containment behaviour is unchanged.

## 0.137.0

### Minor Changes

- 7dc810f: Add `LexicalIndex.contrast` and `ahl incident-search --hypothesis LABEL [--control-label LABEL]`, an `incident-contrast-v1` report that groups lexical matches into supporting, contradicting, control and unresolved (`unknown`/`ambiguous`) cases, each bounded separately by `--top-k` so close supporting matches cannot hide counterexamples. Results carry root hashes instead of raw root IDs, labels, evidence references and provenance, and withhold summaries from private records. The report counts distinct and shared roots and unmatched hypothesis-labeled incidents, and always states `diagnosis: hypothesis_only`, `causal_claim: false` and a non-estimable prevalence.

## 0.136.0

### Minor Changes

- 04959df: Add `evaluation.adapters.AdapterSpec`, an opt-in declarative capability contract for one presentation adapter (`ahl.adapter-spec.v1`), and `review_candidate_spec`, a non-executing check of an untrusted candidate against the controller-owned spec and project authorization. A spec that declares side effects or any filesystem, network, credential or nested-tool grant is rejected, and so are limits above the fixed ceilings and unknown or missing fields. A candidate that adds a tool, transform or grant, raises a limit, renames the adapter, or changes its contracts or runtime is rejected. New implementation bytes need a `previous_digest` equal to the authorized spec's `content_digest` (the implementation SHA-256, not the spec digest), and unchanged bytes must keep the authorized `previous_digest`. The review never runs adapter code or promotes, and it reports runtime integration as unsupported. Nothing calls these APIs by default.

## 0.135.1

### Patch Changes

- c7e0fc5: Move the test suite from `tools/tests` into a top-level `tests/` package with `tests/unit/<area>/`, `tests/integration/<area>/` and `tests/support/`, using absolute imports between test modules. pytest uses `--import-mode=append` so installed wheel and archive runs still load the installed package, and a guard test fails on any test module outside `tests/` (the evaluator's own checks stay beside its scripts). Collected tests and every Taskfile selection are unchanged; wheel and release archive contents are unchanged.

## 0.135.0

### Minor Changes

- 9563b0b: `sources.ref_movement.ref_movement` classifies how one ref, or HEAD, moved between two checkpoints of a `local_git/git/v2` journal. The statuses are `unchanged`, `fast_forward`, `non_fast_forward`, `appeared`, `disappeared`, `unobserved` and `unknown`. Ancestry comes only from captured native parent edges, and a history ceiling or shallow boundary keeps a rewrite `unknown`. A non-fast-forward move keeps its cause `unknown`: a force-push, reset, rebase or squash look the same. The function reads only the journal and runs no Git.

## 0.134.1

### Patch Changes

- 24cf262: Move the diagnostic corpus benchmark, docs, duplicate hook, effective agents, evaluation foundation, evidence, experiment, grader budget, control and correction, harness change plan, harness inventory and history report tests to pytest fixtures, plain asserts and parametrized cases, keeping every assertion and selected test. `TaskBankTests`, `GraderCorrectionTests` and `InstructionFixture` keep the `setUp` and `doCleanups` interface that other test modules build on.

## 0.134.0

### Minor Changes

- 80c4f89: Add `diagnostics.coverage.report` and `render_markdown`, a private `mechanism-coverage-v1` JSON and escaped Markdown report over mechanism records or `run_queue` output. Each mechanism keeps its responsible component, claim level (`observed_pattern`, `supported_diagnosis`, `development_recommendation`, `validated_improvement`), disposition and coverage state separate. A record without captured evidence is `unknown_capture` whatever its disposition, a disposition the record cannot support stays open, and complete coverage requires every mechanism resolved plus an explicit complete-capture declaration. Routes and claim levels are reported as hypotheses, not causal proof.

## 0.133.1

### Patch Changes

- 1362723: Convert fourteen configuration, construction, controller, correction, derivation and diagnosis test modules from `unittest.TestCase` to pytest fixtures, plain `assert` and `pytest.mark.parametrize`, without dropping a case or an assertion. `task test:evaluation:history-identity` now selects `-k TestHistoryIdentity` and `task test:configuration:responses:kernel` selects `TestConfiguredResponsesKernel`, so both still run the same tests. The shared harnesses that other test modules build directly keep their `setUp` and `doCleanups` methods.

## 0.133.0

### Minor Changes

- df8eef9: Add `evaluation.skills.paired_transfer`, a paired skill-present versus skill-absent report over matched task roots under a predeclared target/control policy with a declared `max_control_loss`. A skill that helps its target tasks but loses more than the tolerance on an unrelated control is rejected as negative transfer, and a critical regression also rejects it. An observed activation in the absent arm, or missing matched target or control roots, is inconclusive. Preload stays a diagnostic condition, and the main contrast never filters on activation. Activation counts only as an `activated: true` record with evidence. An injected hash, `activated: false` or a bare label stays unknown. Unverified and unidentified records are excluded and counted. The report never certifies or promotes.

## 0.132.3

### Patch Changes

- 989fe5b: Move the adversarial bank, agent definition, analysis, bank correction, export, inspection, requalification, behaviour and benchmark tests to pytest fixtures, plain asserts and parametrized cases, keeping every assertion and selected test.

## 0.132.2

### Patch Changes

- 6ea80a9: Give offline evaluation roles and sandboxed graders an empty session keyring. `SandboxBackend.command()` now launches bubblewrap through the same host-side keyring trampoline as hook trials, which joins a new empty session keyring and installs a seccomp filter that fails `add_key`, `request_key` and `keyctl`. A candidate or grader therefore cannot search, describe or read the validator's keys, even by serial number; bubblewrap's namespaces do not isolate keyrings. `/proc/keys` still lists the type and description of keys the validator's uid may view. A kernel without key support proceeds, and any other failure stops before bubblewrap starts. `ahl sandbox-check` then reports `keyring_isolation_unavailable`. Permission-audit runs launch their observer through the trampoline, so the traced exec chain is unchanged. `SandboxBackend.bubblewrap_command()` returns the bubblewrap argv alone for nested launches.

## 0.132.1

### Patch Changes

- 7171d8d: Stop the sandbox process bound from failing every run on a busy host. Without a cgroup root, `SandboxBackend.run()` set `RLIMIT_NPROC` on the launcher, which counts every process of the invoking real UID, so bubblewrap's first clone failed with `EAGAIN` once the user ran more than 32 tasks. The cap is now set on the sandbox's first process inside its own user namespace (Linux 5.14+), while bubblewrap holds it on `--block-fd`, so it counts only the sandbox's processes. When no sandbox-scoped bound is available, the run continues and its attestation reports `process_bound` as not enforced, and `ahl sandbox-check` lists `no sandbox process bound`. A probe whose clone fails with `EAGAIN` now reports `process_limit_exhausted` instead of `namespace_probe_failed`.

## 0.132.0

### Minor Changes

- 2509dfd: Add the opt-in `sources.okf.ReconcilingOKFExport` reader. Through `Registry.ingest` it compares an ai-memory OKF bundle with the journal's committed page revisions. It records one unconfirmed `tombstone` for each page path missing from the bundle, and a new revision bound to the latest one when a page reappears or reverts to bytes committed earlier, so each path's latest journal revision matches the bundle. Absence is reported as not deletion evidence, renames are not inferred, the checkpoint stays the bundle fingerprint, and `ahl sources import` keeps the default reader.

## 0.131.1

### Patch Changes

- 940e98c: Run the Taskfile test tasks with pytest instead of `python -m unittest`, keeping each task's selected tests. Repeated unittest `-k` filters become one `or` expression, and filter variables such as `KERNEL_TEST_FILTER` now take a pytest `-k` expression. `test:evaluation:bank-qualification` stays on unittest because its wheel variant has no pytest, and the pytest-patterns adaptation lists the files that standard-library-only runners still execute.

## 0.131.0

### Minor Changes

- 42e6c82: Add a seeded Monte Carlo power simulation for frozen fixed-final experiment plans. `ahl experiment --spec PLAN --power-model MODEL [--simulations N] [--simulation-seed S]` draws synthetic trial records from a declared outcome model (baseline success, common or per-family effect, root spread, repeat correlation, critical-regression probability) and judges each set with the unchanged `statistics.analyze` engine. The private `fixed-root-power-simulation-v1` report gives disposition counts, rates and Wilson 95% Monte Carlo intervals, labels the supported rate as power or false-recommendation rate, and keeps roots and repeats separate. No worker or model runs, cohort-pinned and sequential plans are refused, and automatic promotion stays false.

## 0.130.0

### Minor Changes

- 8b376a5: Run `ahl evaluate hooks` trials under the existing bubblewrap backend by default (`--sandbox bubblewrap`). The run has no network and a cleared environment, and it sees only the system directories, the runtime executable and the trial root, read-only at its own path. Only the trial `home`, `tmp`, `codex-home` and `.ahl-canary` folders are writable, and the user's home and credential stores are not mounted. When bubblewrap or user namespaces are unavailable, or the backend's namespace probe fails, the run is `inconclusive` (`sandbox_unavailable`) and nothing executes; there is no unsandboxed fallback. `host_isolation` is `bubblewrap` only when the shipped backend wrapped the run, `none` for `--sandbox none` or a run that never executed, and `unverified` for any other sandbox object. Results add a `sandbox` block. `SandboxBackend.hook_trial_command` builds the hook trial's mounts.

## 0.129.0

### Minor Changes

- cb7875d: `ahl analyze --source-root` now accepts a bounded Claude `projects` directory with the pinned `claude-jsonl-2.1.316` profile. It reads only the project's mapped directories through the source-journal root reader, selects an exact session UUID with `--session`, and reports reached limits, unattributable or unrecognized files and missing directories as coverage caveats.

## 0.128.0

### Minor Changes

- 758f473: Report the owned Git harness snapshot binding inside the live controller source receipt. `SourceSink` accepts an optional `harness_capture`; each successful `finish` then adds `live_verification.harness_snapshot_binding`, the same receipt `harness_binding.bind` returns for that attempt, next to the verified session, attempt and grader revision. Unowned captures report `unknown`, incomplete attempts report no binding, and nothing new is journaled, imported or added as an identity field.

## 0.127.1

### Patch Changes

- 54c8e84: Add the pinned ruff linter (`ruff==0.17.2`, in a new `lint` extra that `task setup:test` installs). `pyproject.toml` selects pyflakes and syntax-error rules (`F`, `E9`) for Python 3.11 and excludes frozen fixtures. `task lint` and `task lint:fix` run it, CI lints before the suite, and the lefthook pre-commit hook lints staged Python files. The tree is clean: unused imports and variables are removed and deliberate re-exports are marked.

## 0.127.0

### Minor Changes

- 0c03bdb: Add an offline PR commit-role join. It names the roles an exact local commit holds in one GitHub pull request (head, base, merge result, test merge or listed member) from native PR edges in the latest checkpoint. A head recorded only in an earlier checkpoint is reported as superseded, so a stale head never counts as current. A missing edge stays unknown and never becomes unlinked, and the private report carries only candidate receipts with no outcome or authority.

## 0.126.0

### Minor Changes

- dec8127: Add opt-in GitHub conditional requests: `GitHubAPI(..., conditional=True)` sends `If-None-Match` with validators held in memory from a prior successful `200`, and replays a `304 Not Modified` as the previously validated response charged its original bytes, so an unchanged recapture yields the same snapshot and never advances the checkpoint. Unsolicited or mismatched 304s reject the capture, failed captures keep the last successful validators, and validators never reach the journal or summary. The default sends no validators.

## 0.125.1

### Patch Changes

- 964eeba: Add the MIT-licensed pytest-patterns skill under `.agents/skills/` with a repository adaptation note, as the reference for the test-suite refactor.

## 0.125.0

### Minor Changes

- f17075e: Document that Codex hook changes stay recommendation-only. At the pinned `openai/codex@d786ff91` source, Codex runs project hook commands in the session working directory and sets no project-root variable, so the hook contract keeps blocking every Codex unit. The source contracts cite the files and lines, and new synthetic tests pin that no Codex command form gets the project-root anchor.

## 0.124.1

### Patch Changes

- 2f0cac3: Bind the governing scope of scoped instruction and rule rewrites to the evaluated tasks instead of the proposer's plan alone (#339). After the evaluation manifest is validated and before baseline or candidate trials run, `instruction_validation.bind` checks the plan's `task_cwd` against the task `cwd` values, where a task without one runs at the root, and checks that each task path lies below that `task_cwd` and an evaluated cwd. A task `cwd` counts only under the controlled Responses executor, which runs the trial there; elsewhere a manifest that declares one is refused. Task paths stay proposer-declared (`scope.task_paths_source`), so the bound scope drops the nested instructions and path rules only they make governing (`scope.task_path_scope`). A plan that declares an unrelated `task_cwd` or task path to reach a sibling `CLAUDE.md`, `AGENTS.md` or rule is refused as `instruction_validation_blocked` (`task_cwd_not_evaluated`, `task_path_not_evaluated`, `task_path_scope_unbound`). The report records `scope.source: "evaluation_manifest_task_cwds"` and `scope.task_cwds`, `check_scope` enforces the bound scope, and `current` reports `scope_unbound` for a scope that was never bound, so no recommendation rests on a proposer-declared scope.

## 0.124.0

### Minor Changes

- cf9a16c: Add the generic harness surface matrix. `surfaces.matrix()` gives each of the eleven surfaces (instructions, path rules, hooks, workflows, agents, commands and skills, plugins, MCP, output styles, memory and settings) its Claude Code and Codex writability and the route a change gets (`adopt`, `contract`, `recommendation` or `excluded`), computed from the classifier rows for one synthetic path per runtime. `ahl sources inventory` prints the declared runtime's column as path-free `surfaces` rows. The change-plan deferred lists of `ahl improve .` and `ahl improve . --repair-contracts` now come from `surfaces.deferred()`: the behavioral candidate defers every surface no runtime routes to adopt, and the contract path defers every surface but skill headers (and `hooks` until every hook contract passes). Memory is excluded, never deferred. The README, a new harness-self-improvement surfaces reference and a new harness-evaluation trial isolation reference document the matrix, the version pins and the unverified items.

## 0.123.0

### Minor Changes

- 938a60e: Add `workflow_contract_v1` to `agent_harness_lab/hooks_contract.py`, which stages Claude Code workflow scripts (`.claude/workflows/*.js`) under the same executable contract as hooks. `stage_workflows` builds journal snapshots without writing the project. The static workflow lint is a hard gate: a candidate whose `meta` is not the first literal, that uses `import(`, `Date.now()`, `Math.random()`, a no-argument `new Date()` or a static `import`, or whose lint is inconclusive is blocked before any run, and so is a removed, group- or world-writable or nested-repository script. A passed unit is admitted by `Journal.prepare(..., hook_contract=...)` like a hook unit and resolves its change-plan operations, but never lifts the deferred `hooks` surface. Analysis never runs a workflow. `trial_request` only describes a native run inside an isolated trial workspace outside the project, with `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` capped at 2 and an args fixture of at most 2048 bytes, and the caller runs it. `outcome` returns `recommendation_only` with a patch when there are no runs, and `inconclusive` when the runs are malformed. It returns `improved` only for graded baseline and candidate runs of such requests. Codex has no workflow loader, and every workflow document records that.

## 0.122.0

### Minor Changes

- e0acd48: Add `ahl evaluate hooks` (`hook_validation_v1`, `agent_harness_lab/hooks_validation.py`). It runs one staged hook unit beside a harmless nonce canary, and only inside a new private trial workspace outside every Git checkout and input. The environment carries no credentials, and `HOME`, `TMPDIR` and `CODEX_HOME` all point inside the trial. The host is not isolated: hooks run as the invoking user and can still reach the host filesystem and network. The unit must pass `hook_contract_v1` again, or nothing executes. Canary evidence is reported as observed, skipped or inconclusive, separately for native and fake runtimes. A real runtime runs only with `--native-canary`. Codex stays inconclusive while `--dangerously-bypass-hook-trust` is an unverified capability row. Malformed events and results, missing executables, nonzero status, timeouts, cancellation, reentrancy, duplicate events and out-of-scope writes (found by a trial diff) are bounded failure classes. Disabled, unmatched and unsupported handlers are never effective. A hook that hides errors, blocks required work or changes permissions cannot qualify as an improvement.

## 0.121.3

### Patch Changes

- 7dd5ef4: Correct the 0.113.0 and 0.114.2 changelog entries to the shipped config inventory: `.mcp.json` and output styles are `config` nodes, `.claude/settings.json` and `.codex/config.toml` keep the `hook` kind and are read by the config parser through multi-surface dispatch, and `.claude/settings.local.json` is presence-only and never read.

## 0.121.2

### Patch Changes

- 2385d7c: Route Claude commands and `SKILL.md` files whose content holds shell pre-execution syntax (`` !`command` `` or a ` ```! ` block) to the hook contract instead of adopting them. Variants that the pinned Claude Code docs do not confirm, and inline forms inside plain fenced code blocks, fail closed.

## 0.121.1

### Patch Changes

- 2a12998: New tests pin how the Codex instruction byte budget treats directories left `unknown` by a declared `project_root_markers` entry that the checkout does not contain. In such a directory the first existing candidate is selected. An empty `AGENTS.override.md` adds no bytes to `project_doc_max_bytes` and still keeps a large `AGENTS.md` beside it from being counted, so the `task_cwd` file fits a budget sized for itself alone. A non-empty selection is counted in place of the large file, and that includes one made only of the separators U+001C to U+001F. The source contract now spells out this rule. Behaviour is unchanged.

## 0.121.0

### Minor Changes

- 1a881cb: Add `hook_contract_v1` (`agent_harness_lab/hooks_contract.py`), a static contract for one hook deployment unit: the `hooks` key of `.claude/settings.json`, `.codex/hooks.json` or `.codex/config.toml` plus the checkout scripts its handlers reference. `promotion.journal.key_edit` rewrites only the `hooks` key of JSON or TOML, so `permissions`, `env` and every other key keep their bytes through create, update and rollback. The contract blocks unknown events, matchers that do not compile (Python `re` as an unverified proxy), non-command handlers, missing or symlinked scripts and unset timeouts, and marks network or credential references recommendation-only. It never writes `settings.local.json`, managed layers or Codex trust state, and Codex units list `requires_user_trust_review`. The journal admits a unit only when a caller passes a contract that it re-evaluates as passed. A partial config-and-script write resumes or recovers as one deployment, and a concurrent edit is a conflict that keeps the user's work. Change plans resolve `contract_required` operations only through a passed contract, and the one-call path drops `hooks` from its deferred surfaces only then. Nothing is executed. Skill frontmatter that registers hooks now needs the contract, as agent frontmatter already did.

## 0.120.0

### Minor Changes

- 047c973: Staged Claude `.claude/agents` and `.claude/commands` files and Codex `.codex/agents` role files are now validated before evaluation by the new `sources/agents_validation.py`, which reuses the agent and command inventory parsers. A create or update that the runtime would skip, reject or partly ignore (no leading fence, a leading blank line, a missing required field, bad YAML or TOML, an unknown or ignored field, a duplicate name) or that declares hooks is `blocked`. A change to a permission field such as `tools`, `permissionMode`, `mcpServers`, command `allowed-tools` in any YAML form, or any Codex role field outside an allowlist of identity, instruction and model-tuning fields is `recommendation_only`. A Codex role update that changes only `sandbox_mode` or another field a role cannot override is flagged `no_override_effect`, and a command shadowed by a skill is flagged `shadowed_by_skill` with a `migrate_to_skill` recommendation. Both are `no_effect` and never count as an improvement, unless the candidate also changes something effective. Removals stay adoptable. `ahl improve` stops such a candidate before evaluation with status `blocked`, `inconclusive` or `no_change`, and `workflow.adopt` refuses it.

## 0.119.0

### Minor Changes

- 9108b07: Add `agent_harness_lab/sources/instruction_validation.py`, which validates scoped instruction and path-rule candidates. It runs the instruction and rule resolvers again on a baseline closure and a candidate closure, each made of the project's in-checkout instruction files with the staged copy laid over them. A candidate that changes a nested instruction or any rule file must declare an `instruction_plan`. The candidate is blocked when it edits outside the governing scope, edits a rule that matches no declared task path, adds an import cycle or missing import, changes shadowing without declaring it, drops a declared task path from a rule's `paths`, moves or removes a required text from the active context, or starts from a stale baseline. `ahl improve` writes the validation report and blocks before evaluation. `one_call.check_scope` now rejects a changed instruction or rule file outside the validated scope, and without one it rejects any nested file the frozen baseline does not hold. Active-context bytes are a secondary measurement. A reduction made by moving text out of the active context earns no credit, and length never selects a winner. Removing active guidance is `recommended` only when regression controls pass in trial workspaces that staged each version faithfully, and it still needs certification. The validation runs again before a recommendation is recorded.

## 0.118.5

### Patch Changes

- 80dfa8f: A frontmatter fence line that ends in spaces or tabs, such as `--- `, is now `unsupported_yaml` in every mode of the shared reader, not only in `texts()`. An agent definition whose opening fence is `--- ` was read as having no fence and labelled `skipped_silently`; it now stays `unknown` with reason `frontmatter_unsupported_yaml`, because whether the runtime trims the fence is not verified. Commands, skills, prompts and path rules keep their existing `frontmatter_unsupported` verdict for such a file. The docs now match the code in three more places. `docs/telemetry.md` no longer says every MCP call gains `loading_signal`: plugin MCP names (`mcp__plugin_...`) and names without exactly two `__` parts gain none. The Codex instruction docs say that a candidate that exists but is not a single-link regular file fails the capture closed, where Codex skips a non-file candidate. Multi-surface dispatch covers only the files in `harness_inventory.COMBINED`: `.claude/settings.json`, `.claude/settings.local.json` (private and never read) and `.codex/config.toml`.

## 0.118.4

### Patch Changes

- e84d947: Config recommendations now refuse with `ValueError` a forged inventory whose rows are each valid but that no capture writes together, such as two same-name server rows without their scope precedence or a settings digest list replaced by a scalar, where they previously crashed with `KeyError` or `TypeError`. A user-layer output style, whose precedence over a same-name project style is not recorded, is now `unverified` and carries `shadowed: null`. `not_inventoried` now lists managed MCP servers, managed settings policies and Codex managed configuration. Plugin bundle `status` returns `dirty_checkout` when a touched path became a symlink, directory, hardlink or special file, and refuses a malformed manifest with `ValueError`. A checkout whose worktree walk visits more than 10000 entries gets the `checkout_bound_exceeded` receipt instead of an error; a worktree deeper than the harness inventory's 32 levels is refused earlier as `inventory_blocked`.

## 0.118.3

### Patch Changes

- a8533ed: Vendored and generated trees are no longer adoptable harness surfaces. A path below `node_modules`, `.venv`, `venv`, `vendor`, `bower_components`, `jspm_packages`, `site-packages`, `__pypackages__`, `.tox` or `.nox` is at most `unsupported` and carries the `vendored` facet, and the harness inventory still lists it with the fact `vendored: true`. The promotion journal also refuses a nested path whose folder the project's ignore rules exclude, through a read-only `git check-ignore --no-index`; an unknown git answer fails closed. Their `CLAUDE.md`, `AGENTS.md`, `.claude/rules` and skill files could previously be journaled because those trees hold no `.git` of their own.

## 0.118.2

### Patch Changes

- 13f6656: `harness_inventory.join_loading` now counts a loading record once per `(case_id, event_id)`, so a capture read twice no longer inflates the counts. Repeats are reported as `duplicate_events` with a `duplicate_event_identity` warning, and `duplicate_event_conflict` when a repeat differs from the kept copy. `loading_evidence` is `none` unless a node has an exact attachment, and `attachment_shapes` is `none` when no attachment or hook output was counted.

## 0.118.1

### Patch Changes

- 982f729: Keep the 1 MiB runtime configuration bound in front of every decoder in multi-surface dispatch. The harness inventory now refuses a combined `.claude/settings.json` or `.codex/config.toml` over `MAX_CONFIG_BYTES` once, before any parser runs, recording `parse_failed` for the primary kind and every facet. The `config` parser also checks the bound itself, so an `.mcp.json` node over it is `parse_failed` too, and the hook, plugin and command parsers share the same constant.

## 0.118.0

### Minor Changes

- 81556a3: Add `agent_harness_lab/config_recommendations.py`, a recommendation-only report built from config inventory and harness inventory documents. It flags shadowed Claude MCP servers, duplicate Codex servers (precedence `unverified`), `.mcp.json` servers that no user settings approve, Codex servers in a project layer that is not declared trusted, and output styles without `keep-coding-instructions: true`. For each Codex `.rules` file it suggests a `codex execpolicy check` command for the user to run. Memory locations are reported only as present and excluded. The report opens no file, runs nothing and writes nothing. Text comes from fixed templates and facts are only labels and digests, so no secret value can appear. Every row has `adoption_authority: false` and `publication_allowed: false`.

### Patch Changes

- efd8662: Config recommendations now refuse an inventory whose `version` is not a label, a `declared` inventory whose version differs from `surfaces.PINS`, and a digest field that is not a SHA-256 value. No digest covers these fields, so a forged value could previously reach the report. `mcp_server_shadowed` now records `winner_approval` and is `unverified` when the winning `.mcp.json` server is rejected or not approved by user settings. The memory exclusion test now records `dir_fd`-relative opens, with a positive control.

## 0.117.0

### Minor Changes

- 6ca3e83: Add `agent_harness_lab/plugin_recommendations.py`, which turns a proposed change to an explicitly selected external plugin checkout into a reviewable patch bundle. Nothing is applied. `workflow.recommend_plugin_change` routes the change to private `0o700` state, where the bundle holds a git-format `patch.diff` computed against the recorded HEAD and a `manifest.json` with the HEAD commit and per-file hashes. The checkout must be pinned to the HEAD the plugin inventory recorded, and its worktree must equal the HEAD tree; otherwise the call returns a `refused` receipt and writes nothing. Worktree, committed-tree, Git-directory and Git-output bounds are checked before reading, so a tree DAG, an oversized configuration or a compressed object bomb is refused as `checkout_bound_exceeded`, and a `state` path containing `..` is refused. Commit and tree objects are read through the hardened `GitView` copy. `status()` reports `stale_patch` once HEAD moves. Enablement changes stay `recommendation_only`. Changed components are re-parsed with the registered parsers in a temporary copy, while runtime loading and compatibility stay `unverified`. No `claude plugin` or `codex plugin` command runs, and nothing is pushed or published.

## 0.116.0

### Minor Changes

- b897f84: Staging and adoption now cover nested `CLAUDE.md`, `.claude/CLAUDE.md`, `AGENTS.md` and `AGENTS.override.md` files, `.claude/rules/**/*.md`, `.claude/agents/**/*.md`, `.codex/agents/**/*.toml`, `.claude/commands/**/*.md` and nested `.claude/skills` or `.agents/skills` bundles, all through `surfaces.classify`. These rows are adoptable only when the caller confirms checkout containment, and only for non-executable paths they name. `candidate_states` checks a staged copy, and the promotion journal re-probes the project, so a file inside a nested repository stages but never adopts. Inventories and other lexical callers get the previous verdicts. Settings, `CLAUDE.local.md`, hooks, workflows, Codex `.rules`, MCP, memory and plugin checkouts stay non-adoptable. Default discovery still stages only root instructions and root skill bundles. Both proposer prompts list the allowed kinds from `surfaces.adoptable_surfaces()`. Configured `harness_paths` refuse `private_excluded` files. Change plans mark kinds without an adoptable row as unresolved, along with every hook-facet operation, so agent edits stay unresolved. The behavioral path still adopts nothing automatically.

### Patch Changes

- f02090e: Nested-surface adoption now checks what it writes, not only where. `candidate_states` and `Journal.prepare` classify a changed file with its execute bits, so an executable `.claude/rules/*.md` or a suffix-less script in a nested skill bundle needs the hook contract. An agent definition whose Claude frontmatter or Codex role file registers hooks also needs it, and an undecodable, escaped or unparsable definition fails closed. A rollback no longer breaks when a `.git` appears below the project after adoption, while a new promotion of the now-nested file is still refused.

## 0.115.0

### Minor Changes

- 13426c6: The pinned Claude Code 2.1.316 native profile now records `nested_memory` and hook-output attachments, `Agent`/`Task` `subagent_type` requests and `mcp__<server>__` tool prefixes as content-free `loading_signal` metadata (path, content, agent-name and MCP-server digests). These attachment shapes are unverified and backed only by synthetic fixtures. `harness_inventory.join_loading` joins them to inventory nodes. A node's `observed_loading` becomes `observed_pattern` only when both path and content hash match exactly, and `effective` stays `unknown`. Evidence for a path or name the inventory lacks is counted as unattributed. A missing capture leaves every node `unknown`, and Codex inventories record `no_native_loading_signal`.

## 0.114.3

### Patch Changes

- 922b250: The command, skill and prompt inventory now reads frontmatter only through `texts()`, a new text mode of the shared bounded reader in `sources/frontmatter.py`, and keeps no frontmatter logic of its own. `texts()` drops a leading BOM, returns `None` without a leading fence, `''` for an empty value and `None` for a list or mapping, and reports a space-padded fence as `unsupported_yaml`. `read()` and `string_lists()` are unchanged, and inventory verdicts are the same as before.

## 0.114.2

### Patch Changes

- df5da73: The harness inventory now offers `.claude/settings.json` and `.codex/config.toml` to every parser whose kind is among the file's classifier facets. Other files with a second facet, such as a `hooks/hooks.json` inside a skill bundle or an agent definition's hook facet, are still read by their primary parser only. The hook parser keeps the node's `parse_status` and plain facts. The config and new plugin-enablement parsers each record namespaced `config.*` and `plugin.*` facts with their own `parse_status`, so a failure in one parser no longer hides the others. `.claude/settings.local.json` carries the same facets but stays `private_excluded`, so no parser reads it. The plugin parser records counts only, so plugin ids, marketplace locations and secret values never reach a node.

## 0.114.1

### Patch Changes

- 6cb118f: The declared Codex instruction inventory now selects each project directory's instruction file by existence, as `openai/codex@d786ff91` `codex-rs/core/src/agents_md.rs` does. The first existing regular-file candidate (`AGENTS.override.md`, `AGENTS.md`, then the fallback names) is selected whatever its content. An empty selection is recorded as `unknown` with reason `selected_empty`, contributes no guidance or byte budget, and shadows the directory's later candidates, so an empty `AGENTS.override.md` now hides that directory's `AGENTS.md` instead of falling through. An untrusted project or a directory above the project root now marks empty files `out_of_scope` too. `CODEX_HOME` keeps its first-non-empty rule.
- 8649f74: The declared Codex instruction inventory now decides whether a project or `CODEX_HOME` instruction file is empty with Rust `str::trim` semantics, as `openai/codex@d786ff91` does in `codex-rs/core/src/agents_md.rs` and `codex-rs/codex-home/src/instructions/mod.rs`. Python `str.strip()` also removed U+001C to U+001F, so a file containing only those separators was recorded as `selected_empty` with no byte budget, although Codex loads it and charges its bytes. Such a file is now content: it is declared applicable, counts against `project_doc_max_bytes`, and a budget it exhausts blocks the receipt.

## 0.114.0

### Minor Changes

- 2983071: Cooperative Claude Code and Codex trials now copy each `harness_paths` file at its relative path at any depth and record `workspace_surfaces` (included paths with kind and SHA-256, absent paths, `observed_loading: "unknown"`). Each trial requests exclusion of user, local and global layers, gated on new `surfaces.CAPABILITIES` rows: Claude Code gets `--setting-sources project`, `--strict-mcp-config` with an empty staged MCP config and `--settings` with `disableAllHooks`, and Codex gets a temporary `CODEX_HOME` holding only the copied `model` and `model_reasoning_effort` and one trust entry for the trial workspace. The Codex home holds no credentials. Neither the argv nor the environment names the real `CODEX_HOME` or `~/.claude`. `results.json` replaces the free-text isolation admission with an `ahl-trial-surfaces-v1` descriptor. Its status is `inherited_unverified` while the rows are unverified, and it never says `isolated`. The controlled Responses executor accepts an optional task `cwd` and loads the root-to-`cwd` `AGENTS.md` chain in order. A chain over 32 KiB blocks instead of being truncated.

### Patch Changes

- 4a7d49c: A Codex CLI evaluation now blocks as `codex_credentials_unavailable` before any trial when the binary reports the `codex-cli` banner and `CODEX_API_KEY` is not set, because the credential-free temporary `CODEX_HOME` cannot reach a saved `codex login`. `results.json` records `runtime.codex_authentication` (`environment_variable_unobserved`, `unavailable`, `unknown` or `inherited`). The Claude Code trial descriptor now lists user and local permission rules, sandbox settings, `env` and `apiKeyHelper` as excluded by `--setting-sources project`, and inherits only project and managed permissions. The execution reference, workflow guide and help text now say to put trial permissions in the fixture's `.claude/settings.json`.

## 0.113.0

### Minor Changes

- ef6fa40: Add `agent_harness_lab/sources/config_inventory.py`, a presence-only inventory of runtime configuration. It covers Claude `.mcp.json`, project and user `settings.json` and output styles, Codex `.codex/config.toml` MCP servers and instruction-replacing keys, and memory locations. Rows hold only vocabulary labels, booleans, counts and digests, so command, argument, URL, env, header and token values are never recorded. Memory locations and `.claude/settings.local.json` are `private_excluded`: their presence comes from `lstat` and they are never opened. Roots outside the checkout are read only when declared by role. Codex project servers stay trust `unknown` unless the project is declared trusted. MCP server digests match `telemetry_server_sha256` for `mcp__` tool names. `surfaces.RULES` adds `recommendation_only` config rows for the config files and `private_excluded` rows for memory stores, while the hook rows keep `.claude/settings.json` and `.codex/config.toml` `contract_required`. In the surface walk, `.mcp.json` and output styles are `config` nodes. `.claude/settings.json` and `.codex/config.toml` keep the `hook` kind with a `config` facet, so the hook parser owns them; 0.114.2 later let the config parser read them through multi-surface dispatch. `.claude/settings.local.json` is presence-only and is never read.

### Patch Changes

- 976a3be: Fix the config inventory found in review. A deeply nested `.codex/config.toml` is now `parse_failed` under the same depth bound as JSON, instead of a `RecursionError` that crashed the inventory and the surface walk. A settings file at a runtime path is always inventoried, even when it carries AHL's derivation `profile` key; AHL's derivation snapshot stays excluded by its path alone. The memory audit test now also detects reads by path string.

## 0.112.0

### Minor Changes

- bbb535d: Add `agent_harness_lab/sources/plugins_inventory.py`, a read-only inventory of plugin and marketplace enablement. It reads Claude Code `enabledPlugins` and `extraKnownMarketplaces` from `.claude/settings.json`, and reads `.claude/settings.local.json` only on opt-in. For Codex it reads `[plugins."name@marketplace"]` and `[marketplaces.<name>]` from `.codex/config.toml`. An enabled plugin stays `content_not_selected` unless the caller selects a separate Git checkout for it through `plugin_checkouts`. That mapping is also an optional `ahl.json` key, capped at 32 absolute paths. A selected checkout gets the harness inventory walk with the plugin-root layout and its own `HarnessSnapshot` at the recorded HEAD. It is marked `external_repository`, and `surfaces.classify(path, origin="external_repository")` returns `recommendation_only` for every path in it except `.git` and cache paths, which stay `private_excluded`. A Codex config nested deeper than the JSON depth bound raises `ValueError`. Its components use the registered parsers; this release adds the `plugin` manifest parser. A plugin-root `CLAUDE.md` is marked `not_loaded_by_runtime`, a hooks file missing its `hooks` wrapper is flagged, and the manifest follows each runtime's pinned search order. No plugin cache, plugin or git command, or network is used.

## 0.111.0

### Minor Changes

- 7b4a701: Add `agent_harness_lab/sources/commands_inventory.py`, a read-only inventory of Claude Code slash commands, nested and ancestor skill roots, and Codex custom prompts. It builds on the harness inventory. Commands under `.claude/commands` get `a:b` ids and are flagged `shadowed_by_skill` when a skill has the same id. Their `name` and `paths` frontmatter keys are flagged as ignored. Nested `<subdir>/.claude/skills` are `on_demand`, and only a nested skill whose directory name clashes with another skill gets a `/<subdir>:<directory>` id, with the subdirectory relative to `task_cwd`. Emitted ids are derived from paths only: a frontmatter `name` that differs from its directory is flagged `id_withheld`. Codex `.agents/skills` from `task_cwd` up to the checkout root are all listed, and skills with the same name are flagged, never merged. Name, depth and unverified description limits are flagged, `agents/openai.yaml` presence is recorded, and `[[skills.config]]` disables are applied only from a caller-declared config. Codex prompts are read only from a caller-declared `CODEX_HOME` and are labelled `deprecated` and `loader_unverified_at_head`. Nodes the harness inventory leaves unread are skipped, and harness change plans still list command files as unresolved. Every entry keeps `observed_loading` and `effective` as `unknown`.

## 0.110.0

### Minor Changes

- 129378e: Add `agent_harness_lab/sources/agents_inventory.py`, a declared inventory of Claude Code `.claude/agents/**/*.md` and Codex `.codex/agents/**/*.toml` custom agent definitions, plus caller-declared user, plugin and `CODEX_HOME` roots. A new bounded frontmatter reader, `sources/frontmatter.py`, reports Claude skip reasons (`no_leading_fence`, `bad_yaml`, `missing_name`, `invalid_name`, `missing_description`), keeping `bad_yaml` for syntax every YAML parser rejects and `unknown` for valid YAML outside its subset. It flags unknown fields as `ignored_by_runtime`, checks the `omitClaudeMd` and `autoCompactWindow` version gates against the declared version, and marks plugin-only ignored fields as `ignored_for_plugin_agents`. Codex role files are parsed with `tomllib`. They need a name, a description and non-blank `developer_instructions`. Unknown keys are `unknown_field_rejected`, and `sandbox_mode`, `approval_policy`, `model_provider` and `mcp_servers` are `no_override_effect`. Same-layer duplicates are warned, a role without a description inherits one from a lower-layer role and wins, an untrusted project layer is `gated`, and unknown project trust gives `depends_on_project_trust` wherever trust changes the outcome. Overly nested TOML is reported as `unknown` instead of crashing the capture. Precedence labels are declared only: no definition is reported as available or loaded, and load timing stays `unverified`. Agent files, including those below a `hooks` or `skills` folder, now classify as kind `agent` with the hook contract facet, so their changes are never adoptable and embedded hooks are listed for hook classification instead of being executed, with an `unparsed_hooks` placeholder when a file that mentions hooks cannot be read.

## 0.109.0

### Minor Changes

- 7296a87: Add `agent_harness_lab/sources/workflows_inventory.py`, a static inventory and heuristic lint of Claude Code workflow scripts (`.claude/workflows/*.js`). Scripts are never executed: a bounded standard-library lexer skips comments, strings and template text, and it checks that `export const meta = {` is the first statement and holds a plain literal with `name` and `description`. Anything else is `meta_not_first_literal`. The lexer also counts `import(`, `Date.now(`, `Math.random(` and no-argument `new Date` in code and records `phase()` titles. Results are labelled `static_lint_not_runtime_validation`, and a lexer doubt is `lint_inconclusive` with null counts, never a pass: a `/` after `}`, `++` or `--` is `regex_or_division_ambiguous`, an out-of-range `\u{...}` escape is `invalid_escape`, and a malformed script never fails the whole inventory. Project scripts on the `task_cwd`-to-root path follow the documented precedence: the closest directory wins, project beats personal and plugins are namespaced. Undocumented ties are `clash_unresolved`. Personal and plugin directories are read only when the caller declares them. `.claude/workflows/*.js` now classifies as a `contract_required` `workflow` surface, even beneath a `hooks` or `skills` directory, the harness inventory registers the lint as its `workflow` parser, and the capability table records the 2.1.248 and 2.1.269 gates. Codex has no workflow loader and returns `unsupported` with that evidence.

## 0.108.0

### Minor Changes

- 08e9bd3: Add `agent_harness_lab/sources/hooks_inventory.py`, a static hook inventory. It parses the hooks key of `.claude/settings.json`, plugin `hooks/hooks.json`, Codex `.codex/hooks.json` and the `[hooks]` table of `.codex/config.toml` as data only. Each handler records its event against the pinned event lists, its matcher kind (`exact`, `pipe_list`, `regex` or `all`), its handler type, timeout and `onFailure`. A command resolves to a hashed `referenced_script` node or to `external_or_dynamic_command`. Codex `prompt` and `agent` handlers are `parsed_but_skipped`. Unknown events and fields, a missing plugin wrapper, and both Codex representations in one layer are flagged. `.claude/settings.local.json` is `private_excluded` and never read. Other settings keys, env and header values are never recorded, only digests. Native runtime, Git developer and ordinary-script hooks are distinguished. No hook command or script is executed or imported, and `observed_execution` is always `unknown`. The `surfaces` table classifies Claude settings and Codex hook config as `contract_required` hook surfaces, and Git hook managers as `recommendation_only`.

## 0.107.0

### Minor Changes

- 0b6bac1: Add `agent_harness_lab/sources/claude_rules.py`, which classifies Claude Code path-scoped rules (`.claude/rules/**/*.md`, nested rules directories included) against declared task paths and setting sources: `launch`, `on_demand_subdirectory`, `conditional_matched`, `conditional_unmatched`, `conditional_unknown` or `skipped_setting_sources`. A new bounded, standard-library frontmatter reader accepts only a `paths` YAML list or flow sequence of strings. Any other construct is `frontmatter_unsupported`, and brace expansion past 256 patterns is `blocked`. Symlinked rules are refused as `symlink_not_followed`. No rule is reported as loaded: `observed_loading` and `effective` stay `unknown`. The harness inventory registers a `path_rule` parser and classifies Codex `.codex/rules/*.rules` files as `exec_policy`. They are `recommendation_only`, read once for a digest and never evaluated, and `codex execpolicy check` is recorded as their native validator. Selected rule files in the Claude instruction receipt now name their frontmatter instead of `rules_not_modeled`. Glob dotfile, case, bracket and negation semantics are marked unverified.

### Patch Changes

- 703460c: Bound hostile Claude path-scoped rules. A pattern of more than 64 path segments is now `blocked`, brace groups are found in one linear scan, and glob matching no longer recurses, so a rule file can no longer raise `RecursionError` or burn minutes of CPU during capture or inventory. A `.md` file below `.claude/rules/` is now kind `path_rule` even when its path contains a `skills/` directory, so such rules are no longer dropped from the rules receipt.

## 0.106.0

### Minor Changes

- 5b82622: Inventory nested instructions across the whole checkout. The Claude Code profile now walks the checkout without following links or entering nested repositories. Every `CLAUDE.md`, `.claude/CLAUDE.md`, `CLAUDE.local.md` and `AGENTS.md` is classified against `task_cwd` as a launch ancestor, `on_demand_subdirectory` (its imports are resolved but stay `unknown`), a shadowed `AGENTS.md`, or `outside_task_scope`. `CLAUDE.local.md` is always `private_excluded`: it is hashed but never admitted, expanded or output. The optional declared `instruction_files` mode and `claude_md_excludes` patterns are inputs; an unknown mode leaves every project file `instruction_files_setting_unknown`, and exclude matching is labelled unverified. A walk over 100000 entries or depth 64 is `blocked`. Codex captures accept a caller-declared `CODEX_HOME`, where the first non-empty `AGENTS.override.md` or `AGENTS.md` applies. They also accept declared `project_root_markers` (`[]` limits discovery to the cwd) and `project_trust: declared_untrusted`, which drops project files. `CODEX_HOME` is never read unless declared. The surface inventory classifies nested instruction files as `recommendation_only` and registers an instruction parser that reports path-free relation, trigger and size facts, never loading evidence.

### Patch Changes

- 765e672: Keep the whole-tree Claude Code instruction walk bounded and non-fatal. Files are hashed while streamed, so outside-scope and `CLAUDE.local.md` files no longer stay in memory, and an expanded file is re-read, at most 4 MiB of it. An unreadable subdirectory or instruction file becomes an `unknown` node (`instruction_directory_unreadable` or `instruction_file_unreadable`); the receipt is `blocked` only when it sits on or below the task directory. An on-demand import through a link, a nested repository or an unreadable path becomes an unresolved node instead of failing the capture. An oversized on-demand file is no longer skipped silently: following the documented truncation, its imports are still resolved, the file is marked `on_demand_truncation_unverified`, and imports past the smallest documented 40,000-character limit are `import_beyond_on_demand_truncation_unverified`.

## 0.105.0

### Minor Changes

- 07c59f5: Add `agent_harness_lab/sources/harness_inventory.py` and `ahl sources inventory`, a read-only inventory of the harness surface files in one checkout. It walks the checkout without following links and refuses symlinks, special files, `.git`, nested repositories and hard-linked surface files. Every regular file that `surfaces.classify` recognizes becomes a node with its kind, scope, content hash, mode, declared state, parse status, trust and a capability reference. `observed_loading` and `effective` are always `unknown`. Node path identities match `HarnessFile`, and an optional Git `inventory_profile` binds the inventory to the captured `HarnessSnapshot` without changing its fingerprint. Bounds are 1000 nodes, 10 MiB, depth 32 and 20000 entries. Going over any of them gives `blocked`, never a truncated result. Roots outside the checkout are read only when the caller declares them, and those nodes are labelled `caller_declared_external`. Project trust is a declaration that defaults to `unknown`. Parsers register in a sorted `PARSERS` tuple and are all stubs in this release. The CLI writes to a private `0700` XDG state directory with `publication_allowed: false`.

## 0.104.0

### Minor Changes

- 5aad085: Add `agent_harness_lab/surfaces.py`, which now owns harness-surface classification and the writable allowlist. `classify(relative_path, runtime, mode)` returns the kind, scope directory, executable flag, writability (`adoptable`, `contract_required`, `recommendation_only`, `private_excluded` or `unsupported`) and plan facets. Candidate scope checks, journal ownership, skill-bundle discovery, root instruction snapshots and change-plan operations now call it, and their verdicts are unchanged: no new path becomes writable. The module also holds a frozen `CAPABILITIES` table pinned to Claude Code 2.1.317 and Codex 0.166.0 (`openai/codex@d786ff91`), with public doc URLs. Items the 2026-11-05 research did not confirm stay `unverified`, and a row without a doc URL, the runtime pin or a status is rejected. A characterization table pins today's verdicts for every caller.

## 0.103.2

### Patch Changes

- 89e4222: Add a synthetic native-capture walkthrough to the telemetry contract. A committed four-row `claude-jsonl-v1` fixture shows what normalization keeps and what it leaves out: bodies are omitted, a tool error stays `execution_status: error` with an unknown outcome, a missing result becomes `unmatched_call` coverage, and state and input/result fingerprints stay absent. The page says normalization is not general sanitization and that compatibility with released CLIs is unverified. A test runs the documented snippet and ingests the fixture into a ledger, and fails if either output stops matching the page.

## 0.103.1

### Patch Changes

- 586815c: State the improve/watch recommendation boundary in CLI help and the README. Top-level, `ahl improve --help` and `ahl watch --help` now say what each command changes (private run artifacts, a run lock and, for watch, its checkpoint) and what AHL itself never writes (project instructions, skills, hooks and other harness files). The help also says the agent each command starts is cooperative: read-only project access is instructed, not enforced, and AHL rejects a stale result after a concurrent project change without reverting it. `--repair-contracts` is named as the only path that may apply a bounded skill-header repair, which a project `ahl.json` keeps recommendation-only. Watch help now says it reruns on changed evidence or execution configuration, not only on changed evidence. Command behavior and runtime gates are unchanged.

## 0.103.0

### Minor Changes

- 8d5c2a0: Add an offline `local_file/cognee-export/v1` source for one selected Cognee v1.6.5 graph export of one dataset (`GraphSnapshot.save()` JSON or the `format="json"` nodes/edges file). Documents, chunks, entities, other nodes and edges become separate hash-only claims namespaced by instance, dataset label and dataset ID, each with an origin-document hash that resolves to the document's claim; only edges whose name and endpoint types match a pinned model field count as native structure; an export naming another dataset is refused, and a file without a dataset ID gets unknown lineage with cross-source joins disabled. Nothing imports Cognee, runs recall or inference, opens a store or mutates the graph, and the shape stays labelled unverified.

## 0.102.0

### Minor Changes

- 61544d6: Import one extracted Hindsight v1.1.0 bank transfer archive offline with the `local_file/hindsight-bank-archive/v1` source. Retained documents, extracted facts, causal relations, consolidated observations and curation-archive (invalidated) facts become separate hash-only claims. Each claim keeps its record time apart from its validity window, and its assertion status (current, historical, not yet valid, invalidated or undetermined) is judged at the archive's export time. An archive for a bank other than the selected one is blocked before any document is read. Recall, reflect, retain and any network or service call are refused. Compatibility stays labelled unverified, and no claim becomes a task outcome, agent defect or independence label.

## 0.101.0

### Minor Changes

- 8d97cc7: Add the offline `mem0-oss-export` source for one selected Mem0 OSS v2.2.1 memory and history export. Memories and history rows become hash-only contextual claims: `ADD`/`UPDATE`/`DELETE` events are versions and tombstones, superseded, expired and deleted memories stay in evidence but leave the currently-asserted count, and declared `user_id`/`agent_id`/`run_id` filters exclude other scopes. History for unlisted memories is excluded unless selected. Compatibility stays unverified, the hosted Platform v3 is unsupported, no server or network is contacted, and no memory becomes a task outcome, task root or independent case.

## 0.100.8

### Patch Changes

- 992665d: Count Claude-Mem search hits against the row bound. `max_rows` now bounds the records an export admits rather than its rows: each session row counts once, each observation, summary and prompt row twice (its claim and its `search_hit`), plus the one `claude_mem_export` record. The documented 100,000 ceiling previously admitted up to 200,001 records; it now admits at most 100,000. Rows later rejected for missing identity still count, because the bound is checked before rows are mapped.

## 0.100.7

### Patch Changes

- 7154dc1: Treat a pytest case whose finite setup, call and teardown durations sum to a non-finite total as an invalid duration. The case now gets `duration_seconds: null` with the `invalid_duration` warning, as the source contract documents, instead of the whole test-results capture being refused with `invalid test duration`.

## 0.100.6

### Patch Changes

- 390a2c6: Keep GitLab merge requests whose source fork was deleted. GitLab sets `source_project_id` to null once the source project is deleted; the merge request is now recorded with `source_project_state: "unknown"` and a null `source_project_sha256` instead of failing the whole capture as an integrity error. An approver whose `user` object is missing or has no `id` is counted in `approvers_unidentified` instead of failing the capture, as documented; a `user` that is not an object, a non-positive ID or a boolean ID is still refused.

## 0.100.5

### Patch Changes

- 5ebdddd: Refuse special files before opening the leaf. `open_nofollow` now runs `lstat` on the final name relative to its walked parent and refuses anything but a regular file before the open, so an allowlisted file that is already a device node is never opened (a leaf swapped after the check is still caught by the post-open `fstat` of readers) and a Unix socket raises the labelled `ValueError` (`artifact must be a regular single-link file` for artifact extraction, `input must be a bounded single-link regular file` for other reads) instead of a bare `OSError`. The descriptor is still checked with `fstat` after the open. FIFO test cases now run on a thread with a timeout, so a blocking open fails the test instead of hanging the suite.

## 0.100.4

### Patch Changes

- 92d9be6: Create, lock and open root directories through the no-follow component walk, so a parent directory swapped for a symlink after the caller's checks is refused instead of followed. The new `open_beneath(path, flags, mode=0o600)` reuses the walk and opens the final name relative to its parent with the caller's flags, always adding `O_NOFOLLOW | O_CLOEXEC`. Private journal file writes use it. A locked journal opens its store once through the walk, creates `.lock` relative to that held store descriptor, and publishes its marker and events from that descriptor after re-walking the store path; a store replaced while locked raises the new `case store changed while locked`. Project configuration creation, working-state capture, analysis snapshots and publication, runtime image scans and the delegated cgroup root open their directories with `open_directory_nofollow`. Exclusive-create and lock behaviour and permissions are unchanged, and existing messages are kept; a swapped ancestor, or a symlinked final component that used to raise `OSError` (`ELOOP`), now raises `input crosses a symlink`.

## 0.100.3

### Patch Changes

- 6d8c690: Route the remaining full-path no-follow opens through the component walk, so a parent directory swapped for a symlink after containment is refused instead of followed. Bank revision tree fsyncs, regression case evidence fsyncs and lineage snapshot fsyncs now open files with `open_nofollow`, and `sync_directory` opens directories with the new `open_directory_nofollow`, which reuses the same walk and opens only the final component `O_RDONLY | O_DIRECTORY` so it can be fsynced. Error messages and call-site signatures are unchanged; a swapped ancestor raises `input crosses a symlink`.

## 0.100.2

### Patch Changes

- dde63c3: Open contained reads one path component at a time so a parent directory swapped for a symlink after the containment check is refused instead of followed. `read_regular`, `regular_sha256`, `regular_size`, `regular_equal`, `tree` and `artifacts` now walk from `/`, opening each directory by name from its already opened parent with `O_DIRECTORY | O_NOFOLLOW` (`O_PATH` on Linux, so search-only directories still resolve) and the leaf with `O_NOFOLLOW | O_NONBLOCK`, then keep the regular-file, single-link and byte-bound checks on the final descriptor and the 1 MiB streaming chunks. Every intermediate descriptor is closed on all paths. Platforms whose `os.open` lacks `dir_fd` support refuse these reads. Call-site signatures are unchanged.

## 0.100.1

### Patch Changes

- 33617d5: Bound scalar values in hostile JSON exports before decoding. The shared screen for pytest JSON reports and Claude-Mem exports now also counts strings, numbers and literals outside object keys, in the same streaming pass that skips string contents, against a new `max_json_values` ceiling that a selection may only lower: 2,500,000 for pytest JSON and 4,000,000 for Claude-Mem. Measured with `tracemalloc`, a decoded value costs up to about 90 B and a container up to about 150 B, and both budgets can fill in one document, so the bound is their sum: under about 360 MiB for pytest JSON and 490 MiB for Claude-Mem at these ceilings. Object keys are not counted, because each key has a counted value, so an object of many unique short keys still peaks at about 20 to 24 times its size, bounded only by the byte limit (`max_report_bytes` or `max_export_bytes`). An unterminated string is now refused in one pass instead of being rescanned from every later quote. The loader, `limits` and `HostileReport` move to `agent_harness_lab/sources/hardened.py` and stay importable from `sources.test_results`, and both sources share one read, hash, re-hash and selection check.

## 0.100.0

### Minor Changes

- 77b9abd: Add a read-only `api/gitlab/v4` source for selected issues and merge requests of one explicitly named project on GitLab.com or a self-managed instance. The selection names a canonical HTTPS instance root (sub-paths allowed), a numeric project ID or a literal `group/subgroup/project` path (sent once URL-encoded as the `:id`; `..`, percent-encodings and other escapes are refused), the issue and merge request IIDs and what to capture (`approvals`, `issues`, `merge_requests`, `notes`). Requests are GET only and nothing is enumerated. Records key on the host, the numeric project ID returned by `/projects/:id`, the object kind and the IID, so issue 7 and merge request 7, and the same IID in another project or on another host, stay distinct; the global `id` is kept separately, and a fork's `source_project_id` keeps its own project identity. The server version comes from `/version` or is `unknown`. Issues, merge requests (source and target project and branch, `sha`, `merge_commit_sha`, `squash_commit_sha`, state, `merged_at`, `draft`), user notes, system notes (a separate `gitlab_system_note` record) and approvals are hash-only records, and a merged, closed or approved merge request never becomes a verified task outcome. Note listings use offset `page`/`per_page` with `X-Next-Page`, `X-Total` and `Link`; incomplete pages, 401/403/404/429 and spent budgets block the checkpoint, while a missing approvals endpoint is an `unsupported_endpoint` gap. `ahl sources` accepts the GitLab configuration with `--authorization-env NAME` or `--authorization-file`, prints a `gitlab_summary` on preview and exits 3 when an import is blocked. The Gitea reader now runs on a shared capture ledger and shared transport helpers for budgets, headers and `Link` pagination checks, which the GitHub reader also uses. Threaded discussions, MR commits and changes, linked issues and pipeline evidence remain open.

## 0.99.0

### Minor Changes

- ae4c73c: Add an offline `local_file/claude-mem-export/v1` source that reads one selected Claude-Mem JSON export (the `scripts/export-memories.ts` output) pinned to upstream release v15.9.0, commit `d0968e5d`. Other declared releases are refused, as is any version field in the export that disagrees with the declared one. The export carries no version of its own, so the release stays caller-declared and the profile is marked `compatibility: unverified`. Observations, generated summaries, user prompts, memory sessions and the query's search hits become separate hash-only `contextual_assertion` claims, namespaced by a declared instance label. A summary is a derived session synthesis, never an observation or an independent case. A search hit points at its target claim and is not evidence of use. No claim becomes a verified task outcome. Unknown fields, rows without an ID, missing or conflicting timestamps, duplicate IDs, total mismatches and unscoped exports are counted or warned, never dropped silently. Bodies, session IDs, projects and the query are fingerprinted only. `ahl sources preview` prints a `claude_mem_summary`, and profile `claude-mem-export-v1` is rejected by public export. The source never contacts the worker or MCP server, opens the SQLite database or touches the network. The test-result source's bounded JSON loader is now shared as `load_json`. Worker/MCP reads, a SQLite snapshot mode, `tool_uses` and cross-journal duplication checks remain open.

## 0.98.0

### Minor Changes

- 15d8946: Add a read-only `api/gitea/v1` source for selected issues and pull requests of one explicitly named repository on a self-hosted Gitea instance. The selection names a canonical HTTPS instance root, `owner/repo`, the issue and PR numbers and what to capture (`comments`, `issues`, `pulls`, `reviews`); `http://` and non-canonical roots are refused, and nothing is enumerated. Identity is the instance host, port and path plus the owner/repository name and the issue/PR number or comment/review ID, so the same number on another host or repository stays distinct and a fork head keeps its own repository identity. The server version is recorded from `/api/v1/version` or marked `unknown`. Issues, PRs (base/head repository, branch and SHAs, state, draft, merged and merge commit), comments and reviews (state, commit, stale/dismissed/official) are hash-only records, and a closed issue, merged PR or approval never becomes a verified task outcome. Listings use `page`/`limit` with `Link` and `X-Total-Count`; incomplete pagination, 401/403/404/429 and spent budgets are explicit coverage states that block the checkpoint, while a missing review endpoint is an `unsupported_endpoint` gap. `ahl sources` accepts the Gitea configuration, a new `--authorization-env NAME` option or the existing `--authorization-file`, prints a `gitea_summary` on preview, and exits 3 when an import is blocked. Non-200 responses now raise `HTTPStatusError`, a `TransportError` carrying only the status code. Inline review comments, PR commits and files, timelines and CI evidence remain open.

## 0.97.0

### Minor Changes

- 969aab6: Add an offline `local_file/test-results/v1` source that imports selected JUnit XML and pytest JSON reports bound to a caller-declared full commit SHA (40 or 64 hex). Each test case becomes a hash-only `test_case_result` development-artifact record with status `passed`, `failed`, `error`, `skipped` or `unknown`, plus the native outcome label and duration when present. Conflicting, rerun, expected-failure and unrecognized outcomes stay `unknown`, and duplicate case names stay as flagged occurrences. Results are CI evidence about the declared commit only: `commit_verified` is false, causal status and independence stay unknown, no task outcome is verified, and profile `ci-test-results-v1` is rejected by public export. Hostile-input handling uses only the standard library. DOCTYPE/ENTITY and other markup declarations, non-UTF-8 encodings and NUL bytes are refused before parsing. Bounded `XMLPullParser` chunks abort early on element, depth, attribute and case limits, and pytest JSON rejects duplicate keys, non-finite numbers, deep nesting and invalid schemas. `ahl sources preview` reports a `test_results_summary`. GitHub Actions run ingestion, artifact downloads and commit joins remain open.
- Bound pre-decode memory for hostile test reports: pytest JSON nesting and container counts are screened before decoding (new `max_json_containers` limit), JUnit start tags are checked against the attribute bound before expat builds them, finished XML elements are released while parsing, and report bytes are no longer retained for the change check. Status-like JUnit testcase attributes and pytest passes with a non-passing phase now map to `unknown` instead of `passed`.

## 0.96.0

### Minor Changes

- 4525e96: Map declared skill evidence in pinned Claude Code 2.1.316 captures. A `Skill` tool call with a nonempty `skill` name adds `skill_signal: declared_invocation` to its `tool_call` event, and a `Read` of an exact `PROJECT/{.agents/skills,.claude/skills,skills}/<name>/SKILL.md` path adds `skill_signal: file_read`. Each carries a pseudonymous `skill_id` and a new `skill_signal_confidence` label (`declared_name`, `full_read_request` or `partial_read_request`); no name, path, argument or content is copied. The `skill`/`file_path` input field names are an assumption from Claude Code's public tool interface, not from the pinned SDK reference. The adapter capability is `skill_activation: False` with `skill_signal: observed_declared`. These are requests, not activation: `evaluation.skills.activation` never treats them as activated, and outcomes stay unknown. Captures without such calls keep identical events, identities, collection fingerprints and summaries. Codex adapters are unchanged.

## 0.95.2

### Patch Changes

- f5cbb36: Document which upstream ai-memory session-observation fields are normalized. Pin with tests that titles, bodies, body tool headers, extension events and unrecognized row fields never become tool names, call IDs or outcomes.

## 0.95.1

### Patch Changes

- bd2ffd7: Record the private skill invocation context (`invocation.json`, origin `skill`, `execution_authority=False`) as soon as an `ahl skills invoke` run directory exists, including runs that the configuration preflight blocks before evaluation and `--repair-contracts` runs. The receipt parity contract now requires `invocation.json` in the skill run and its absence from the CLI run. Receipts, statuses, exit codes and the `ahl improve` route are unchanged, and the context grants no authority.

## 0.95.0

### Minor Changes

- dc0d039: Add a receipt parity contract (`ahl-entry-receipt-parity-v1`, `agent_harness_lab/entry_parity.py`) between `ahl improve PROJECT` and `ahl skills invoke PROJECT`. For the same project, frozen inputs and runtime, both routes return the same exit code, stdout receipt and `workflow.json` keys and values, including status, recommendation, the `decision` block, the change plan and prerequisites. The only allowed differences are the private run directory, digests that bind run-local timing or invocation context, measured durations and remaining budget, the `origin` and `parent_run_id` given to preparation children, and the skill-only `invocation.json`. Stderr matches apart from the run directory and elapsed times, and a managed-preparation marker denies both routes with identical output. Receipts, statuses, exit codes and gates are unchanged, and the contract grants no authority.

## 0.94.1

### Patch Changes

- 54a2718: Fix the default `ahl improve` single-run `decision` block so it can never change a run's outcome. It no longer hashes the whole evaluation tree. That hash raised on routine trial-workspace symlinks (virtualenvs, `node_modules/.bin`) and turned `no_change` or `evaluation_failed` runs into `invalid_input`. The block now binds bounded `results.json` and manifest hashes, recording `unknown` when they cannot be read. A failure to build the explanation yields `{"status": "unavailable"}` and leaves the result unchanged. The block also reports `difference_outside_gate_splits` when only held-out or undeclared splits differ. It takes splits from the manifest, so a trial reporting another split counts as unknown with a `trial_split_mismatch` reason. It records `final_attempt` and `describes_final_attempt`.

## 0.94.0

### Minor Changes

- 6f14c5f: Default `ahl improve` runs now add a private `decision` block (profile `ahl-single-run-decision-disposition-v1`) to `workflow.json` after any exactly covered single-run evaluation. It explains why that evidence cannot support a recommendation: `disposition` is `insufficient_evidence` (or `invalid_evidence` when frozen inputs changed), and `next_evidence` is `requires_repeated_paired_experiment`. It reports observed per-split pair counts, keeping non-pass/fail outcomes unknown, and labels the observed pattern without diagnosing it. It also lists the unmet reasons: one repeat per task and arm, no frozen plan, a descriptive profile, unverified roots, isolation qualification from the live prerequisite scope and unverified mandatory certification prerequisites. It binds the latest attempt's evaluation, manifest, baseline and candidate hashes. Statuses, exit codes, the `recommendation` string, `application_eligible`, `automatic_promotion` and every existing gate are unchanged, all authority fields stay false, and public benchmark export rejects the profile.

## 0.93.0

### Minor Changes

- 05bbc19: Add `sources.memory_provenance.bind_provenance`, an offline API that relates declared `Handoff` and `Workstream` concept records in an authorized ai-memory OKF bundle to the session and page records already imported from that bundle. Links bind only on exact identifiers inside the declared project and workspace scope, and only while the bundle still equals the journal's latest checkpoint. They become `candidate` `JoinReceipt`s with the new `handoff_from_session`, `memory_links_session` and `memory_links_page` relations. Missing, ambiguous, cross-scope, self-referencing and malformed links stay `unlinked` with reasons. Duplicate or invalid record identifiers emit no links. Each record's `created_at` becomes a `TemporalFacet` knowledge time, and naive or missing times stay unknown. Upstream ai-memory documents no OKF handoff or workstream type, so the shape is caller-declared and reported as such. Reports hold fingerprints, receipts and counts only, never bodies, identifiers or paths. They write nothing, claim no delivery, injection, native session correlation or independence, and are rejected by public benchmark export.

## 0.92.1

### Patch Changes

- 6056c90: Correct how declared Claude source order is reported and attributed. A case whose records span files has unknown capture order, but valid strictly increasing timestamps can still order it, so the receipt now separates `cross_segment_unordered_cases` from `cross_segment_timestamp_ordered_cases`. Recurrence and matching coverage report `cross_file_capture_order_unknown_cases` and `cross_file_unordered_cases` instead of `cross_file_cases`, and the Markdown report states both counts. The `claude-native-order-v1` profile is accepted only on pinned `claude-jsonl-2.1.316` Claude records. The `source_order` summary records `declared_by: native_adapter` for the pinned adapter and `declared_by: caller` for normalized ledgers such as exported `events.v2.jsonl` files. The collection fingerprint now leaves out the source-order fields only for the pinned adapter; for caller-supplied ledgers it includes them, so a ledger that changes only its subordinals changes the fingerprint. Selection and output are unchanged for inputs without these fields.

## 0.92.0

### Minor Changes

- 629beaf: Add a versioned within-line source order to pinned Claude Code 2.1.316 captures. Several events from one native line (content blocks plus response usage/stop facets) used to share one `capture_order`, so method selection excluded those cases. Each event now also records `source_order_profile: "claude-native-order-v1"`, `source_suborder` (the content-array position, with usage and stop facets after the line's blocks) and `source_order_segment` (the physical file). Within one file and profile, method selection treats a strictly increasing `(capture_order, source_suborder)` as declared capture order. It reports these cases in `method_selection.inputs.source_order` and in the recurrence and matching coverage, and lists ties without a usable subordinal and cases that span files as still unordered. Records spanning files of a project-root journal stay unordered even when their offset ordinals increase. The subordinal is not execution or causal order and adds no outcome or independence label. Event IDs, journal record identities and revisions, collection fingerprints and duplicate-UUID checks ignore the new fields, so existing values are unchanged. Inputs without the fields keep identical analysis output and receipts. The schema rejects partial declarations and unknown profiles.

## 0.91.1

### Patch Changes

- 7a98385: Fix `agent_harness_lab.optimization.router.run_queue` evaluating `tool_adapter` mechanisms without adapter authorization. The queue now checks each record's component through `route()`, sharing the held dispositions used by `dispositions`. An unauthorized adapter record is deferred as `adapter_route_not_authorized`: its evaluation callback is not invoked and no budget is charged. Pass `authorized_adapters=True` to evaluate adapter routes. Queues without adapter routes keep the same order, deduplication, budget charges and outcomes.

## 0.91.0

### Minor Changes

- 737463a: Add `agent_harness_lab.diagnostics.mechanisms.from_proposal`, which admits untrusted proposer `mechanisms`/`falsifiers` JSON as unverified `MechanismRecord`s. It is pure and total over the proposal and returns a private `proposer-mechanism-admission-v1` receipt with each admitted entry (`proposed_unverified`, falsifier attached per mechanism) and every rejected location with a reason: malformed or unknown fields, authority claims, components or severities outside the router vocabulary, citations outside the controller's evidence allowlist, duplicate or contradictory mechanisms, several distinct falsifiers, and explicit, reported count/text bounds (`None` means unlimited; oversized input is rejected, never truncated). Admitted records keep disposition `proposed` and the unreviewed `insufficient_evidence` component. Add `agent_harness_lab.optimization.router.dispositions`, a deterministic plan of queue dispositions from separately reviewed routes that neither evaluates nor charges the budget and never yields validated or recommended. Both profiles are rejected by public export. `ahl improve` behavior is unchanged.

## 0.90.0

### Minor Changes

- 1eaebba: Add `agent_harness_lab.sources.temporal`, an offline view of which imported knowledge records were in force at a given instant, based on what each record declares. A `TemporalFacet` records a revision's knowledge time, declared validity interval, decision status and explicit supersessions. `resolve` reports `in_force`, `superseded`, `not_yet_valid`, `expired`, `not_adopted` or `unknown` with reasons, and `resolve_store` binds facets to one validated source journal and its revision edges. The default historical replay ignores corrections first recorded after the instant; `as_known_now` is an explicit retrospective view. Missing, unparseable or timezone-less times, supersession cycles, untied revisions and competing successors are reported as unknown instead of being resolved. Results are descriptive and private: they establish no truth or authority, and public export rejects the `knowledge-temporal-v1` profile. Existing record and journal fingerprints are unchanged.

## 0.89.7

### Patch Changes

- 51f1553: Analysis now holds less state per event. The recurring-sequence suffix automaton keeps its lengths, links and positions in parallel arrays, stores a single outgoing transition as a pair instead of a dict, releases transitions before counting roots, and keeps only each state's root count rather than a set for every state. Event references stay `(case_id, event_id)` pairs until they are emitted as evidence, observations replayed for method selection are value tuples instead of dicts, and cases whose capture order and timestamps have both become unusable drop their stored events because they can no longer be selected. Observation cache entries are tuples too. On a synthetic 192k-event corpus, peak traced memory fell from 2.3 KB to 0.6 KB per event. `analyze()`, `report()` and `ahl analyze` outputs, ordering, counts, findings and receipts are byte-identical.

## 0.89.6

### Patch Changes

- 713b33e: The evaluation runner now uses less peak memory. The input `digest` hashes each file through one reused 1 MiB buffer, so it no longer holds two copies of every file. `trace_result` classifies the agent stream in one pass and keeps only the flags, counts and usage it needs, not every parsed event. `results.json` is written with `json.dump` to a temporary sibling that replaces the file once complete, so the runner no longer builds the whole document as a string after every trial, and a serialization error still leaves the previous `results.json` in place. Digests, trace outcomes, `results.json` bytes, file modes and errors are unchanged.

## 0.89.5

### Patch Changes

- 43b8bfa: A source metadata cache with a byte limit no longer serializes the whole cache to check that limit before each commit. The new `atomic_json_size` helper counts the bytes `atomic_json` writes from the same encoder stream and stops once the limit is exceeded, so the check holds one chunk at a time instead of a string and a bytes copy of the cache. Ingest takes record identities from the records already validated on read instead of parsing each one again, keeps one dictionary per newly imported record, and checks metadata and graph references against the identity index without copying it into sets. The cache file format, the written bytes, the byte and record limits and every error message are unchanged.

## 0.89.4

### Patch Changes

- 1e2e9ae: Reads that only hash, size or compare a file now hold one chunk at a time instead of the whole file. New `regular_sha256`, `regular_size` and `regular_equal` helpers apply the same regular-file, symlink, single-link and byte-limit checks as `read_regular`. They are used for lineage store snapshots and the cache re-check, the normalized export readback, the closed source pin, correction, revision and oracle byte accounting, and the smaller manifest and receipt hashes. The benchmark input digest and the sandbox binary digest use `hashlib.file_digest`. Derivation snapshot pins feed `repr` into the hash in pieces, so they no longer build an escaped copy of every file. Digests, pins, error messages, limits and ordering are unchanged.

## 0.89.3

### Patch Changes

- 6d40b18: Native Codex and Claude captures use less peak memory. Decoded rows are released as soon as they are correlated instead of staying alive next to the normalized events, discovery drops its merge and conflict tables before building snapshots, pinned `collect` lets analysis free each event once it has been consumed, and the Claude projection sorts in place. Events still become visible only after the capture is re-verified. Records, summaries, digests, snapshots and journal bytes are unchanged.

## 0.89.2

### Patch Changes

- 48d3c62: The evaluation runner now splits agent JSON Lines traces on line feeds only, tolerating CRLF endings. A record whose string contains a raw U+2028, U+2029 or U+0085 parses as one record instead of being reported as `invalid_trace`, and U+000B, U+000C and U+001C to U+001E are no longer treated as record boundaries. Traces without those characters are classified exactly as before.

## 0.89.1

### Patch Changes

- 18790e0: Local Git capture now copies packfiles, pack indexes and loose objects into its private view in 1 MiB chunks, and hashes commit binary patches, object read-backs and the trusted Git binary incrementally. Memory no longer grows with the largest pack or patch: on a synthetic 128 MiB packed blob, peak traced Python allocation fell from about 350 MiB to about 2 MiB. Snapshots, summaries, digests, records and journal bytes are byte-identical, and the existing stamp, size, output and binary bounds and their errors are unchanged.

## 0.89.0

### Minor Changes

- 194eee2: Add a frozen schema v2 multi-class diagnostic triage policy in `agent_harness_lab.diagnostics.triage_policy`. Validation reports a root-grouped class-wise confusion matrix, per-class TP/FP/FN/TN with abstentions, abstention reasons, a label-free review queue bounded by the declared review capacity, explicit per-error-type costs, and severe misses as a separate count with hashed root IDs. It never selects thresholds. It refuses thresholds that are not human-preregistered and roots listed as fitting, calibration or threshold-tuning roots. Results stay `rejected` or `insufficient_evidence`, descriptive only, and private to the benchmark exporter. Schema v1 binary policy output is unchanged.

## 0.88.0

### Minor Changes

- 97f0204: Bind a closed live controller attempt's checked harness input tree to a clean local-Git `HarnessSnapshot` captured earlier in the same process from the same checkout location. The private receipt is `verified` only on an exact match, `mismatch` when the tree differs, and `unknown` for imported, late, relocated, dirty-at-capture or unowned inputs. Effective loading stays unverified, and no journal field, import label or authority is added.

## 0.87.2

### Patch Changes

- b67c104: Make the synthetic sequential history tests deterministic under host load. The fixture's 0.25-second arm and 3-second root quotas, not the 30-second history budget, were what a loaded host exhausted: a real grader subprocess timed out, the controller stopped the root as incomplete, and tests then failed with a misleading downstream error. The fixture now uses generous synthetic quotas, reports why a run did not seal (controller stop reason, journal reason, dispatched roles, trial statuses, elapsed against budget), and keeps root-quota and history-budget exhaustion covered by explicit tests that advance an injected clock. Production deadline enforcement is unchanged.

## 0.87.1

### Patch Changes

- 4dc32b6: Bound the Codex `0.166.0-v2` root walk to 128 directory levels and, by default, 250,000 visited entries with an iterative traversal; an optional `max_walk_entries` descriptor field (positive, at most 5,000,000) overrides the entry bound and is part of the selection digest only when present. Reaching a bound now reports a labelled `scan_depth`/`scan_entries` limit with an unknown `walk_limits` receipt and blocks the checkpoint instead of walking unbounded trees or crashing with a recursion error. In-bound scans are unchanged; the Claude subagent walk shares the same helper.

## 0.87.0

### Minor Changes

- 71b3721: Add an explicit bounded Claude Code `2.1.316-v2` project-root source profile. Map the declared project to the pinned reader's sanitized per-project directory inside selected roots only, admit files by native record scope, merge archive/prefix copies per session writer by native UUID, and report per-file accepted/rejected/unknown receipts without following links. The `2.1.316-v1` file profile, its identities and fingerprints are unchanged.

## 0.86.0

### Minor Changes

- 83bb4ec: Add a `diagnostic-corpus` input profile to `ahl benchmark`. It reads a digest-checked `CorpusStore.export_development` manifest, keeps the corpus fitting/development split and declared root groups, and never re-splits or admits protected partitions. Exposure-retired protected items must carry the export's retirement reference and are counted by declared partition in the report. Every report states label provenance counts; default JSONL rows are labeled `adapter_smoke` and never count as reviewed. Corpus reports are private and descriptive only, and they grant no gold-label, certification or classifier-selection authority.

## 0.85.0

### Minor Changes

- 2bdf76e: Derive the isolation element of the recommendation-only `promotion.policy.decide` API from a live qualified implementation-prerequisite scope (`prerequisite_scope`) instead of a caller boolean. A scope that is absent, lost, oversized, copied, expired or not fully qualified reports `isolation: unknown` and blocks. The legacy `isolation_verified` keyword is now declaration-only: it is recorded under `declared_prerequisites` and can no longer satisfy isolation, so decisions only become stricter. Other certification prerequisites, automatic promotion and adoption authority are unchanged.

## 0.84.0

### Minor Changes

- b67732d: Add an explicit GitHub selection v6 creation-time window for conversation and inline review comments, and record previously present in-window comments missing from a complete recapture as unconfirmed `deleted_or_unobservable` tombstones; a comment listed again after a tombstone becomes a new present revision bound to it. Windows are validated and fingerprinted; failed or truncated captures produce no tombstones; earlier selection versions keep their fingerprints and behavior.

## 0.83.0

### Minor Changes

- e4ce919: `ahl experiment --preflight` now reports a descriptive `precision-sample-size-v1` plan: the minimum total of independent roots, with one sufficient allocation across families, that the frozen weighted-root Hoeffding method needs to meet the plan's half-width target and criteria, or an explicit infeasible reason for the task cap, trial ceiling, frozen cohort membership or a numerically unrepresentable target or alpha. Repeats never count as roots, and the plan never changes budgets, banks or adoption.

## 0.82.0

### Minor Changes

- ab3cf49: Add a declared Claude Code 2.1.317 project memory inventory to offline Git captures. It fingerprints root and nested `CLAUDE.md`, `.claude/CLAUDE.md` and `CLAUDE.local.md` files, plus bounded `@path` imports up to the documented four hops, with missing, cyclic, external, out-of-cwd, depth-limited and Markdown-ambiguous imports flagged explicitly and unresolved references aggregated per importing file. AGENTS.md shadowing is labelled as resting on the assumed default setting. Rules, on-demand subdirectory files and managed or user memory stay unknown, observed loading stays unknown, and nothing outside the checkout is read.

## 0.81.0

### Minor Changes

- 0c4dd72: Add an offline Git/GitHub commit join over cached checkpoints. It keys on the declared GitHub repository fingerprint plus the exact full lowercase SHA, reports sources without a shared repository identity as unlinked, force-pushed commits as stale and missing identity as unknown, and emits only a private candidate receipt with no outcome or authority.

## 0.80.0

### Minor Changes

- cf21240: Add signed closed-input delegation for conditional final-bank requalification: `ahl bank-review trust-delegation-reviewers`, `allocate-delegation` and `prepare-delegation` prepare an unsigned request for an external reviewer, and a live, process-bound closed domain joins each owned construction stage to its observed inputs, native completions and publication. Renewal issues one consumed-before-reservation capability and never refunds it. Focus, source context, memory and incident inputs are rejected under this profile, and its private profiles are excluded from public benchmark export. Provider identity, pretraining and external exposure stay unknown; no certification, application or adoption authority is granted.

## 0.79.0

### Minor Changes

- ec8245f: Route installed harness self-improvement skill invocations through the existing project controller and preserve its configuration, authorization, budget and completion contract. Deny accidental nested controller or trial entry from managed preparation children.

## 0.78.0

### Minor Changes

- 325b2c6: Configure existing controlled Responses settings and bounded worker references once in ahl.json, then resolve them through plain improvement and watch. Preserve offline policy, explicit overrides and legacy runtime shapes; report local readiness without authenticating or launching a runtime, and stop further transport when admitted references change.

## 0.77.0

### Minor Changes

- 6d77ddd: Bind structural and behavioral change proposals to one immutable private review contract, with exact file inventories and a shared identity carried into guarded structural application receipts.

## 0.76.19

### Patch Changes

- 9c46288: Enforce the workflow prerequisite receipt bound on every save: measure the cached compact canonical encoding, discard oversized receipts, stop later admissions and report the encoding with the counted bytes.

## 0.76.18

### Patch Changes

- a52d494: Report a committed contract repair truthfully when recording its result fails or is interrupted: read back the journal and exact expected inventory, keep the deployment and rollback identity, and require intervention when the target changed.

## 0.76.17

### Patch Changes

- fca4a15: Run existing local lexical retrieval in analysis when a reviewed-declaration corpus and query are explicitly supplied; retain private untrusted results and actual method receipts.

## 0.76.16

### Patch Changes

- 3b7c194: Select supported analysis interpretations from structural evidence prerequisites and report complementary methods with shared-input dependence and unqualified raw outputs.

## 0.76.15

### Patch Changes

- fd1ee23: Run shared directly-follows process mining during analyze and improve, expose executed methods and evidence coverage in private receipts, and report aggregate progress on stderr. Add the analysis alias while preserving JSON stdout and behavioral application gates.

## 0.76.14

### Patch Changes

- Expose authenticated fixed experiment schedules for private inspection without changing evaluation authority.

## 0.76.13

### Patch Changes

- Report authenticated fixed experiment history coverage without treating unsealed progress as evidence.

## 0.76.12

### Patch Changes

- cd63e89: Expose the selected executor's controller-observed harness input digest in private live source rechecks, preserving unknown effective loading and replay boundaries.

## 0.76.11

### Patch Changes

- 4d08f26: Stop further controlled inference after a grader permission audit becomes violated or unknown, preserving separate artifact outcomes and existing schedule records.

## 0.76.10

### Patch Changes

- 81fcaa1: Reject incomplete sentence-embedding input coverage before encoding through a checked unprompted Transformer and Pooling pipeline. Preserve saved encoder and real model context limits without silently scoring truncated text or inventing chunk aggregation.

## 0.76.9

### Patch Changes

- 5119c78: Retain all extracted TF-IDF training features and reject unsupported or exceeded NLI model contexts instead of silently truncating evidence or hypotheses. Long inputs still require a local model with sufficient supported capacity.

## 0.76.8

### Patch Changes

- 336047b: Read every classifier benchmark example and complete evidence text by default, with an optional explicit user-set example limit. Preserve malformed-input and split validation.

## 0.76.7

### Patch Changes

- 8404487: Evaluate explicit frozen incident-triage policies on held-out declared roots with class-wise errors, abstentions and policy-specific decisions. Preserve unverified independence and label authority; descriptive classifier accuracy does not grant certification.

## 0.76.6

### Patch Changes

- f85eed6: Use explicitly pinned project task banks for a single cooperative improvement comparison, respecting the shared preparation/trial budget and preserving recommendation-only results.

## 0.76.5

### Patch Changes

- e904932: Analyze an explicitly scoped, pinned ai-memory session through paginated read-only MCP, with faithful lifecycle activity and explicit diagnostic coverage and snapshot limitations.

## 0.76.4

### Patch Changes

- 422e6a5: Report privacy-safe collection stages and evidence counts on stderr while preserving JSON receipts on stdout.

## 0.76.3

### Patch Changes

- 6e69595: Recognize ai-memory pre/post tool hooks as call/result activity while preserving unknown tool identities and outcomes when structured metadata is absent.

## 0.76.2

### Patch Changes

- 04e2601: Use one Python 3.14 CI version and collect both test suites with parallel pytest workers, including installed-layout checks. Keep pytest tooling in optional test dependencies.

## 0.76.1

### Patch Changes

- Remove implicit analysis size, read, retention and reporting ceilings; preserve explicit caller limits, scope checks, private metadata handling and truthful upstream incompleteness. Admit complete read-only preparation inputs while retaining controlled execution and adoption safeguards.
- Explain command inputs, outputs, defaults and side effects throughout CLI help, and distinguish proposer-declined, unchanged-candidate and unsupported-evaluation no-change outcomes.

## 0.76.0

### Minor Changes

- 3b5cef1: Add an opt-in root AGENTS instruction protocol that injects frozen content into actual controlled Responses requests and binds owned request facts to worker and comparison custody. Keep model identity, semantic adherence, certification and adoption authority unverified.

## 0.75.0

### Minor Changes

- 668b273: Persist realized comparison schedules and bind reserved inference checkpoints to the actual issuing process, role, trial and cumulative budget before transport. Preserve spent reservations on interruption, reject copied or inherited clients, and keep cold resume and provider reconciliation unsupported.

## 0.74.0

### Minor Changes

- 65c2d18: Connect controlled improve and watch to an explicitly selected private evaluation store. Automatically record owned proposer, author and feedback handoffs, refuse managed freshness for actual constructed scientific assets, and preserve unknown initial parentage, shared control boundaries and unmanaged defaults. Stage completion supplies no certification or adoption authority.
- 65c2d18: Bind explicitly selected construction stores to the existing repeated improvement controller. Reject stores inside private comparison inputs before metadata writes, retain immutable request and shared trial limits, and preserve unqualified single-root outcomes.

### Patch Changes

- 65c2d18: Bind owned author output once inside the actual role before returning it. Reject re-registration and later artifact rewrites before registration or external publication, retaining unresolved exposure without a refund.

## 0.73.0

### Minor Changes

- d4ef0ae: Add an opt-in fixed repeated-bank path to improve, with fresh private Responses execution custody, sealed history and verified decision receipts. Keep certification and automatic adoption unavailable.

## 0.72.0

### Minor Changes

- a77398f: Execute conditional finite-bank sequential diagnostics through fresh paired root blocks, with exact conservative inference and controller-owned inspection history. Preserve fixed-final defaults and keep scientific assumptions, adoption and future-model performance unverified.

## 0.71.0

### Minor Changes

- 8d838d6: Qualify a bounded Linux restricted-process startup protocol from authenticated worker readbacks and owned native completions. Reject audited workflow recommendations with missing facts while keeping full certification and model identity unverified.

## 0.70.0

### Minor Changes

- 4658ab1: Report bounded implementation prerequisites from the public controlled workflow's actual owned worker and fresh-grader receipts. Keep certification authority unverified, permission violations visible and automatic promotion disabled.

## 0.69.0

### Minor Changes

- bf1ff81: Add purpose-specific signed final-bank review with actual native control audits and conditional qualification consumed by protected diagnostic access. Preserve explicit external-exposure unknowns and the remaining certification and adoption gates.

## 0.68.0

### Minor Changes

- e289aae: Add optional offline OpenSSH key approvals to private regression review under an explicitly installed host public-key policy. Bind approvals to frozen case evidence and current policy, preserve unsigned review compatibility and historical verdicts on revocation, and retain development-only admission without scientific certification.

## 0.67.0

### Minor Changes

- 14eb7d8: Report exact frozen-plan root-level precision before repeated execution, with an optional pinned half-width target that blocks infeasible dispatch without changing legacy plan identities or fixed-final inference.

## 0.66.0

### Minor Changes

- d6efb7a: Add an explicit owned development-variant lane using existing controlled authoring and the access ledger. Bind actual input/output bytes, preserve conservative may-derived exposure through transitive variants, and block managed freshness while construction is pending or unresolved. Raw unconfigured authoring remains outside this lane; no independence or certification authority is introduced.

### Patch Changes

- f1b048c: Bind owned author output once inside the actual role before returning it. Reject re-registration and later artifact rewrites before registration or external publication, retaining unresolved exposure without a refund.

## 0.65.0

### Minor Changes

- 1d686ac: Resolve project runtime, harness scope and budgets before improvement or monitoring, and emit private operation-level change plans. Add explicitly requested minimal skill-header BOM repairs with verified journaled application and public rollback. Recheck configuration and deadlines at mutation checkpoints, safely recover interrupted writes, preserve foreign edits, and prevent inherited child cleanup from releasing the parent's project lock. Behavioral promotion and native activation remain unverified.

## 0.64.0

### Minor Changes

- 8b18ffd: Add explicit data-only Promptfoo and open-source OpenAI Evals subset imports with private frozen snapshots, semantic conversion reports and unqualified regression proposals. Preserve foreign scores and references as reported claims; require separate reproduction and audited oracle evidence before existing development-bank admission.

## 0.63.0

### Minor Changes

- Add `ahl update` for release installations, retain installation locations and selected skill directories, and serialize installation transactions to keep launchers and receipts consistent. Bundle the checksum-verifying installer and document one-line installation.
- 2bef4b9: Capture explicitly selected controller sources from actual pinned offline workers and fresh artifact graders. Exact live capabilities support bounded runtime and grader-attempt projections; private journals preserve declared metadata and candidate relationships without replaying verification from serialized claims.

### Patch Changes

- Make installation and project usage prominent in the README and document newcomer guidance from public sources.
- Use focused bug and feature issue forms and a shorter pull request template with explicit verification and privacy guidance.
- Keep managed access retirement and case publication under one store-writer lock so a competing writer cannot strand the winning reservation before dispatch.
- b5a0c1b: Bind optional live source receipts to the existing permission monitor's privately owned launch and wire completion. Preserve declared journal replay, exact grader command and independent permission qualification. Retire source-session authority on normal and exceptional exit, including saved Python-context reuse, and bind live authority to its issuing process.

## 0.62.0

### Minor Changes

- 4f13fdd: Connect private one-shot protected-diagnostic reservations and durable exposure accounting to actual controller dispatch. Preserve unverified qualification, reject unsupported certification claims, and refuse known retired-asset reuse without preventing ordinary development comparisons.

### Patch Changes

- f2516f7: Clarify permission-audit inference stopping: proposer, evaluator-author and executor command failures stop continuation; grader audit failures block final qualification while remaining trials can still run.

## 0.61.0

### Minor Changes

- 3941676: Add an opt-in Linux x86_64 permission-result audit for pinned, quota-backed isolated workers, with private bounded observations and qualification gates separate from artifact outcomes.

## 0.60.1

### Patch Changes

- d5c2884: Separate task-bank review declarations from certification authority. Keep structural validation and descriptive export available without falsely marking self-labeled banks certification-eligible or their roots verified independent.

## 0.60.0

### Minor Changes

- 290366c: Add opt-in hash-only ai-memory MCP selected-page captures through the existing source registry and journal, with shared bounds, scoped readbacks and explicitly partial retrieved-context coverage.

## 0.59.1

### Patch Changes

- 74b90cf: Reject observed payload or declaration changes during normalized local export capture before advancing source checkpoints. Readbacks recheck scope and enablement before opening the payload, preserve stable v1–v3 snapshot identities, and make no complete-history or execution-authority claim.
- 74857fe: Run the existing wheel and archive validation tasks concurrently after serial package preparation, requiring both layouts to pass under the unchanged offline-packaging CI job.

## 0.59.0

### Minor Changes

- 408e5d9: Add a bounded private diagnostic annotation corpus API with immutable review journals, blinded packets, disagreement/adjudication history, stale-client protection, protected-split alias checks and explicit exposure retirement. Exported annotations remain operator-attested declarations without gold-label, classifier-selection or executable task-outcome authority.

## 0.58.0

### Minor Changes

- Add frozen, bounded trajectory assertions over controller requests, denials, dispatches and observed results. Combine three-valued action compliance with independent artifact grades, retain critical violations and unknown required evidence, and expose private descriptive reports without reconstructing controller authority from saved JSON.

## 0.57.0

### Minor Changes

- Retain bounded private assistant text and refusal observations separately from tool actions, with explicit protocol, quota, omission and visibility metadata. Preserve malformed or denied-response observations without treating text as task success or proof of external delivery. Enforce UTF-8 retention bounds and mark lossy invalid-Unicode observations unknown. Keep execution quotas, worker policy and automatic-adoption restrictions unchanged.

## 0.56.0

### Minor Changes

- Execute reviewed corrected-oracle qualification before rerunning preservation comparisons. Freeze original harness inputs, preserve prior cohort membership and rules, run fresh historical-pass and repaired-case phases, bind actual sealed evidence into a new cohort manifest, then execute both original comparison arms under the corrected oracle. Retain interrupted attempts and historical evidence after revocation, reject input overlap before writes, enforce aggregate limits and one deadline, and block public export of private qualification records. Preserve version-1 rerun compatibility and recommendation-only behavior.

## 0.55.0

### Minor Changes

- Add opt-in guarded development search using actual controller executions and freshly verified preservation receipts. Bind authorized patches to prepared harness identities, preserve charges and genuine run custody across interruption, revalidate cached results and require fresh paired confirmation before a development recommendation for review. Enforce early input-entry limits and deadlines through final verification. Keep callback results unverified and certification, automatic adoption and corrected-oracle requalification disabled.

## 0.54.0

### Minor Changes

- Generate private JSON, Markdown and HTML reports from freshly verified controller receipt references. Retain qualification provenance, preservation endpoints, losses and recoveries, intervals, assumptions and unknown observations. Recheck current authority before writing output, escape untrusted report content and refuse public export regardless of publication labels. Keep optimization integration, corrected-oracle requalification and adoption authority pending.

## 0.53.0

### Minor Changes

- Persist bounded private analysis receipts bound to current controller evidence, frozen qualification, paired analysis and the analysis engine. Reopen authority and recompute results when verifying a receipt, with explicit regeneration after engine changes. Add receipt creation and verification CLI commands and prevent controller/cohort data from being publicly exported through spoofed publication labels. Receipts confer no adoption authority; optimization/report integration and corrected-oracle requalification remain pending.

## 0.52.0

### Minor Changes

- Add conditional paired-root preservation endpoints and descriptive loss/recovery reporting for frozen cohorts. Bind numeric criteria to exact manifest bytes and allocate error across primary, family and required cohort claims. Preserve missing observations, critical-invariant vetoes and legacy plan behavior. Keep cohort-enabled promotion blocked pending bound decision and optimization receipts.

## 0.51.0

### Minor Changes

- Freeze preservation-cohort membership from reviewed prior controller executions and bind it to optional experiment plans and private history. Preserve legacy plan digests and trial IDs, enforce current task/oracle and exposure checks before dispatch, and keep favorable cohort decisions blocked while preservation analysis and decision-receipt integration remain pending.

## 0.50.0

### Minor Changes

- Add an exposed paired adversarial development bank with separate completion and final-artifact effect grading. Bind frozen behavior policies into private experiment history, reject verified critical candidate effects, and block recommendations when required observations are unknown. Preserve legacy history interpretation and reject protected-split relabelling of public development policies.

## 0.49.0

### Minor Changes

- Record bounded private controller observations for Responses tool requests and results, including denied requests and missing visibility. Preserve existing execution quotas and offline history admission; observations alone do not establish safe behavior.

## 0.48.0

### Minor Changes

- Apply reviewed grader corrections to immutable private bank revisions, preserving original approval and revocation chains and durably invalidating the old oracle first. Execute fresh complete baseline/candidate reruns from recorded plans under the same pinned runtime and one deadline; retain interrupted attempts, exact generated run identities and honest legacy identity limits. Add explicit apply/rerun commands, historical-plan inspection, subset export and real source/installed sandbox controls. Keep certification, native identity, causal benefit and automatic promotion unqualified or disabled.

## 0.47.0

### Minor Changes

- 4010413: Bind controlled-bank comparisons to actual current bank approval, selected task policy, materialized fixture identities and grader versions. Recheck inherited revocations through execution and guarded analysis, preserve legacy unbound history bytes, and retain immutable evidence when authority becomes unavailable. Validate the boundary with native controls and real pinned replay/admission/comparison workers; correction application remains separate work.

## 0.46.1

### Patch Changes

- Fix task-bank exports to relative output directories by using one absolute destination for fixtures and grader controls. Reject parent traversal before creating output, preserve existing destinations and retain symlink/source-overlap checks.

## 0.46.0

### Minor Changes

- Add private frozen grader-correction proposals, controlled old/replacement audits and explicit operator artifact review. Preserve failed and retryable observations, reject forged or changed evidence, and keep grading defects separate from historical task failure. Reuse the existing audit core and retain bank/root/exposure metadata; approved immutable bank replacement remains separate work.

## 0.45.0

### Minor Changes

- Add private controller-owned history for actual pinned offline comparisons and monotone quarantine of shared grader dependencies. Preserve sealed historical evidence, invalidate affected comparisons across task subsets, reject incomplete or forged results, and require current oracle history for certification promotion. Retain legacy mathematical analysis with unknown validity. Positive grader correction approval and immutable bank replacement remain separate work.

## 0.44.1

### Patch Changes

- Bind repeated experiment plans to the actual complete grader bundles, grading arguments and artifact selection before execution. Changed oracles require a new plan and fresh baseline/candidate trial identities. Preserve descriptive legacy manifests; expose a Task command for computing the oracle pin. Historical comparison invalidation remains separate work.

## 0.44.0

### Minor Changes

- Add explicit private admission of controlled, operator-reviewed regression cases into immutable development-bank revisions. Preserve sealed raw/materialized evidence and external grader controls, bind accepted markers and inherited revocation, reject stale/duplicate/orphaned admissions, and retain legacy bank behavior. Native provenance and independent roots remain unverified; oracle correction and comparison invalidation remain separate work.

## 0.43.0

### Minor Changes

- Add private operator-attested source-lineage review over exact scoped cache snapshots, with immutable decisions, stale-cache handling, conservative components and explicit independence/derivation conflicts. Reuse regression journal persistence without changing its event bytes. Keep native freshness, independent roots, task outcomes and bank eligibility unverified.

## 0.42.0

### Minor Changes

- Add versioned bounded lexical grouping receipts and fixture/prompt exposure checks to task-bank validation. Detect normalized copies under distinct declared roots, preserve negation and ordering, reject ambiguous JSON, freeze grouping revisions in exported manifests and keep lineage/independent-root claims unverified.

## 0.41.0

### Minor Changes

- Add a private controller-owned regression review lifecycle with exact declaration copies, real offline reproduction, sealed grader/artifact evidence and event-bound operator attestations. Preserve interrupted and unqualified attempts, reject stale/self/session-only positive reviews, quarantine tampered evidence, and bound journal capacity and encoded events before dispatch or writes. Keep bank admission, publication, authenticated independence and historical verification disabled or unestablished.

## 0.40.0

### Minor Changes

- Add explicit offline regression replay over hash-bound harness, configuration, memory and recorded task-start snapshots. Audit draft controls, then compare recorded/minimized fixtures with fresh A/A and A/B workspaces under one absolute deadline and fixed resource profile. Retain graded outcomes, artifact hashes, earlier-valid evidence and distinct instability/defect dispositions in private descriptive receipts without authenticating history, establishing causality or admitting tasks automatically.

## 0.39.0

### Minor Changes

- Audit explicitly supplied regression drafts against frozen broken, partial, complete, alternative-valid and superficial artifact controls in the offline sandbox. Bind proposal/task/control hashes and runtime identity, require aggregate resource profiles, and retain private typed receipts under one parent deadline. Keep historical reproduction, independent review, bank admission and automatic promotion unverified or disabled.

## 0.38.0

### Minor Changes

- Add a bounded regression reproduction proposal validator and read-only CLI. Record exact declared snapshot/source identities, preserve missing evidence and distinguish task failures from recovered errors and environment/grader defects. Receipts never verify reproduction, admit tasks, authorize publication or promote changes automatically.

## 0.37.0

### Minor Changes

- Extend explicit Responses execution to controlled improve/watch preparation roles. Give proposer and evaluator author separate minimal views and fresh histories, preserve one client/budget through paired trials and refinement, publish complete bounded authored trees atomically, and derive/freeze grader commands in the controller. Persist request reservations and ambiguous failures without native fallback. Keep recommendation-only outcomes and unverified model/lineage qualification.

## 0.36.0

### Minor Changes

- Add an explicit controller-owned Responses executor for prepared paired evaluations. Keep credentials outside offline workers, require pinned-image/cgroup/storage profiles, preserve bounded working state in controller memory between commands, enforce shared request/tool/deadline caps, and regrade final allowlisted artifacts in fresh namespaces. Synthetic transport and real-kernel state controls validate the boundary; full proposer/evaluator orchestration, live API validation and automatic promotion remain pending.

## 0.35.1

### Patch Changes

- Charge evaluator input/configuration preparation to the whole-run budget and preserve the original improve deadline across trial-stage dispatch. An expired parent or preparation budget prevents runtime probes and model launches; inherited deadlines can only narrow existing caps.

## 0.35.0

### Minor Changes

- Add opt-in offline artifact grading for cooperative Codex and Claude evaluations and improve/watch workflows. Freeze complete grader bundles before controls, require typed outcomes and declared artifacts, block unavailable boundaries before agent execution, and forward resource/image selections to both control and trial graders. Native agents remain cooperative and automatic promotion stays disabled.

## 0.34.0

### Minor Changes

- Connect explicitly selected Claude native files to private source journals with exact row revision history, declared execution metadata, message membership and current-only relationship rechecks. Share bounded native journal machinery with Codex while preserving its preview hashes, block partial/failed checkpoints, and keep derived facets and unverified execution claims distinct.

## 0.33.0

### Minor Changes

- Add an explicit pinned Claude Code 2.1.316 native file profile with scoped writers, private block/message metadata, parallel tool correlation, compaction coverage and conservative response usage. Share guarded JSONL boundaries with Codex, enforce expansion limits before allocation, preserve duplicate UUID idempotence, and withhold conflicting or incomplete native response facets.

## 0.32.0

### Minor Changes

- Journal explicitly scoped Codex roots through the shared bounded scanner, preserving per-thread membership and exact native revision history across active/archive copies. Block incomplete root checkpoints and conflicting native claims, including file-local suppressed usage ordinals, while retaining ordinary metadata-only telemetry and unknown execution outcomes.

## 0.31.0

### Minor Changes

- Add revision-bound native Codex session membership and unambiguous tool-result relationships. Recheck only through the built-in scoped reader, reject partial files and forged proof sources, preserve stale/conflicted links and unknown execution identity, and leave journals unchanged.

## 0.30.0

### Minor Changes

- Connect explicitly selected native Codex captures to shared source journals with exact revision history, declared execution metadata, coverage and checkpoint membership. Keep partial-tail previews visible while blocking their import, preserve old model declarations and derived coverage identities, and revalidate scoped selections through the full bounded capture lifecycle.

## 0.29.0

### Minor Changes

- Add explicit bounded native Codex source-root and exact thread selection with visible scan/capture limits. Filter headers before full reads, merge archive/prefix duplicates before correlation, and deduplicate response usage without hiding ordinal conflicts. Preserve unknown lineage and outcomes, shared read budgets, private paths and unchanged default discovery.

## 0.28.0

### Minor Changes

- Add an explicit Codex 0.166.0 rollout profile for private v2 telemetry. Pin the public wire schema, validate project/version/physical history boundaries, preserve partial tails and unknown execution settings, fingerprint private metadata, and count only deduplicated own-response usage. Keep default discovery and legacy adapters unchanged.

## 0.27.0

### Minor Changes

- Add explicit read-only relationship rechecks for the built-in local Git v2 reader. Verify exact current captured relationships while preserving stale revisions, missing identities, conflicts, reference-only targets and unknown execution loading. Share comparison logic with GitHub without changing its reader admission or report contract; leave sources and journals unchanged.

## 0.26.0

### Minor Changes

- Add an explicit local Git v2 profile that atomically captures scoped commit/ref/harness relationships and coverage in the shared source journal. Preserve reference-only objects, dirty snapshots, shallow and capped-history gaps, unknown execution loading and old checkpoints; keep the v1 profile unchanged.

## 0.25.0

### Minor Changes

- Expose explicitly scoped private source-journal context in analyze and doctor without collecting sources or contacting services. Report declared execution identities, coverage gaps/limits and graph counts separately from telemetry and readiness prerequisites; preserve unknown target binding, independence and capture completeness. Fingerprint untrusted labels, bound summaries with explicit omissions, and leave journals unchanged, including legacy and missing-cache cases.

## 0.24.0

### Minor Changes

- Add explicit GitHub CLI configuration and a bounded live native-relationship recheck. Admit exact native source/ID/revision relationships through a fresh built-in capture, preserve stale/missing/conflicting uncertainty and unknown independence, and keep stored candidates unchanged. Probes/status remain offline; authorization is read only from an explicitly supplied file and is never persisted. Serialized proof labels cannot self-certify imported graphs or task outcomes.

## 0.23.0

### Minor Changes

- Persist bounded, revision-bound relationship claims with atomic graph/execution metadata checkpoints. Add journal v4 with read-only migration from v1–v3, normalized export v3 and an opt-in GitHub v5 graph profile. Preserve old capture hashes and historical graphs, reject foreign/dangling references and self-certified verified/reviewed labels, and keep independence unknown pending explicit relationship resolution.

## 0.22.0

### Minor Changes

- Add explicit GitHub v4 full-SHA commit selection, per-commit file provenance and a distinct commit-comment discussion type. Reuse native PR commit identities, retain exact parent/head/base/merge relationships and unknown blob identities, and reject truncated, conflicting or changing captures without advancing checkpoints. Preserve v1–v3 scopes and request sets; add an opt-in native public-commit acceptance task.

## 0.21.0

### Minor Changes

- Add an opt-in authenticated GitHub v3 review-thread profile. Bind fixed read-only GraphQL queries to checked REST repository, PR, comment and revision identities; capture native resolved/outdated states and nullable line ranges with bounded nested pagination and stable readbacks. Preserve older source scopes and requests, explicit unknowns, partial coverage and atomic failure without inferring task outcomes.

## 0.20.0

### Minor Changes

- Add an explicit v2 GitHub selection for native timeline and CI/check evidence while preserving v1 scope and requests. Bind timeline projections and issue references to native parents/identities, retain unmapped forms as partial capture, and bind check runs/statuses to the captured PR head. CI success remains process evidence rather than a verified task grade.

## 0.19.1

### Patch Changes

- Preserve an absent or null PR merge reference as unknown while retaining the reported merged state. Do not reject otherwise valid partial metadata or substitute the current head for an unavailable merge SHA.

## 0.19.0

### Minor Changes

- Add an explicit GET-only GitHub REST source for selected issue/PR metadata, conversation and inline comments, review submissions, proposed files and commit lineage. Verify repository/native parent identities, constrain pagination and capture budgets, recheck PR heads and preserve private hash-only metadata with declared partial coverage. Approvals and merges remain process evidence rather than task grades.

## 0.18.0

### Minor Changes

- Add immutable content-free execution identity and declared coverage receipts through explicit normalized export v2, preview/status and atomic journal v3. Preserve v1 exports and v1/v2 journal history, bind metadata changes to new checkpoints and keep missing/conflicted identities explicit. Current collectors reject verified execution claims rather than trusting provenance labels.

## 0.17.0

### Minor Changes

- Add an optional declared Codex project instruction inventory to offline Git captures. Fingerprint root and nested guidance, overrides, fallbacks, shadowing and task scope while preserving unknown loading and ambient state. Unsupported versions and ambiguous native truncation remain unresolved, and discovery grants no mutation authority.

## 0.16.0

### Minor Changes

- Add an explicit offline Git metadata source with bounded private object-store copies, verified object integrity and selected immutable harness-file snapshots. Record hashes instead of private paths or commit text, ignore source execution settings and remotes, and retain unknown runtime-loading and effective-configuration state.

## 0.15.0

### Minor Changes

- Allow mutable source snapshots to return to previously observed content without treating the change as a pagination cycle. Keep native revision deduplication and opaque cursor guards, and migrate metadata journals atomically to schema 2 only after a successful import.

## 0.14.0

### Minor Changes

- Add opt-in quota-backed private storage for offline sandbox workers and graders. Verify bounded work, temporary and shared-memory volumes, seed fixtures through a private directory handoff, and export only bounded declared artifacts after whole-tree cleanup. Require explicit cgroup controls, deny HugeTLB allocation through an inherited syscall policy, and keep automatic promotion disabled.

## 0.13.0

### Minor Changes

- Add opt-in SHA-256-pinned extracted runtime images to offline executors and pristine graders. Inspect a bounded private rootfs without executing image code, bind its complete content/permission/ownership/mtime/link/xattr identity, reject unsafe files and role-data overlap, and verify integrity before and after each worker. Expose explicit image flags and a Taskfile pin command; unpinned diagnostics remain labeled and automatic promotion stays disabled.

## 0.12.1

### Patch Changes

- Fix an oracle-read bypass in the starter Python grader: sandboxed submitted code now runs in a nested namespace without oracle or grader-process access. Version the frozen graders as v2 while preserving the explicitly trusted cooperative diagnostic path.

- Add opt-in native kernel canaries in a disposable foreground systemd user scope, including real role/file/network boundaries, pristine regrading, aggregate cgroup resources and offline paired evaluation. Support source, wheel and archive layouts without persistent services or changing runtime defaults. Document per-user process-limit failures and keep unsupported tests explicit; full isolation certification remains pending.

## 0.12.0

### Minor Changes

- Add opt-in delegated Linux cgroup v2 controls for offline executors and pristine graders. Verify aggregate memory/process caps and CPU bandwidth policy before launch, attach before exec, kill the whole descendant tree and require complete accounting before attestation. Missing delegation or cleanup failure never falls back to a weaker boundary. Kernel enforcement canaries require an explicit delegated host; disk quotas, inference brokering and full role isolation remain pending.

## 0.11.0

### Minor Changes

- Add an opt-in stateless JSON MCP reader for ai-memory memory_query and memory_read_page. Require explicit scope/authentication and pinned server/tool schemas, reject mutators/global queries/stateful or SSE-only responses, bound discovery and payloads, and redact failures without retries. Reuse bounded HTTPS exchange logic with the existing GET transport. Remote CLI activation and normalized MCP journal ingestion remain pending.

## 0.10.0

### Minor Changes

- Read explicitly selected extracted ai-memory OKF v0.2 project bundles with an optional YAML extra. Preserve parsed page metadata in memory, import fingerprinted contextual evidence through atomic checkpoints, and report freshness, authorship and lifecycle claims without treating summaries as execution or review proof. Reject unsafe YAML, links, special files, nested scopes and project mismatches; never read the derived database or start servers/hooks.

## 0.9.0

### Minor Changes

- Add an explicitly authorized HTTPS GET transport for source adapters with TLS verification, same-origin/path pagination, bounded pages/records/bytes, timeouts and cooperative deadlines. Reject redirects, rate limits, malformed/partial responses, cursor cycles and credential-bearing URLs without automatic retries. Provider decoders stay explicit; no remote connector is enabled by installation or discovery.

## 0.8.0

### Minor Changes

- Add explicit offline source probe, preview, import and status commands with version-gated registry dispatch. The local normalized-metadata export connector checks declared project/scope and root identity before reading bounded record data, freezes file snapshots and imports through atomic checkpoints. Default discovery enables no sources; provider APIs and native session formats remain pending.

## 0.7.0

### Minor Changes

- Add a bounded private metadata journal with atomic record/checkpoint commits, source-scoped revision idempotency, preserved tombstones and explicit supersession claims. Reject stale or cyclic cursors, conflicting revisions and cross-project cache use; report ambiguous filesystem commits for inspection. Keep unknown capture and grading authority unchanged. Centralize reusable development commands in Taskfile and replace standalone packaging smoke commands with native unittest cases shared by source, wheel and archive layouts.

## 0.6.0

### Minor Changes

- Migrate the zero-clone staged pre-commit gate to Lefthook. Explicit guarded hook installation preserves foreign hooks and migrates the repository's legacy hook path; automatic npm lifecycle installation is disabled.
- Install Lefthook explicitly in release automation and run feature CI once per pull request, retaining all required checks and main-branch validation.

- Define strict metadata-only source, evidence and import-receipt contracts and an explicit version-gated capability registry. Preserve separate evidence planes and unknown provenance; discovery performs no source reads, plugin imports or network calls. Production connectors and checkpoint persistence remain pending.

## 0.5.1

### Patch Changes

- Keep doctor readiness checks limited to bank metadata, explicitly report unverified fixture/oracle contents, and block unsupported filesystem capabilities without mutation. Preserve full bank integrity verification for audits and evaluation, and reject unsafe or malformed bank files with bounded reads.

## 0.5.0

### Minor Changes

- 5508681: Add explicit project configuration to evaluate. Validate requested tasks, fixtures
  and oracle bundles against the configured bank, narrow harness/runtime/resource
  scope, record private effective settings and invalidate changed configuration.
  Unsupported profiles block execution. Configuration stays opt-in and existing
  invocation syntax remains compatible.
  Freeze evaluation inputs before runtime version queries, and stop dispatch when
  those queries or later work change frozen input contents or configured file modes.

## 0.4.0

### Minor Changes

- d299507: Add explicit offline fixture-command execution to paired evaluations. Executors
  receive only their fresh fixture and selected read-only harness; a separate
  offline grader evaluates bounded artifact copies with a pristine oracle bundle.
  Unsupported sandbox hosts block without host fallback. Export artifact allowlists
  with task-bank manifests. This mode makes no model calls or automatic promotions.
- 9c19d25: Add offline doctor checks, strict project configuration and preview-first init.
  Creation is explicit, atomic and exclusive; diagnostics omit private file contents
  and keep authentication and full isolation unverified. Configuration consumption
  is currently limited to doctor/init and does not authorize runtime execution.

### Patch Changes

- 0544449: Add opt-in offline sandbox regrading for task-bank controls. Extract bounded
  allowlisted artifacts into fresh read-only inputs, verify pristine oracle copies,
  and reject malformed or inconsistent typed grades. Unsupported sandbox hosts
  report blocked without host fallback. Include calculator source in its artifact
  contract; behavioral promotion remains disabled.
- bfef7d9: Reject writable sandbox workspaces that overlap read-only inputs. Bound combined
  stdout/stderr capture, clean up workers when selector setup fails, and count
  preflight work against the execution deadline. Share one wall-clock budget across
  offline grader audits and preserve completed checks on timeout or exhaustion.
- 9e8542f: Require zero production-source clones in jscpd working-tree and staged pre-commit
  checks. Remove the clone baseline and share telemetry identity registration logic
  without changing idempotence, conflict detection or retention behavior.

## 0.3.0

### Minor Changes

- d83b6a1: Add bounded development-only mechanism/search APIs, explicit skill/adapter/retrieval evidence contracts, private journaled adoption and guarded manual rollback, matched benchmark publication checks, offline package CI and isolated retrieval-policy simulators. Keep unsupported runtime integration, calibration and live certification explicit; no paid execution, automatic rollout or training is enabled.
- 248d3a9: Add frozen paired experiment plans, conservative root-level analysis, task-bank integrity and split checks, single-use certification access, bounded artifact extraction and an optional offline sandbox capability probe. Keep behavioral changes recommendation-only while isolation and independent certification prerequisites are unverified.
- a2a3d3a: Ship a reproducible synthetic starter task bank, objective grader falsification controls, safe descriptive manifest export and typed grading envelopes. Freeze complete declared grader bundles, preserve graded outcome provenance and include runtime fixture assets in wheel/archive installs. Keep task independence and live certification explicitly unverified.
- 1804bc2: Add typed v2 metadata envelopes, bounded native call/result correlation, a private idempotent ledger and outcome provenance APIs. Preserve successful evaluation controls without treating completion as correctness. Apply accepted capture limits after project filtering and report scan exhaustion.

### Patch Changes

- 82fe77e: Detect repeated observations across explicitly read-only calls with bounded state-aware caches. Persist watch attempts atomically, limit transient retries, preserve interrupted/corrupt checkpoints, and return truthful CLI exit codes for incomplete and blocked runs.
- 10c1f55: Explain that diagnosis requires a fresh output path while preserving existing-output refusal and exit code 2.

## 0.2.0

### Minor Changes

- Install the CLI and both agent skills from verified GitHub release assets without cloning. Run automatic diagnosis and improvement through one CLI, and manage versions and release changelogs with Changesets.

## 0.1.0 — 2026-10-31

- Project-owned harness evaluation and self-improvement skills.
- Dependency-free trace mining, offline diagnosis, and paired Codex evaluation.
- Optional local classifier benchmark with root-separated splits and abstention.
- Research-to-criterion references and open-source contribution guidance.

Experimental release: synthetic smoke checks do not establish
production diagnostic accuracy or cross-project reliability.
