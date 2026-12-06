# SiYuan 3.8.12-1 for TOS 7

TOS 7 Docker application package (four files) for [SiYuan](https://github.com/siyuan-note/siyuan),
a privacy-first personal knowledge management system.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `siyuan_x86_64.tar.gz` | `af9ed6ab84bb025cc463963e14180a97d599e4b9f548b834c7c665e590d5ff4b` |
| aarch64 | `siyuan_aarch64.tar.gz` | `175caf2be5323c22b838602127832ab9c04086ac576939510b02bbd1ff68e003` |

## Details

- Upstream image: `b3log/siyuan:v3.8.12` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `siyuan`; `depend`: `["DockerEngine"]`
- Web UI: host port `18091` → container `6806`
- Container user: `1000:1000` (non-root). The upstream entrypoint requires root
  to create the user and chown the app directories; this package bypasses it and
  runs the kernel directly as UID 1000.
- Data: `/Volume1/DockerAppData/siyuan/workspace` → `/siyuan/workspace`
- Features: Markdown WYSIWYG, block references and bidirectional links, PDF
  annotation, knowledge graph, document outlines.

## First start

```bash
sudo mkdir -p /Volume1/DockerAppData/siyuan/workspace
sudo chown -R 1000:1000 /Volume1/DockerAppData/siyuan/workspace
```

A random access auth code is generated on first start at
`/Volume1/DockerAppData/siyuan/workspace/conf/access_auth_code.txt` and printed
once to the container log. Enter it at the login screen. To change it, replace
the file contents and restart the container.

The Docker edition is browser-only: desktop/mobile client connections,
PDF/HTML/Word export and Markdown file import are not available. Use a
TLS-terminating reverse proxy before exposing the service to the internet.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, root
  URL returns HTTP 401 until the access code is entered, API returns HTTP 200
  with that code, kernel runs as UID 1000, and the access code persists across
  restart.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream SiYuan is licensed under **AGPL-3.0**. Source:
<https://github.com/siyuan-note/siyuan>. This package distributes only the TOS
integration files and does not modify the upstream application.
