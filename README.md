# devtty1-OpenCode-setup

# OpenCode in Docker

A ready-to-build Docker setup for running [OpenCode](https://github.com/sst/opencode) as a self-hosted
coding agent. The image is based on Arch Linux, installs OpenCode and every build tool it needs by
itself, and runs the agent as a non-root user on `localhost` only.

Nothing needs to be installed on your host except Docker and the OpenCode CLI (which you only use as
a client to connect). No `npm install`, no `pacman -S opencode`, no manual setup — the container
builds all of that during `docker build`.

---

## Repository layout

```
.
├── Build/
│   └── Dockerfile              # builds the image (Arch + opencode + toolchain)
├── Example/
│   └── docker-compose.yml      # example service definition, edit the paths/password
└── README.md
```

`Build/` and `Example/` are meant to be copied: build in `Build/`, run in `Example/`.

---

## Prerequisites

On the **host**, you only need:

| Requirement | Why |
|---|---|
| Docker (or Podman) | builds the image and runs the container |
| OpenCode CLI | the client you use to connect to the server inside the container |

That's it. Everything else — OpenCode, npm, git, curl, gcc, cmake, ninja, python, ripgrep, chromium
and friends — is installed inside the image by the Dockerfile itself [1].

Recommended host directory layout:

```
$USER/
├── .config/opencode                 # your global OpenCode config (mounted read-only)
├── Docker/
│   └── <project-name>/
│       ├── data/
│       │   └── local                # container $HOME/.local → opencode session files
│       └── cache                    # optional: container cache
└── Projects/
    └── <project-name>               # the folder the agent actually works in
```

The compose file itself lives in `~/Docker/<project-name>`.

---

## 1. Build the image

From the `Build/` folder:

```bash
cd Build
sudo docker build -t devtty1-opencode:latest .
```

What happens here:

- The base image is `archlinux:latest` [1].
- A group and user `devtty1` with UID/GID `1000:1000` are created, and `HOME` is set to
  `/home/devtty1` [1].
- `pacman` installs opencode, npm, git, curl, wget, python, `base-devel`, cmake, gcc, ninja, make,
  pkgconf, ca-certificates, jq, ripgrep, grep, fd, nano, tree, less, zip, unzip, file, which,
  procps-ng, iproute2 and chromium, then the pacman cache is cleared to keep the image small [1].
- The container drops to `USER 1000:1000` and sets `/project` as the working directory [1].
- The default command starts the OpenCode server:
  `opencode serve --hostname 0.0.0.0 --port 4096` [1].

Chromium is included so the agent can render/screenshot web pages; `base-devel`, cmake, gcc and
ninja are in there so the agent can actually compile and build what it writes.

---

## 2. Configure the compose file

Copy `Example/docker-compose.yml` to `~/Docker/<project-name>/docker-compose.yml` and adjust it:

```yaml
services:
  opencode:
    image: devtty1-opencode:latest
    container_name: opencode
    pull_policy: never
    ports:
      - 127.0.0.1:4096:4096
    environment:
      OPENCODE_SERVER_PASSWORD: YourSecurePassword
    volumes:
      - /your/project/folder:/project # the folder the ai agent works in
      - /your/config/folder:/home/devtty1/.config/opencode:ro # your opencode config folder
      - ./data/local:/home/devtty1/.local # opencode session files
      - ./data/.gitconfig:/home/devtty1/.gitconfig # the gitconfig for the agent
```

Explanation of each line that matters:

- `pull_policy: never` — the image is built locally, so Docker must not try to pull it from a
  registry. Build first, then run.
- `127.0.0.1:4096:4096` — the port is bound to the loopback interface only, so the server is
  reachable from your machine and never from your LAN. The `--hostname 0.0.0.0` inside the container
  is only about the container's own network namespace.
- `OPENCODE_SERVER_PASSWORD` — password the server asks for when a client connects. Change it.
- `/your/project/folder` → `/project` — the workspace the agent edits. Set this to
  `$USER/Projects/<project-name>`.
- `/your/config/folder` → `/home/devtty1/.config/opencode:ro` — your OpenCode config, mounted
  **read-only** so the agent can read it but never rewrite it. Set this to
  `$USER/.config/opencode`. If you'd rather the container keep its own config instead of reusing
  your host one, just drop this mount.
- `./data/local` → `/home/devtty1/.local` — keeps your chat/session history across container
  rebuilds.
- `./data/.gitconfig` → `/home/devtty1/.gitconfig` — the git identity (and credential helper) the
  agent uses when it commits.

Create the folders before starting:

```bash
mkdir -p data/local
touch data/.gitconfig
```

Optionally, to persist the image's cache between runs, add a cache mount pointing at
`~/Docker/<project-name>/cache`.

---

## 3. Start it

From the folder that contains your `docker-compose.yml`:

```bash
sudo docker compose up -d
```

Check that it's up:

```bash
sudo docker compose ps
sudo docker compose logs -f opencode
```

Stop / restart:

```bash
sudo docker compose down
sudo docker compose restart
```

---

## 4. Connect

OpenCode ships a TUI client that can attach to a remote server. Point it at the container:

```bash
export OPENCODE_PASSWORD=YourSecurePassword && opencode --server http://127.0.0.1:4096
```

`OPENCODE_PASSWORD` is what the client sends to authenticate against the
`OPENCODE_SERVER_PASSWORD` you set in the compose file.

### Make it an alias

Typing that every time is annoying, so add an alias to `~/.bashrc` (or `~/.zshrc`):

```bash
alias opencode-docker='OPENCODE_PASSWORD=YourSecurePassword opencode --server http://127.0.0.1:4096'
```

Reload the shell:

```bash
source ~/.bashrc
```

Now `opencode-docker` drops you straight into the TUI connected to the container.

Prefer not to keep the password in a dotfile? Read it from a file instead:

```bash
alias opencode-docker='OPENCODE_PASSWORD=$(cat ~/.config/opencode-docker/password) opencode --server http://127.0.0.1:4096'
```

---

## What's inside the image

Installed at build time and available to the agent [1]:

- **Agent:** opencode, npm, node toolchain
- **VCS:** git (with a mounted `.gitconfig`)
- **Build tools:** base-devel, gcc, cmake, ninja, make, pkgconf
- **Language:** python
- **Files/network:** curl, wget, file, zip, unzip, tree, less, nano, which, jq
- **Search:** ripgrep, grep, fd
- **System/networking:** procps-ng, iproute2, ca-certificates
- **Browser:** chromium

---

## Security notes

- **Non-root:** the container runs as UID/GID `1000:1000`, not root [1].
- **Localhost only:** the published port is bound to `127.0.0.1`, so nothing on your network can
  reach port 4096.
- **Password-protected:** the server requires `OPENCODE_SERVER_PASSWORD`.
- **Read-only config:** your OpenCode config is mounted with `:ro`.
- **Blast radius:** whatever you mount into `/project` is writable by the agent. Mount only the
  project you want it to touch, and remember that a container with your mounted folders is not a
  sandbox against data loss — the agent can edit and delete anything it can see.
- If you want stronger isolation, run this inside a VM (e.g. on Proxmox) or with rootless Docker /
  Podman. Note that membership in the `docker` group is effectively root on the host, so treat that
  group like sudo access.

---

## Rebuilding after changing the Dockerfile

```bash
cd Build
sudo docker build -t devtty1-opencode:latest .
cd ../<project-name>
sudo docker compose up -d
```

Your sessions, config and project files survive that, because they all live in bind mounts rather
than inside the image.

---

## Troubleshooting

| Problem | Likely cause / fix |
|---|---|
| `pull policy is never and image ... not found` | You didn't build the image, or built it with a different tag. Run the `docker build` in `Build/`. |
| `address already in use: 4096` | Something else already listens on 4096; change the host side of the port mapping. |
| 401 / auth error when connecting | `OPENCODE_PASSWORD` doesn't match `OPENCODE_SERVER_PASSWORD`. |
| Connection refused | Container isn't running (`docker compose ps`) or you're connecting from another machine — it's localhost-only by design. |
| Agent can't push/commit | Your `./data/.gitconfig` is missing an identity (`user.name`, `user.email`) or credential helper. |
| Permissions problems on mounted folders | The container runs as `1000:1000`; make sure your host user is also UID 1000 or fix ownership of the mounted dirs. |
