# Control file: AsBuild Core

Current state only. Times in UTC. Read first in every session. Skills: `engineering-playbook`, `engineering-build-loop`, `.claude/skills/asbuild-project/`.

## Now
- AsBuild v0.4.2 is the final product (D60, done 2026-11-21T14:59Z): nothing more is built unless a real user asks (playbook 1.2). The parking list holds only four new ideas, not evaluated.
- D62 done: the build-or-prompt comparison. The full test report (summary, a user's walkthrough, the use-case map, strengths by area, results, method, models, limits, a manual and prompt v2): https://claude.ai/artifact/13QdGB7nrnZF8yd3NZ9Nqz. Fable 5.2 was not run on round 6: the owner's 3B, 2026-11-28 (it was already lowest on the blind set at almost five times Sonnet's cost). The whole kit (prompts, scenario designs, AsBuild's verdicts and receipts, every run's answer, scripts) and the report as PDF and Markdown are in the private `hevelius-ai/asbuild-proofs`, folder `prompt-comparison/` (#3, merged 2026-11-28); the local home folder is written there as `<home>`.
- D61 done: the public TypeScript demo `hevelius-ai/asbuild-demo-ts`, its README listing #3 PROVEN, #4 NOT PROVEN, #5 WAITING FOR YOU and #6 UNRESOLVED. The README's receipts section links both demos. The product description PDF (two sections) is in the kit folder, outside the repository.
- v0.4.2, v0.4.1, the parked-ideas review (D59) and v0.4.0: done; the log holds their steps.
- The board: https://claude.ai/artifact/5b6CiKgT3pouct5UKN1TUu. Its Haiku keeper is archived (the owner, 2026-11-21); the board was not updated after v0.4.2.
- Branches in `hevelius-ai/asbuild`: `main` only. In `hevelius-ai/asbuild-demo` and `hevelius-ai/asbuild-demo-ts`: `main` and one branch per open demo pull request (the demo pull requests stay open on purpose). In `hevelius-ai/asbuild-proofs` (private, the v0.4.0 test lab): `main`, `proof/m2-live-bases`, `proof/m3-story` and `proof/walkthrough-app` (b5d6308, the app the walkthroughs and the TypeScript demo use); `main` holds `prompt-comparison/` (D62's records). In `hevelius-ai/auto-job-search`: `build/S4` (the closed #14, the evidence of Core's done line 1).
- AsBuild 0.4.2 is installed on this computer.
- Plan usage: next weekly reset 2026-12-01T09:00Z.

## Open pull requests and merge order

1. `records/kit-and-cleanup` (this file and the log): records only.

## Running jobs

None.

## Open decisions

None.

(Docker: the owner's standing yes, D52, 2026-11-18.)

## QUALITY RISK

None open.

## Next steps

1. Nothing is planned: building restarts only for a real user's request.
2. Known issues: none open.
3. The playbook holds 1.12's "Clean up at every close" (saved by the owner, checked 2026-11-22).
