# Draughts Game web app — Tasks

> **What this document is for:** It answers *what do we do next?* It splits the approved design into small, verifiable steps and tracks progress against them.

Last updated: 2027-01-02

<!--
How to use this file
* This file holds the order of work and its progress. It does not repeat the requirements or the design.
* In "Refs", "spec 6.2" means spec.md section 6.2, and "plan 3.1" means plan.md section 3.1.
  "Test N" refers to the numbered tests in plan section 7.2. "Design" means docs/design/rule-switches.html.
* The API's repository has its own task list. "API T27" means T27 there.
* Task numbers continue from the finished work in `docs/archive/`, so a number is never used twice.
* One task is one working session and one pull request. A task that grows beyond that is split into smaller tasks here.
* Tick a task only when every "Done when" item is true, "Verify" has passed and, for a task that changes behaviour, the review has no open blockers.
* Record deviations from the spec or plan in "Notes", and update that document to match.
* If a session ends before the task is done, write a checkpoint in "Notes": what is done, decisions and why, what failed, and the next step.
* When a task is ticked, cut its "Notes" to at most 5 short lines. Put the evidence, the review rounds and the final report in the pull request description.
* The first unticked task whose dependencies are done is the next task.
* Tasks marked (manual) use the live app or need the owner's own judgement. The owner does them, or approves each step. Claude can prepare and check them.
-->

Unless a task says otherwise, run commands from the repository root. Task branches start from `main`, and their pull requests merge into `main`.

| Script | What it runs |
| --- | --- |
| `npm run check` | Type check, lint, format check, unit and component tests, build |
| `npm run audit` | `npm audit`, with the approved exceptions in `docs/audit-exceptions.md` (plan 6) |
| `npm run e2e` | Builds the site, then runs the Playwright tests in `e2e/` against `vite preview` |

**Every merge to `main` deploys to the live site.** So each task leaves a complete game for the players.

## Phase 1 — Rules and state

Goal: the game can follow both rule options, and remembers them. No screen sets them yet, so nothing changes for a player. This phase does not wait for the API.

- [ ] **T25 — Add the rule options to the rules**
  - Refs: spec 2.7, spec 6.1.5 item 3, spec 6.2.4 examples 27–33, 36 and 37, plan 1.2, plan 3.3.2, tests 40–42
  - Depends on: —
  - Done when:
    - `RuleOptions` and `HOUSE_RULES` exist, and `rules` is a required argument of `legalMoves`, `hasMove`, `nextSteps`, `outcome` and `findPath`, with no default value.
    - Every caller outside the rules passes `HOUSE_RULES`, so the game does not change.
    - Tests 40 to 42 pass, and no expected result in the existing tests has changed.
  - Verify: `npm run check` and `npm run e2e`
  - Notes:

- [ ] **T26 — Keep the rule options with the game**
  - Refs: spec 6.1.1 items 2 and 6, spec 6.1.2 item 7, spec 6.1.3 items 1 and 7, spec 6.1.7, spec 6.1.8 items 5 and 9, spec 6.2.4 examples 34, 35 and 38, plan 3.3.3, plan 3.4, plan 3.5 decision 16, tests 43–45
  - Depends on: T25
  - Done when:
    - `Settings` holds `rules`, with both options off by default, and all code that has a game uses that game's `rules` in place of `HOUSE_RULES`. The development preview page can keep `HOUSE_RULES`, because its boards have no game.
    - `canEndTurn` decides whether a chain can stop, and the reducer and the "End turn" button use it.
    - A game saved by the live site before this task opens with both options off.
    - Tests 43 to 45 pass.
  - Verify: `npm run check` and `npm run e2e`; then save a game with the code on `main`, open it with this branch, and see the same game
  - Notes:

## Phase 2 — Players can use the options

Goal: a player can turn each option on at game setup, the computer follows it, and the site explains it.

- [ ] **T27 — Send the rule options to the API**
  - Refs: spec 3 goal 7, spec 5.5, spec 6.1.4 item 1, spec 6.1.5 items 1 and 3, spec 8 item 7, plan 3.3.4, plan 4, plan 8.4 steps 1 and 2, test 46
  - Depends on: T26, API T27
  - Done when:
    - API T27 is ticked.
    - Both requests always carry both fields, with the values of the current game.
    - Test 46 passes, and test 18 expects the new body.
    - Spec section 5.5 holds requests and responses captured from the live API, not draft ones.
  - Verify: `npm run check` and `npm run e2e`; then, after the merge, one computer game and one tip on the live site
  - Notes:

- [ ] **T28 — Show the rule options during a game**
  - Refs: spec 6.1.3 item 7, spec 6.4.2 item 2, spec 6.4.3, plan 3.3.3, plan 3.6 ("Rule options during a game"), test 48, Design
  - Depends on: T26
  - Done when:
    - The line under the controls names each option that is on, as in the Design, and is not shown when both are off.
    - In a chain that must be finished, there is no "End turn" button, and the status title and the announcement do not offer to end the turn.
    - The owner has approved the two new texts. Drafts: the title "Jump again", and the announcement "You must jump again."
    - Test 48 passes. The board's bottom row still fits on a 320 by 568 screen.
  - Verify: `npm run check` and `npm run e2e`
  - Notes:

- [ ] **T29 — Add the switches to game setup**
  - Refs: spec 6.1.1, spec 6.4.2 item 1, spec 6.4.3, spec 6.5 item 1, spec 6.6 item 17, plan 3.5 decision 17, plan 3.6 ("Rule options on game setup", "Game setup on a laptop" and the motion table), tests 47, 49, Design
  - Depends on: T27, T28
  - Done when:
    - The "Rules" group has the two switches, with the approved wording and the look of the Design, in light and dark mode.
    - Each switch works with the mouse, by touch and with the keyboard, and the knob does not slide with reduced motion.
    - For a computer game on a 1280 by 720 window, game setup does not scroll down. `e2e/layout.spec.ts` checks this.
    - Tests 47 and 49 pass. Tests 34 and 35 also cover game setup and a game with both options on.
  - Verify: `npm run check` and `npm run e2e`; then compare game setup with the Design at 375 by 812 and 1280 by 720
  - Notes: After this task, players can use the options. Do T30 next, so that How to play explains them.

- [ ] **T30 — Explain the rule options on How to play**
  - Refs: spec 6.1.11 items 1, 3, 4 and 7, spec 6.4.4, test 50
  - Depends on: T29
  - Done when:
    - "Our house rules" says that two of the rules can be changed, what each option does, and that both are off by default.
    - "Using the game" says where to turn them on, and what happens to "End turn".
    - "Taking", "Jumping again" and "Kings" are still true when an option is on.
    - Test 50 passes.
    - The owner has approved the wording, before the pull request merges.
  - Verify: `npm run check` and `npm run e2e`
  - Notes:

- [ ] **T31 — Play the live games and check the definition of done (manual)**
  - Refs: spec 9, plan 8.4 step 4
  - Depends on: T30
  - Done when:
    - The owner has played, on the live site, a computer game with each option on, and a two-player game with both on, on a phone and on a desktop.
    - Each item for the rule options in spec section 9 has its evidence in the pull request.
    - The API's logs show no failed requests from those computer games.
    - `README.md` has no untrue sentence, and the repository's About box on GitHub is still right.
    - One-off release steps for the rule options are removed from plan section 8.4, and the rollback text stays.
  - Verify: `npm run check`, `npm run audit` and `npm run e2e`; then the list above, in the pull request
  - Notes: When this task is ticked, suggest running `/retrospective`.

---

## Blocked

None. T27 waits for API T27.
