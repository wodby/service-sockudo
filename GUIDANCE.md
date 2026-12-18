# Sockudo on Wodby

What Wodby sets up for this Sockudo service. It runs the official Sockudo image (`ghcr.io/sockudo/sockudo`), a Rust
Pusher-protocol WebSocket server, backed by the linked Redis or Valkey service for cross-replica fanout, caching, and
rate limiting.

## How applications reach it

- Inside the cluster: `http://<app service name>:6001` for server-side Pusher HTTP API calls (`/apps/<app_id>/events`,
  `/apps/<app_id>/batch_events`, `/apps/<app_id>/channels`).
- From browsers and external clients: `wss://<primary domain>:443` (port `6001` is exposed as the main HTTP/HTTPS
  endpoint with HTTPS redirect enabled).
- Prometheus metrics are served inside the cluster on port `9601` at `/metrics`.

## Application credentials

Wodby generates one default Pusher-compatible application using service tokens:

- `app_id` -> `SOCKUDO_DEFAULT_APP_ID`
- `app_key` -> `SOCKUDO_DEFAULT_APP_KEY`
- `app_secret` -> `SOCKUDO_DEFAULT_APP_SECRET` (secret)

Standard Pusher server SDKs and browser clients (`pusher-js`, Laravel Echo) work by pointing their host/wsHost at
Sockudo with these credentials.

## Scaling and defaults

- The required `redis` link wires `DATABASE_REDIS_HOST`, `DATABASE_REDIS_PORT`, and `DATABASE_REDIS_PASSWORD`, with
  `ADAPTER_DRIVER=redis`, `CACHE_DRIVER=redis`, `RATE_LIMITER_DRIVER=redis`, and `DATABASE_REDIS_KEY_PREFIX=sockudo:`.
  Scaling replicas works out of the box.
- Client-to-client whisper events are disabled by default (`SOCKUDO_DEFAULT_APP_ENABLE_CLIENT_MESSAGES=false`). Override
  that variable if your application relies on client events.
- Health endpoints on port `6001`: `/up` (startup), `/ready` (readiness with connection capacity watermarks), and
  `/live` (liveness).
- The container runs as the non-root `sockudo` user (uid `999`, gid `999`) with `SHUTDOWN_GRACE_PERIOD=30` seconds.
