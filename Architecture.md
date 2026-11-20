# Architecture

```text
app/        the interface: React, TypeScript, Monaco, Three.js
engine/     the Python engine: runs your code, simulates, checks missions, stores progress
content/    the lessons, the glossary and the catalog
docs/       the verified reading list behind every lesson reference
deploy/     Docker files, for local use or a hosted server
```

The same interface and the same engine run in two setups. Only the transport between them and the place where progress is stored change.

```mermaid
flowchart LR
  subgraph local["On your machine: npm run dev or Docker"]
    direction LR
    ui1["Interface"] -- "WebSocket on 127.0.0.1,<br/>with a session token" --> eng1["Engine (Python)"]
    eng1 --> run1["Separate process<br/>with time and memory limits"]
    eng1 --> db[("SQLite: progress and notes")]
  end
  subgraph pages["In the browser: GitHub Pages"]
    direction LR
    ui2["Interface"] -- "messages" --> eng2["Engine in Pyodide,<br/>inside a Web Worker"]
    eng2 --> store[("Browser storage")]
  end
```

Run locally, the interface talks to the engine over a WebSocket on 127.0.0.1, with a session token. Your code runs in a separate process with time and memory limits, so an infinite loop only costs you a restart of that process.

The browser build runs the same engine in the page through Pyodide, in a Web Worker, so the site is served as static files on GitHub Pages. A run that takes too long, or asks for too much memory, ends that worker and a new one starts.
