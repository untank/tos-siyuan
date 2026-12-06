# SiYuan for TOS 7 · Docker application

TOS 7 Docker application package for [SiYuan](https://github.com/siyuan-note/siyuan)
(package version `3.8.12-1`). App Center installs it through DockerEngine and
runs the upstream `b3log/siyuan:v3.8.12` image.

SiYuan is a privacy-first personal knowledge management system with a
local-first architecture. It supports Markdown WYSIWYG editing, fine-grained
block references and bidirectional links, PDF annotation, a knowledge graph,
and document outlines.

## Package

```text
siyuan_<arch>.tar.gz
├── config.ini
├── siyuan.lang
├── siyuan.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `siyuan`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18091`, protocol `http`
- Web: host `18091` → container `6806`
- Data: `/Volume1/DockerAppData/siyuan/workspace` → `/siyuan/workspace`
- Container user: `1000:1000` (non-root)

## Non-root implementation

The upstream image's entrypoint starts as root, creates the `siyuan` user,
chowns `/opt/siyuan`, `/home/siyuan` and the workspace, and then drops to UID
1000 with `su-exec`. To satisfy the TOS `user:` non-root rule, this package
bypasses that entrypoint and runs `/opt/siyuan/kernel --workspace=/siyuan/workspace serve`
directly as UID/GID `1000:1000` with `HOME=/siyuan/workspace`. The host
workspace directory must be writable by `1000:1000`.

## Requirements

- TOS 7.1, x86_64 (`amd64`) or aarch64 (`arm64`)
- DockerEngine installed and enabled in App Center
- Host port `18091` free

## First start

```bash
sudo mkdir -p /Volume1/DockerAppData/siyuan/workspace
sudo chown -R 1000:1000 /Volume1/DockerAppData/siyuan/workspace
```

Open `http://<NAS>:18091` and create/import a workspace as needed. The Docker
edition is browser-only: desktop/mobile client connections, PDF/HTML/Word
export and Markdown file import are not available in this mode.

On first start the container generates a random access auth code at
`/Volume1/DockerAppData/siyuan/workspace/conf/access_auth_code.txt` and prints
it to the container log. Enter it at the login screen. To change it, replace
the contents of that file and restart the container.

Use a TLS-terminating reverse proxy before exposing the service to the
internet.

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation, extract the package and run `docker compose up -d`.

## Validation

- x86_64: validated on TOS 7.1.0498-beta / App Center 1.1.0012 with the final
  package SHA-256; cold start and restart both healthy, the root URL returns
  HTTP 401 until the generated access code is entered, the API returns HTTP 200
  with that code, the kernel runs as UID 1000, and the code persists across a
  container restart.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream SiYuan is licensed under **AGPL-3.0**. The full license text is in
`LICENSE`; the corresponding source is
<https://github.com/siyuan-note/siyuan>. This repository distributes only the
TOS integration files and does not modify the upstream application.
