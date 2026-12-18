# Sockudo service for Kubernetes on Wodby

Run [Sockudo](https://sockudo.io/), the open-source, Rust-based Pusher-compatible WebSocket server, as a service for
Kubernetes applications managed by Wodby.

This repository defines the Wodby service manifests and operational configuration for Sockudo.

- [Browse Wodby services](https://wodby.com/services)
- [Wodby service documentation](https://wodby.com/docs/2.0/services/)
- [Service manifest reference](https://wodby.com/docs/2.0/services/template/)

## Wodby stacks using this service

- [Sockudo application stack](https://github.com/wodby/stack-sockudo)

## Service overview

| Property | Manifest configuration |
| --- | --- |
| Service name | `sockudo` |
| Type | Service |
| Versions | `5.3` by default |
| Workloads | `main` (Deployment, primary, scalable) |
| Containers | `sockudo` using `ghcr.io/sockudo/sockudo` |
| Endpoints | `sockudo`: HTTP 6001 (main, public), HTTP 9601 (metrics, private) |
| Service links | `redis` (required, Redis or Valkey) |
| Application build | Not buildable from application source |
| Helm | chart `oci://registry-1.docker.io/wodby/stateless`; version `0.4.0` |
| Configuration and operations | 3 generated tokens (`app_id`, `app_key`, `app_secret`) |

## Connect clients and backends

Wodby generates default Pusher-compatible credentials (`app_id`, `app_key`, `app_secret`) on first deployment. Point
server-side Pusher SDKs at the internal cluster address `http://<app service name>:6001` (or the service's HTTPS
domain) and point browser clients such as `pusher-js` or Laravel Echo at the HTTPS domain over port `443`.

## Use this service

Use this service through [Sockudo application stack](https://github.com/wodby/stack-sockudo), or reference `sockudo`
from a custom Wodby stack.

## Validate the service manifest

```bash
wodby service validate-manifest service.yml --org <org-id> --include GUIDANCE.md
```

See the [service manifest reference](https://wodby.com/docs/2.0/services/template/) and the
[managed services index](https://github.com/wodby/services).
