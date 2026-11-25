# Running locally

The quickest way needs no install: [Ket Lab in the browser](https://orlandomotapires.github.io/ket-lab/) runs the engine inside the page through Pyodide, and progress stays in the browser.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/startup-dark.gif">
  <img src="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/startup-light.gif" alt="The site on a first visit: a bar at the top goes through the five start-up steps, from Python to Qiskit and PennyLane, and then the tracks appear.">
</picture>

<sub>A first visit, recorded in real time from a local build with the connection held to 50 Mbit/s. The page downloads about 33 MB (Python, Qiskit and PennyLane) and was ready after about 14 seconds.</sub>

## On your machine

You need Python 3.11 or newer and Node 22 or newer (nvm or fnm make Node 22 easy to install).

```bash
npm run setup   # once: checks the versions, creates engine/.venv and installs everything
npm run dev     # then open http://localhost:5173
```

Progress is saved in `~/.local/share/ket-lab` on Linux. The engine also keeps a dated copy of it every day, and the Backup button on the tracks page exports everything, notes included, to one file.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/backup-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/orlandomotapires/ket-lab/images/backup-light.png" width="500" alt="The Backup dialog, with Export progress and Import progress.">
</picture>

So far the platform has only been tested on Linux.

## With Docker

Docker needs neither Python nor Node. The image is published with every release, for Intel and AMD machines and, since 0.4.0, for ARM ones (Apple Silicon, ARM Linux); Docker picks the right one.

The short way is one command. It shows the download, starts the latest release in the background, waits until it is ready and gives you the terminal back with the address to open:

```bash
curl -fsSL https://raw.githubusercontent.com/orlandomotapires/ket-lab/main/scripts/run-docker.sh | sh
```

Put `sudo` before `sh` if your user is not in the docker group, and set `KET_LAB_PORT=9000` before `sh` for another port. Running it again while Ket Lab is up only tells you where it is. The [script](https://github.com/orlandomotapires/ket-lab/blob/main/scripts/run-docker.sh) is about sixty lines, if you would rather read it before running it.

The same thing by hand, in the foreground (Ctrl+C stops it):

```bash
docker pull ghcr.io/orlandomotapires/ket-lab:v0.4.0
docker run --rm --name ket-lab-v0.4.0 -p 127.0.0.1:8080:8080 -v ket-lab-progress:/data ghcr.io/orlandomotapires/ket-lab:v0.4.0
```

Then open <http://localhost:8080>. Progress is kept in the `ket-lab-progress` volume, and the port is reachable only from your machine. The container is named after the release, `ket-lab-v0.4.0`, so `docker ps` shows which version is running. `--rm` removes the container when it stops; your progress stays in the volume, and the same command starts it again. Before 0.3.0 the volume was called `qlp-progress`; to keep that progress, use `-v qlp-progress:/data` instead. For a newer release, change the version in both places, or use `latest` for the image.

`docker run` uses a local image when one exists and does not check for a newer one, so pull first (or add `--pull always`). This matters if you once built the image yourself, because a local build has the same name.

From a clone of the repository, `docker compose -f deploy/local.yml up` runs the published image with the same settings, and `up --build` builds it from your local code instead. [deploy/README.md](https://github.com/orlandomotapires/ket-lab/blob/main/deploy/README.md) covers the optional Docker server.
