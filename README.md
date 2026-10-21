# Homelab Stack — Public Architecture Explainer

This document is a reader-focused overview of the current homelab stack. It describes the live LAN, Flint 3, Tailscale, native Mullvad integration, Docker networking, service access model, and the automation/AI-agent platform built on top — without publishing secrets or runtime environment values.

The Compose files and Caddyfile are the implementation source of truth; this page is the human-readable architecture view.

## 1) What this stack is

This is a single-host Docker Compose homelab running on an Origimagic A1 Mini PC (`a1mini`) under Omarchy (Arch Linux; the machine doubles as a Hyprland desktop). It provides:

- Home automation and HomeKit support
- Data orchestration (Airflow + dbt/BigQuery) and workflow automation (n8n)
- Managed SFTP and SMB file sharing
- Private operations and productivity applications (issue tracking, habit tracking, RSS, mobile BigQuery client)
- An Obsidian "context engine" that turns RSS articles, ebooks, and videos into markdown
- A coding-agent platform: an agent orchestrator daemon, isolated code-execution sandboxes, and issue-tracker-driven agent delegation
- Reverse-proxied LAN and Tailnet access
- Private Tailnet-native services such as Golink

The design goals are:

1. Docker Compose (a core file plus an auto-merged override file) as the application source of truth.
2. Caddy as the normal HTTP/HTTPS ingress point.
3. The same `*.homelab.internal` names working from the LAN and remotely over Tailscale.
4. Minimal direct service exposure.
5. Host-attached storage available to the stack and exported through Samba.
6. VPN egress handled by Tailscale’s native Mullvad integration rather than a VPN container in Compose.
7. Everything that can be automated on the host itself is — deploys, sync jobs, and updates run as systemd units, not cron-and-pray.

## 2) Current network topology

```text
                                      Tailnet
             ┌──────────────────────────────────────────────────────────┐
             │                                                          │
             │  Remote clients        Tailnet-native nodes   Mullvad    │
             │  laptops / phones      go (golink), caddy     exits      │
             │                                                          │
             └───────────────┬──────────────────┬───────────────────────┘
                             │                  │
                 encrypted Tailscale      optional per-client exit
                             │                  │
                             ▼                  ▼
                    ┌────────────────┐   Mullvad WireGuard server
                    │ Flint 3 router │   selected per Tailscale client
                    │ GL-BE9300      │
                    │ LAN gateway +  │
                    │ AdGuard DNS    │
                    └───────┬────────┘
                            │
                  LAN 192.168.8.0/24
                            │
                    ┌───────▼────────┐
                    │ A1 Mini PC     │
                    │ 192.168.8.200  │
                    │ 100.67.168.44  │
                    │ Docker + Caddy │
                    │ + Tailscale    │
                    │   subnet       │
                    │   router for   │
                    │ 192.168.8.0/24 │
                    └───────┬────────┘
                            │
                   homelab Docker network
```

The important role separation is:

- **Flint 3** is the LAN gateway, AdGuard Home DNS resolver, and DHCP server for the physical network.
- **The A1 Mini PC** is the Docker host *and* the Tailscale subnet router: its own `tailscaled` advertises the `192.168.8.0/24` LAN route into the tailnet, so remote Tailscale clients reach LAN services through the A1 itself.
- **Tailscale native Mullvad integration** supplies selectable Mullvad exit nodes directly in the tailnet. There is no VPN container in this Compose stack.

The A1 is reachable as `a1mini.tail34b632.ts.net` at `100.67.168.44` (the Tailscale IP changed when the host was rebuilt; it is no longer the `100.102.x` address from earlier revisions of this document).

For ordinary home internet use, Flint’s AdGuard Home is the local DNS decision point and forwards upstream resolution to NextDNS. DNS filtering/policy and internet egress are therefore separate steps: AdGuard Home chooses or blocks the name, while Flint routes the resulting connection to the internet through the home ISP.

## 3) LAN, DNS, and remote access

### LAN path

```text
LAN client
  -> Flint 3 / AdGuard Home at 192.168.8.1
  -> wildcard rewrite: *.homelab.internal -> 192.168.8.200
  -> Caddy on the A1
  -> target container or host-network service
```

AdGuard Home runs on Flint 3, not in Docker. The wildcard rewrite keeps service URLs stable and avoids maintaining per-device hosts-file entries.

### Normal internet path through AdGuard Home and NextDNS

```text
LAN client
  ├─ DNS query
  │    -> Flint 3 / AdGuard Home at 192.168.8.1
  │    -> NextDNS upstream resolver
  │    -> filtered DNS answer
  │
  └─ application connection
       -> Flint 3 gateway/NAT
       -> home ISP
       -> internet destination
```

### Remote path over Tailscale

```text
Remote Tailscale client
  -> Tailscale Split DNS for homelab.internal
  -> Flint 3 resolver at 192.168.8.1
  -> subnet route 192.168.8.0/24 advertised by the A1
  -> A1 at 192.168.8.200
  -> Caddy
  -> target service
```

The `homelab.internal` Split DNS rule still points at Flint’s LAN address for name resolution, but the actual traffic path is the A1’s advertised subnet route. Each remote client must accept advertised subnet routes for this to work off the home LAN.

The `.internal` suffix is intentional: `.local` is intercepted by mDNS on macOS and similar clients, which makes it unsuitable for this DNS design.

### SMB path

```text
LAN or remote Tailscale client
  -> SMB to the A1’s LAN address over 192.168.8.0/24
  -> Samba using host networking
  -> /mnt/data/{data,shares,documents,backups}
```

Remote SMB access uses the same advertised subnet route as the web services. It does not require a separate file-sharing VPN.

## 4) Tailscale and Mullvad roles

### The A1 as subnet router

The A1’s `tailscaled` advertises `192.168.8.0/24` into the tailnet. Remote clients route LAN traffic through the A1 — which is convenient, because the A1 is also where nearly every service lives. The machine does not offer itself as an exit node; general internet egress for remote clients stays on their own connection unless they pick an exit node.

### Native Mullvad integration

Tailscale’s native Mullvad integration adds a fleet of Mullvad WireGuard exit nodes to the tailnet. They appear as location-named peers with default routes for IPv4 and IPv6 — a per-client egress choice:

- No exit node: normal ISP egress.
- A Mullvad exit node: egress through the selected Mullvad location.

The Mullvad integration does not replace the home subnet route; LAN access remains a separate, more-specific route. There is no Proton VPN or VPN-gateway container anywhere in the design.

### Tailnet-native application nodes

Some services are reachable directly as Tailscale nodes rather than through Caddy:

- `go.tail34b632.ts.net` — Golink private shortlinks (runs as its own container with a dedicated tsnet identity, not on the Docker bridge network).
- `n8n-caddy` — the Caddy container itself joins the tailnet via the `caddy-tailscale` image, in addition to bridging the Docker network. This is currently used for identity/experimentation rather than serving routes.
- The issue tracker (below) is additionally published on the tailnet via host-level Tailscale Serve, so its web app and API are reachable at `a1mini.tail34b632.ts.net` on dedicated HTTPS ports without touching Caddy at all.

## 5) HTTP ingress and routing

Caddy is the normal application ingress. It uses the Tailscale-enabled Caddy image, but the current access policy is enforced primarily by source-network rules in the Caddyfile:

- LAN clients are allowed from `192.168.8.0/24`.
- Tailscale clients are allowed from `100.64.0.0/10`.
- Higher-risk services return `403` outside those ranges.

```text
                         ┌──────────────────────┐
                         │        Caddy         │
                         │  HTTP/HTTPS ingress  │
                         └──────────┬───────────┘
                                    │
       ┌────────────────────────────┼─────────────────────────────┐
       │                            │                             │
  Home / operations            Automation                    Apps / data
       │                            │                             │
  ha, homebridge,            airflow, n8n,                 calibre, marker,
  portainer, uptime,         n8n-webhook                   rssbox, opencode,
  sftpgo                                                   subnotes, accountable,
                                                           bq, itsaplan
```

### Current Caddy hostnames

| Hostname | Destination | Access notes |
|---|---|---|
| `ha.homelab.internal` | Home Assistant on the host network | LAN/Tailnet through Caddy |
| `homebridge.homelab.internal` | Homebridge UI Unix-socket proxy | LAN/Tailnet through Caddy |
| `portainer.homelab.internal` | Portainer | Caddy HTTPS upstream |
| `uptime.homelab.internal` | Uptime Kuma | LAN/Tailnet through Caddy |
| `airflow.homelab.internal` | Airflow API server/UI | LAN/Tailnet through Caddy |
| `n8n.homelab.internal` | n8n editor/admin | LAN/Tailnet source-range restricted |
| `n8n-webhook.homelab.internal` | n8n webhook handlers | Only webhook paths are handled |
| `sftpgo.homelab.internal` | SFTPGo web/admin UI | LAN/Tailnet source-range restricted |
| `calibre.homelab.internal` | Calibre content server | LAN/Tailnet source-range restricted |
| `marker.homelab.internal` | Marker ebook converter | LAN/Tailnet source-range restricted |
| `opencode.homelab.internal` | OpenCode web server | LAN/Tailnet source-range restricted |
| `rssbox.homelab.internal` | rss-box application | LAN/Tailnet source-range restricted |
| `langfuse.homelab.internal` | Langfuse web application | Private UI; OpenRouter uses separate public HTTPS ingress to the optional authenticated relay |
| `subnotes.homelab.internal` | Subnotes frontend | LAN/Tailnet through Caddy |
| `subnotes-api.homelab.internal` | Subnotes backend | LAN/Tailnet through Caddy |
| `subnotes-pb.homelab.internal` | Subnotes PocketBase | LAN/Tailnet through Caddy |
| `accountable.homelab.internal` | Accountable frontend | LAN/Tailnet source-range restricted |
| `accountable-pb.homelab.internal` | Accountable PocketBase | LAN/Tailnet source-range restricted |
| `bq.homelab.internal` | bq-mobile PWA frontend | LAN/Tailnet source-range restricted |
| `bq-pb.homelab.internal` | bq-mobile PocketBase | LAN/Tailnet source-range restricted |
| `bq-api.homelab.internal` | bq-mobile OAuth/token backend | LAN/Tailnet source-range restricted |
| `itsaplan.homelab.internal` | It’s a Plan web app | LAN/Tailnet source-range restricted |
| `itsaplan-api.homelab.internal` | It’s a Plan API | LAN/Tailnet source-range restricted |

Two stale routes (`ollama`, `optimusprime`, plus a `plane` route) remain in the Caddyfile for names that no longer have backends — they simply return errors and are slated for cleanup.

## 6) Current container inventory

> Scope: services defined in `docker-compose.yml` + `docker-compose.override.yml` (auto-merged), plus the separate issue-tracker Compose project. Internal databases and workers are intentionally not routed directly.

| Container | Role | Exposure pattern |
|---|---|---|
| `homeassistant` | Home automation core | Host networking; Caddy route |
| `homebridge` | HomeKit bridge and device integration | Host networking |
| `homebridge-ui-proxy` | Unix-socket bridge from Homebridge UI to Caddy | Internal socket |
| `airflow-postgres` | Airflow metadata database | Docker-internal only |
| `airflow-init` | Airflow migrations/bootstrap | Internal one-shot job |
| `airflow-apiserver` | Airflow API/UI backend | Caddy route |
| `airflow-scheduler` | Airflow scheduler | Docker-internal only |
| `airflow-dag-processor` | Airflow DAG parser | Docker-internal only |
| `airflow-triggerer` | Airflow asynchronous trigger service | Docker-internal only |
| `n8n-postgres` | n8n database | Docker-internal only |
| `n8n` | Workflow automation engine | Caddy editor and webhook routes |
| `sandbox-tls-init` | One-shot mTLS bootstrap for the n8n sandbox | Internal job; writes certs to a shared volume |
| `sandbox-api` | n8n Instance-AI sandbox control plane (gRPC/HTTPS, mTLS) | Docker-internal only |
| `sandbox-runner-1` | Privileged Docker-in-Docker runner that spawns short-lived execution sandboxes for the n8n assistant | Docker-internal only; privileged |
| `portainer` | Docker management UI | Caddy route; host-published UI |
| `uptime-kuma` | Monitoring and checks | Caddy route; host-published UI |
| `caddy` | Reverse proxy and TLS ingress; also a tailnet node | Host HTTP/HTTPS ingress |
| `calibre` | Ebook library/content server | Restricted Caddy route |
| `marker` | Ebook-to-Markdown conversion service | Restricted Caddy route |
| `sftpgo` | Managed SFTP service and web/admin UI | SFTP endpoint plus restricted Caddy route |
| `samba` | SMB shares for host storage | Host networking; LAN/Tailnet subnet access |
| `watchtower` | Scheduled image update runner | Docker daemon access; no user route |
| `opencode` | Headless coding/web assistant | Restricted Caddy route |
| `golink` | Private Tailnet shortlinks | Direct Tailnet node; no Docker bridge network |
| `rss-box-postgres` | rss-box database | Docker-internal only |
| `rss-box-redis` | rss-box cache/queue | Docker-internal only |
| `rss-box` | RSS reader, parsing, and summarization service | Restricted Caddy route |
| `langfuse-web`, `langfuse-worker` | LLM trace ingestion, observability, and evaluation UI/workers | Private Caddy route; data stores are internal |
| `langfuse-postgres`, `langfuse-clickhouse`, `langfuse-redis`, `langfuse-minio` | Langfuse persistence, analytics, queue, and blob storage | Internal Docker network only |
| `subnotes-pocketbase` | Subnotes data backend | Caddy route |
| `subnotes-backend` | Subnotes API/transcript processing; writes into the Obsidian vault | Caddy route |
| `subnotes-frontend` | Subnotes web UI | Caddy route |
| `accountable-pocketbase` | Accountable data backend | Restricted Caddy route |
| `accountable-frontend` | Accountable habit-tracker web UI | Restricted Caddy route |
| `bq-mobile-pocketbase` | bq-mobile data/auth backend (encrypted) | Restricted Caddy route |
| `bq-mobile-backend` | Google OAuth flow + BigQuery access-token vending | Restricted Caddy route |
| `bq-mobile-frontend` | Mobile-first BigQuery client PWA | Restricted Caddy route |

**Separate Compose project — the issue tracker** ([It’s a Plan](https://github.com/croffasia/itsaplan), self-hosted AGPL Linear-style tracker, deployed from a vendor Compose file plus a local overlay):

| Container | Role |
|---|---|
| `postgres` | Tracker database (internal) |
| `rustfs` | S3-compatible object storage for attachments (internal) |
| `migrate` | One-shot schema migrations |
| `api` | Tracker API — also joins the `homelab` Docker network so other containers (and Caddy) can reach it |
| `worker`, `bot` | Background jobs and automation hooks |
| `web` | Tracker web app |

Its images are pinned by digest and excluded from Watchtower — it upgrades only deliberately.

## 7) Docker network and host-network exceptions

```text
                         Docker network: homelab
 ┌────────────────────────────────────────────────────────────────────┐
 │ Caddy · Airflow · n8n + sandbox · Portainer · Uptime · SFTPGo     │
 │ Calibre · Marker · OpenCode · rss-box · Subnotes · Accountable    │
 │ bq-mobile · itsaplan-api                                          │
 └────────────────────────────────────────────────────────────────────┘

 Host-network services:
   Home Assistant  -> Caddy proxies to the A1 host address
   Homebridge      -> UI exposed to Caddy through a Unix socket proxy
   Samba           -> SMB listens on the A1's LAN interfaces

 Tailnet-native services:
   Golink          -> its own Tailscale node, no homelab bridge network
   Caddy           -> bridges the homelab network AND joins the tailnet
```

Most application containers communicate by Compose service name on the shared `homelab` bridge network. Databases, caches, queues, and workers remain internal unless a Caddy route is explicitly defined.

## 8) The agent platform

The newest layer of the stack turns the homelab into a multi-provider coding-agent platform:

```text
It's a Plan issue                Paseo daemon (host)
tracker (@mention / assign)      tailnet-only listener
        │                             │
        ▼                             ▼
itsaplan-runner (systemd)      interactive agents
        │                      codex / devin /
        ▼                      cursor / omp
   omp agent session
        │
        ├── quota/rate-limit failure?
        │      └── paseo-continuity plugin hops the task
        │          to a successor agent (different provider/model)
        │          in the same workspace
        │
        └── posts results back as issue comments
             via per-team MCP keys
```

- **Paseo** (`paseo daemon run`, systemd user unit on the host) is the orchestrator: it launches and supervises coding agents from several providers against local workspaces, and exposes them to a desktop app over the tailnet.
- **It’s a Plan** is the delegation front-end: each team gets an external "agent" identity; assigning or @mentioning it on an issue hands the work to a runner agent. Agent sessions are imported back into Paseo so they’re visible alongside interactive sessions.
- **Failover**: a local plugin watches for provider quota/rate-limit failures and automatically re-dispatches the task to a configured successor chain across providers (e.g. open-source-agent → Devin → Codex → Cursor), so a single provider outage doesn’t strand the work.
- **n8n Instance-AI sandbox**: a separate mechanism with the same spirit — n8n’s assistant executes code in short-lived containers spawned by a privileged DinD runner, gated by an mTLS control plane (`sandbox-tls-init` → `sandbox-api` → `sandbox-runner-1`).
- **OpenCode** provides a headless coding/web assistant HTTP surface behind a restricted Caddy route.

## 9) Data and automation pipelines

### Airflow + dbt + BigQuery

Airflow 3 (LocalExecutor: postgres + init + apiserver + scheduler + dag-processor + triggerer) runs the data platform. DAGs execute dbt models against BigQuery, with model SQL living in a **separate repository** — a host `dbt-sync.timer` fast-forwards beta/master worktrees every two minutes via a deploy key, so model pushes reach production DAGs without any Airflow restart. A maximum-bytes-billed setting caps query cost.

**CI/CD**: pushing to the stack repo triggers a GitHub Actions pipeline — image builds run on GitHub-hosted runners, and the deploy job runs on a **self-hosted Actions runner on the A1 itself** (a systemd user service), which pulls the repo and runs a flock-guarded deploy script that recreates the Airflow containers only when no DagRuns are active. DAG-only edits deploy via a plain `git pull` because the DAG directory is live-mounted.

**Failure triage**: DAG `on_failure_callback`s file triage bugs into the issue tracker with redacted log tails, deduplicating against existing open issues.

### n8n

n8n handles event-driven automation (its Postgres holds live state). Since the community edition has no git Source Control, a host timer exports every workflow to JSON and commits+pushes changes every 30 minutes — git history mirrors what’s live. Webhooks enter through `n8n-webhook.homelab.internal`, which only proxies webhook paths; the editor stays behind the LAN/Tailnet restriction.

### Langfuse traces and evaluations

Langfuse v3 is running again with a private UI, worker, Postgres, ClickHouse, Redis, and object storage. The [relay project](https://github.com/sgoley/unofficial-ts-aperture-langfuse-relay) supports `RELAY_MODE=aperture`, `openrouter`, or `both`:

```text
OpenRouter Broadcast → public HTTPS ingress → authenticated relay → private Langfuse
Aperture hooks       → private tailnet relay                    → private Langfuse
LAN / Tailscale users → private Caddy route                      → Langfuse UI
```

OpenRouter mode preserves native OTLP JSON/protobuf payloads and exposes only authenticated ingestion plus a project credential check. It uses relay credentials independent of the actual Langfuse project keys. The UI and read/admin APIs remain private. An embedded Tailscale node can also reach a private upstream when `LANGFUSE_USE_TSNET=true`; OpenRouter still needs public HTTPS ingress to the relay.

The optional relay overlay binds to localhost:4319 and has not been deployed or published through public ingress yet. Langfuse evaluators and rules are configured separately after observations arrive. The [setup guide](https://github.com/sgoley/homelab-stacks-public/blob/main/docs/langfuse-openrouter.md) covers credentials, both deployment layouts, OpenRouter workspace settings, privacy, and evaluations.

## 10) The Obsidian context engine

A pipeline turns incoming media into a searchable personal knowledge base:

```text
 RSS feeds ──> rss-box ──┐
 ebooks    ──> marker ───┼──> markdown in the Obsidian vault ──> git-synced
 YouTube   ──> sub-notes ┘    (raw -> wiki -> private/public)      continuously
```

- **rss-box** (Fastify + Postgres + Redis) reads feeds and emits article summaries.
- **marker** converts ebooks to Markdown.
- **sub-notes** (PocketBase + Bun backend + web UI) transcribes and summarizes YouTube videos, writing into a `clips/` subfolder of the vault. Its backend is pinned to the host user’s uid so the vault’s git sync can always manage the files.
- The vault is a git repo on the host, kept continuously synced by a headless `obsidian-sync` systemd service.

## 11) Storage and operational behavior

- Stateful services persist data in named Docker volumes.
- Host storage is mounted at `/mnt/data` from a WD 5 TB USB drive; Samba exports `data`, `shares`, `documents`, and `backups` from that mount.
- A manual `backup-homelab.sh` stops the stack and archives compose metadata, image/volume/network inspects, and data to an external drive (plus OS-level snapper snapshots from the btrfs layout).
- The stack is started and stopped as one Compose project; the issue tracker runs as a second, deliberately pinned project.
- Health checks and dependency conditions coordinate startup (the n8n sandbox chain is the strictest: n8n waits on `sandbox-api` healthy, which waits on `sandbox-tls-init` completing).
- **Watchtower** pulls `latest`-tagged images and restarts containers daily at 4 AM UTC; pinned stacks are excluded via labels.

## 12) Host services (non-Docker)

Several pieces of the platform are systemd units rather than containers:

| Unit | Role |
|---|---|
| `paseo.service` (user, linger-enabled) | Agent orchestrator daemon on the tailnet |
| `actions-runner.service` (user) | Self-hosted GitHub Actions runner for deploys |
| `n8n-workflow-export.timer` (user) | Commits n8n workflow JSON exports every 30 min |
| `obsidian-sync.service` (system, as the host user) | Continuous git sync of the Obsidian vault |
| `dbt-sync.timer` (system) | Fast-forwards dbt model worktrees every 2 min |
| `itsaplan-runner.service` (user) | Issue-tracker agent runner |
| `tailscaled`, `ufw`, `sshd` | Tailnet + subnet routing, firewall, remote access |

## 13) Security posture

- Full-disk encryption (LUKS2) on the system drive; ufw enabled.
- Secrets and environment values remain outside Git.
- Caddy is the normal web ingress; most containers have no direct user-facing route.
- Higher-risk web surfaces are restricted to the LAN and Tailscale CGNAT ranges.
- n8n separates webhook-only paths from the editor/admin surface; its stored credentials are encrypted at rest.
- The n8n sandbox isolates assistant-generated code in short-lived containers behind an mTLS control plane — the privileged DinD runner is the single explicitly-privileged container.
- bq-mobile keeps Google credentials backend-only: the PWA receives short-lived access tokens and calls BigQuery directly, so query data never transits the homelab backend.
- The issue tracker is invite-only, Tailscale-Serve-published, and uses agent-scoped API keys rather than shared credentials for automation.
- SMB and SFTP are reachable through the LAN or the advertised Tailnet subnet, not through public port-forwarding.

## 14) Current-state notes

- The host was rebuilt from Ubuntu Server to **Omarchy** (Arch, Hyprland); it is now both the server and a daily-driver desktop.
- The **Langfuse observability stack is running again** behind private Caddy at `langfuse.homelab.internal`. The relay project now supports Aperture hooks, OpenRouter's native Langfuse/OTLP requests, or both. Its optional Compose overlay provides an authenticated relay on localhost:4319; public HTTPS ingress to that relay still needs to be configured. OpenRouter can then deliver traces while the Langfuse UI stays private. Langfuse evaluates observations separately with evaluators and rules. See [the OpenRouter setup runbook](https://github.com/sgoley/homelab-stacks-public/blob/main/docs/langfuse-openrouter.md).
- **Plane was retired** (issue tracking moved to It’s a Plan); `ollama`, `optimusprime`, `uno-mas`, `immich`, and `odysseus` are likewise removed or dormant.
- The A1 — not the router — is now the Tailscale subnet router for the LAN.
- A few stale Caddy routes and env keys remain as harmless leftovers from removed services.

## 15) Reader takeaway

This homelab is a private-first application and agent platform behind one Docker host and one normal HTTP ingress. Flint owns the physical LAN and DNS; the A1 owns Docker, Tailscale subnet routing, and an increasingly self-operating automation layer — CI deploys itself, workflows export themselves, dbt models sync themselves, and coding agents pick up issues, execute, and report back across multiple providers with automatic failover. Caddy maps stable internal names to services while direct Tailnet nodes handle private shortlinks and tracker access without adding public exposure.
