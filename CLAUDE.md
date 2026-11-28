# Draughts Game web app

* Firefox does not start from Claude's tools on the owner's computer ("spawn UNKNOWN"), since T2. Run local e2e tests with `--project=chromium --project=webkit --project=chromium-phone --project=webkit-phone`. The required `e2e` check in CI runs Firefox. Do not record this as a process gap.
* The required checks on `main` are the jobs `check` and `e2e`. Do not rename them.
