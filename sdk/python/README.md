# ornn-sdk (Python)

Python client for [Ornn](https://github.com/ChronoAIProject/Ornn) — the end-to-end skill life-cycle manager for AI agents.

Wraps the `/api/v1/*` HTTP surface with auth injection, response-envelope unwrapping, and typed errors (`OrnnError`). Mirrors the [TypeScript SDK](../typescript/README.md) so agents written in either language have the same programmatic entry point.

> Authentication uses NyxID access tokens. Pair this SDK with your existing NyxID auth flow — this package does not handle OAuth.

## Install

Use Python 3.10+ in a virtual environment. Install the alpha SDK from
a fresh checkout of the checked revision.

```sh
git clone https://github.com/ChronoAIProject/Ornn.git
cd Ornn
git switch --detach 88f2d786cc4d6f15b2077d39633eaa9261783b0f
python -m pip install -e ./sdk/python
```

Use the [source instructions](../../docs/SDK_PUBLISHING.md#pre-publish-install)
until the planned v1 registry release. [#1017](https://github.com/ChronoAIProject/Ornn/issues/1017)
tracks packaging for the [TypeScript SDK](../typescript/README.md#quickstart).

## Quickstart

Read a skill you can access by its GUID. Set `ORNN_BASE_URL` to your trusted
Ornn HTTPS origin without `/api/v1` and `SKILL_GUID` to the GUID. Supply
`NYXID_ACCESS_TOKEN` through your local secret manager. Keep it out of
source and logs. Save this as `read.py` and run `python read.py`.

```python
import os
from urllib.parse import quote
from ornn_sdk import OrnnClient

origin = os.environ["ORNN_BASE_URL"]
guid = os.environ["SKILL_GUID"]
token = os.environ["NYXID_ACCESS_TOKEN"]
if not origin or not guid or not token:
    raise ValueError("Set the origin, GUID and access token")

with OrnnClient(base_url=origin, token=token) as ornn:
    skill = ornn.request("GET", f"/skills/{quote(guid, safe='')}")
if not isinstance(skill, dict) or skill.get("guid") != guid:
    raise ValueError("Check the skill GUID in the API response")
version = skill.get("version")
if not isinstance(version, str) or not version.strip():
    raise ValueError("Check the skill version in the API response")
print(skill["guid"], version)
```

The client unwraps `data`. For the [OpenAPI example fields](../../ornn-api/src/openapi/paths/skillsCrud.ts),
expect `550e8400-e29b-41d4-a716-446655440000 1.2`. Your version may differ.
This single GET downloads no package and publishes nothing.

A private skill outside your access can return the same `404 skill_not_found`
as a missing skill. Check the GUID and ask the owner to confirm read access.
For a 401, renew your NyxID session. If the GUID is missing, renamed or
different, stop before making another call.

Use `request` for this read. At the pinned revision, `get()` expects `id`
and raises `KeyError` on the documented `guid` response
([#1013](https://github.com/ChronoAIProject/Ornn/issues/1013),
[TypeScript counterpart #1114](https://github.com/ChronoAIProject/Ornn/issues/1114)).
Older [test fixtures](https://github.com/ChronoAIProject/Ornn/issues/1014)
use different fields. The example was checked with mocked responses only.

## Token refresh

For long-running processes, pass a `token_resolver` callable instead of a static token:

```python
ornn = OrnnClient(
    base_url="https://ornn.chrono-ai.fun",
    token_resolver=lambda: nyxid_session.access_token(),
)
```

The resolver is invoked on every request, so your existing caching / refresh logic is reused.

## Errors

Any non-2xx response (or a 2xx with a failure envelope) raises `OrnnError`:

```python
from ornn_sdk import OrnnClient, OrnnError

try:
    with OrnnClient(base_url=origin, token=token) as ornn:
        ornn.request("GET", "/skills/unknown")
except OrnnError as err:
    print(err.status, err.code, err.request_id)
    # 404 skill_not_found req_01HXYZ...
    raise
```

Error codes follow [`docs/CONVENTIONS.md` §1.4](../../docs/CONVENTIONS.md) (lowercase snake_case).

## API

| Method | What |
|---|---|
| `search(...)` | `GET /skill-search` — returns `SkillSearchResult` |
| `get(guid_or_name, version=None)` | `GET /skills/:id` — use [the checked request](#quickstart) for `guid` and `version` |
| `list_versions(guid_or_name)` | `GET /skills/:id/versions` — returns `list[SkillVersionEntry]` |
| `download_package(guid, version)` | `GET /skills/:id/versions/:v/download` — returns `bytes` |
| `publish(zip_bytes, skip_validation=False)` | `POST /skills` — returns `SkillDetail` |
| `update(id, metadata=..., zip_bytes=..., skip_validation=False)` | `PUT /skills/:id` — returns `SkillDetail` |
| `delete(id)` | `DELETE /skills/:id` |
| `request(method, path, **kwargs)` | escape hatch for any other `/api/v1/...` call |

For the complete contract see [`docs/CONVENTIONS.md`](../../docs/CONVENTIONS.md) and `/api/v1/openapi.json`.

## Status

First-cut Python SDK, covers read + write + download paths. Streaming endpoints (skill generation, playground chat) are not yet wrapped — callers can use `client.request()` as an escape hatch, or wait for a dedicated streaming API.

Async flavor (`AsyncOrnnClient` backed by `httpx.AsyncClient`) is a small follow-up; the sync client is intentionally the default for notebook / script use.

## Development

```bash
# From sdk/python/
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest
```
