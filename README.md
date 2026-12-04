# fleet-tracker-api-spec

Canonical OpenAPI and example payloads for Fleet Tracker staff APIs (FL-1…).

| File | Purpose |
| --- | --- |
| [`openapi.yaml`](openapi.yaml) | OpenAPI 3 — source of truth for Spring codegen in `fleet-tracker-backend` |
| [`endpoints.md`](endpoints.md) | Human index of paths + example links |
| [`examples/`](examples/) | Frozen JSON / SSE fixtures |

## Consumers

- **Backend:** `fleet-tracker-backend` generates Spring interfaces from `openapi.yaml`
- **Platform:** clone via `./bin/update-source.sh api-spec` → `source/api-spec`
- **Web:** treat examples + OpenAPI as the staff contract until clients generate types

## Local with platform

```bash
./bin/update-source.sh api-spec
# → source/api-spec
```
