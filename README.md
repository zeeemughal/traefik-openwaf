# OpenWAF – Traefik plugin

Traefik middleware that sends every request to an **OWASP ModSecurity Core Rule Set** engine and passes it on only if
the engine allows it. Part of **[OpenWAF for Traefik](https://github.com/zeeemughal/openwaf-traefik)** – the engine
setup (official `owasp/modsecurity-crs` image), rule management (CLI, MCP server, REST API) and docs live there.

**Status: early development.**

## Why another ModSecurity plugin
- **Every request is inspected.** WebSocket handshakes go to the engine too – no request header can skip inspection
  (the older forwarder plugins skip any request with an `Upgrade: websocket` header).
- Hop-by-hop headers (`Expect`, `Connection`, `Upgrade`, …) are not forwarded, so large uploads don't trigger false
  positives.
- Own request-body limit (413 without asking the engine), a timeout, and your choice of what happens when the engine is
  unreachable (`failOpen`).
- Optional, **off by default**: skip plain static files (`GET`/`HEAD` with a static extension and no query string).
- Standard library only; tested with `go test -race` and in a full Traefik + engine end-to-end suite.

## Use
Static configuration (`traefik.yml`):
```yaml
experimental:
  plugins:
    openwaf:
      moduleName: github.com/zeeemughal/traefik-openwaf
      version: v0.3.0
entryPoints:
  websecure:
    http:
      middlewares:
        - openwaf@file      # protect every router on this entrypoint
```
Dynamic configuration (file provider):
```yaml
http:
  middlewares:
    openwaf:
      plugin:
        openwaf:
          wafUrl: http://openwaf-engine:8080
          engineKeyFile: /etc/traefik/dynamic/openwaf/engine-key   # written by the backend (`openwaf key`)
```
The middleware must be defined in the **file provider** (`@file`): `engineKeyFile` and `trustedProxies` are refused on
middlewares from Docker labels. Without a valid key the engine refuses every request (`errorStatus` / `failOpen` apply).
v0.2.0 or later is required for OpenWAF 0.1.0 and later; v0.1.0 of this plugin sends no key and does not work with it.
v0.3.0 adds `trustedProxies` (OpenWAF 0.1.8).
Run the engine as described in the [main project](https://github.com/zeeemughal/openwaf-traefik#readme).

## Options
| Option | Default | Meaning |
|---|---|---|
| `wafUrl` | – (required) | Base URL of the engine container |
| `timeoutMillis` | `2000` | How long to wait for the engine |
| `maxBodyBytes` | `10485760` | Larger request bodies get 413 without asking the engine |
| `failOpen` | `false` | Engine unreachable: `true` = pass the request on (unprotected), `false` = answer `errorStatus` |
| `errorStatus` | `502` | Status when the engine is unreachable and `failOpen` is false |
| `skipStaticFiles` | `false` | `true` = plain GET/HEAD for files with a static extension skip the engine |
| `staticExtensions` | css, js, images, fonts, media | Extensions used by `skipStaticFiles` |
| `engineKeyFile` | – | Path (inside the Traefik container) of the engine key file; file-provider middlewares only |
| `trustedProxies` | – | Behind a CDN or another proxy: addresses/ranges (at most /8 IPv4, /16 IPv6) whose `X-Forwarded-For` entries are skipped to find the visitor, who is then sent to the engine and the app as `X-Real-Ip`; file-provider middlewares only. Set it together with the entrypoint's `forwardedHeaders.trustedIPs` - see [Behind a CDN or proxy](https://github.com/zeeemughal/openwaf-traefik/blob/main/docs/guides/behind-a-proxy.md) (trusting a CDN's ranges trusts all its customers) |
| `mode` | engine setting | Per-app: `block`, `monitor` or `off`, within the admin's limits |
| `paranoia` | engine setting | Per-app paranoia level 1-4, within the admin's limits |
| `excludeRules` | – | Per-app rule ids, ranges or `tag:...` to exclude, within the admin's limits |
| `settingsOnly` | `false` | Only pass per-app settings to the next inspecting instance; never ask the engine |

The removed `engineKey` (inline key) option is refused with an error: an inline key is readable in Traefik's API.

If Traefik cannot load the plugin (e.g. no internet at start for a catalog plugin), routers that use it fail –
keep an eye on the [canary check](https://github.com/zeeemughal/openwaf-traefik#readme) (`openwaf test`).

## Development
This repository is published from `plugin/` of
[openwaf-traefik](https://github.com/zeeemughal/openwaf-traefik); please open issues and pull requests there.
`go test -race ./...`

## Security
Report vulnerabilities privately via the main project's
[security policy](https://github.com/zeeemughal/openwaf-traefik/security/policy).

## License
Apache-2.0. Not affiliated with Traefik Labs or OWASP.
