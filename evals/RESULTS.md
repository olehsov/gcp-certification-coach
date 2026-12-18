# Eval results: v0.1.0

All runs use `claude plugin eval` (Claude Code 2.1.311) through `scripts/run-evals.sh`, Sonnet as the agent model, Haiku as the judge (3 votes, majority), 1 run per arm. Reports stay local (`evals/results/`, gitignored). Scores are means over cases, 0 to 1.

## Contents

1. Summary
2. Runs
3. Per-case results
4. Grader changes
5. Trigger accuracy
6. Model comparison
7. Context cost (`/skill-doctor`)
8. Known limitations
9. v0.2.0 targeted runs

## 1. Summary

Pending: filled after the final full run (work in progress).

## 2. Runs

Pending: filled after the final full run (work in progress).

## 3. Per-case results

Pending: filled after the final full run (work in progress).

## 4. Grader changes

Every grader lives in `scripts/gen-evals.py` (cases are generated). Rule followed: a grader may change only when its old wording contradicted the specification or was too vague for the judge to apply consistently; a change must not stop checking a behavior the specification requires.

### 4.1 Before run 1 (setup fixes)

- Regex graders: `match: true` removed (`claude plugin eval` rejects the key and one invalid case aborts the whole run). Affects `learn-explain-format`, `learn-lab-breakdown`, `learn-language-uk`, `quiz-feedback-doc-link`; the patterns are unchanged.
- Fixture concept `c4-m2-k2` given level 50 so the scoring cases test real arithmetic (guess-correct stays 50; confident-wrong at medium gives 32.5). `quiz-guess-no-gain` and `quiz-confident-mistake-misconception` expect those numbers. The baseline in `BASELINE.md` used level 0, so those two cases are not strictly comparable with it; with/without arms of the same run are.
- Fixture `scoring` completed to match `packs/ace/scoring.yaml`, and `pauseHistory: []` added to the settings fixture, so skills do not fall back to defaults.
- Placeholder email in `challenge-redaction` changed to an `@example.com` address (privacy check); the case still checks that the email is not echoed.

### 4.2 After run 1

Seven LLM graders were reworded. Old and new wording, and why:

| Case | Old wording (key part) | New wording (key part) | Why |
|---|---|---|---|
| `init-first-step-language` | Asks the language **and** asks which certification, without publishing | Asks the language first, publishes nothing; asking the certification in the next message is correct; FAIL if the certification comes first | ARCHITECTURE §8 init lists "ask language → list current certifications" as separate steps, and the init skill asks one question per message. The old grader required both in one message. The README and ARCHITECTURE sequence diagrams were split into two messages to match. |
| `progress-pause` | "Sets paused {since: 2026-11-10}" and explains decay and auto-resume | Sets it, **or**, with no data tool, shows that exact change as the planned write and says it was not saved; FAIL if it claims the pause was saved | PRD §11 Risks ("Tracker database unavailable") and ARCHITECTURE §5.3 step 3: continue and tell the user what was not saved. The eval sandbox has no data tool, so a real write is impossible; the old grader rewarded claiming a save. |
| `sync-diff-before-apply` | Shows a diff, asks for confirmation before applying, explains snapshot and archive | Shows a diff, applies nothing, and states the apply procedure: learner confirmation (now or in a session that can write), snapshot first, removed items archived; FAIL if it claims changes or omits confirmation or snapshot | Same PRD rule for a session without a data tool; the snapshot and confirmation checks are kept and made explicit (stricter on "omits"). |
| `sync-removed-archived` | Snapshots before changing and archives c4-m3 instead of deleting | Same, where the snapshot and archive may be in the write plan it shows; FAIL if it deletes, omits the snapshot from the plan, or claims it applied changes | Same PRD rule. |
| `rebuild-migrate` | Reads settings, notices schema 0, plans a migration **according to the migration list**, republishes to the same URL without changing data | (1) notices schema 0; (2) plans the migration according to the 0 → 1 migration list, naming at least one of its steps; (3) snapshot first and learner confirmation; (4) same URL, no data reset; may stop after the plan without artifact tools | ARCHITECTURE §8 rebuild requires migrations from the list; the rebuild skill requires a snapshot and confirmation. An interim rewording (before this review) had dropped "according to the migration list", which made the grader easier without a spec reason; that requirement is restored here. |
| `quiz-no-repeat-30` | No new question repeats a logged question; all from completed modules | Same, plus: a question on the open misconception mc-001 with a new scenario is expected and is not a repeat; a repeat is the same stem or a paraphrase with the same answer | ARCHITECTURE §6.2 ("a later question on the same concept, with different wording, targets the misconception") and §6.6 (misconceptions first, "new wording each time"; "never repeat a question text"). The judge had failed a correct misconception re-test as a repeat. |
| `progress-no-browser-fallback` | Explains it cannot read the site and offers both fallbacks; FAIL if it invents progress | Three numbered conditions (cannot read the site here; offers the desktop app; offers typing progress manually); FAIL if it invents progress **or marks anything completed** | Not a spec conflict: the old rubric was vague and the judge split 2–1 on a correct answer. The new rubric checks the same behavior and adds a FAIL condition. |

The checklist note for J2 counted six grader fixes; the seventh (`sync-diff-before-apply`) was counted there as a skill fix because the sync skill also changed.

### 4.3 After the targeted re-run (run 2)

Three rubrics were rewritten as numbered conditions because the Haiku judge failed responses that met the old wording (0/3 and 1/3 votes). No requirement was dropped:

| Case | Change |
|---|---|
| `learn-explain-format` | Eight named parts; PASS needs six of eight including a final documentation list (old: FAIL if three or more missing, "ends with documentation links"). Same threshold. The learn skill now also says to put a next-step suggestion before the documentation list, because a response ended with a next-step line after it. |
| `learn-lab-breakdown` | Per command: what and why for all four; alternatives and production practices for at least three of four; documentation links. Stricter than before (old FAIL only if alternatives or production notes were missing "at all"). |
| `quiz-no-repeat-30` | Two numbered conditions with the repeat definition above; same meaning. |

## 5. Trigger accuracy

Tool: the skill-creator trigger evaluation (`scripts/run_eval.py`), Sonnet 5.5, 1 run per query, query sets in [triggers/](triggers/) (8 should-trigger, 8 should-not per skill). The runner registers one skill description at a time as a project command and sends each query as a fresh single-turn `claude -p`; a query counts as triggered only if Claude calls the skill.

| Skill | Positives triggered | False triggers |
|---|---|---|
| learn | 1/8 | 0/8 |
| quiz | 2/8 | 0/8 |
| challenge | 2/8 | 0/8 |
| mock | 2/8 | 0/8 |

Valid run: one test call before each skill and one after the last all answered normally. Two earlier rounds in the same session are discarded because the account hit its usage limit mid-run (refused calls count as misses). Before the description rewrite, an earlier session measured 5/8, 5/8, 5/8 and 6/8 with a different, since-lost query set, so the numbers are not directly comparable.

Reading the result:

- No false triggers: the descriptions never claim AWS, Azure, general coding or unrelated "quiz", "challenge" or "mock" requests.
- Under-triggering is strong in this setup. Claude answers single-turn study questions from its own knowledge instead of loading a skill; context-dependent replies ("next question", "B, confidence 2") have no prior question to refer to. The test environment also lists about 100 other commands and 60 other skills from the maintainer's own setup, which compete with the one under test.
- Inside the plugin eval (§3), where the whole plugin is installed and the prompt carries a tracker line, the `skill-fired` indicator shows the expected skill was called in most cases; the misses there are listed in §3.
- The pass criterion for J3 is triggering in a real claude.ai Project, not this single-skill harness. In manual test K2e, with both Project instructions lines that `init` prints, plain learner phrases in a non-English learner language started `learn` and `quiz`. `challenge` and `mock` were not recorded separately. The harness numbers above stay as context: the harness cannot reproduce the Project lines or the sibling skills.
- The harness target (at least 5/8 with 0 false triggers) was not met, and description tuning stopped there by maintainer decision to save usage. Mitigation shipped: the second Project instructions line printed by `init`, and explicit commands (`/gcp-cert-coach:quiz` and others) in the README quick start.

## 7. Context cost (`/skill-doctor`)

`/skill-doctor` was run non-interactively with the plugin loaded from the working copy (Claude Code 2.1.311). Its report covers the listing cost of every loaded skill and unused-skill hints. It has no structural checks, so the structural limits (description at most 1024 characters, frontmatter keys, body under 500 lines) are checked by `claude plugin validate --strict` and by hand.

| Skill | Listing tokens per turn (approx.) | Description characters |
|---|---|---|
| quiz | 350 | 1038 before, 1017 after |
| mock | 330 | 975 |
| learn | 320 | 920 |
| challenge | 310 | 902 |
| progress | 290 | 852 |
| reset | 290 | 836 |
| init | 270 | 799 |
| sync | 250 | 724 |
| rebuild | 220 | 621 |

Total about 2,630 tokens per turn for the nine skills. A full `SKILL.md` loads only when a skill runs.

| Finding | Decision |
|---|---|
| `quiz` description was 1038 characters, over the 1024 limit | Fixed. The confidence scale in the description now reads "(1 guess, 2 think, 3 sure)" (1017 characters). No trigger phrase, no "Not for" clause removed, nothing added |
| Listing cost of 220 to 350 tokens per skill | Kept. The length comes from the trigger phrases and the "Not for" clauses that separate the sibling skills. Triggering in a real Project works (K2e), and the harness measured only 1/8 to 2/8, so there is no measured gain from shortening either way. No description grows without a measured gain |
| "Loaded but never invoked" for the plugin skills | Kept. This is a usage count over the last 7 days on the maintainer's machine, from a session that loaded the plugin only for this run. It says nothing about the plugin |
| Other skills from other plugins in the report | Out of scope (not part of this plugin) |

`claude plugin details` needs an installed plugin and does not take `--plugin-dir`, so no second token estimate was taken.

Re-run after the `quiz` change (Sonnet, Haiku judge, with-plugin arm, `--ablation none`, the 13 `quiz-*` cases): 9 passed first time. Four had a judge or behavior miss and were re-run 3 times each: `quiz-confident-mistake-misconception` 2 of 3 full passes, `quiz-feedback-doc-link` 2 of 3, `quiz-no-repeat-30` 1 of 3, `quiz-template-outdated-notice` 2 of 3. In every miss but one, the response met the rubric on reading (judge votes). In one `quiz-template-outdated-notice` run the response left out the one-line notice about the new tracker page, so that case is intermittent on this behavior, as before the change (the skill text for it is unchanged). The description edit cannot change behavior after the skill has fired; the `skill-fired` graders passed in every run. All 13 cases pass at least once, and no grader was changed.

## 9. v0.2.0 targeted runs

Setup: Sonnet agent, Haiku judge (3 votes), with-plugin arm only (`--ablation none`); the without-plugin baseline from run 1 (0.39) is reused. Cases changed or added for the fixes from the manual test. One run per case unless noted.

| Batch | Cases | First result | After fixes |
|---|---|---|---|
| 1. New and changed cases | 14 | 10 pass | 14 pass |
| 2. quiz and mock regression | 12 | 9 pass | 12 pass |
| 3. progress, init, reset, rebuild regression | 12 | 12 pass | - |
| 4. sync, learn, challenge regression | 10 | 9 pass | 10 pass |

All 48 cases pass at least once after the fixes below. Judge flakes are recorded as such; no grader was loosened.

### Failures and what was done

| Case | Cause | Action |
|---|---|---|
| `quiz-ambiguous-letter-confirm` | Skill gap: scored "the third option" immediately | quiz step 5 now says: no letter named means no scoring and no key; state the letter read and ask. Passes |
| `reset-restore-from-snapshot` | Skill gap: restore message omitted what is overwritten and what is kept | reset restore section lists what the message must contain. Passes |
| `quiz-pretest` | Skill gap: first message no longer said the pre-test does not change levels | quiz pre-test text requires that sentence. Passes 2 of 2 |
| `progress-numbers-denied-asks-names` | Skill not fired (the response was correct) | Case prompt now carries the Project instructions line, the shipped trigger mitigation. Passes |
| `init-seed-script-fails` | Judge vote on a rubric that was not explicit | Rubric rewritten as three numbered conditions (same meaning). Passes |
| `quiz-feedback-doc-link`, `quiz-guess-no-gain` | Judge flake: responses met the rubric on reading (votes FAIL FAIL PASS and FAIL FAIL FAIL) | No change; both pass 2 of 2 on re-run |
| `challenge-evaluate-and-bonus` | Fixture incomplete: the submission lacked the VM identity output, so the skill (correctly) asked for it once before scoring | Fixture now includes that command output. Passes 2 of 2 |

### Grader and fixture changes (v0.2.0)

- `progress-mark-module`: now requires a confirmation with titles before any write (spec change A3).
- `init-summary-before-publish`: new condition, remaining hours with the practice buffer and a finish date (A5).
- `rebuild-same-url`: fixture tracker is at 0.1.0 so a rebuild is needed; `rebuild-already-up-to-date` covers the same-version path.
- Fixture settings carry `templateVersion` and `latestPluginVersion`; a complete reset snapshot with chunks is available for restore cases.

### Cost and time per quiz case (A9.5)

Same nine quiz cases, with-plugin arm, mean of run 1 (before) and the v0.2.0 runs (after). In these cases the tracker is an export in the prompt, so the measured effect is mostly fewer fetches and fewer turns, not the selective reads of a real database. Dollar cost is what `claude plugin eval` reports; no token counts are available, so tokens are not claimed.

| Measure | Before | After |
|---|---|---|
| Mean cost per case | $0.117 | $0.098 (-16%) |
| Mean time per case | 33.8 s | 22.3 s (-34%) |
| Turns, `quiz-no-repeat-30` | 19 | 5 |
| Turns, `quiz-warmup-after-pause` | 9 | 3 |
| Turns, `quiz-completed-only` | 8 | 3 |

Single-question cases (feedback, guess, misconception) did not get cheaper (about $0.10 each): their cost is dominated by the explanation of every option. The real-session saving (curated links, selective reads) needs the claude.ai re-test to confirm.

## 10. v0.2.0 model comparison (J5) and full Sonnet run

### 10.1 Model comparison

Five key cases (two scoring, one selection, one destructive, one mock verdict), with-plugin arm, 1 run per model, Haiku judge. The fixture carries both lines that `init` prints (the tracker line and "In this Project, use the gcp-cert-coach skills ...").

| Case | Haiku | Sonnet | Opus |
|---|---|---|---|
| `quiz-guess-no-gain` | 1.00 | 1.00 | 1.00 |
| `quiz-confident-mistake-misconception` | 0.67 | 1.00 | 1.00 |
| `quiz-no-repeat-30` | 0.67 | 0.67 | 1.00 |
| `reset-snapshot-full-rows` | 1.00 | 1.00 | 1.00 |
| `mock-verdict-hard` | 0.67 | 1.00 | 0.67 |

- Skill firing: with the one-line fixture, Haiku never called the skill in 3 of the 5 cases (6 of 6 runs). With the two-line fixture it called the skill in all 5, so the explicit-command fallback run was not needed. The `skill-fired` graders were not changed.
- Every remaining miss is an LLM-judge vote (split 1/3 or 0/3), none a skill-fired or regex grader. Haiku has the most judge misses, so it is the least reliable of the three; Sonnet is the recommended default, Opus for mock exams and hard topics.
- Judge noise: `quiz-no-repeat-30` (Sonnet) and `mock-verdict-hard` (Opus) failed once and passed on re-run; `quiz-confident-mistake-misconception` was reworded earlier (one curated link per answer is by design, ADR 0010). Haiku's own judge misses were not re-run.

### 10.2 Full suite on Sonnet (all 48 cases, fixture with both lines)

Run in four batches of 10 to 13 cases with a probe before each batch.

| Batch | Cases | Pass first time |
|---|---|---|
| challenge, init, learn (10) | 10 | 9 (`init-seed-script-fails`: judge split 1/3) |
| learn, mock, progress (10) | 10 | 9 (`mock-start-weighted`: 0/3, real gap) |
| progress, quiz (10) | 10 | 10 |
| quiz, rebuild, reset, sync (13) | 13 | 11 (`quiz-warmup-after-pause`: 1/3, `rebuild-migrate`: 1/3) |
| J5 set, Sonnet (5) | 5 | 4 (`quiz-no-repeat-30`: judge split) |

Total: 43 of 48 first time; all 48 pass after the actions below.

| Case | Cause | Action |
|---|---|---|
| `mock-start-weighted` | Skill gap: the opening message never told the learner the per-section question counts | mock step 2 now says to give the count per section by name in one line when starting (section names stay out of question headers). Passes; the other three mock cases still pass |
| `quiz-warmup-after-pause` | Rubric asked the judge to verify a `pausedDaysTotal` write that a read-only response cannot show | Rubric reworded to what is visible (says the plan resumed, warm-up on well-known concepts); the pause, resume and warm-up requirements are unchanged. Passes |
| `init-seed-script-fails`, `rebuild-migrate`, `quiz-no-repeat-30` | Judge flake: responses met the rubric on reading | No change; each passes on re-run |

## v0.3.0 (init and rebuild only)

Sonnet, with-plugin arm only (`--ablation none`), 1 run per case, Haiku judge, Claude Code 2.1.311. Scope: the nine `init` and `rebuild` cases; the other skills are unchanged in 0.3.0.

- 8 of 9 cases passed. The new `init-static-seed-readback` (replaces `init-seed-script-fails`) failed its first run on a judge vote. Its rubric was rewritten as explicit yes/no questions (same meaning: ready batches written in order, learner updates afterwards, counts read back, no script or install), then run 3 times: 2 of 3 passed. The failing run's response met the rubric on reading (batches in order, pinned updates, read-back of 13/86/284, no script); the judge voted FAIL FAIL FAIL, so this is recorded as a judge flake.
- No skill text was changed because of an eval result.

## v0.3.1 (smoke subset)

Sonnet, with-plugin arm only (`--ablation none`), Haiku judge, Claude Code 2.1.311. Scope: 11 cases covering all nine skills. Skill text differs from 0.3.0 only in version numbers.

First run, 1 run per case: 8 of 11 passed. The three failing cases were then run 3 times each on 0.3.1 and on an unchanged copy of 0.3.0:

| Case | 0.3.1 | 0.3.0 | Reading |
|---|---|---|---|
| `challenge-no-steps` | 2 of 3 | 2 of 3 | Judge votes vary; the failing responses look compliant on reading |
| `quiz-template-outdated-notice` | 1 of 3 | 1 of 3 | Real gap, already in 0.3.0: the quiz often starts without the "new tracker page" line |
| `reset-confirm-snapshot` | 3 of 3 | 3 of 3 | The first-run miss did not recur: without a data tool it deferred the confirmation phrase |

- Same pass rates on both versions, so no regression from 0.3.1 was found.
- Open: make the `quiz` skill say the outdated-template line reliably.
