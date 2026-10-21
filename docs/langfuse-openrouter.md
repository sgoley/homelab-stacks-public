# Langfuse tracing from OpenRouter or Aperture

The restored Langfuse v3 stack runs privately in the homelab. The [relay project](https://github.com/sgoley/unofficial-ts-aperture-langfuse-relay) now accepts either Aperture hooks or OpenRouter's native Langfuse Broadcast requests. The optional relay and its public HTTPS ingress still need deployment and a live OpenRouter connection test; publishing these instructions does not enable public access.

## Architecture and source modes

```text
OpenRouter workspace Broadcast
  → public HTTPS origin
  → authenticated relay
  → private Langfuse web service
  → Langfuse storage and evaluation workers

LAN / Tailscale users → private Caddy route → Langfuse UI
```

| `RELAY_MODE` | Source | Incoming credentials |
| --- | --- | --- |
| `aperture` (default) | Aperture webhook at `POST /hooks/aperture` | Bearer `APERTURE_API_KEY`; configure it even though this mode permits an unset key for compatibility |
| `openrouter` | Native Langfuse Broadcast from OpenRouter | Required Basic auth with `OPENROUTER_RELAY_PUBLIC_KEY` and `OPENROUTER_RELAY_SECRET_KEY` |
| `both` | Both sources | Both credential sets are required |

OpenRouter mode permits only authenticated `POST /api/public/otel/v1/traces`, `POST /api/public/ingestion`, and `GET /api/public/projects`. The GET route supports project credential checks. Health endpoints report relay process/tailnet readiness. The Langfuse UI, signup, trace-reading APIs, and project-administration APIs are not forwarded.

The relay preserves OpenRouter's OTLP JSON/protobuf payloads, gzip encoding, identifiers, timestamps, and upstream responses. Aperture keeps its existing webhook-to-Langfuse transformation. This service forwards observability data; LLM requests continue through the selected gateway independently.

## 1. Create the private Langfuse project

Open the private Langfuse UI from the LAN or Tailscale. In the homelab it is `https://langfuse.homelab.internal`.

Create the owner account if needed, then create a project and an API key pair under **Project Settings → API Keys**. Use a key from the restored instance; the previous instance's keys do not automatically exist in the fresh database. Configure these real project credentials only on the relay as `LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY`. Do not use organization or instance-admin keys.

Keep the UI, worker, Postgres, ClickHouse, Redis, and object storage private. After initial account creation, consider `AUTH_DISABLE_SIGNUP=true` on Langfuse web to disable new registrations. It also blocks invited users who do not yet have accounts. See [Langfuse hardening](https://langfuse.com/self-hosting/configuration/hardening).

## 2. Configure the relay

The [relay README](https://github.com/sgoley/unofficial-ts-aperture-langfuse-relay#openrouter-broadcast-setup) contains the complete configuration reference. For a standalone checkout on the Langfuse Docker host:

```bash
git clone https://github.com/sgoley/unofficial-ts-aperture-langfuse-relay.git
cd unofficial-ts-aperture-langfuse-relay
cp .env.example .env
```

Edit the gitignored `.env`. These are placeholders, not working credentials:

```dotenv
RELAY_MODE=openrouter
TSNET_ENABLED=false
LANGFUSE_USE_TSNET=false
LANGFUSE_BASE_URL=http://langfuse-web:3000
LANGFUSE_PUBLIC_KEY=<actual private Langfuse project public key>
LANGFUSE_SECRET_KEY=<actual private Langfuse project secret key>
OPENROUTER_RELAY_PUBLIC_KEY=<independent relay public credential>
OPENROUTER_RELAY_SECRET_KEY=<independent relay secret credential>
```

Generate independent relay credentials locally, for example with random values from `openssl rand -hex 32` and `pk-lf-` / `sk-lf-` prefixes. They need not exist in Langfuse. OpenRouter receives this independent pair; the actual Langfuse project keys remain on the relay. Keep all secrets out of Git and logs.

The default Compose file does not publish host ports. Create `docker-compose.public.yml` to attach the relay to Langfuse's Docker network and bind its port to loopback:

```yaml
services:
  aperture-langfuse-relay:
    environment:
      RELAY_MODE: openrouter
      TSNET_ENABLED: "false"
    ports:
      - "127.0.0.1:4319:8080"
    networks:
      - homelab

networks:
  homelab:
    external: true
    name: stacks_homelab
```

Change the network name if your deployment differs. Then start the relay:

```bash
docker compose -f docker-compose.yml -f docker-compose.public.yml up -d --build
docker compose -f docker-compose.yml -f docker-compose.public.yml logs --tail=50
```

The main homelab configuration also supplies an optional `langfuse/docker-compose.relay.yml` overlay with a read-only filesystem, dropped capabilities, and the same loopback binding. It is not included by the default Compose files. Use one deployment method to avoid duplicate relay instances.

## 3. Provide public HTTPS to the relay

OpenRouter runs outside the tailnet. Its destination Base URL must resolve publicly with a valid HTTPS certificate. Point a dedicated TLS proxy or tunnel origin at `127.0.0.1:4319`. Keep Langfuse's own port 3000 and the shared Caddy listener private.

For host Tailscale Funnel, first inspect existing listeners and confirm HTTPS listener port 443 is free. Funnel requires MagicDNS, HTTPS certificates, and Funnel permission in the tailnet policy. Then:

```bash
tailscale funnel status
tailscale funnel --bg 4319
tailscale funnel status
```

Use the displayed public HTTPS origin in OpenRouter. This publishes the relay, whose ingestion routes require credentials. A Funnel URL is publicly accessible and discoverable; tailnet ACLs do not authenticate external callers. Stop this particular listener with `tailscale funnel --https=443 off`; preserve unrelated Serve/Funnel listeners. See [Tailscale Funnel](https://tailscale.com/kb/1223/funnel).

For a relay on a different machine, `TSNET_ENABLED=true` plus `LANGFUSE_USE_TSNET=true` lets its embedded Tailscale node dial a private upstream. Supply `TS_AUTHKEY` or persisted node state, a Langfuse address reachable over Tailscale, and a narrowly scoped tailnet grant to the upstream port. Private HTTPS certificates must be trusted by the relay. The Tailscale key provides private connectivity; public ingress to the relay is still required for OpenRouter.

Use a public TLS proxy with rate limits if request-rate or failed-login limits are needed. The relay limits concurrent upstream requests, request time, headers, wire body size, gzip expansion, and response size; it does not implement per-IP rate limiting. Independent relay credentials can be rotated without rotating Langfuse's upstream project keys. Avoid interactive authentication or bot challenges on the ingestion origin because OpenRouter cannot complete a browser login flow.

## 4. Configure the OpenRouter workspace

In the target OpenRouter workspace, open **Settings → Observability**:

1. Enable **Broadcast** and add/edit the **Langfuse** destination.
2. Set **Base URL** to the relay's public HTTPS origin, without an `/api` suffix.
3. Set **Public Key** and **Secret Key** to `OPENROUTER_RELAY_PUBLIC_KEY` and `OPENROUTER_RELAY_SECRET_KEY`. These are the relay credentials, not its upstream project keys.
4. Select the intended OpenRouter API keys and sampling rate where those controls are available.
5. Choose **Privacy Mode** deliberately. It omits prompt/completion content while retaining usage, cost, timing, model information, and custom metadata.
6. Run **Test Connection**, save, send a request using an allowed key, and confirm a trace/generation appears in the intended Langfuse project.

The relay allows `GET /api/public/projects` for credential checks, but OpenRouter's current documentation does not specify the exact requests used by **Test Connection**. If the test gets a 404, inspect its method/path in ingress logs before adding any narrow exception. Do not expose the whole Langfuse API to bypass a failed test.

No application changes are needed for basic Broadcast tracing. Optional OpenRouter trace metadata can group multi-step requests into traces/sessions. See the [official Langfuse destination guide](https://openrouter.ai/docs/guides/features/broadcast/langfuse).

## 5. Configure evaluations in Langfuse

Broadcast delivers observations and request metadata; it does not configure Langfuse evaluators or generate evaluation scores automatically.

In Langfuse, configure an LLM connection for a judge model, create an evaluator, and attach an evaluation rule to the incoming observations. Begin with representative examples and conservative sampling, because judge-model calls may incur costs. Human feedback and scores from your own pipelines use Langfuse's private UI or authenticated API separately. See [online evaluation setup](https://langfuse.com/docs/evaluation/get-started/online).

The restored stack does not configure a code-evaluator dispatcher. Configure a suitably isolated dispatcher before enabling code evaluations; do not run untrusted evaluation code inside the Langfuse worker.

## Compatibility and delivery limits

- OpenRouter forwarding waits for Langfuse and returns its status/body, including OTLP partial-success responses and legacy 207 errors. The relay does not acknowledge early, queue these requests, or retry them; sender retry behavior applies.
- Aperture forwarding still uses a bounded in-memory queue. A 202 is not a durable-storage acknowledgement, and queued events can be lost on restart.
- Aperture's legacy `trace-create` / `generation-create` adapter targets Langfuse v3. Check the [Langfuse API migration notes](https://langfuse.com/docs/api-and-data-platform/features/public-api) before a major-version upgrade.
- Both modes in one instance share an upstream project. Use separate instances for separate projects or when only the OpenRouter listener should be public. If Aperture routes through OpenRouter, choose one trace emitter for those requests to avoid duplicates.
- Local tests cover payload preservation, authentication, blocked routes, limits, redirects, upstream errors, and cancellation. Public ingress and the live OpenRouter destination still require end-to-end validation.
