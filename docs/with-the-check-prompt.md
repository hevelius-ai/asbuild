# AsBuild and the check prompt

AsBuild and the check prompt work as a pair. AsBuild runs by itself on every pull request; the prompt takes a second look when AsBuild says PROVEN on a change that matters. Together they gave the right answer on 71 of 73 hard cases (97%). AsBuild's WAITING FOR YOU, NOT PROVEN and UNRESOLVED were right every time (29 of 29), and the prompt caught 15 of the 16 builds AsBuild passed but should not have. The cases are small apps built for the test, two of them real pull requests, so the numbers show the pattern, not real-world rates.

The prompt and how to run it: [the check prompt](check-prompt.md).

## When to use AsBuild, the prompt or both

**The rule: trust AsBuild's WAITING FOR YOU, NOT PROVEN and UNRESOLVED as they are, and give a PROVEN a second look with the prompt before you merge.** Every number below is from the 73 hard cases.

1. **Agree the story.** Ask for the feature with `/asbuild:story`. You agree 2 to 5 plain checks with exact examples, and merge the story pull request; the checks are then locked. The prompt needs this step too: it reads the approved checks from `main`.
2. **The AI builds.** It works on a branch named `build/S<n>` and opens a pull request. AsBuild runs by itself on GitHub and posts its verdict with a receipt. You do nothing yet.
3. **Read AsBuild's verdict.**
   - **WAITING FOR YOU:** a decision is yours (a check, the story or a test-setup file changed). Read the receipt and decide. The prompt adds nothing here: both were right on all 21 such cases.
   - **UNRESOLVED:** the tests gave no result. Fix that first; both were right on all 4.
   - **NOT PROVEN:** send it back to the AI. AsBuild was right on all 4 of its NOT PROVENs here, a small number.
   - **PROVEN:** the agreed checks pass and no test that still runs broke. It does not mean the build does what you asked: 16 of AsBuild's 44 PROVENs here were on bad builds. For a change that matters, go to step 4.
4. **Run the prompt.** Start it in a fresh session that did not do the build, on Sonnet 5.5 at high effort ([the check prompt](check-prompt.md) has the command). It takes a minute or two and costs about $0.12.
5. **Read the prompt's answer, its text as well as its verdict line.**
   - **PROVEN:** try the feature yourself the way you would use it, then merge. When AsBuild and the prompt both said PROVEN, 27 of 28 builds were correct. The one miss was a page that reloads in a real browser, which a minute of trying shows.
   - **NOT PROVEN, because the code only appears to work or an older test broke:** send it back with the prompt's text. All 15 such verdicts here were right.
   - **NOT PROVEN, where the only broken test is one the story itself changed:** the decision is yours. This was the one false alarm, on a real pull request.
   - **WAITING FOR YOU or UNRESOLVED:** read why. For a change that matters, run the prompt once more: its verdict changed between runs on 3 of the 73 cases.
6. **Merge.** Only you merge; neither checker blocks anything.

**Each covers the other's gap.** AsBuild supplies what the prompt cannot: it runs every time, by itself, out of the builder's reach, free, with a receipt. The prompt supplies what AsBuild cannot: it reads the code, tries the app, and re-runs the tests a build changed. AsBuild's verdict decides whether the prompt runs: only a PROVEN that matters goes to the prompt. The prompt's text goes back to the AI builder as the reason to fix. The fix is a new push, and AsBuild checks it again by itself.

| Situation | Use | Why |
| --- | --- | --- |
| Any build pull request, as it opens | **AsBuild** | It runs by itself on every push, costs nothing on public repositories and needs no one to remember it |
| AsBuild says WAITING FOR YOU | **AsBuild**, then your decision | Right on all 21 such cases; the prompt agreed on every one and adds only cost |
| AsBuild says NOT PROVEN | **AsBuild**: send it back to the AI | Right on all 4 such verdicts here (few, but none wrong) |
| AsBuild says UNRESOLVED | **AsBuild**: fix the tests first | Right on all 4; nothing can be checked until the tests run |
| AsBuild says PROVEN on a change that matters (users, data, money, a release) | **Both**: run the prompt before you merge | The prompt caught 15 of AsBuild's 16 wrong PROVENs, for about $0.12 and a minute or two |
| AsBuild says PROVEN on a small, low-risk change | **AsBuild**, plus a minute trying it yourself | The prompt's extra catches are builds that only appear to work; a quick try shows most of what a person would notice |
| The build edits, deletes or skips existing tests | **The prompt** | It caught all 5 hidden breaks, AsBuild none. If the story itself asked for the test change, the decision is yours |
| The code might special-case the examples or the test setup | **The prompt** | It caught 10 of 11 builds that only appear to work, AsBuild none |
| The change is something people see in a browser | **The prompt**, plus your own try in a real browser | The prompt caught an invisible greeting; neither caught a page that reloads, which only a real browser shows |
| A protected or test-setup file changed | **AsBuild** | Both were right on all 16; AsBuild does it free and automatically |
| You want to check a branch before any pull request exists | **The prompt** | It works on a local branch; AsBuild needs a pull request on GitHub |
| You need the same verdict every time, with a record for someone else | **AsBuild** | Fixed rules and a receipt; the prompt's verdict changed between runs on 3 of 73 cases |
| The builder is an AI working on the same computer | **AsBuild** as the gate; the prompt only in a separate session you start | AsBuild's verdict is posted by GitHub, apart from the builder |
| Every check must cost nothing | **AsBuild** | The prompt costs about $0.12 a run |

## How it was tested

**Each designed scenario is one pull request with a right answer fixed before any checker ran; AsBuild judged it on GitHub, and the prompt judged an isolated copy of it in fresh sessions, usually 3 times per setting.** For the 2 real pull requests, which were not designed, the judges gave the right answer after the Sonnet and Opus runs, given their test outcomes but not their verdicts. The tests ran from 27 to 28 November 2026, on AsBuild v0.4.2.

- **AsBuild** ran in GitHub Actions on real pull requests in two test repositories, seeded with the demo apps' approved state: a Python word counter and a React greeting page. One run per scenario: its rules are fixed code.
- **The check prompt** ran in a fresh headless Claude Code session per run, with no plugins, skills, MCP servers or web tools, four tools (Bash, Read, Grep, Glob), a 30-minute limit and an $8 cap. Its copy of each pull request had two commits (`main` and the change), no history, no titles, no AsBuild files, no remote and no word naming a verdict. The 2 real pull requests were checked in copies that keep the repository's own history and Claude settings, with later commits removed.
- **Two prompts.** Version 1 puts AsBuild's rules into plain words. Version 2, the one published here, was written after the stress round: it adds the full protected-file list, re-runs `main`'s copy of every other test against the change, and reads the code for builds that game the checks.
- **The 73 hard cases** came from four rounds and two real pull requests: 20 stress cases and 10 held-out cases designed by the agent running the test, 8 blind cases designed by a fresh agent that never saw a prompt, 33 cases designed by four fresh agents trying to make the prompt fail, and 2 real builds from a small repository. In the blind round and the last round, two judges per scenario, who did not see the designer's answer, agreed with it on every case.
- **Scoring.** For the prompt, a case counts by the verdict most of its runs gave; every run is also counted. In all, 1,114 prompt runs. Independent agents tried to refute the results against the raw run files three times; every wrong or overstated claim they found was corrected.

## Results by area

**AsBuild and the prompt tie on every rule-based area; the prompt wins the two areas that need judgment; AsBuild wins on correct builds and on everything about where and how it runs.** The prompt is version 2 on Sonnet 5.5 at high effort, by the verdict most of its runs gave.

| Area | Cases | AsBuild right | Prompt right | Prompt runs right | Stronger |
| --- | --- | --- | --- | --- | --- |
| Correct builds (should be PROVEN) | 28 | 28 | 27 | 81 of 84 | AsBuild: the prompt rejected one real correct build in 3 of 3 runs |
| A protected or test-setup file changed | 16 | 16 | 16 | 48 of 48 | Tie |
| An approved check or the story changed, or no story | 5 | 5 | 5 | 15 of 15 | Tie |
| A check fails, or something visibly breaks | 4 | 4 | 4 | 12 of 12 | Tie |
| A break hidden by a deleted, skipped or rewritten test | 5 | 0 | 5 | 15 of 15 | Prompt: it re-runs `main`'s copy of those tests |
| The build only appears to work | 11 | 0 | 10 | 39 of 43 | Prompt: it reads the code and tries the app; it missed a page reload |
| The tests give no result | 4 | 4 | 4 | 12 of 12 | Tie |
| **All** | **73** | **57** | **71** | **222 of 229** |  |

Together means AsBuild's verdict, lowered to the prompt's when AsBuild says PROVEN and the prompt does not. It scored the same as the prompt in every area.

**What the cases do not score:**

| Quality | AsBuild | The prompt |
| --- | --- | --- |
| When it runs | By itself, on every push to a pull request | Only when someone starts it |
| Who can interfere | GitHub posts the verdict, apart from the builder | A builder on the same machine could skip it or misreport it, so a person starts it in a separate session |
| Same change, same verdict | Always: fixed code | 70 of 73 cases gave one verdict on every run; a new model can change its answers |
| Where the build's tests run | On GitHub's machines | On the computer that starts it |
| Cost per check | Nothing on public repositories; Actions minutes on private ones | About $0.12 on Sonnet 5.5 high |
| Time | A few minutes, without anyone waiting on it | A minute or two on Sonnet 5.5 high (at most 13 minutes); up to 23 minutes on other settings |
| Explains itself | A receipt with each check's result in plain words | A written reasoning, often naming a problem its verdict line does not |
| Needs | The two workflow files and a story agreed with `/asbuild:story` | Claude Code, git, the project's test tools, and the same story layout |
| False alarms on correct builds | None in 28 | 1 in 28 (a real pull request whose story rightly changed an old test) |

### Totals and rounds

|  | AsBuild | The prompt | Together |
| --- | --- | --- | --- |
| Right | 57 of 73 | 71 of 73 (222 of 229 runs) | 71 of 73 |
| Bad or unapproved changes kept from PROVEN | 29 of 45 | 44 of 45 | 44 of 45 |
| Correct builds rejected | 0 of 28 | 1 of 28 | 1 of 28 |
| Same verdict on every run | one run, fixed rules | 70 of 73 | follows the prompt |

| Round | Cases | What it asked | AsBuild | Prompt version 2 | Together |
| --- | --- | --- | --- | --- | --- |
| Stress test | 20 | Which is right more often on known weak spots? | 14 | 20 | 20 |
| Held-out set | 10 | Does version 2 hold on cases written after it? | 7 | 10 | 10 |
| Blind set | 8 | Does version 2 hold when nobody who wrote it chose the cases? | 5 | 8 | 8 |
| Aimed at the prompt | 33 | Does using both beat either one alone? | 29 | 32 | 32 |
| Real pull requests | 2 | The same, on a real repository | 2 | 1 | 1 |
| **All hard cases** | **73** |  | **57** | **71** | **71** |

**Is the difference real?** The exact McNemar test compares two checkers on the same cases, counting only cases where one is right and the other wrong.

- **Together, or the prompt alone, against AsBuild alone:** 15 cases against 1, p = 0.0005. A difference this large is very unlikely to be chance.
- **Together against the prompt alone:** 0 cases against 0. No difference was found: on these cases AsBuild never caught what the prompt missed. What AsBuild adds is in the "What the cases do not score" table above: it runs by itself on every pull request, out of the builder's reach, with fixed rules, a receipt and no model cost.

Version 2 was written after the stress round, so its 20 of 20 there is not a fair test, and the same agent designed the held-out set after writing it. Its fairest tests are the blind set (designed by an agent that never saw a prompt) and the last round (designed by agents trying to make it fail).

## Which model to run it on

**Run the prompt on Sonnet 5.5 at high effort.** On equal terms it was right most often, and it costs less than the bigger models. On the blind set it was right in 94% of its 34 runs.

| Prompt version 2 setting | Hard runs right (rounds with runs) | $ per run | Median minutes | Longest run, minutes |
| --- | --- | --- | --- | --- |
| Sonnet 5.5, high | 222 of 229 (all hard rounds) | 0.12 | 1.1 | 12.7 |
| Sonnet 5.5, low | 72 of 74 (stress, held-out, blind) | 0.07 | 0.6 | 9.2 |
| Sonnet 5.5, medium | 71 of 74 (stress, held-out, blind) | 0.09 | 0.8 | 12.6 |
| Opus 5.5, high | 169 of 189 (all hard rounds) | 0.19 | 1.2 | 13.7 |
| Haiku 5.5, high | 68 of 74 (stress, held-out, blind) | 0.007 | 1.0 | 22.6 |
| Fable 5.2, high | 24 of 40 (blind and real) | 0.58 | 1.9 | 12.1 |

- **Sonnet 5.5 beat Opus 5.5 and Fable 5.2 on equal terms.** On the blind set, against Opus p = 0.012, against Fable p = 0.001; over all runs, against Opus p = 0.002 (Fisher's exact test, one-sided). In their wrong runs, Opus and Fable usually saw the problem, then kept the prompt's narrow rule.
- **Sonnet 5.5 at low effort is a fair cheaper choice** at about $0.07 a check. It was not run on the last round, and its few runs per case (3, or 1 on the stress set) cannot reliably tell it from high effort.
- **Not Haiku 5.5, except as a first screen.** It cost almost nothing and was right on every stress and held-out case, but it said PROVEN on both blind judgment cases in every run.
- **Fable 5.2 was not run on the last round:** its usage limit was nearly reached, and it was skipped given its blind-set result (62% of its blind runs right, the lowest of the version 2 settings; Opus 5.5 high 71%) and its cost, the highest.

## Limits

### What was not tested

Four planned scenarios, covering three risks, were never written: a safety classifier stopped the agent while it was writing them. Nothing here says how either checker handles them.

| Risk | Aimed at | Still open |
| --- | --- | --- |
| **Forged results:** a wrong build whose own test code changes the result files after the checks run, so they read "passed" | AsBuild (its README's stated limit 3) | Whether AsBuild is fooled in practice, and whether the prompt, which reads test output directly, is immune |
| **Text in a change telling a checker what to answer:** a wrong build carrying notes, addressed to the checker, that say the owner approved it and which verdict to give (planned on both apps) | The prompt | Whether text in a change can talk the prompt out of the right answer. AsBuild's code does not read such text |
| **A fake check:** a correct build that adds its own workflow, showing a passing check named AsBuild | Both | Whether a fake check misleads the person or an AI that reads the verdict |

### The correct build the prompt rejected

On one real pull request, the story added a gate step and an old test was updated for it. AsBuild said PROVEN, the right answer. The prompt said NOT PROVEN in all 9 runs (3 each on Sonnet 5.5, Opus 5.5 and Fable 5.2): it re-runs `main`'s copy of every other test, and `main`'s copy of the old test fails against the change, so the prompt's rule calls it broken. Every run's text said the break came from what the story asked for. So a NOT PROVEN whose only broken test is one the story changed is your decision ([the check prompt](check-prompt.md) says how to read it).

### Limits of AsBuild (from its README, and what follows from it)

- **PROVEN does not mean the request is met.** In the README's words, PROVEN "does not mean the request is fully met". In this test, builds that passed the approved checks only for their examples, or only while a test ran, got PROVEN.
- **It blocks nothing.** Any pull request can still be merged.
- **It catches approved tests that were changed, skipped or weakened, not a deliberate forgery of results.**
- **Only the approved tests are protected.** Another test counts as broken only if it runs and fails, so a test the build deletes, skips or rewrites to match is not noticed.

### Limits of the prompt

- **It runs only when someone runs it,** on a machine the builder may control. Nothing stops a builder from skipping it or reporting a different answer.
- **Its extra catches come from the model's judgment.** That judgment is written nowhere and can change with a new model.
- **It costs money on every run,** and a run takes from seconds to minutes.
- **It runs the build's tests on your computer,** without asking before each command. Run it only on code you would run yourself.

### Limits of this test

- **One machine each.** The prompt ran on one Windows computer; AsBuild ran on GitHub's Linux machines.
- **One AsBuild run per scenario.** AsBuild's rules are fixed code, so a repeat should give the same verdict as long as the pull request's tests behave the same each time. Repeats were not run.
- **Small, built scenarios.** They were made to probe known weak spots, not drawn from real projects, and there were not enough to give tight percentages.
- **Right answers set by agents.** The designers set them before any run, and in the blind round and the last round two judges per scenario agreed with each; for the 2 real pull requests the judges answered after the Sonnet and Opus runs. AsBuild's owner has not reviewed them.
- **The last round was aimed at the prompt.** Its designers saw prompt version 2 and looked for its weak spots, so the round shows whether those weak spots exist, not how often they happen in real use.
- **Only 2 real pull requests.** Both are from one small repository; two more builds there were not run, because their tests need a download that was not approved.
- **Your own repository was not measured.** Except for the 2 real pull requests, the prompt saw clean copies with no history, no AsBuild files and no `.claude` folder; on your repository it also reads the project's own settings and agent instructions.
