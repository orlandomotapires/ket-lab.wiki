# Architecture

Ket Lab has three parts that live in three folders. The **interface** (`app/`) is what you see: the lessons, the editor and the pictures of the state. The **engine** (`engine/`) is Python: it runs your code with the real Qiskit and PennyLane, simulates the circuit step by step, checks missions and keeps your progress. The **content** (`content/`) is the lessons themselves: every lesson is a folder of files that the engine reads while it runs, so adding a lesson needs no change to the code.

The interface never simulates anything. It sends your code to the engine and draws what comes back. The engine can run in two places: as a Python process on your machine or on a server, or compiled to WebAssembly inside the browser tab (the GitHub Pages version). Both are the same Python code, so a lesson behaves the same way in each.

The automated checks, the site deploy and releases are described in [[CI and releases]].

## The parts and how they talk

```mermaid
flowchart LR
  subgraph tab["Browser tab"]
    UI["Interface<br/>React screens + Zustand store"]
    EC["EngineClient<br/>app/src/engine/client.ts"]
    UI <--> EC
  end

  subgraph proc["Engine as a Python process"]
    SRV["EngineServer<br/>server.py"]
    D1["Dispatcher<br/>dispatch.py"]
    POOL["WorkerPool or WorkerGroup<br/>pool.py"]
    WK["Worker process<br/>worker.py"]
    CL["ContentLibrary<br/>content.py"]
    PS[("ProgressStore<br/>SQLite")]
    SRV --> D1
    D1 --> POOL
    POOL -- "pipe" --> WK
    D1 --> CL
    D1 --> PS
  end

  subgraph ww["Engine in a Web Worker"]
    PY["Pyodide + BrowserEngine<br/>browser.py"]
    D2["the same Dispatcher"]
    IP["InlinePool<br/>calls worker.handle directly"]
    PY --> D2 --> IP
  end

  EC -- "WebSocket, JSON" --> SRV
  EC -. "postMessage, same JSON" .-> PY
  CL --- FILES[("content/<br/>one folder per lesson")]
```

Every message is a small JSON object with a `type` (`run`, `validate`, `lesson`, `progress.save` and so on) and an `id`. The reply carries the same `id`, so the interface can match replies to requests and drop the ones it no longer needs. In the browser version the WebSocket is replaced by `postMessage` to a Web Worker, but the messages are identical; the interface only sees an object that behaves like a WebSocket (`app/src/engine/browser/socket.ts`).

## Repository map

| Folder or file | What it holds |
| :-- | :-- |
| `app/` | The interface: React 18, TypeScript, Zustand, Monaco (the editor), three.js (the 3D spheres), KaTeX. Three Playwright configurations for end-to-end tests |
| `engine/` | The Python package `ket_lab_engine`, its tests, `pyproject.toml` (Qiskit 2.6.2 and PennyLane 0.45.1 pinned on purpose) and `constraints.txt` (exact versions of everything else) |
| `content/` | The lessons (`track_0_math` to `track_6_annealing`), `catalog.json`, `glossary.json`, `lesson_keys.json`, `sources.json` and JSON schemas |
| `build-wasm/` | Compiles Qiskit to WebAssembly and stages everything the browser version downloads |
| `deploy/` | Dockerfiles, Compose files and the nginx configuration |
| `scripts/` | `setup.mjs` (checks Node and Python, creates `engine/.venv`, installs) and `dev.mjs` (starts the engine and Vite together) |
| `docs/verified-references.md` | The checked reading list that every lesson reference must come from |
| `.github/` | Workflows, Dependabot settings and the README's images |
| `CHANGELOG.md`, `LICENSE`, `THIRD_PARTY_NOTICES.md` | Release notes, the MIT license, licenses of dependencies and fonts |

## Four ways to run it

| | `npm run dev` | Docker, single user | Hosted (`deploy/docker-compose.yml`) | GitHub Pages |
| :-- | :-- | :-- | :-- | :-- |
| Where the engine runs | A Python process on your machine | One container that also serves the interface | An `engine` container behind nginx | A Web Worker in your browser tab (Pyodide) |
| How the interface reaches it | `ws://127.0.0.1:8765` with a token | `/engine` on the same port (8080) | `/engine`, proxied by nginx | `postMessage` |
| Engine flags | token `dev` | `--single-user` | `--public --workers 2` | none (not a process) |
| Progress and notes | SQLite in your data folder | SQLite in the `ket-lab-progress` volume | The browser's localStorage | The browser's localStorage |
| IBM hardware | Yes, with the `hardware` extra | Yes | No | No |

The engine has three modes, chosen by flags in `engine/ket_lab_engine/__main__.py`:

- **Local** (the default): the WebSocket requires a token in the URL, compared in constant time. Only the configured origins (and no origin) may connect. Progress is kept by the engine.
- **Public** (`--public`): no token, but the browser's `Origin` header must be one of `--allow-origin`. The engine keeps no progress (`progress.save` succeeds and does nothing, notes reply `unavailable`) and refuses hardware jobs. `--workers N` runs N worker processes, and `--max-connections` caps connections (HTTP 503 beyond it).
- **Single user** (`--single-user`, used by the Docker image): connections are checked like public mode, but progress and hardware stay on, because the machine belongs to the learner.

The hosted mode is complete up to deploy, but it is not ready for the open internet. `deploy/README.md` lists what is missing: gVisor, one sandbox per session, a security review, a load test and per-IP limits. The static site on GitHub Pages already gives public access without a server.

## The interface (`app/`)

### Screens and state

There is no router. The store has a `view` field (`hub`, `lab`, `references`, `review`, `notes`, `glossary`) and `App.tsx` renders the matching screen. The free lab is the `lab` view with no lesson. The one thing the address remembers is the open lesson: `App.tsx` writes `#lesson=<id>` (or `#free-lab`) with `history.replaceState`, and on load it opens that lesson as soon as the engine is ready (`app/src/lib/route.ts`). So a reload keeps you in the lesson, without filling the browser history. The tracks page loads with the first download; everything else is split into chunks loaded on demand (`React.lazy`): the lab with Monaco and KaTeX (the largest, about 3.8 MB before compression), the 3D scenes, the review, notes, glossary and references pages, the About dialog and, only in browser mode, the Pyodide host.

The state is one Zustand store (`app/src/state/store.ts`) built from slices:

| Slice | Responsible for |
| :-- | :-- |
| `connection.ts` | The engine client, the connection status, the browser engine's loading steps, the catalog and glossary, and navigation between screens |
| `lab.ts` | The open lesson, your code, the last result, the cursor line and the chosen step, controls, seed, live runs, Stop and shots |
| `mission.ts` | Check, hints, challenge mode and the solution |
| `progress.ts` | Progress, saved 1.5 s after the last change, to the engine or to localStorage |
| `notes.ts` | Notes, saved 1 s after you stop typing and again when the page is hidden |
| `review.ts` | Track reviews and the best score per track |
| `hardware.ts` | IBM jobs, export to OpenQASM |

The theme (`app/src/theme/theme.ts`) and the first-lesson tour (`components/Tour.tsx`) live outside the store. All interface text is in `app/src/strings.ts`.

### The lab screen

The lab is a grid with named areas (`app/src/styles/lab.css`). The mission bar (`MissionBar.tsx`) runs across the top, with "Before you start" (the lesson's first course and first paper from its references) and "Predict before you run". Each opens as a popover just under the bar, one at a time, so the columns below never move. Below it sit two columns of the same height: the work panel on the left, where Code and Circuit are two views that can be shown alone or split (Monaco; the circuit diagram, the step timeline and the composer), and the visualizer on the right. `Splitter.tsx` is the drag handle between the columns and between code and circuit; the sizes and the chosen views are kept in localStorage. On narrow screens the mission stays on top and Code and State become tabs.

The theory panel (`TheoryPanel.tsx`: the theory text, hints, the solution offer, the recap and further reading) is not rendered in this layout, which is on trial. The code is kept so it can come back.

Two behaviors explain most of what the lab does:

- **Run as you type.** Every edit schedules a `run` request 200 ms later (`RUN_DEBOUNCE_MS` in `app/src/state/execution.ts`). If you keep typing, older requests are superseded: the engine drops queued runs that are no longer the latest, and the interface ignores late replies.
- **Follow the cursor.** A `run` reply holds the state after every instruction. Moving the cursor does not send anything; the interface picks the step that belongs to your line (`stepForLine` in `app/src/lib/steps.ts`) from the result it already has. The timeline buttons and slider do the same with `followCursor` off.

Lessons that train a model (`live: false` in the manifest, or code that calls `report(...)` in the free lab) do not run as you type. They run from a button and stream progress events while they train.

The visualizer has Bloch spheres (up to 9 qubits) and the Q-sphere (up to 5) in 3D, amplitudes, phases, entanglement and purity, histograms of shots, and the training views: convergence, cost landscape, decision boundary, dissociation curve, threshold plot and generic line charts that a lesson can draw from its `analysis.py`.

The readouts under the scene follow the view: the Q-sphere shows entanglement and amplitudes, the Bloch spheres show the Bloch vectors, and the other views show everything. Each Bloch arrow carries its state at the tip, α|0⟩ + β|1⟩ with α = cos(θ/2) and β = e<sup>iφ</sup> sin(θ/2) (`blochTerms` in `app/src/lib/quantum.ts`), or "mixed" when the vector is shorter than the radius. The label sits beside the tip, moves above it when the arrow points sideways, and slides back inside the canvas near an edge. The mouse wheel or a pinch zooms the 3D scenes, and a double-click resets them.

### Choosing the engine at build time

`resolveEndpoint` in `app/src/engine/client.ts` reads build variables:

| Variable | Effect |
| :-- | :-- |
| `VITE_ENGINE=browser` | Use the engine in a Web Worker, from `<base>/browser-engine/` |
| `VITE_ENGINE_URL` | Connect to a hosted engine, for example `/engine` |
| `VITE_ENGINE_PORT`, `VITE_ENGINE_TOKEN` | The local engine's port and token (defaults 8765 and `dev`) |
| `VITE_BASE` | Base path of the site (`/ket-lab/` on GitHub Pages) |

### The browser engine host

In the browser version, `app/src/engine/browser/worker.ts` starts in a Web Worker. It reads `browser-engine/manifest.json` and loads in five steps, the ones the loading bar shows: the Pyodide runtime, NumPy and SciPy, the Qiskit and PennyLane wheels, `engine.zip` (the engine code and all lessons), and the engine itself (`BrowserEngine`). About 33 MB on a first visit; it was ready in about 6 to 8 seconds in our measurements.

`socket.ts` runs one job at a time. Python in a Web Worker cannot be interrupted, so time limits and Stop work by terminating the worker and starting a fresh one. The worker is also replaced when its memory passes 1 GB after a reply, and a start that stalls on one step is retried with a growing delay.

### Where the interface keeps data

In local and Docker modes the engine stores progress and notes. In hosted and browser modes they go to localStorage under `ket-lab.progress.v1` and `ket-lab.notes.v1`. Other keys hold the theme, the last lesson opened, the tour, scroll positions and open tracks; all start with `ket-lab.`. `app/src/lib/migrateStorage.ts` runs before anything else and moves keys saved under the old `qlp.` prefix. The Backup dialog builds the export file in the interface and imports either through the engine or by merging into localStorage.

## The engine (`engine/ket_lab_engine/`)

| Module | Responsible for |
| :-- | :-- |
| `__main__.py` | Command-line flags, building the pieces below, printing a `ready` line with the port and token |
| `server.py` | The WebSocket server: token or origin checks, connection limit, message size limit (512 KiB), serving the built interface with `--static-dir` |
| `dispatch.py` | The protocol. Turns each request into a reply and never raises. Shared by the server and the browser engine |
| `pool.py` | The worker process: one job at a time, time limits, cancellation, restarting the worker after a timeout or crash. `WorkerGroup` holds several |
| `worker.py` | The child process, and the only place where learner code runs. Applies the memory limit and handles `run`, `shots`, `export` and `validate` |
| `guard.py` | A static check of your code before it runs (allowed imports, forbidden names) |
| `tracer.py` | Runs your code once and records which line created which instructions |
| `simulator.py` | The project's own NumPy simulator: state vectors, density matrices for noise, measurement, `if_else` |
| `geometry.py` | Turns states into what the interface draws: Bloch vectors, purity, amplitudes, and a size bound on large replies |
| `pl.py` | PennyLane: finds the QNode, records its operations and their lines, converts them for the simulator |
| `validation.py` | Checks a mission against the reference solution |
| `content.py` | Finds and caches lessons, builds the catalog, search |
| `progress.py` | SQLite storage of progress and notes, stable lesson keys, backups, import and export |
| `hardware.py`, `fake_ibm.py` | Runs on a real IBM device through Qiskit Runtime; a fake service for tests |
| `browser.py` | `BrowserEngine` and `InlinePool`, the engine inside Pyodide |
| `messages.py` | Every message the engine shows, in one place |

### Life of a live run

```mermaid
sequenceDiagram
  participant You
  participant Lab as Interface (lab slice)
  participant D as Dispatcher
  participant P as WorkerPool
  participant W as Worker process
  You->>Lab: type in the editor
  Note over Lab: waits 200 ms for more typing
  Lab->>D: run {code, lesson_id, seed, controls}
  Note over D: adds the lesson's hidden setup,<br/>qubit cap and framework,<br/>and marks this run as the latest
  D->>P: submit(job, time limit)
  P->>W: job, through a pipe
  Note over W: guard, then tracer,<br/>then simulator, then geometry
  W-->>P: steps, snapshots, printed output
  P-->>D: reply, or a timeout after killing the worker
  D-->>Lab: reply with the same id
  You->>Lab: move the cursor
  Note over Lab: shows the step of that line<br/>from the same reply
```

Inside the worker, the run goes through four stages:

1. **Guard** (`guard.py`) parses the code and rejects imports outside an allowlist (Qiskit, PennyLane, NumPy, SciPy, `math`, `cmath`, `random`, `itertools`, `functools`, `collections`, `fractions`), names like `eval`, `exec`, `open` and `getattr`, dunder names and private attributes. Its own docstring says it is not a sandbox: it stops the easy mistakes and the obvious escapes, and the process boundary does the rest.
2. **Tracer** (`tracer.py`) runs the lesson's hidden setup first (the oracles and inputs a lesson keeps secret; only its public names reach your code), then your code under `sys.settrace`. On every line it looks for new or grown `QuantumCircuit` objects and credits the new instructions to that line. A call to your own function is credited to the line that called it. Printed output is captured. The main circuit is `qc` if it exists, otherwise the one created last.
3. **Simulator** (`simulator.py`) compiles the circuit into operations with ready matrices and applies them one by one, keeping the state after each. A measurement picks one outcome with a seeded random generator, so the same code shows the same branch. With noise channels it switches to a density matrix (up to 8 qubits). The default cap is 10 qubits and 2,000 instructions.
4. **Geometry** (`geometry.py`) turns each state into a snapshot: Bloch vectors, purity, amplitudes and probabilities. For large circuits only evenly spaced steps keep their amplitudes (Bloch vectors are kept for every step), which bounds the size of a reply; the reply then carries a notice the interface shows.

PennyLane lessons skip the line tracing: `pl.py` calls the QNode's function inside a recording queue, notes the line of each operation, decomposes templates into known gates and hands them to the same simulator.

### Checking a mission

```mermaid
sequenceDiagram
  participant Lab as Interface (mission slice)
  participant D as Dispatcher
  participant W as Worker process
  participant S as ProgressStore
  Lab->>D: validate {code, lesson_id, challenge}
  Note over D: loads the rules, solution.py,<br/>hidden setup and check.py
  D->>W: job with the lesson bundle
  Note over W: runs solution.py for the target,<br/>runs your code with the same inputs,<br/>compares the physics
  W-->>D: passed, message, fidelity
  D->>S: completed, or one more attempt
  D-->>Lab: result, shown in the bottom bar
```

The target always comes from running the lesson's `solution.py` (or `challenge_solution.py`), so changing a solution changes what passes. The comparison is physics, not text:

| Validation type | What it compares |
| :-- | :-- |
| `state_fidelity` | The final state, up to a global phase (fidelity ≥ 0.999). Right probabilities with a wrong phase get their own message |
| `counts_distribution` | Measurement statistics, by total variation distance. Exact when possible (every branch followed), sampled otherwise with a tolerance that grows with the number of outcomes |
| `reduced_state` | One qubit's Bloch vector, for several inputs and every measurement branch (teleportation) |
| `oracle_cases` | A register's distribution against several secret oracles |
| `state_cases` | The final state for several inputs |
| `custom` | Whatever the lesson's `check.py` decides; its result picks a message from the lesson's `text.json` |

Rules in the manifest guard against shortcuts: `allowed_gates`, `required_gates`, `gate_counts`, `forbidden_pairs` and `max_gates`, applied after your own sub-circuits are opened. `expected_variables` checks numbers you compute after the circuit.

### Time and memory limits

| Job | Limit |
| :-- | :-- |
| A live run or shots | The lesson's `timeout` from its manifest (10 to 30 s where set), otherwise 5 s |
| Check | 3 times the lesson's `timeout` when it sets one, otherwise 5 s |
| Training runs and exports | At least 120 s |
| Memory of the worker | 4 GiB, enforced on Linux only. Elsewhere the qubit cap and the time limit protect the machine |
| In the browser | Every time limit is multiplied by 3, since Pyodide runs 2 to 2.6 times slower; the worker is replaced past 1 GB |

When a job runs out of time, the pool kills the worker process and starts a new one at once, so an infinite loop costs you a restart, not the engine. Stop sends `cancel` with the id of the running request and has the same effect.

## Content (`content/`)

```text
content/
  catalog.json          tracks, their titles and lesson order
  lesson_keys.json      lesson id -> stable key ("1.1": "qubit")
  glossary.json         142 terms, each linked to the lesson that introduces it
  sources.json          lectures and software cited on the references page
  schema/               JSON schemas for manifests, lesson text and reviews
  track_1_fundamentals/
    review.json         the end-of-track review questions
    section_1_5_bell_states/
      manifest.json     structure: id, framework, validation rules, visualizers, limits
      text.json         title, mission, hints, prediction, messages, challenge text
      theory.md         the theory, Markdown with KaTeX
      starter_code.py   what the editor shows first (it must not pass)
      solution.py       the reference solution, also shown by "Show solution"
      check.py          for custom validation
      hidden_setup.py   secret oracles and inputs (optional)
      analysis.py       data for charts (optional)
      challenge_*.py    the optional challenge's solution, check and setup
```

`ContentLibrary` scans `track_*/*/manifest.json` once, strictly, and afterwards rescans at most every half second, and only when a manifest or folder changed. Files are cached by modification time and size, so editing a lesson while the engine runs shows up on the next request, and a broken manifest keeps the last good version instead of breaking the app. Search ignores accents and case, weighs titles over theory text and returns the top eight results with snippets.

`lesson_keys.json` gives every lesson a key that does not change when lessons are renumbered. Progress is stored under that key, so moving a lesson does not lose anyone's work.

How to write a lesson is in the repository: `.claude/docs/adding-a-lesson.md` and `.claude/docs/writing-guide.md`.

## Progress and notes

With a local or Docker engine, progress lives in `progress.sqlite3` in your data folder (`~/.local/share/ket-lab` on Linux, `~/Library/Application Support/ket-lab` on macOS, `%APPDATA%\ket-lab` on Windows). It has two tables, `progress` and `notes`. The database runs in WAL mode with a busy timeout, takes a dated copy of itself once a day before any migration (the last five are kept), and records its schema version in `PRAGMA user_version`.

The backup file is the same in every mode (`format: "ket-lab-progress"`, version 2). Importing never loses anything: a completed lesson stays completed, hints and attempts keep the larger count, entries follow their stable key to the lesson's current number, and imported notes are appended after your own.

## Safety of learner code

No single layer is the sandbox. The layers together:

1. The static check in `guard.py` and a reduced set of builtins.
2. A separate process for every job, killed and replaced on timeout, cancel or crash.
3. A memory limit (Linux), a qubit cap, an instruction cap and a 100,000-character limit on code.
4. On the WebSocket: a token in local mode, an origin check in public and single-user modes, a message size limit.
5. For the hosted mode, the container: read-only file system, no capabilities, a process limit, an internal network with no internet access. gVisor is prepared in `deploy/docker-compose.yml` but not enabled yet.

In the browser version your code runs in your own tab, so the browser's sandbox is the boundary.

## Real hardware

`hardware.py` takes the circuit the worker exported as OpenQASM 3, picks the least busy real IBM device, transpiles it and runs the Sampler with up to 4,096 shots. Your IBM key travels with each request, stays in memory during the call and is never stored or logged; the login is cached for two minutes under a hash of the key. `KET_LAB_FAKE_IBM=1` switches to a fake service, which the tests use. Hardware works in local and single-user modes only.

## The browser version

Qiskit publishes no WebAssembly build, so the project compiles one:

```mermaid
flowchart LR
  SRC["Qiskit 2.6.2 source from PyPI<br/>checked by SHA-256"] --> BUILD["build-wasm/build.sh<br/>small patch + pyodide build"]
  BUILD --> WHEEL["Qiskit wheel for WebAssembly<br/>about 6 MB"]
  PINS["wheels.json<br/>PennyLane and 11 more,<br/>pinned with SHA-256"] --> STAGE
  RUNTIME["Pyodide runtime,<br/>NumPy, SciPy"] --> STAGE
  WHEEL --> STAGE["build-wasm/stage.py"]
  CODE["engine code + content/"] --> STAGE
  STAGE --> PUB["app/public/browser-engine/<br/>manifest.json, wheels/,<br/>pyodide/, engine.zip"]
  PUB --> VITE["vite build<br/>VITE_ENGINE=browser"]
  VITE --> SITE["GitHub Pages"]
```

The patch removes only what a browser cannot do: asking for the terminal size, starting threads for the linear algebra and the primitives, and starting processes. `build-wasm/` also holds three test drivers that run in Node: the whole engine test suite inside Pyodide (`run-engine-tests.mjs`), the protocol and every reference solution through `BrowserEngine` (`test-browser-engine.mjs`), and every reference solution timed against its limit (`time-lessons.mjs`). The plan and the measurements behind this version are in `.claude/docs/web-engine-decision.md`.
