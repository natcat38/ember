# Roadmap — Ember

**Current stage: Build**
**Next up:** iPhone checks and the open calls in `docs/Verify_List.md` (draft copy, the step-row question), then Verify, two weeks of use, then phase 4 (decisions D1–D4 open in `docs/Phase4_Plan.md`).

Build: phases 1–3 shipped; slice 7 part 2 waits for the iPhone install test. Green pushes to `main` deploy, migrations first.

Lifecycle: Define → Plan → Build → Verify → Review → Ship.
Agents: read this file at session start, state the current stage and next unchecked item before any other work, and update this file (checkboxes + Current stage + Next up) before ending. Product and design decisions belong to the user — elicit them with questions, never decide for them.

## 1 · Define — done

`docs/Product_Scope.md` and `docs/UX_Flows.md`. Skills: superpowers:brainstorming, grill-with-docs, feature-scope-docs.

## 2 · Plan — done

`docs/Tech_Scope.md`, `docs/adr/` and `docs/Design_Direction.md`. Skills: superpowers:writing-plans, to-issues, hallmark (design direction).

## 3 · Build — the only stage where feature code happens

- [ ] Day-1 hygiene: `.gitignore`, README, CI, `/protect-repo` and `wrangler.jsonc` config are done; no Docker (D1 runs locally under wrangler). Open, owner's call: add an OKF knowledge bundle and validator (local + CI)? It is not in the approved Tech_Scope slice 0.
- [ ] Vertical slices from the Tech Scope, in order. Every slice: implement → test → commit with a message that names the slice. No slice starts while the previous one is red.

Exit: all slices to the cut line done, CI green. Skills: tdd, ponytail.

## 4 · Verify — does the real thing work

- [ ] Run the actual app end-to-end (not just tests): the happy path plus each hard rule from Product_Scope.
- [ ] UI: check the built screens against Design_Direction.md — states (loading/empty/error), 375px, keyboard focus.

Exit: no known broken flows. Skills: run, webapp-testing, diagnose.

## 5 · Review — quality gate before polish

- [ ] `/code-review high --fix` on the accumulated work.
- [ ] `/simplify` pass.
- [ ] UI: web-design-guidelines audit.

Exit: findings addressed or explicitly waived. Skills: code-review, simplify, web-design-guidelines.

## 6 · Ship — recruiter-ready

- [ ] README rewrite: screenshots, architecture diagram, run-in-3-commands, "why I built this".
- [ ] API docs/Swagger if applicable.
- [ ] Deployed demo link.
- [ ] Final pass with /repo-review.

Exit: /repo-review comes back clean. Skills: repo-review.

## House rules

- Docs before code; scope doc changes are cheaper than code changes.
- Enforcement lives in the backend; the UI mirrors it.
- One well-finished project beats three tutorial follow-alongs.
- If a stage feels like ceremony for a tiny project, shrink the doc to a few sentences — but never skip the stage.
