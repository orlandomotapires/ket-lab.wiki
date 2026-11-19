# Architecture

```text
app/        the interface: React, TypeScript, Monaco, Three.js
engine/     the Python engine: runs your code, simulates, checks missions, stores progress
content/    the lessons, the glossary and the catalog
docs/       the verified reading list behind every lesson reference
deploy/     Docker files, for local use or a hosted server
```

Run locally, the interface talks to the engine over a WebSocket on 127.0.0.1, with a session token. Your code runs in a separate process with time and memory limits, so an infinite loop only costs you a restart of that process.

The browser build runs the same engine in the page through Pyodide, in a Web Worker, so the site is served as static files on GitHub Pages. A run that takes too long, or asks for too much memory, ends that worker and a new one starts.
