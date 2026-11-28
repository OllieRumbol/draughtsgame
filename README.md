# Draughts

A draughts game for the web, made in memory of my grandad, Ernest Rumbol, and played with the house rules we played by.

Two people can play on one device, or one person can play against the computer at three levels: Easy, Normal and Hard. The computer's moves come from a separate API, [DraughtsGameFunction](https://github.com/OllieRumbol/DraughtsGameFunction).

Play it at <https://ollierumbol.github.io/draughtsgame>.

## Documents

| Document | What it holds |
| --- | --- |
| [`docs/spec.md`](docs/spec.md) | What the site must do, including the house rules |
| [`docs/plan.md`](docs/plan.md) | How it is built, and why |
| [`docs/tasks.md`](docs/tasks.md) | The order of work, and its progress |
| [`docs/design/site.html`](docs/design/site.html) | The approved design. Open it in a browser. |

## Get started

You need Node.js 26, the version in `.nvmrc` and in CI. Node.js 24 also works.

1. Install the packages:

   ```bash
   npm ci
   ```

2. Start the dev server:

   ```bash
   npm run dev
   ```

3. Open <http://localhost:5173/draughtsgame/>.

The dev server forwards requests for `/api` to the live API, so games against the computer also work on your computer (`docs/plan.md`, section 3.5, decision 9).

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the dev server |
| `npm run test` | Runs the unit and component tests once |
| `npm run check` | Runs the type check, lint, format check, tests and build. Run it before you open a pull request. |
| `npm run audit` | Fails on any known vulnerability that is not approved in [`docs/audit-exceptions.md`](docs/audit-exceptions.md) |
| `npm run e2e` | Builds the site, then runs the Playwright end-to-end tests in `e2e/` against `vite preview` |
| `npm run format` | Formats the code with Prettier |
| `npm run build` | Builds the site into `dist/` |
| `npm run preview` | Serves the build from `dist/` on your computer |

## Deployment

The workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) deploys the site to GitHub Pages:

1. Every pull request runs the `check` job (audit, type check, lint, format check, tests and build) and then the `e2e` job.
2. A merge to `main` runs the same two jobs. When both pass, the `deploy` job publishes the build that the end-to-end tests ran against.
3. A failed `check` or `e2e` job stops the deploy. The live site keeps the last good version.

The `deploy` job runs only on `main`, and only when the repository variable `DEPLOY_ENABLED` is `true`. To stop all deploys, set it to `false` in Settings → Secrets and variables → Actions → Variables.

To deploy `main` again without a new commit, open Actions → CI → Run workflow, and choose `main`.

### Rollback

Use one of these:

* **Revert the pull request** that caused the problem, and merge the revert. The merge deploys the reverted site.
* **Re-run an earlier run.** In Actions → CI, open a successful run on `main` from before the problem, and choose "Re-run all jobs". A re-run builds and deploys that run's commit, not the newest one. GitHub lets you re-run a run for up to 30 days only.

`docs/plan.md`, section 8, describes the workflow and the release in more detail.

## Licence

The code is under the MIT licence, in [`LICENSE`](LICENSE).

The licence does not cover the tribute on the About page or the photos. They are not free to reuse, and remain the copyright of the repository's owner.
