# CI and releases

Four workflows in `.github/workflows/` do everything that happens on GitHub: they test what lands on `developer` and `main`, deploy the site, publish the Docker image and create releases. Dependabot keeps the GitHub Actions up to date. How the code itself is organized is on [[Architecture]].

```mermaid
flowchart LR
  BR["Work branch"] -->|pull request| DEV["developer"]
  DEV -->|pull request| MAIN["main"]
  DEV --> CI["ci.yml<br/>all the checks"]
  MAIN --> CI
  HAND["Run workflow<br/>(by hand, any branch)"] --> CI
  MAIN --> PAGES["pages.yml"]
  PAGES --> SITE["GitHub Pages<br/>orlandomotapires.github.io/ket-lab"]
  TAG["Tag v*"] --> REL["release.yml"]
  TAG --> IMG["image.yml"]
  REL --> GHREL["GitHub Release<br/>notes from CHANGELOG.md"]
  IMG --> GHCR["ghcr.io/orlandomotapires/ket-lab<br/>amd64 + arm64"]
  BOT["Dependabot<br/>monthly, Actions only"] -->|pull request| DEV
```

Changes that touch only documentation skip `ci.yml` and `pages.yml`: `README.md`, `CHANGELOG.md`, `LICENSE`, `docs/**`, `.claude/**` and `.github/assets/**`. A new push to `developer` or `main` cancels the CI run still going on the older commit of that branch.

## Branches

Work happens on short branches that merge into `developer` through a pull request. `developer` is the permanent branch where changes meet and get tested together, and the repository's default branch, so new pull requests target it; when it is in a good state, a pull request from `developer` merges it into `main`, and `main` is what the site and the releases are built from.

Work branches and pull requests get no automatic CI run. The full set took too long to wait for on every commit, so CI runs once a change is pushed or merged into `developer`, and again when it reaches `main`. Before merging, run the tests on your machine (see [[Development]]). To run CI on a branch anyway, open the CI workflow in the Actions tab and use "Run workflow".

## `ci.yml`: the checks on `developer` and `main`

```mermaid
flowchart LR
  PR(["Push or merge into<br/>developer or main"])
  PR --> ENG["Engine<br/>Linux, Windows, macOS"]
  PR --> APP["Interface"]
  PR --> E2E["End to end<br/>(Playwright)"]
  PR --> DOCK["Docker images build<br/>amd64, arm64"]
  PR --> WB["Engine in Pyodide<br/>(build)"]
  WB --> WS["Engine in Pyodide<br/>(test suite)"]
  WB --> WBR["Engine in Pyodide<br/>(browser mode)"]
```

| Job | Runs on | What it proves |
| :-- | :-- | :-- |
| **Engine** | Ubuntu, Windows and macOS | The engine installs with the exact versions of `engine/constraints.txt` and the whole suite passes on all three systems. On Linux it also runs `ruff` (syntax errors, undefined names, unused imports) and `mypy` (types, settings in `engine/pyproject.toml`). The suite includes the content checks: every lesson's solution passes its own validation, every starter fails it, every challenge is harder than its mission, schemas, glossary and reviews |
| **Interface** | Ubuntu | `tsc` type check, the Vitest unit tests and a production build |
| **End to end** | Ubuntu 24.04 | Starts a real engine and Vite and drives Chromium through the lessons with Playwright: flows, layout at several widths, shortcuts, notes, charts, glossary, review, accessibility (axe) and engine limits. Then the same against a hosted-mode engine (`--public --workers 2`) |
| **Docker images build** | `ubuntu-latest` and the native ARM runner `ubuntu-24.04-arm` | Builds `deploy/Dockerfile.local` on both architectures, starts it and waits until it serves the interface. On amd64 it also builds the two hosted-mode images |
| **Engine in Pyodide (build)** | Ubuntu | Compiles Qiskit for WebAssembly with `build-wasm/build.sh` (cached, see below) and stages the browser engine with `stage.py`. Uploads both as artifacts |
| **Engine in Pyodide (test suite)** | Ubuntu, after the build | The whole engine test suite inside Pyodide, in Node (`run-engine-tests.mjs`). Seven server-only files are skipped |
| **Engine in Pyodide (browser mode)** | Ubuntu 24.04, after the build | The protocol and every reference solution through `BrowserEngine`; every solution timed against its time limit (none may use more than half); then the app built for the browser, tested in Chromium, Firefox, WebKit (Safari's engine) and on emulated Pixel 7 and iPhone 14 screens |

The two Playwright jobs are pinned to Ubuntu 24.04 because `playwright install --with-deps` cannot install its fonts on the Ubuntu 26.04 runners yet.

### Caches and artifacts

- The compiled Qiskit wheel is cached under a key made from the hash of `build-wasm/build.sh`, the patches and `build-wasm/package.json`. A normal run restores it in seconds; Qiskit is recompiled (about 5 minutes) only when one of those files changes.
- `browser-engine` (the staged files) passes from the build job to the two Pyodide jobs and is kept for 7 days. `qiskit-wasm-wheel` is kept for 30 days.
- When a Playwright job fails, its HTML report is uploaded as an artifact, with traces of the failed tests.

### Running the same checks on your machine

```bash
npm test                            # engine: mypy + pytest; interface: tsc + vitest
engine/.venv/bin/ruff check engine  # lint, as in CI
npm run test:e2e                    # end to end in local mode (needs Google Chrome)
npm --prefix app run e2e:hosted     # end to end against a hosted-mode engine
```

The Pyodide jobs need Python 3.14, Rust and Node 22; the commands are in `build-wasm/README.md`.

## `pages.yml`: the site

On every push to `main` (and on demand from the Actions tab) this workflow builds the browser version and deploys it to GitHub Pages. It reuses the cached Qiskit wheel, stages the browser engine, runs `test-browser-engine.mjs` as a last check, then builds the interface with `VITE_ENGINE=browser` and `VITE_BASE=/ket-lab/`. Deploys never cancel each other, so the site always ends on the latest `main`.

The site has no server: everything, the Python engine included, is static files.

## `image.yml`: the Docker image

On every `v*` tag, this workflow builds `deploy/Dockerfile.local` for `linux/amd64` and `linux/arm64` and pushes both under one tag to `ghcr.io/orlandomotapires/ket-lab`, as `vX.Y.Z` and `latest`. Docker picks the right architecture when you pull. The arm64 half is built under emulation (QEMU); the Dockerfile builds the interface on the runner's own platform, since its output is static files, so only the Python stage is emulated. CI has already built and tested arm64 natively on every pull request.

## `release.yml` and how to cut a release

On every `v*` tag, this workflow takes the `## X.Y.Z` section of `CHANGELOG.md` and creates the GitHub Release "Ket Lab vX.Y.Z" with it as notes. It fails if that section is missing or empty.

To release version X.Y.Z:

1. On a branch from `developer`, rename `## Unreleased` to `## X.Y.Z` in `CHANGELOG.md`.
2. Set the version in `package.json`, `app/package.json`, `engine/pyproject.toml` and `engine/ket_lab_engine/__init__.py`, then update both lockfiles with `npm install --package-lock-only` (at the root and in `app/`).
3. Run the tests locally, open the pull request into `developer` and merge it. Wait for CI on `developer`.
4. Open a pull request from `developer` into `main` and merge it. Wait for CI on `main` to pass, then tag it: `git tag vX.Y.Z && git push origin vX.Y.Z`. The tag starts `release.yml` and `image.yml`.
5. Once the image is published, update the pinned Docker commands on [[Running locally]]. The README's one-command start (`scripts/run-docker.sh`) takes the latest release by itself.

The site does not wait for a tag: it follows `main`.

## Dependabot

`.github/dependabot.yml` updates only the GitHub Actions used by the workflows, once a month, in one pull request into `developer`. Like any pull request it gets no CI run of its own: the new actions are first exercised when it is merged into `developer`, so look at that CI run, and the actions in `image.yml` and `release.yml` only run at the next tag, so check that release's workflows too.

npm and pip updates are not automated. The engine pins Qiskit and PennyLane on purpose (the lessons depend on their APIs) and those packages pin others exactly, while the interface's major versions (React, TypeScript, Vite) need a planned migration; automatic pull requests for them almost never passed. Those upgrades are done by hand, on a branch, with the tests run locally and the full CI run by hand ("Run workflow") before merging. Dependabot's security alerts are a repository setting and keep working.

## Other tests worth knowing

- `engine/tests/` has about 300 test functions. Many are parametrized over all 53 lessons, so pytest collects close to a thousand.
- The content suite is the safety net for lesson writers: run `npm run test:engine` after editing a lesson.
- `build-wasm/time-lessons.mjs` is the tool to use when a lesson becomes heavier: it shows how close each reference solution comes to its time limit in the browser.
