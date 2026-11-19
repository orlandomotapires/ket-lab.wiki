# Running locally

The quickest way needs no install: [Ket Lab in the browser](https://orlandomotapires.github.io/quantum_learning_plataform/) runs the engine inside the page through Pyodide, and progress stays in the browser.

## On your machine

You need Python 3.11 or newer and Node 22 or newer (nvm or fnm make Node 22 easy to install).

```bash
npm run setup   # once: checks the versions, creates engine/.venv and installs everything
npm run dev     # then open http://localhost:5173
```

Progress is saved in `~/.local/share/quantum-learning-platform` on Linux. The engine also keeps a dated copy of it every day, and the Backup button on the tracks page exports everything, notes included, to one file.

So far the platform has only been tested on Linux.

## With Docker

There is also a Docker setup that needs neither Python nor Node:

```bash
docker compose -f deploy/local.yml up --build
```

Then open <http://localhost:8080>. It has not been tried on a real machine yet, so expect rough edges. [deploy/README.md](https://github.com/orlandomotapires/quantum_learning_plataform/blob/main/deploy/README.md) covers the optional Docker server.
