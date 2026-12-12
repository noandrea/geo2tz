# Geo2Tz

[![QA](https://github.com/noandrea/geo2tz/actions/workflows/quality.yml/badge.svg)](https://github.com/noandrea/geo2tz/actions/workflows/quality.yml) [![Release](https://img.shields.io/github/v/release/noandrea/geo2tz)](https://github.com/noandrea/geo2tz/releases) [![Go Reference](https://pkg.go.dev/badge/github.com/noandrea/geo2tz/v2.svg)](https://pkg.go.dev/github.com/noandrea/geo2tz/v2) [![Go Report Card](https://goreportcard.com/badge/github.com/noandrea/geo2tz)](https://goreportcard.com/report/github.com/noandrea/geo2tz) ![GHCR Pulls](https://ghcr-badge.elias.eu.org/shield/noandrea/geo2tz/geo2tz) [![License: MIT](https://img.shields.io/github/license/noandrea/geo2tz)](LICENSE)

**Fast, offline, self-hostable `lat/lon → IANA timezone` service — available as an HTTP API and an MCP server.**

Geo-coordinates are sensitive data. Geo2Tz resolves coordinates locally using an in-memory R-tree index built from [timezone-boundary-builder](https://github.com/evansiroky/timezone-boundary-builder) (land + oceans) — no external APIs, no API keys, no rate limits, and zero coordinates leaving your infrastructure.

[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://stand-with-ukraine.pp.ua/)

- **Private & 100% offline** — self-hosted alternative to Google Time Zone API and third-party geolocation services.
- **HTTP API + MCP server** — query over REST (`GET /tz/:lat/:lon`) or connect directly to AI assistants and agents over stdio (`geo2tz mcp`).
- **Minimal `FROM scratch` image** — static Go binary + bundled timezone boundaries; no OS layer, shell, or package manager.
- **Sub-millisecond, zero-alloc lookups** — ~137 µs index lookup (`0 allocs/op`), < 0.25 ms HTTP p95.

---

## Quickstart

### HTTP API (Docker)

```sh
docker run -d --name geo2tz --pull=always -p 2004:2004 ghcr.io/noandrea/geo2tz:latest
```

```sh
curl -s http://localhost:2004/tz/51.477811/0 | jq
```

```json
{
  "coords": {
    "lat": 51.477811,
    "lon": 0
  },
  "tz": "Europe/London"
}
```

### MCP Server (Claude Desktop, VS Code, Cursor, Claude Code)

The Docker image bundles the timezone database, so no extra setup is required:

```json
{
  "mcpServers": {
    "geo2tz": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "ghcr.io/noandrea/geo2tz:latest", "mcp"]
    }
  }
}
```

See the [MCP server](#mcp-server) section for available tools and local binary setup.

---

## Performance & Footprint

Measured on the full global dataset (`timezones-with-oceans`, `v2026e`, `linux/amd64`):

| Metric | Value | Notes |
| --- | --- | --- |
| Index lookup latency | **~137 µs / lookup** | `0 B/op`, `0 allocs/op` (`BenchmarkGeo2TzTreeIndex_LookupZone`, 114 global coordinates) |
| HTTP end-to-end latency | **~0.17 ms p50** (< 0.25 ms p95) | Localhost `GET /tz/:lat/:lon` |
| Static binary size | **~11 MB** | `CGO_ENABLED=0` Go binary |
| Container image | **`FROM scratch` (~65 MB)** | Binary + ~54 MB bundled `timezones.zip`, zero OS layers |
| Memory (RSS) | **~365 MB** | Full land + oceans R-tree polygon index held in RAM (~4 s startup) |

Reproduce the index benchmark locally with:

```sh
go test -bench=BenchmarkGeo2TzTreeIndex_LookupZone -benchmem ./db
```

---

## HTTP API

Coordinates are decimal degrees in the ranges `[-90, 90]` for latitude and `[-180, 180]` for longitude. CORS is enabled (`*`).

### `GET /tz/:lat/:lon`

Returns the IANA timezone identifier for the given coordinates (`200 OK`):

```sh
curl -s http://localhost:2004/tz/51.477811/0 | jq
```

```json
{
  "coords": {
    "lat": 51.477811,
    "lon": 0
  },
  "tz": "Europe/London"
}
```

Invalid coordinates return `400 Bad Request`:

```sh
curl -s -w "\nHTTP %{http_code}\n" http://localhost:2004/tz/51.477811/1000
```

```json
{"message":"lon value 1000 out of range (-180/+180)"}
HTTP 400
```

### `GET /tz/version`

Returns the version metadata of the bundled timezone database (also suitable for readiness/liveness probes):

```sh
curl -s http://localhost:2004/tz/version | jq
```

```json
{
  "version": "2026e",
  "url": "https://github.com/evansiroky/timezone-boundary-builder/releases/tag/2026e",
  "geo_data_url": "https://github.com/evansiroky/timezone-boundary-builder/releases/download/2026e/timezones-with-oceans.geojson.zip"
}
```

### Optional Token Authorization

Set `GEO2TZ_WEB_AUTH_TOKEN_VALUE` (or `web.auth_token_value` in config) to require a query-parameter token on `/tz/:lat/:lon` requests (verified with constant-time BLAKE2b comparison):

```sh
docker run --pull=always -p 2004:2004 \
  -e GEO2TZ_WEB_AUTH_TOKEN_VALUE=secret \
  ghcr.io/noandrea/geo2tz:latest
```

Requests without a valid token fail with `401 Unauthorized` (`{"message":"unauthorized"}`). Passing the configured parameter (default `t`) succeeds:

```sh
curl -s "http://localhost:2004/tz/41.902782/12.496365?t=secret" | jq
```

```json
{
  "coords": {
    "lat": 41.902782,
    "lon": 12.496365
  },
  "tz": "Europe/Rome"
}
```

---

## MCP Server

Geo2Tz ships with a built-in [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server (`geo2tz mcp`) running over stdio. Lookups execute completely offline against the local timezone database, and logs are written to `stderr` so the protocol stream stays clean.

### Available Tools

| Tool | Inputs | Description |
| --- | --- | --- |
| `get_timezone` | `lat` (`-90..90`), `lon` (`-180..180`) | Returns the IANA timezone identifier (e.g. `Europe/Rome`) for the coordinates. |
| `get_tz_version` | *(none)* | Returns the version and source URLs of the timezone boundaries database in use. |

### Docker Setup (Recommended)

Add to your MCP client configuration (e.g. Claude Desktop `claude_desktop_config.json`, VS Code `mcp.json`, or Cursor):

```json
{
  "mcpServers": {
    "geo2tz": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "ghcr.io/noandrea/geo2tz:latest", "mcp"]
    }
  }
}
```

### Local Binary Setup

Prebuilt binaries are available on the [Releases](https://github.com/noandrea/geo2tz/releases) page. The standalone binary does not embed the GeoJSON archive, so fetch it once into a local directory:

```sh
mkdir -p ~/.local/share/geo2tz
geo2tz update latest \
  --db ~/.local/share/geo2tz/timezones.zip \
  --version-file ~/.local/share/geo2tz/version.json
```

Then configure your MCP client using absolute paths (no `~` expansion):

```json
{
  "mcpServers": {
    "geo2tz": {
      "command": "/usr/local/bin/geo2tz",
      "args": ["mcp"],
      "env": {
        "GEO2TZ_TZ_DATABASE_NAME": "/home/you/.local/share/geo2tz/timezones.zip",
        "GEO2TZ_TZ_VERSION_FILE": "/home/you/.local/share/geo2tz/version.json"
      }
    }
  }
}
```

---

## Configuration

Geo2Tz is configured via environment variables (prefixed with `GEO2TZ_`) or an optional config file.

| Environment variable | Default | Description |
| --- | --- | --- |
| `GEO2TZ_WEB_LISTEN_ADDRESS` | `:2004` | Address and port the HTTP server binds to. |
| `GEO2TZ_WEB_AUTH_TOKEN_VALUE` | *(empty)* | When non-empty, enables query-token authorization. |
| `GEO2TZ_WEB_AUTH_TOKEN_PARAM_NAME` | `t` | Query-parameter name carrying the auth token. |
| `GEO2TZ_TZ_DATABASE_NAME` | `tzdata/timezones.zip` | Path to the timezone GeoJSON zip archive. |
| `GEO2TZ_TZ_VERSION_FILE` | `tzdata/version.json` | Path to the timezone version metadata file. |

A config file is loaded automatically when present at `/etc/geo2tz/config.{yaml,toml,json}`, or via `--config <path>`. Keys mirror the environment variables under `web.*` and `tz.*` (e.g. `web.auth_token_value`).

---

## Deployment

Container images are published to GitHub Container Registry at [ghcr.io/noandrea/geo2tz](https://github.com/noandrea/geo2tz/pkgs/container/geo2tz).

### Docker

```sh
docker run --pull=always -p 2004:2004 ghcr.io/noandrea/geo2tz:latest
```

The image is built `FROM scratch`, containing only the `geo2tz` binary and bundled `tzdata/` directory — no shell, `curl`, or `wget`.

### Docker Compose

```yaml
services:
  geo2tz:
    container_name: geo2tz
    image: ghcr.io/noandrea/geo2tz:latest # pin to a release tag in production
    ports:
      - "2004:2004"
    restart: unless-stopped
    # uncomment to enable authorization via request token
    # environment:
    #   GEO2TZ_WEB_AUTH_TOKEN_VALUE: ${GEO2TZ_TOKEN}
    #   GEO2TZ_WEB_AUTH_TOKEN_PARAM_NAME: t
    #   GEO2TZ_WEB_LISTEN_ADDRESS: ":2004"
```

Because the image is `FROM scratch`, shell-based Compose healthchecks won't work; use an external HTTP probe against `/tz/version`.

### Kubernetes

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: geo2tz
  name: geo2tz
spec:
  replicas: 1
  revisionHistoryLimit: 3
  selector:
    matchLabels:
      app: geo2tz
  template:
    metadata:
      labels:
        app: geo2tz
    spec:
      containers:
        - name: geo2tz
          image: ghcr.io/noandrea/geo2tz:latest # pin to a release tag in production
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 2004
          # if GEO2TZ_WEB_AUTH_TOKEN_VALUE is non-empty, token authorization is enabled
          # env:
          #   - name: GEO2TZ_WEB_AUTH_TOKEN_VALUE
          #     value: "secretsmaybebetter" # default is empty
          #   - name: GEO2TZ_WEB_AUTH_TOKEN_PARAM_NAME
          #     value: "t"                  # default value
          #   - name: GEO2TZ_WEB_LISTEN_ADDRESS
          #     value: ":2004"              # default value
          readinessProbe:
            httpGet:
              path: /tz/version
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /tz/version
              port: http
            initialDelaySeconds: 10
            periodSeconds: 30
          resources:
            requests:
              cpu: 50m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
---
apiVersion: v1
kind: Service
metadata:
  name: geo2tz-service
spec:
  type: ClusterIP
  ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: http
  selector:
    app: geo2tz
```

---

## Development

### Updating the Timezone Database

Download or update the local `tzdata/` archive from [timezone-boundary-builder](https://github.com/evansiroky/timezone-boundary-builder):

```sh
geo2tz update current  # download the version specified in tzdata/version.json
geo2tz update latest   # update to the latest upstream release
geo2tz update 2026e    # download a specific release tag
```

### Testing & Benchmarking

```sh
make test-ci
go test -bench=. -benchmem ./db
```

---

## Maturity & Contributing

Geo2Tz is mature, stable, and actively maintained for production workloads, with regular timezone database updates and security releases.

Feedback, bug reports, and feature ideas are always welcome — feel free to [open an issue](https://github.com/noandrea/geo2tz/issues/new) or submit a pull request.
