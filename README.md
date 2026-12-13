# devtty1-OpenCode-setup

A ready-to-build Docker setup for running [OpenCode](https://opencode.ai/) as a self-hosted
coding agent. The image is based on Arch Linux, installs OpenCode and every build tool it needs by
itself, and runs the agent as a non-root user on `localhost` only.
The current structure is one Docker container per OpenCode Project.

---

## Repository layout

```
.
├── Docs/
│   └── plan                    # just a plan i kept for development
├── Build/
│   └── Dockerfile              # builds the image (Arch + opencode + toolchain)
├── Example/
│   └── data                    # files needed to run the compose
│   └── docker-compose.yml      # example compose file, edit the paths/password
└── README.md
```

Build the docker image in `Build/` and copy/rename `Example/` to how your Project is named.

---

## Prerequisites

On the **host**, you only need:

| Requirement | Why |
|---|---|
| Docker | builds the image and runs the container |
| OpenCode CLI | the client you use to connect to the server inside the container |

Recommended host directory layout:

```
$USER/
├── .config/opencode                 # your global OpenCode config (mounted read-only)
├── Docker/                          
│   └── <project-name>/              # location of the docker compose files and specific OpenCode files for that one Project
│       └── docker-compose.yml       # location of the docker compose file
│       ├── data/
│       │   └── .gitconfig           # the .gitconfig of the agent
│       │   └── local                # container $HOME/.local → opencode session files
└── Projects/
    └── <project-name>               # the folder the agent actually works in
```

The compose file itself lives in `~/Docker/<project-name>`.

---

## 1. Build the image

From the `Build/` folder:

**Legacy Builder**:

```bash
git clone https://github.com/StormGamerPro/devtty1-OpenCode-setup.git
cd devtty1-OpenCode-setup/Build
sudo docker build --no-cache --pull -t devtty1-opencode:latest .
```
**BuildKit**:  
Requires the package `docker-buildx`

```bash
git clone https://github.com/StormGamerPro/devtty1-OpenCode-setup.git
cd devtty1-OpenCode-setup/Build
sudo docker buildx build --no-cache --pull --load -t devtty1-opencode:latest .
```
---

## 2. Configure the compose file

Copy `Example/docker-compose.yml` to `~/Docker/<project-name>/docker-compose.yml` and adjust it:

```yaml
services:
  opencode:
    image: devtty1-opencode:latest
    restart: unless-stopped
    container_name: opencode
    pull_policy: never
    ports:
      - 127.0.0.1:4096:4096
    environment:
      OPENCODE_SERVER_PASSWORD: YourSecurePassword
    volumes:
      - ~/Projects/<project-name>:/project # the folder the ai agent works in
      - ~/.config/opencode:/home/devtty1/.config/opencode:ro # your opencode config folder
      - ./data/local:/home/devtty1/.local # opencode session files
      - ./data/.gitconfig:/home/devtty1/.gitconfig # the gitconfig for the agent
```

**Before running the container, make sure to adjust the following settings to match your system:**

- `OPENCODE_SERVER_PASSWORD`: Replace `YourSecurePassword` with a secure password of your choice.
- Replace `<project-name>` with the name of your project.
- Replace `~/` with the absolute path when you run docker as root like `~/` → `/home/devtty1/`.

Create the folders in `~/Docker/<project-name>/` before starting and don't forget to create the directory where the AI Agent works in like `~/Project/<project-name>/` :  
These folders need to be created before you run the compose file since they need to have the permissions of the `USER` and not `root`

Folders/files you need to create in the folder `~/Docker/<project-name>/`:

```bash
mkdir -p data/local
touch data/.gitconfig
```

Folders you need to create in the folder `~/Project/`:

```bash
mkdir -p <project-name>
```


---

## 3. Start it

From the folder that contains your `docker-compose.yml`:

```bash
sudo docker compose up -d
```

Check that it's up:

```bash
sudo docker compose ps
sudo docker compose logs opencode
```

Stop / restart:

```bash
sudo docker compose down -v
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

- **Non-root:** the container runs as UID/GID `1000:1000`, not root.
- **Localhost only:** the published port is bound to `127.0.0.1`, so nothing on your network can
  reach port 4096.
- **Password-protected:** the server requires `OPENCODE_SERVER_PASSWORD`.
- **Read-only config:** your OpenCode config is mounted with `:ro`.
- If you want stronger isolation, run this inside a VM (e.g. on Proxmox) or with rootless Docker /
  Podman.
  
