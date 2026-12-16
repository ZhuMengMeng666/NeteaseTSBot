# Project operations

- The current deployment and operations entry point is [HOWTOSTART.md](HOWTOSTART.md), including the verified default Docker network and explicit local debugging configuration.
- Keep that guide, the Chinese/English README summaries, Compose files, startup scripts and `tsbot.env.example` consistent when changing deployment defaults.
- Distinguish source development, container deployment, remote build/test, production and disaster recovery. Repository checks do not verify a live deployment; do not invent host addresses or replace historical environment records.
- Multi-server operations are documented in HOWTOSTART.md under “一个项目连接多个 TeamSpeak 服务器”. Production for this fork uses the All-in-One single container with its built-in Bot Manager, not the legacy multi-container Compose layout. Keep the server catalog generator, Web selector, cookie isolation and that guide consistent. Generated instance data and credentials must remain untracked and outside Docker build contexts.
## Main-only build hardening

This fork's `main` intentionally keeps these deployment-specific changes when syncing from upstream:

- `docker/Dockerfile.backend`: Aliyun apt/pip mirrors and the npmmirror Playwright download host.
- `docker/Dockerfile.voice-service`: Aliyun apt mirrors and the USTC crates sparse registry.
- `Dockerfile.netease-api`: the packaged NeteaseCloudMusicApi 4.32.0 image.
- `docker-compose.yml` and `scripts/multi_server_render.py`: only Web is published on loopback; backend, voice service and Netease API remain internal. Keep restart policies, health checks, healthy startup ordering, timezone and log rotation.
- GitHub Actions must not build, publish or run Docker images for this fork. Keep Docker publishing removed and deploy from upstream-published images.

When upstream changes these files or deployment defaults, merge the upstream behavior around these constraints instead of dropping them. Re-run Compose validation, Dockerfile checks, relevant image builds and repository tests after every upstream sync.
- Embedded host builds (such as `webspeak-plugin-tsbot`) integrate via [web/src/hostRuntime.ts](web/src/hostRuntime.ts). Keep its exported API backward-compatible and route new browser `localStorage`/`sessionStorage`/IndexedDB keys through `hostStorageKey()`, `serverStorageKey()`, or `hostDatabaseName()` instead of raw literals.
