# Draughts Game web app — Plan

> **What this document is for:** It answers *how will we build it?* It turns the approved requirements in spec.md into a design, and it is agreed before any code is written.

Status: Approved
Last updated: 2027-01-02

---

## 1. Approach

Rebuild the web app in the same repository, on Vite, React and TypeScript, and replace the Create React App code in `src/`. The game rules become one pure TypeScript module, ported from the API's move generator and tested on its own (spec section 3, goal 4). One reducer holds the game state. The board and pages are drawn from that state, with no changes in place (spec section 4.1, items 1 to 3). A GitHub Actions workflow checks every pull request and deploys `main` to GitHub Pages with no stored token (spec section 3, goal 2, and section 6.5, item 5).

The work runs in five phases:

1. **Tooling and delivery.** Replace the build tools and add the new workflow. The workflow checks every pull request. It does not deploy yet, so the old game stays live (section 8.3).
2. **Rules.** The rules module, with every rule example in spec section 6.2.1 as a test.
3. **Game.** The game state, the API service, the board, the computer's turn, undo, saving, and errors, in the new look.
4. **Pages.** Game setup, How to play and About, with the real content.
5. **Release.** Accessibility checks, the owner's sign-off, and the release.

### 1.1 Options considered

| Option | Pros | Cons |
| --- | --- | --- |
| Refactor the current Create React App code step by step | Keeps working code at every step | Create React App is deprecated ([React blog, 2025-02-14](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)). Almost every file changes anyway: JavaScript to TypeScript, the logic split, the redesign. |
| **Rebuild in the same repository** | Current tools from the start. The history, the issues and the GitHub Pages address stay. | The live site keeps the old app until phase 5. |
| A new repository | A clean start | Loses the history and the Pages address `ollierumbol.github.io/draughtsgame`, which the API's CORS rule depends on (spec section 2.5). |

Chosen: rebuild in the same repository. The old app stays live from the `gh-pages` branch until the new app is ready (section 8.3).

| Option | Pros | Cons |
| --- | --- | --- |
| **Vite single-page app** | Static files, which GitHub Pages serves as they are (spec section 5.4). The current default for a single-page app with static hosting (`~/.claude/rules/react.md`). | None for this site. |
| Next.js | Server rendering and server routes | GitHub Pages cannot run server code. The site has no search-engine need. |

Chosen: Vite.

### 1.2 Rule options

The rule options (spec section 2.7) are a second, smaller piece of work on the finished app. It has three steps:

1. **Rules and state.** The rules module, the reducer and the saved game take the options. No screen sets them yet, so the game does not change for a player.
2. **API.** The service sends both fields. This needs the API release first (spec section 8, item 7).
3. **Screens.** Game setup, the status card, the announcements and How to play. Players can use the options from here.

---

## 2. Configuration

Nothing in this site is secret (spec section 6.5, item 5). Every setting is in the repository.

| Setting | Value | Where | Notes |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | `https://func-draughts-game-chhwarhkf4hphjf0.uksouth-01.azurewebsites.net/api` | `.env.production` | Read once in `src/services/api.ts`. Spec section 5.1. |
| `VITE_API_BASE_URL` | `/api` | `.env.development` | The Vite dev server forwards `/api` to the live API (section 3.5, decision 9). |
| `VITE_API_BASE_URL` | `https://api.test/api` | `.env.test` | Vitest runs in `test` mode, which reads neither file above. MSW answers requests to this address, so no test request leaves the computer. |
| Vite `base` | `/draughtsgame/` | `vite.config.ts` | The site is served under this path (spec section 2.5). |
| Dev proxy target | The production base URL, without `/api` | `vite.config.ts` | Used by `npm run dev` only. |
| Request time limit | 15,000 ms | `src/services/api.ts` | Spec section 6.1.9, item 5. A constant, not a setting, because it changes only with the spec. |
| Animation timings | See section 3.6, "Motion" | `src/components/board/timings.ts` | Constants. One file, so they can be tuned in one place. |
| Saved game key | `draughts.game.v1` | `src/services/storage.ts` | The `v1` lets a later version discard old saves (spec section 6.1.8, item 5). |
| Theme key | `draughts.theme` | `src/services/storage.ts` | `"light"` or `"dark"`. Missing means "use the device" (spec section 6.4.1, item 2). |
| Node.js | 26 (the current LTS, checked on 2026-11-14) | `.nvmrc` and the workflow | Spec section 3, goal 1. Every chosen package also supports Node 24, which the owner's computer has today. |

Vite exposes only variables that start with `VITE_` to the browser ([Vite env docs](https://vite.dev/guide/env-and-mode)). None of them is secret.

`api.ts` throws when it is loaded and `VITE_API_BASE_URL` is empty. So a missing setting fails the tests and the first page load, not a game in progress.

---

## 3. Architecture

### 3.1 Components

The folders follow "Project structure" in `~/.claude/rules/react.md`, plus `src/game/` for the rules and the game state, which are plain TypeScript.

```
src/
  main.tsx                  Start-up: fonts, theme, router
  routes.tsx                All routes, in one place (section 3.3.5)
  game/                     Plain TypeScript. Imports nothing from React.
    board.ts                Board type, square helpers, starting board
    rules.ts                Legal moves, steps of a chain, applying a move, end of the game
    path.ts                 The jump order of the computer's move (spec section 6.1.5, item 4)
    game-state.ts           The reducer: the whole game, undo history and phases
    saved-game.ts           Checking a saved game read back from storage
  services/
    api.ts                  GetNextMove and GetPotentialMoves (spec section 5)
    storage.ts              localStorage, wrapped so that a failure never breaks the game
  hooks/
    useComputerTurn.ts      Asks the API, with time limit and cancel
    useTips.ts              Show tips
    useSavedGame.ts         Load on start, save after every turn
    useComputerMoveSteps.ts Shows the computer's move one jump at a time, with the pause
    useTheme.ts             Light or dark, and the button
    usePrefersReducedMotion.ts
  components/
    board/                  Board, Square, Piece, marks, animation, keyboard
    layout/                 Header, navigation, light and dark button, footer
    live-region/            Screen reader announcements
  pages/
    play/                   Setup, game screen, status, controls, captured stacks
    how-to-play/            Rules text and the small board pictures
    about/                  Tribute, photo, how it's built
    not-found/
  styles/
    tokens.css              Colours, type, spacing, motion, for light and dark
    global.css
  types/
e2e/                        Playwright tests (section 7)
```

What each part depends on:

* `game/` depends on nothing else in the app. It is the rules engine that spec section 3, goal 4 requires to be testable without drawing the page.
* `services/` depends on `game/` for types only.
* `hooks/` connect `services/` and `game/` to React.
* `components/` and `pages/` draw the state and send actions. They do not contain rules.

### 3.2 Existing code to follow or reuse

* `DraughtsGameFunctionService/Engine/MoveGenerator.cs` in the API repository (read on 2026-11-14). `rules.ts` ports its logic, so that the web app and the API agree (spec section 6.2.1):
  * simple moves, and capture chains found depth first, with each landing square as a separate move;
  * a captured piece stays on its square until the move ends. So it cannot be captured twice, and no piece can land on its square;
  * a king may land on the square where its chain started;
  * a man that reaches the far row becomes a king, and its chain stops;
  * two chains with the same start, end and captured set are one move.
* `DraughtsGameFunctionTests/` in the API repository. The worked examples in spec section 6.2.1 come from it, and the tests here use the same boards.
* `src/logic/api.js` on `main` shows the request and response field names. It is replaced, not reused.
* Nothing else from the old `src/` is reused. `src/logic/helpers/` has the defects in spec section 4.1, item 11. `src/logic/automatedPlayerV*.js` is unused.

### 3.3 Interfaces and contracts

#### 3.3.1 Game types (`src/game/board.ts`)

```ts
// The API's encoding (spec section 2.3). The web app never uses 6.
export type Cell = 0 | 1 | 2 | 3 | 4 | 5;
export type Board = readonly (readonly Cell[])[]; // 8 rows of 8
export type Player = 1 | 2;
export type Position = { row: number; col: number };

export type Move = {
  from: Position;
  to: Position;
  captured: Position[]; // in jump order
  path: Position[]; // every landing square, in order. One item for a simple move.
};
```

#### 3.3.2 Rules (`src/game/rules.ts`, `src/game/path.ts`)

```ts
// The two rule options (spec section 2.7).
export type RuleOptions = { menCanTakeKings: boolean; mustFinishChain: boolean };
export const HOUSE_RULES: RuleOptions; // both off

export function legalMoves(board: Board, player: Player, rules: RuleOptions): Move[];
export function hasMove(board: Board, player: Player, rules: RuleOptions): boolean;

// The next steps for one piece. During a chain, only further jumps by the same piece.
export type Step = { to: Position; captured: Position | null };
export type ChainSoFar = { start: Position; captured: Position[] };
export function nextSteps(board: Board, from: Position, chain: ChainSoFar | null, rules: RuleOptions): Step[];

// Applies a whole move: removes the captured pieces and promotes a man on the far row.
export function applyMove(board: Board, move: Move): Board;

// Spec section 2.1, item 7, for the player who moves next. The reason is shown with the result (spec section 6.3).
export type Outcome =
  | { kind: "playing" }
  | { kind: "win"; winner: Player; reason: "noPieces" | "noMoves" };
export function outcome(board: Board, toMove: Player, rules: RuleOptions): Outcome;

// Spec section 6.1.5, items 3 and 4. Null when no legal chain matches, which counts as a failure.
export function findPath(board: Board, player: Player, from: Position, to: Position, takes: Position[], rules: RuleOptions): Move | null;
```

The options change two places in `rules.ts`, the same two as in the API's move generator:

* `menCanTakeKings`: `canCapture` also lets a man take a king. Every function above uses it, so targets and the end of the game follow the option.
* `mustFinishChain`: `captureChains` adds a landing square only when no further jump is possible from it. So `legalMoves` and `findPath` refuse a computer move that stops early (spec section 6.2.4, example 37). `nextSteps` does not change, because it gives one jump at a time.

`rules` is a required argument with no default value, so the compiler finds every caller.

`findPath` checks legality and finds the jump order in one step. It searches the chains from `from`, under the same rules as `legalMoves`, for one that ends on `to` and captures exactly the squares in `takes`, in any order. The first one found is used (spec section 6.1.5, item 4, and example 17).

#### 3.3.3 Game state (`src/game/game-state.ts`)

```ts
export type Settings = {
  opponent: "twoPlayers" | "computer";
  level: "easy" | "normal" | "hard"; // the API names (spec section 2.4)
  firstPlayer: Player;
  rules: RuleOptions; // fixed for the whole game (spec section 6.1.1, item 6)
};

export type Phase =
  | { kind: "turn"; selected: Position | null; chain: ChainSoFar | null }
  | { kind: "computerThinking"; requestId: number }
  | { kind: "computerMoving"; move: Move; step: number }
  | { kind: "computerFailed"; requestId: number }
  | { kind: "over"; result: Result };

// Spec section 6.3. "gaveUp" also tells canUndo that Undo is not offered (spec section 6.1.7, item 7).
export type Result = { winner: Player; reason: "noPieces" | "noMoves" | "gaveUp" };

export type Snapshot = { board: Board; toMove: Player; capturedBy: Record<Player, number> };

export type GameState = {
  settings: Settings;
  board: Board;
  toMove: Player;
  capturedBy: Record<Player, number>;
  turnStart: Snapshot; // the start of the current turn, for Undo during a chain
  history: Snapshot[]; // the start of each finished turn, for Undo
  lastComputerMove: { from: Position; to: Position } | null;
  requestCount: number; // the requests for the computer's move so far. The next one gets requestCount + 1.
  phase: Phase;
};

export type Action =
  | { type: "select"; at: Position }
  | { type: "chooseTarget"; at: Position }
  | { type: "endTurn" }
  | { type: "undo" }
  | { type: "giveUp" }
  | { type: "computerMoveReceived"; requestId: number; move: Move }
  | { type: "computerMoveFailed"; requestId: number }
  | { type: "computerStepShown" }
  | { type: "retry" };

export function newGame(settings: Settings): GameState;
export function gameReducer(state: GameState, action: Action): GameState;
export function canUndo(state: GameState): boolean;
export function canEndTurn(state: GameState): boolean; // during a chain, unless the chain must be finished
```

Rules that the reducer enforces:

* **Select.** `select` on the selected piece clears the selection. `select` on another own piece switches to it. Any other square clears the selection. During a chain, `select` and a click on a square that is not a target do nothing (spec sections 6.1.2 and 6.1.3).
* **Moves and chains.** `chooseTarget` applies one step. When further jumps exist, and the man has not just become a king, the phase keeps `chain` (spec section 6.1.3). Otherwise the turn ends.
* **End turn.** `canEndTurn` is the one place that decides whether a chain can stop. The reducer ignores `endTurn` when it is false. The controls, the status title and the announcement use it too, so they always agree (spec section 6.1.3, item 7).
* **End of a turn.** At the end of every turn, the reducer pushes `turnStart` to `history`, then checks `outcome` (spec section 6.1.6, item 1). The next turn's `turnStart` is the board after this turn. Then:
  * if the game is over, the phase becomes `over`;
  * if it is the computer's turn, the phase becomes `computerThinking`;
  * otherwise, the phase becomes `turn` for the next player.
* **Undo** (spec section 6.1.7):
  * In a computer game, it pops snapshots until the snapshot is for the person's turn. So it removes the computer's reply and the person's turn together.
  * During a chain, it restores `turnStart`.
  * `canUndo` is false while the phase is `computerThinking` or `computerMoving`, or after a player gives up.
  * In a computer game, `canUndo` is also false when `history` holds no snapshot for the person's turn. This happens in a game that the computer started, before the person's first turn ends. Undo never restores a snapshot for the computer's turn, so it never starts a new request.
* **Computer moving.** In `computerMoving`, `board` changes at each `computerStepShown`, so the state matches what the screen shows. After the last jump, one more `computerStepShown` ends the turn, once the last slide and any crowning have been shown. So the turn passes only when the move has been shown (spec section 6.1.5, item 7). The owner approved this on 2026-11-23.
* **Give up during the computer's turn.** In `computerThinking` or `computerMoving`, `giveUp` restores `turnStart`, which is the board before the computer's move. Then the phase becomes `over`, and the computer wins (spec section 6.1.6, item 4). The hook's cleanup cancels the request or the animation.
* **Stale responses.** `requestCount` counts the requests in this game, and each new request gets `requestCount + 1`, so `requestId` goes up by one for every request. A `computerMoveReceived` or `computerMoveFailed` with an old `requestId` is ignored (spec section 6.6, item 5).
* **Purity.** The reducer is pure. It never calls the API or storage. Hooks do that (section 3.3.4).

#### 3.3.4 API service (`src/services/api.ts`)

```ts
export type Level = "easy" | "normal" | "hard";

export type ApiFailure =
  | { kind: "network" }
  | { kind: "timeout" }
  | { kind: "http"; status: number }
  | { kind: "badBody" }
  | { kind: "unsuccessful" }; // successful: false in the body

export type ApiResult<T> = { ok: true; value: T } | { ok: false; failure: ApiFailure };

export type ApiMove = { from: Position; to: Position; takes: Position[] };

// timeLimitMs defaults to 15,000 (section 2). Tests pass a short limit (section 7.1).
export function getNextMove(board: Board, level: Level, rules: RuleOptions, signal: AbortSignal, timeLimitMs?: number): Promise<ApiResult<ApiMove>>;
export function getTips(board: Board, player: Player, rules: RuleOptions, signal: AbortSignal, timeLimitMs?: number): Promise<ApiResult<Position[]>>;
```

How the service behaves:

* **Requests.** It sends `{ "Difficulty": level, "Board": board }` and `{ "Board": board, "TipFor": player }` (spec sections 5.1 and 5.2). Each also carries `MenCanTakeKings` and `MustFinishChain`, always both, as `true` or `false` (spec section 5.5).
* **Body check.** It checks the body by hand, with a small type guard for each response. It returns a typed result and never throws. A library such as Zod is not needed for two small response shapes.
* **Time limit.** It combines the caller's signal with `AbortSignal.timeout(timeLimitMs)` through `AbortSignal.any` ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/any_static)). This works in every browser that spec section 6.5, item 2 lists.
* **Who calls it.** `useComputerTurn` calls `getNextMove` while the phase is `computerThinking`. Then it runs `findPath`, and dispatches `computerMoveReceived` or `computerMoveFailed`. Its effect cleanup aborts the request when the phase changes, for example on Give up or New game.

#### 3.3.5 Routes (`src/routes.tsx`)

React Router's hash router keeps the old addresses working (spec section 6.1.10). GitHub Pages serves one `index.html`, so a hash router needs no 404 workaround.

| Address | Page |
| --- | --- |
| `#/` | Play |
| `#/howtoplay` | How to play |
| `#/about` | About |
| anything else | Not found |

#### 3.3.6 Board component

```ts
type BoardProps = {
  state: GameState;
  dispatch: (action: Action) => void;
  tips: Position[]; // from useTips
};
```

The board uses the ARIA grid pattern: `role="grid"`, with rows and `gridcell`s, and one roving `tabindex`. All 64 squares are cells. The arrow keys move the focus one square up, down, left or right, light squares included, and stop at the edge of the board. A light square is named, for example, "Row 8, column 2, light square", and Enter or Space on it does nothing. The owner chose every square over dark squares only on 2026-11-15, because it is the standard grid behaviour. Enter or Space act on the focused cell. Escape clears the selection ([ARIA APG grid pattern](https://www.w3.org/WAI/ARIA/apg/patterns/grid/)). Each cell's accessible name follows spec section 6.4.3, item 2. Announcements go to one polite live region.

### 3.4 Data model

**Saved game (`localStorage`, key `draughts.game.v1`).** The `GameState` from section 3.3.3, saved as JSON after every change to it, except a change of selection, a step inside a chain, and `computerStepShown`. So the save points are: Start game, the end of every turn (which includes game over and the start of the computer's turn), Undo, Give up, a failed computer move, and Try again.

* The phases `computerThinking` and `computerMoving` are saved as `computerThinking`. So a refresh asks the API again (spec section 6.1.8, item 3).
* `computerMoving` is saved as `computerThinking`, with the board from before the computer's move, and `requestId` = `requestCount`.
* A selection is not saved. After a refresh, no piece is selected.
* A chain in progress is not saved, so a refresh mid-chain returns to the start of that turn.
* After Undo, the saved game is the restored one. So a refresh does not bring back the undone turns.
* The game is written whenever its saved form changes, except during a chain. So a selection and a computer jump being shown write nothing.

`saved-game.ts` checks the parsed JSON before it is used:

* 8 rows of 8 cells, with values 0 to 5;
* the settings values;
* `turnStart` and every snapshot in the history, with `turnStart` for the player to move;
* the captured counts and `requestCount`, as whole numbers of 0 or more;
* the last-move mark: two squares on the board, or none;
* the phase: only a phase that is saved (`turn` with nothing selected, `computerThinking`, `computerFailed` or `over`), and one that fits whose turn it is. A request id must be from 1 to `requestCount`.

Anything that fails a check is discarded (spec section 6.1.8, item 5).

**Games saved before the rule options.** Their settings have no `rules`. `parseSavedGame` adds `HOUSE_RULES` when `rules` is missing, before the checks (spec section 6.1.8, item 9). When `rules` is there but is not two booleans, the game is discarded like any other damaged save. The storage key stays `draughts.game.v1`, because a new key would lose every saved game.

**Theme (`localStorage`, key `draughts.theme`).** `"light"` or `"dark"`, written only when the player uses the light and dark button.

**Storage failures.** Every read and write is wrapped in `try`/`catch`. If storage is not available, the game runs without saving (spec section 6.6, item 10).

### 3.5 Key decisions

| # | Decision | Choice | Why | Alternatives rejected |
| --- | --- | --- | --- | --- |
| 1 | Language | TypeScript 6.0, `strict` | `~/.claude/rules/react.md`. TypeScript 7.0 is the newest version, but `typescript-eslint` 8.72 supports only versions below 6.1 (its `peerDependencies`, checked on 2026-11-14). | TypeScript 7.0, until `typescript-eslint` supports it |
| 2 | Memoization | React Compiler through Babel (`@rolldown/plugin-babel` and `babel-plugin-react-compiler`) | The rules file enables it in new projects. The `@vitejs/plugin-react` 6.3 README marks the native compiler option "experimental", and the Babel route is the stable one. | The native compiler option; manual `useMemo` |
| 3 | State | One `useReducer` over `GameState`, in the Play page | Many values change together (board, turn, history, phase). This fixes spec section 4.1, items 1 to 3. | Context for all state; a state library |
| 4 | Rules location | `src/game/`, ported from the API | One copy of the rules in the web app, matching the API (spec section 4.1, item 11, and section 6.2.1) | Calling the API for every check: slow, and it needs the network |
| 5 | Styling | CSS Modules, with tokens as CSS variables in `tokens.css` | Built into Vite, with no extra package. Bootstrap's look is on the avoid list (section 3.6). | react-bootstrap; Tailwind; CSS-in-JS |
| 6 | Animation | CSS transitions and the Web Animations API | The motion is small and fixed (section 3.6), so no library is needed. | Framer Motion; React Spring |
| 7 | Fonts | Served by the site through `@fontsource-variable/fraunces` and `@fontsource-variable/source-sans-3` | No request to Google, which keeps spec section 6.5, item 6 (no tracking). Both fonts use the SIL Open Font License. | Google Fonts links |
| 8 | Routing | React Router 8, hash router, from the `react-router` package | Section 3.3.5. One file of routes. `react-router-dom` stops at version 7 (`npm view`, 2026-11-15). | Paths with a GitHub Pages 404 workaround; hand-written hash routing |
| 9 | Local API calls | The Vite dev server proxies `/api` to the live API | The API allows only `ollierumbol.github.io` in a browser (spec section 5.3). A dev-server proxy calls it from Node.js, where CORS does not apply ([Vite `server.proxy`](https://vite.dev/config/server-options#server-proxy)). On 2026-11-14, a POST with `Origin: http://localhost:5173`, sent from outside a browser, got the normal tips response, so the API does not reject such requests. No change to the API is needed. | Add `localhost` to the API's CORS; run the API locally |
| 10 | Deployment | GitHub Actions, with `actions/upload-pages-artifact` and `actions/deploy-pages` | It needs no stored token, only the workflow's `pages: write` and `id-token: write` permissions ([GitHub Docs: custom workflows for Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)). This meets spec section 6.5, item 5. | The `gh-pages` package with the 2021 `TOKEN` secret |
| 11 | Tests | Vitest and React Testing Library for units and components; MSW for the API; Playwright and `@axe-core/playwright` for end-to-end and accessibility | `~/.claude/rules/react.md`. The accessibility checks in spec section 6.5, item 1 need a real browser for colour contrast, which jsdom cannot compute. | jsdom-only accessibility checks; Cypress |
| 12 | Old code | Remove the old `src/` in the tooling phase. The old app stays live from `gh-pages` until the release. | The new tools cannot build JSX in `.js` files. The owner chose on 2026-11-14 to keep the old game live, rather than show a placeholder (section 8.3). | Keeping both apps side by side; a placeholder page on the live site |
| 13 | A captured piece during the person's chain | Fades away at its jump, as the computer's do. `rules.ts` still treats its square as taken until the turn ends. | Matches the API (section 3.2), so both give the same moves. A chain can never land on a square it captured, because landings are an even number of rows from the start and captured pieces an odd number. So fading a captured piece at its jump changes nothing a player can do. | Keeping captured pieces on the board until the turn ends |
| 14 | Package updates | Dependabot version updates for npm and GitHub Actions, every Monday at 07:00 London time, as `~/.claude/rules/github.md` sets out. A release must be 7 days old before Dependabot proposes it. Minor and patch npm updates come as one pull request, each major update has its own, and all action updates come as one. It ignores `typescript` updates outside the range that `typescript-eslint` supports (decision 1), so it does not open a pull request that cannot install. Section 6 records the security updates. | Keeps spec section 6.5, items 5 and 7 true after the release, at no cost | Updating by hand |
| 15 | Licence | MIT, for the code only. The README says that the About tribute and the photos are not covered, and stay the owner's. | The repository is public, and `layout.md` lists `LICENSE` as a root file. The owner chose this on 2026-11-15. | No licence (default copyright); MIT for everything, which would let anyone reuse the tribute and the photos |
| 16 | Where the rule options live | In `Settings`, as one `rules` value, passed to every rules function | The settings are already fixed for a game, saved with it, and carried through Undo. So spec section 6.1.1, item 6 needs no new code. | A second piece of state beside the settings; two separate booleans, which can be swapped by mistake |
| 17 | The switch control on game setup | A native checkbox with `role="switch"`, drawn in CSS (section 3.6). The owner chose this look on 2027-01-01. | The browser gives the keyboard use, and a screen reader says "on" or "off". No package is needed. | "Off" and "On" buttons like the other choices, which make the card longer; a custom button with its own key handling; a component library |

### 3.6 Design direction

The owner made these choices between 2026-11-10 and 2026-11-14, from the mockups shown in the session.

| Item | Choice |
| --- | --- |
| References | A real wooden draughts board: grain, brass, worn edges, pieces you could almost pick up. A photo of the owner's family board, if the owner supplies one, sets the exact wood colours. |
| Character | Warm, traditional, calm, made with care |
| Signature | **The family board leads.** Wood grain on every square, and a walnut frame with a thin brass inlay. Three details support it and stay small: "For Ernest" with a crown set into the bottom edge of the frame; turned pieces with lathe rings; and captured men stacked beside the board. On desktop, each player's captured men form one upright stack beside the board. On a phone, they form short towers of up to four, side by side, above and below the board. The owner chose the towers on 2026-11-14, because one long sideways row of dark men merged into one shape. |
| Type | Fraunces (variable) for headings, at weight 500, and for the wordmark, at weight 600. Source Sans 3 (variable, weights 400 and 600) for everything else. Scale: 14, 16, 20, 24 and 32 px. Body text 16 px, line height 1.5. The design uses other sizes (11.5 to 26 px, with 14 px body text). This scale wins. |
| Colour | See the table below. |
| Motion | See the motion table below. |
| Avoid | Childish colours (bright primaries, mustard, hot pink, sky blue); flashy effects (glows, confetti, sparkles, bouncing banners); the default Bootstrap look (dark badges, big blue buttons, every block in a card); glossy plastic pieces. |
| Page size | The design's pages are 860 px wide, and the other pages keep that. On a window 1,000 px or wider, the Play page's board fills the window's height, less the header and the margins, from 320 px to 840 px (`--play-board-width` in `tokens.css`). The Play page's frame grows to fit it, and the side column and the setup card fill the rest, so the header keeps the same edges as the game. Narrower windows keep the design's columns, and phones are unchanged. The owner chose this on 2026-11-25, because the board left much empty space on a large screen. |
| Status note | The note under the status title says the last move, as the design does. `statusNote` works it out from the game state, so nothing new is stored or saved, and after Undo it says the move before. It compares the board at the start of the last finished turn with the board at the start of this turn, or, during a chain, with the board now. The computer's move takes its squares from `lastComputerMove`. Wording: "Player 1 moved row 6, column 1 to row 5, column 2.", "You jumped ..., taking a man.", "..., taking 2 pieces.", and the crowning as the screen reader says it. A person's king that ends where it began: "Player 1 jumped, taking 4 pieces." After Undo, a computer's king that ended where it began reads "The computer jumped, taking 4 pieces.", because Undo clears `lastComputerMove`. Room: one line, as the design does; the card grows with a longer note. Three lines on a phone pushed the board's bottom row off a 320 by 568 screen, and the side column between 641 and about 1,100 px wide needs up to five lines (T20 reviews). The owner chose this on 2026-11-27. |
| Wordmark | "Draughts" in Fraunces, weight 600, with the brass crown from the board's frame (the one beside "For Ernest") before it, in `--brass`: as tall as the capitals, with its base on the baseline and a word space before the "D". The crown is hidden from screen readers, so the link's name stays "Draughts". The design shows the word alone, at weight 500. The owner chose this on 2026-11-27, during the T20 sign-off, because the word alone looked too plain. |
| Status mark | A small picture before the status title: a man, 16 px, in the colour of the player who moves, or the brass crown when a player has won. During the computer's turn, and after its move fails, it is the computer's man. The words beside it still say whose turn it is, so the picture is hidden from screen readers and colour is not the only cue. The light man's edge is `--text-muted` in light mode, and the dark man's edge is `--text-muted` in dark mode, so each shows on the card. From 641 to 719 px wide, the side column is too narrow for the mark: in a game against the computer, it pushes titles such as "The computer is thinking…" to three or four lines, so the controls move. So the mark is hidden at those widths. From 720 px wide, and on a phone, every title fits in two lines with the mark. The owner chose this on 2026-11-27, during the T20 sign-off. |
| For Ernest on About | The tribute ends with the board frame's mark: the brass crown, then "For Ernest" in Fraunces, 16 px. The words are `--text-muted`, because brass text has too little contrast on the light page (3.7 to 1). The owner chose this on 2026-11-27, during the T20 sign-off. |
| Rule options on game setup | `docs/design/rule-switches.html`. A group called "Rules" after "Who moves first", with one row for each option: its name, a muted 14 px line under it, and a switch on the right, 44 by 26 px. From 641 to 719 px wide the switch is 38 px wide, so that the names stay on one line. The whole name can be clicked. On or off shows in the position of the knob as well as the colour. The owner chose switches over "Off" and "On" buttons on 2027-01-01. They approved the saved file the same day. On 2027-01-02 the owner approved the wording: "Men can take kings", with "A man can take a king, not only other men.", and "Must keep jumping", with "After a jump, a piece that can jump again has to. The first jump is still your choice." "Must keep jumping" follows How to play, which says "jump again" and never "multi-jump". |
| Game setup on a laptop | On a window at least 1,000 px wide and less than 860 px high, the setup card has less space between its parts, and its buttons are about 8 px shorter. The values are in `docs/design/rule-switches.html`. The words and the text sizes do not change. Without this, the switches push "Start game" below a 1280 by 720 window in a computer game. The owner chose this on 2027-01-02. |
| Rule options during a game | A line under the controls names each option that is on, in `--text-muted`, 14 px. It is not shown when both are off. The owner approved it in the same file on 2027-01-01. It is not in the status card, because one more line there pushes part of the board's bottom row off a 320 by 568 screen. |
| Approved design | `docs/design/site.html`, an interactive mockup of the whole site: the header, game setup, the game in both modes, How to play, About and "page not found". The owner approved the game screen on 2026-11-14, and the whole site on 2026-11-15. It shows the board, the pieces, every mark, the motion, light and dark mode, and the desktop and phone layouts. The comment at the top of the file lists where it differs from the real site. Where it and this plan differ, this plan wins. |
| Content | Spec section 6.1.11. The How to play text is drafted from spec section 2.1 and approved by the owner. The About tribute starts from `About.js` on `main`, with edits the owner accepts one by one. The owner supplies the photo. |

**Colour tokens.** The board and pieces use the same colours in both modes. Contrast was measured with the WCAG 2.2 formula on 2026-11-14. The rule for graphics needs at least 3 to 1, and the rule for text needs at least 4.5 to 1.

| Token | Light | Dark | Use | Contrast |
| --- | --- | --- | --- | --- |
| `--page` | `#F6EFE3` | `#1C1814` | Page background | — |
| `--surface` | `#FBF7F0` | `#26201A` | Cards and panels | — |
| `--border` | `#E3D5BE` | `#3A3027` | Hairlines | — |
| `--text` | `#3B2A1A` | `#EFE6D8` | Body text | 11.99, 14.27 |
| `--text-muted` | `#7A6650` | `#B8A890` | Labels, captions | 4.78, 7.60 |
| `--button` | `#EFE4D2` | `#302820` | Secondary buttons | — |
| `--button-primary` | `#5A3A22` | `#C9A25A` | One main action per view | — |
| `--on-primary` | `#FBF7F0` | `#1C1814` | Text on `--button-primary` | 9.53, 7.39 |
| `--brass` | `#9C7424` | `#C9A25A` | Current page and small page details. Not used on the board. | 3.72 on the light page, 7.39 on the dark page |
| `--link` | `#8A4B1F` | `#E0B96A` | A link in running text, 600 weight, with a 1.5 px underline in the same colour that grows to 3 px under the pointer. A link that leaves the site ends in a small arrow, on the same line as its words. How to play's contents links have the visible label "On this page:". The owner chose this on 2026-11-26, because the design's brass underline in the text colour looked like the header's "current page" line. | 5.91 on the light page, 6.33 on the light surface; 9.51 on the dark page, 8.68 on the dark surface |
| `--maple` | `#E8D3A9` | same | Light squares | — |
| `--walnut` | `#8A5A36` | same | Dark squares | — |
| `--frame` | `#5A3A22` | same | Board frame | — |
| `--board-brass` | `#9C7424` | same | King band, the frame's inlay, the crowning ripple | 3.60 on the light man, 4.25 on the dark man. The inlay is decoration. |
| `--board-mark` | `#CDA965` | same | "For Ernest" and the crown in the frame | 4.58 on the frame. The design's first brass, `#C9A25A`, was 4.27, below 4.5 for text. The owner chose the lighter brass on 2026-11-15. |
| `--man-light` | `#F4EBDD`, edge `#BFA884` | same | Player 1 pieces | 4.94 on walnut |
| `--man-dark` | `#1E140E`, edge `#0A0604` | same | Player 2 pieces | 3.10 on walnut |
| `--cream` | `#FFF6E2` | same | Target dots, last-move line | 5.43 on walnut |
| `--placeholder` | `#3B2A1A` | same | A photo on About that the owner has not supplied yet (the design's placeholder). The owner approved it on 2026-11-26. | `--maple` text 9.35, `--cream` text 12.75 |
| `--placeholder-stripe` | `rgba(255, 246, 226, 0.05)` | same | Faint stripes on that placeholder. Decoration. | — |
| `--stack-light-edge` | `#8A7458` | `#BFA884` | Edge of the captured ivory men stacked beside the board | 3.89 on the light page |
| `--stack-dark-edge` | `#8A7458` | `#8A7A68` | Edge of the captured dark men stacked beside the board, and the line between one man and the next | 3.89 on the light page, 4.26 on the dark page. A near-black edge made a row of dark men merge into one dark shape on a phone. |

The wood grain and the shadows use the `rgba` values in the design file. They are decoration, so they have no contrast need.

**How each board mark looks.** Spec section 6.4.2, item 5 requires that each mark looks different from the others.

| Mark | Look |
| --- | --- |
| King | Two men stacked, the top one offset, with a `--board-brass` band on the top man's edge. It differs from a man by shape and by the band, not by colour alone (spec section 6.4.2, item 6). |
| Selected piece | Lifted: it rises a few pixels, grows to 110% and casts a soft shadow. The player's other pieces step back: they shrink to 86% and fade to 70%, for both players. The step-back is the same during a chain. Light men at 70% are 3.31 to 1 on walnut. Dark men at 70% are 2.34 to 1, below 3 to 1 (measured on 2026-11-15); shrinking does not change that. The owner chose shrink and fade on 2026-11-23, with the exception in spec section 6.5, item 1. |
| Target | A cream dot, 30% of the square, which fades in |
| Computer's last move | A 2 px cream line inside the start and end squares |
| Tip | A cream ring, 60% of the square, with no fill. A target is a solid dot, so the two look different. |
| Keyboard focus | A two-tone ring around the square: 2 px `--cream` inside 2 px `--man-dark`. Brass alone is too close to walnut (1.37 to 1). Each tone passes 3 to 1 on one of the squares: the dark tone on maple (12.33) and on walnut (3.10), and the cream on walnut (5.43). It sits outside the other marks. |

**Motion.** Every timing is in `timings.ts`.

| What | How | Time |
| --- | --- | --- |
| Lift on select | Rises and grows, with a small overshoot (`cubic-bezier(.2,.9,.3,1.25)`) | 180 ms |
| Put down | Reverses the lift | 180 ms |
| Target dots | Fade and grow in | 180 ms |
| The computer's thinking | Its move starts at least 700 ms after the person's move has landed, as the design does. A slower answer adds no wait. The same with reduced motion. The owner chose this on 2026-11-25, because the computer's move came too soon after the person's on Easy and Normal. | 700 ms at least |
| The computer's jump | Slides to the landing square and grows to 116% halfway | 380 ms each, then a 180 ms pause |
| The person's move or jump | The same slide | 200 ms |
| Captured piece | Fades and shrinks to 50%, starting halfway through the jump | 60% of the jump time |
| Promotion (crowning) | The piece rises and grows (180 ms). The second disc and the brass band appear, and one soft brass ripple spreads out from the piece (420 ms). The piece settles back down with a small dip (260 ms). The owner chose this on 2026-11-14, over a man dropped on top and a band drawn around the edge. The same animation is used for the computer's men. | About 600 ms in all |
| "Show me" on How to play | The rule pictures use the same slide, capture fade and crowning as the computer's move, then return to the still picture after about 1 s. | The computer's timings |
| Rule option switch | The knob slides across. Instant with reduced motion. | 180 ms |
| Reduced motion | When the device asks for reduced motion, slides, lifts and the crowning are instant. Fades stay, shortened to 100 ms. The computer's jumps are still shown one at a time, with the pause, so captures can still be counted. | — |

The design is checked against these choices before the owner signs off (spec section 6.4.1, item 1). The owner decides matters of taste.

---

## 4. Error handling

| Situation | Behaviour |
| --- | --- |
| GetNextMove: no network, or `fetch` rejects | `{ kind: "network" }`. The phase becomes `computerFailed`, with the message and "Try again" (spec section 6.1.9). A response that the browser blocks for CORS, such as an error page with no CORS header, also shows as this. |
| GetNextMove: no answer in 15 s | `{ kind: "timeout" }`. Same as above. |
| GetNextMove: any status other than 2xx, for example 400 ("Player 2 has no legal moves."), 403 when the API app is stopped, or 500 | `{ kind: "http" }`. Same as above. The body is not read, and the `errorMessage` is not shown (spec section 6.1.9, item 4). |
| GetNextMove: a 2xx response whose body is not JSON, or not the expected shape | `{ kind: "badBody" }`. Same as above. |
| GetNextMove: HTTP 200 with `successful: false` | `{ kind: "unsuccessful" }`. Same as above. |
| GetNextMove: a legal-looking body, but `findPath` returns null | Same as above (spec section 6.1.9). |
| GetNextMove: cancelled by Give up or New game | The abort is expected. Nothing is shown. A late response is ignored, by `requestId` (spec section 6.6, item 5). |
| Try again | Sends the same request again. Every request is a read with no side effects, so a repeat is safe. |
| GetPotentialMoves: any failure above | A short note beside "Show tips": "Tips aren't available right now." The game goes on (spec section 6.1.4, item 4). |
| GetPotentialMoves: the answer arrives after the board or the turn changed | Ignored. `useTips` aborts the request when the board changes (spec section 6.6, item 15). |
| The API is older than the web app, and ignores the rule options | Its move may be refused by `findPath`, which shows the failure message and "Try again". The release order prevents this (section 8.4). |
| `localStorage` throws, or is full | Caught. The game goes on without saving (spec section 6.6, item 10). |
| Saved data fails the check | Discarded, and game setup is shown (spec section 6.1.8, item 5). |
| An unexpected exception while drawing | An error boundary around each page shows "Something went wrong" with "New game", which clears the saved game. The header and the other pages keep working. React 19 still needs a class component for an error boundary, and `~/.claude/rules/react.md` forbids class components, so the boundary comes from `react-error-boundary` (6.1.6, which supports React 19). |

The service checks in this order: `fetch` rejected (`network`, or `timeout` when the time limit aborted it), then the status (`http`), then the body (`badBody`), then `successful` (`unsuccessful`). Test 17 follows the same order.

No request is retried by itself. Spec section 6.1.9 asks for a "Try again" control, not automatic retries.

---

## 5. Observability

The site has no analytics and no logging service (spec section 3, non-goals, and section 6.5, item 6).

How to tell whether it works:

* **Every pull request:** the workflow's checks (section 8.2) show pass or fail on the pull request.
* **Every deploy:** the "github-pages" environment on GitHub shows each deployment, its commit and its URL.
* **API calls:** the API's own logs (Application Insights, in its repository) record each request with its status and duration. A normal game shows only HTTP 200s (spec section 9).
* **In the browser:** an API failure is shown to the player (section 4), and never only in the console. `console.log` calls are removed before a commit (`~/.claude/rules/react.md`). The lint rule `no-console` enforces this.

---

## 6. Security

| Item | Decision |
| --- | --- |
| Secrets | None in the site. The API is anonymous (spec section 5.3), and its URL is public. |
| CI credentials | No personal access token. The deploy job uses the workflow token, with `pages: write` and `id-token: write` on that job only. The other jobs get `contents: read`. The old secrets `EMAIL`, `TOKEN` and `USERNAME` (from 2021) are deleted after the first deploy from Actions (section 8.3). |
| Third-party actions | First-party `actions/*` are pinned to a major version. Any third-party action is pinned to a full commit SHA. This follows the API repository's workflow. |
| Content Security Policy | A `<meta http-equiv="Content-Security-Policy">` tag, because GitHub Pages cannot set headers: `default-src 'self'; connect-src 'self' https://func-draughts-game-chhwarhkf4hphjf0.uksouth-01.azurewebsites.net; img-src 'self' data:; style-src 'self' 'unsafe-inline'; font-src 'self'; script-src 'self'; base-uri 'self'; form-action 'none'`. `'unsafe-inline'` for styles is needed for the inline `style` attributes that place pieces. A small Vite plugin (`transformIndexHtml`) writes the tag at build time, with the host taken from `VITE_API_BASE_URL`, so the address is set in one place. |
| Untrusted input | API responses (section 3.3.4) and saved data (section 3.4) are checked before use. No HTML is rendered from data. |
| Personal data | None. Storage holds only the game and the theme (spec section 6.5, item 6). |
| Vulnerabilities | `npm audit` runs in CI with no `audit-level`, so any vulnerability fails the job ([npm audit docs, exit code](https://docs.npmjs.com/cli/commands/npm-audit)) (spec section 6.5, item 5). An owner-approved exception is recorded in `docs/audit-exceptions.md`, as one row of a table with the columns advisory ID (`GHSA-…`), package, reason and review date. CI reads it through an `npm audit` wrapper script. The script fails on any advisory that is not in the table, and on a row whose review date has passed. |
| Dependency updates | Dependabot alerts, Dependabot security updates and grouped security updates are on in the repository settings. The owner turns them on, because they are repository settings. Security updates come as one pull request for all affected npm packages, and they do not wait for the 7-day cooldown. Version updates follow decision 14. Dependabot pull requests must pass the same required checks as any other pull request, and the owner reviews and merges each one. No auto-merge. |
| Branch protection | A ruleset on `main`, as `~/.claude/rules/github.md` sets out, made after the new workflow has run once. The owner makes it, because it is a repository setting. |

---

## 7. Testing

### 7.1 Principles

* **Rules:** Vitest unit tests for `src/game/`, with no rendering (spec section 3, goal 4). Every example in spec section 6.2.1 is a test, with the same board.
* **Reducer:** Vitest unit tests that send `Action`s to `gameReducer` and check the next `GameState`. These cover undo, chains, phases, and stale responses.
* **Components:** React Testing Library with `user-event`. Elements are found by role and accessible name. The API is mocked at the HTTP boundary with MSW.
* **End to end:** Playwright, against a production build served by `vite preview`, with the API mocked by Playwright's `page.route`. No test calls the live API, so CI never depends on it, or costs it anything.
* **Browsers:** the Playwright projects are `chromium`, `firefox` and `webkit` at desktop size, and `chromium` and `webkit` at a phone size. They stand in for spec section 6.5, item 2. The owner's games at the release (T21) cover the real phone browsers.
* **Accessibility:** `@axe-core/playwright` on each page and game state in spec section 6.5, item 1, in light and dark mode, at 320 px and 1280 px wide. It runs with the tags `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa` and `wcag22aa`, so the WCAG 2.2 target size rule is included. The keyboard and screen reader games are owner steps.
* **Time and randomness:** the tests use Vitest's fake timers for animation timings. They do not use them for the 15 s limit: on Node 24.19, `AbortSignal.timeout` made no call to the global `setTimeout`, so fake timers cannot move it on (probe, 2026-11-15). Test 17 passes a short `timeLimitMs` instead (section 3.3.4). T8 proves this works with MSW before it writes the other cases. The web app uses no randomness.
* **Old tests:** removed with the old code. They test the old JavaScript files.

### 7.2 Tests

| # | Test | Spec | Defect it catches |
| --- | --- | --- | --- |
| 1 | Starting board and square helpers: dark squares, and rows 0 to 7 | 2.3 | Wrong board set-up |
| 2 | `legalMoves`, examples 1 to 6, each as a set of moves (start, end, captured set) | 6.2.1 #1–6 | Any rule differing from the API: king directions, man takes king, loops, chains that end where they began |
| 3 | Example 7: tips from `legalMoves` match the API's tip list, so the web app's rules and the API agree | 6.2.1 #7 | Drift between the two rule sets |
| 4 | `nextSteps`: example 8 (targets), example 11 (switching pieces), and that a piece with no moves gives none | 6.1.2; 6.2.1 #8, #11 | Wrong targets marked |
| 5 | Chains: example 9 (stays selected, next jump shown), example 10 (End turn) | 6.1.3; 6.2.1 #9–10 | Forced continuation; a lost "End turn" |
| 6 | Promotion ends a chain: example 12 | 2.1 item 6; 6.2.1 #12 | A new king jumping again |
| 7 | A captured piece cannot be captured again in the same chain, whether it is still drawn or has faded, and no chain lands on a square it captured (decision 13) | 2.1 item 5; 3.2 | A piece captured twice; a chain that the API would not allow |
| 8 | `outcome`: examples 13 and 14, a player with no pieces, and a position where neither player can move, each with its winner and reason | 2.1 item 7; 6.2.1 #13–14; 6.3 | Spec 4.1, item 7: the API asked for a move after the game ended; the old tie rule left in by mistake |
| 9 | `findPath`: examples 15 to 18, including `takes` in board order and an illegal response | 6.1.5 items 3–4; 6.2.2 | Spec 4.1, item 4: the chain shown in one step; illegal moves accepted |
| 10 | Reducer: select, select again (put down), switch, choose a non-target | 6.1.2 | Spec 4.1, item 13: the invalid-move dialog |
| 11 | Reducer: undo in a computer game (example 19), in a two-player game (example 21), mid-chain (example 22), and in a game the computer started | 6.1.7; 6.2.3 #19, #21, #22 | Spec 4.1, item 1: undo in place; an Undo that starts a new request |
| 12 | Reducer: `canUndo` is false while thinking or moving (example 20), true after a failure (example 24), and false in a game the computer started until the person's first turn ends | 6.1.7 items 4, 6 | Spec 4.1, item 2: undo racing the computer |
| 13 | Reducer: undo after a win continues the game; not after Give up | 6.1.7 item 7 | Wrong final state |
| 14 | Reducer: give up in each mode, including while the computer is thinking, and while its move is being shown (the board from before the computer's move is kept) | 6.1.6 item 4 | Spec 4.1, item 9: give up did nothing; half a computer move left on the board |
| 15 | Reducer: a stale `requestId` is ignored | 6.6 item 5 | A late move played on a new game |
| 16 | Reducer: the reducer never changes its input. The test deep-freezes the input state. | 3, goal 4 | Spec 4.1, item 3: state changed in place |
| 17 | `api.ts` with MSW: success, 400, 500, 403 HTML, `successful: false`, a bad body, network error, timeout and abort, each giving the right `ApiResult` | 5.1, 5.2, 6.1.9 | Spec 4.1, item 10: hidden errors |
| 18 | `api.ts`: the request body is exactly `Difficulty` and `Board`, with no 6 in the board | 3, goal 7; 6.1.5 item 1 | Old fields sent; tips sent to the API |
| 19 | `saved-game.ts`: a good save, a damaged JSON, a wrong board size, a bad cell value, an old key | 6.1.8 item 5; 6.6 item 9 | A broken save breaking the game |
| 20 | `storage.ts`: storage that throws on read and write | 6.6 item 10 | Private windows breaking the game |
| 21 | Component: setup defaults, level shown only for the computer, and Start game | 6.1.1 | Wrong defaults |
| 22 | Component: Show tips loads, marks squares, hides on a turn change, shows a note on failure, and is not available during a chain | 6.1.4 | Tips left on the board |
| 23 | Component: the computer's move is shown one jump at a time (fake timers), with captures removed at their own jumps, then the last-move mark | 6.1.5 items 4, 9 | Spec 4.1, item 4 |
| 24 | Component: failure shows the message and "Try again"; Try again succeeds (examples 24 and 25) | 6.1.9; 6.2.3 #24–25 | Spec 4.1, item 10 |
| 25 | Component: the board grid's keyboard use (arrows over every square, stopping at the edges; Enter, Space, Escape) and square names, including a light square | 6.4.3 | Keyboard play missing |
| 26 | Component: announcements in the live region for a move, a capture, the computer's move, a failure and the result | 6.4.3 item 3 | Silent screen reader |
| 27 | Component: the light and dark button, its name and the mode it shows, and that it is remembered | 6.4.1 item 2 | Theme not kept |
| 28 | Component: routes `#/`, `#/howtoplay`, `#/about` and an unknown address | 6.1.10 | Broken old links |
| 29 | Component: the About page has no project cards and no old tools list, and has the placeholder until the photo exists | 6.1.11 items 5–6 | Old content left in |
| 30 | E2E: a two-player game from setup to a win, with no network | 6.1.1–6.1.6 | The main flow broken |
| 31 | E2E: a computer game with the mocked API: refresh mid-game (example 23), refresh after Undo, refresh before the computer's first move in a game it starts, and New game | 6.1.8 | Spec 4.1, item 14: game lost on refresh or navigation; undone turns coming back |
| 32 | E2E: the game is not lost when moving to How to play and back | 6.1.8 item 7 | Spec 4.1, item 14 |
| 33 | E2E: the person takes the computer's last piece; no API call is made (example 26) | 6.1.6 item 2 | Spec 4.1, item 7 |
| 34 | E2E with axe: every page and game state, light and dark, at 320 px and 1280 px | 6.5 item 1 | Contrast and ARIA faults |
| 35 | E2E: no sideways scroll at 320 px, at 2560 px, and at 200% zoom at 1280 px | 6.4.1 item 3; 6.6 item 14 | Layout overflow |
| 36 | E2E: clicking a piece and a square leaves no text selection and no caret (`user-select` and `caret-color` are checked) | 6.4.2 item 7 | Spec 4.1, item 6 |
| 37 | CI: `npm audit` fails the build on a known vulnerability. The first run is checked by hand against a package with a known advisory. | 6.5 item 5 | Vulnerable packages released |
| 38 | Component: selecting a piece marks every target square, including the landing square of a jump | 6.1.2 item 2 | Spec 4.1, item 5: the target square not marked |
| 39 | Component: in a game the computer starts, the request for its move is sent only after the board is on screen, not during the first render | 6.1.5 | Spec 4.1, item 8: the computer's first move starting during drawing |
| 40 | `legalMoves`, examples 27 to 33, each as a set of moves. Examples 1 to 7 again, with `HOUSE_RULES`. | 2.7; 6.2.4 #27–33 | An option differs from the API, or changes the house rules |
| 41 | `outcome`, example 36, with the option off and on | 2.7; 6.2.4 #36 | The game ends while a man can still take a king |
| 42 | `findPath`, example 37: a computer move that stops early is refused, and the whole chain is accepted | 6.1.5 item 3; 6.2.4 #37 | The computer breaks the rule that the player must follow |
| 43 | Reducer, examples 34 and 35: during a chain that must be finished, `canEndTurn` is false and `endTurn` does nothing. Undo returns to the start of the turn. | 6.1.3 item 7; 6.2.4 #34–35 | A player stops early, or is stuck |
| 44 | Reducer: the options stay the same after Undo, and to the end of the game | 6.1.1 item 6 | The rules change during a game |
| 45 | `saved-game.ts`, example 38: a save with no `rules` loads with both off. A save with both on keeps them. A damaged `rules` value is discarded. | 6.1.8 items 5, 9; 6.2.4 #38 | Saved games lost at the release |
| 46 | `api.ts`: both requests carry both fields, on and off. This replaces the exact body in test 18. | 5.5; 3, goal 7 | The computer or the tips play by other rules |
| 47 | Component: the setup screen starts with both options off, each can be changed by mouse and keyboard, and New game sets them back to off | 6.1.1 items 1, 2, 5; 6.6 #17 | Wrong defaults |
| 48 | Component: with a chain that must be finished, there is no "End turn", and the status title and the announcement do not offer to end the turn. The options that are on are named during a game. | 6.1.3 item 7; 6.4.2 item 2 | The screen offers a choice that does nothing |
| 49 | E2E: a computer game with both options on, with the mocked API, and a refresh part-way. Tests 34 and 35 also cover game setup and the game with both options on. | 6.1.1, 6.1.5, 6.1.8 | The parts work alone, but not together |
| 50 | Component: How to play names both options, says that both are off by default, and says where to turn them on | 6.1.11 item 3 | A player meets a rule that the site does not explain |

---

## 8. Infrastructure and deployment

### 8.1 Hosting and cost

| Resource | Plan | Free allowance | Expected use |
| --- | --- | --- | --- |
| GitHub Pages | Free, public repository | Sites up to 1 GB, and a soft limit of 100 GB of bandwidth a month ([GitHub Docs: Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), checked on 2026-11-14) | A few MB of files, and hobby traffic |
| GitHub Actions | Free, public repository | Standard GitHub-hosted runners are free for public repositories ([GitHub Docs: GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), checked on 2026-11-14) | A few minutes for each pull request |
| Azure | None new | — | The API is unchanged. Its CORS origin `https://ollierumbol.github.io` stays the same, because the site's address does not change. |

This work has no cost (spec section 6.5, item 4).

### 8.2 Workflow (`.github/workflows/ci.yml`)

It runs on `pull_request`, on `push` to `main`, and on `workflow_dispatch`. It has no path filter, so its required check always runs (`~/.claude/rules/github.md`).

| Job | Steps | When |
| --- | --- | --- |
| `check` | `npm ci`, `npm audit` (with the exceptions file), `tsc -b`, `eslint`, `prettier --check`, `vitest run`, `vite build` | Every run |
| `e2e` | Install the Playwright browsers, `vite build`, run `e2e/` against `vite preview` | Every run, after `check` |
| `deploy` | `actions/configure-pages`, `actions/upload-pages-artifact` with `dist/`, `actions/deploy-pages` to the `github-pages` environment | `push` to `main` and `workflow_dispatch` only, after `check` and `e2e` pass, only when `github.ref` is `refs/heads/main`, and only when the repository variable `DEPLOY_ENABLED` is `true` (section 8.3). The `github.ref` check stops a manual run on another branch from deploying it. |

A failed `check` or `e2e` stops `deploy` (spec section 3, goal 2). Concurrency: one deploy at a time. A newer pull request run cancels an older one on the same branch.

`.github/workflows/main_deploy.yml` is deleted in the same pull request that adds `ci.yml`.

### 8.3 Switch-over and release

The live site must not show a half-built game. The order:

The owner chose on 2026-11-14 to keep the old game live until the release, rather than show a placeholder.

1. **Tooling phase.** `ci.yml` is added and the old workflow is deleted. `DEPLOY_ENABLED` is not set, so `deploy` is skipped. Pages stays on "Deploy from a branch" (`gh-pages`), and the old app stays live. After `ci.yml` has run once, the owner makes the ruleset on `main` (section 6).
2. **Release.**
   1. The last pull request of the game merges to `main`. `deploy` is still skipped.
   2. The owner changes Settings → Pages → Source from "Deploy from a branch" to "GitHub Actions", and sets the repository variable `DEPLOY_ENABLED` to `true`.
   3. The owner runs the workflow on `main` by hand (`workflow_dispatch`). It deploys the new app.
   4. The owner plays the games in spec section 9 on the live site.
3. **After the release.** The owner deletes the `EMAIL`, `TOKEN` and `USERNAME` secrets, and the `gh-pages` branch. The API's stage 3 (removing `Version`) can then go ahead in the API repository (spec section 3, non-goals).

Steps 2.2 and 2.3 are minutes apart. The GitHub documentation ([configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site), read on 2026-11-14) does not say whether the old site stays up between the source change and the first deploy from Actions. So the gap is kept to a few minutes, and the release checks the live site straight after step 2.3. This is accepted for a hobby site.

**Rollback.** Revert the pull request: the merge to `main` deploys the reverted site. Or re-run an earlier successful run on `main` from the Actions page, which builds and deploys that run's commit. `workflow_dispatch` takes a branch, not a commit, so it cannot deploy an earlier commit by itself. Until `gh-pages` is deleted, the owner can also point Pages back to that branch.

### 8.4 Releasing the rule options

1. The API release comes first, with its own checks (spec section 8, item 7). Until then, no pull request that sends the fields merges, because a merge to `main` deploys.
2. Send one request with each field to the live API. Replace the draft examples in spec section 5.5 with the captured ones.
3. The switches merge last of the code changes, after the service sends both fields. The other parts can merge in any order that builds, because nothing can turn an option on before the switches are there. Each merge leaves a complete game on the live site.
4. The owner plays the games in spec section 9 on the live site.

**Rollback.** As section 8.3. An older web app reads a game saved by the new one, because it ignores the extra setting. That game then goes on under the house rules. If a saved turn has no legal move under them, the player can use Undo, Give up or New game.

---

## 9. Risks

| # | Risk | Likelihood | Mitigation |
| --- | --- | --- | --- |
| 1 | The deploy from Actions is first used at the release, so a fault in it shows up late | Medium | Every pull request builds the same `dist/` that `deploy` uploads, and the end-to-end tests run against it. At the release, rollback is to point Pages back to `gh-pages`, which still holds the old app (section 8.3). |
| 2 | The web app's rules and the API's rules drift apart | Medium | Tests 2 and 3 use the API's own examples. A port of `MoveGenerator.cs`, not a rewrite from memory. A difference shows as an illegal computer move, which the web app treats as a failure (section 4). |
| 3 | A faded captured piece is still counted as taken during the chain | None | A chain cannot land on it (decision 13), and test 7 checks that it cannot be captured again. |
| 4 | `typescript-eslint` holds TypeScript at 6.0 | Medium | Decision 1. Dependabot ignores the `typescript` updates that cannot install (decision 14), and still updates `typescript-eslint`. When its supported range allows a newer TypeScript, the ignore is changed in the pull request that brings that `typescript-eslint` update. A minor update arrives in the weekly `minor-and-patch` group. |
| 5 | Playwright tests fail now and then in CI | Medium | The tests use the mocked API, wait for elements to be visible (not fixed sleeps), and retry once in CI. A failure is recorded, not ignored (`~/.claude/CLAUDE.md`, "Working on a task", step 5). |
| 6 | `npm audit` reports a build-only advisory with no fix, and blocks every pull request | Medium | The exceptions file in section 6, approved by the owner, with a review date |
| 7 | The wood grain, the stacked kings and the marks look busy at 320 px | Medium | The design is checked at 320 px before sign-off. The grain and the rings can be turned down in `tokens.css` alone. |
| 8 | The dark pieces' contrast (3.10 to 1) is close to the limit | Low | Measured. Test 34 checks it in every state. A darker edge is the fallback. |
| 9 | The owner's photo or tribute edits come late | Medium | The About page ships with a visible placeholder. The definition of done (spec section 9) lists the owner's sign-off. |
| 10 | The API is stopped by its cost limit during the work | Low | The tests never call the live API. Only the owner's final games need it. |
| 11 | Player 2's faded dark men (2.34 to 1) fail WCAG 1.4.11, which spec section 6.5, item 1 requires. axe does not check the contrast of graphics, so no test catches it. | Certain | Closed on 2026-11-23: the owner chose shrink and fade for both players in T11, and approved the exception in spec section 6.5, item 1. |
| 12 | The setup card gets longer, so on a phone "Start game" is further down | Certain | Measured on a mock-up at 375 by 812. "Start game" ends at 728 px in a two-player game. In a computer game it ends at 819 px, so the player scrolls a little. Before the switches it ended at 528 px and 619 px. On a laptop, tighter spacing keeps the button on the screen: it ends at 665 px on a 1280 by 720 window (section 3.6). A computer game still scrolls on a window lower than about 700 px. |
| 13 | Players do not see why a move is allowed or refused, because the rules differ between games | Medium | The line under the controls names the options that are on, and How to play explains both. |
