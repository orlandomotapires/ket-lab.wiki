# Running locally

The quickest way needs no install: [Ket Lab in the browser](https://orlandomotapires.github.io/ket-lab/) runs the engine inside the page through Pyodide, and progress stays in the browser.

## On your machine

You need Python 3.11 or newer and Node 22 or newer (nvm or fnm make Node 22 easy to install).

```bash
npm run setup   # once: checks the versions, creates engine/.venv and installs everything
npm run dev     # then open http://localhost:5173
```

Progress is saved in `~/.local/share/ket-lab` on Linux. The engine also keeps a dated copy of it every day, and the Backup button on the tracks page exports everything, notes included, to one file.

So far the platform has only been tested on Linux.

## With Docker

Docker needs neither Python nor Node. The image is published with every release:

```bash
docker pull ghcr.io/orlandomotapires/ket-lab:v0.3.0
docker run --rm --name ket-lab-v0.3.0 -p 127.0.0.1:8080:8080 -v ket-lab-progress:/data ghcr.io/orlandomotapires/ket-lab:v0.3.0
```

Then open <http://localhost:8080>. Progress is kept in the `ket-lab-progress` volume, and the port is reachable only from your machine. The container is named after the release, `ket-lab-v0.3.0`, so `docker ps` shows which version is running. `--rm` removes the container when it stops; your progress stays in the volume, and the same command starts it again. Before 0.3.0 the volume was called `qlp-progress`; to keep that progress, use `-v qlp-progress:/data` instead. For a newer release, change the version in both places, or use `latest` for the image.

`docker run` uses a local image when one exists and does not check for a newer one, so pull first (or add `--pull always`). This matters if you once built the image yourself, because a local build has the same name.

From a clone of the repository, `docker compose -f deploy/local.yml up` runs the published image with the same settings, and `up --build` builds it from your local code instead. [deploy/README.md](https://github.com/orlandomotapires/ket-lab/blob/main/deploy/README.md) covers the optional Docker server.
