# @chronoai/ornn-sdk

TypeScript client for [Ornn](https://github.com/ChronoAIProject/Ornn) — the end-to-end skill life-cycle manager for AI agents.

Wraps the `/api/v1/*` HTTP surface with auth injection, response-envelope unwrapping, and typed errors (`OrnnError`).

> Authentication uses NyxID access tokens. Pair this SDK with your existing NyxID auth flow — this package does not handle OAuth.

## Install

Use **Bun** (checked with 1.3.14). The alpha SDK exposes TypeScript source.
To try the checked revision without installing a registry package, use a fresh
checkout and save the example below as `read.ts` in its root.

```sh
git clone https://github.com/ChronoAIProject/Ornn.git
cd Ornn
git switch --detach 88f2d786cc4d6f15b2077d39633eaa9261783b0f
```

For another Bun project, follow the [source linking instructions](../../docs/SDK_PUBLISHING.md#pre-publish-install)
at that revision and import from `@chronoai/ornn-sdk`. The [npm packaging work](https://github.com/ChronoAIProject/Ornn/issues/1017)
is planned for v1. See also the [Python example](../python/README.md#quickstart).

## Quickstart

Read a skill you can access by its GUID. Set `ORNN_BASE_URL` to your trusted
Ornn HTTPS origin without `/api/v1` and `SKILL_GUID` to the GUID. Supply
`NYXID_ACCESS_TOKEN` through your local secret manager. Keep it out of
source, browser bundles and logs. Run `bun read.ts` from the checkout root.

```ts
import { OrnnClient } from "./sdk/typescript/src/index";

const { ORNN_BASE_URL: baseUrl, SKILL_GUID: guid, NYXID_ACCESS_TOKEN: token } = Bun.env;
if (!baseUrl || !guid || !token) throw new Error("Set the origin, GUID and access token");

const ornn = new OrnnClient({ baseUrl, token });
const skill = await ornn.request<{ guid?: string; version?: string }>(
  "GET", `/skills/${encodeURIComponent(guid)}`
);
if (skill?.guid !== guid || typeof skill.version !== "string" || !skill.version.trim()) {
  throw new Error("Check the skill GUID and version in the API response");
}
console.log(skill.guid, skill.version);
```

The client unwraps `data`. For the [OpenAPI example fields](../../ornn-api/src/openapi/paths/skillsCrud.ts),
expect `550e8400-e29b-41d4-a716-446655440000 1.2`. Your version may differ.
This single GET downloads no package and publishes nothing.

A private skill outside your access can return the same `404 skill_not_found`
as a missing skill. Check the GUID and ask the owner to confirm read access.
For a 401, renew your NyxID session. If the GUID is missing, renamed or
different, stop before making another call.

Use `request` for this read. At the pinned revision, `get()` types expose
`id` and `latestVersion` but both can be `undefined` on the documented
response ([#1114](https://github.com/ChronoAIProject/Ornn/issues/1114),
[#1013](https://github.com/ChronoAIProject/Ornn/issues/1013)). Older
[test fixtures](https://github.com/ChronoAIProject/Ornn/issues/1014) use
different fields. The example was checked with mocked responses only.

## Token refresh

For long-running processes, pass an async resolver instead of a static token:

```ts
const ornn = new OrnnClient({
  baseUrl: "https://ornn.chrono-ai.fun",
  getToken: async () => nyxidSession.getAccessToken(), // refreshes if needed
});
```

`getToken` is invoked on every request, so whatever caching / refresh logic your auth layer implements is reused.

## Errors

Any non-2xx response (or a 2xx with a failure envelope) throws `OrnnError`:

```ts
import { OrnnError } from "@chronoai/ornn-sdk";

try {
  await ornn.request("GET", "/skills/unknown");
} catch (err) {
  if (err instanceof OrnnError) {
    console.error(err.status, err.code, err.requestId);
    // e.g. 404 skill_not_found req_01HXYZ...
  }
  throw err;
}
```

Error codes follow [`docs/CONVENTIONS.md` §1.4](../../docs/CONVENTIONS.md) (lowercase snake_case).

## API

| Method | What |
|---|---|
| `search(params)` | `GET /skill-search` |
| `get(guidOrName, version?)` | `GET /skills/:id` — use [the checked request](#quickstart) for `guid` and `version` |
| `listVersions(guidOrName)` | `GET /skills/:id/versions` |
| `downloadPackage(guid, version)` | `GET /skills/:id/versions/:version/download` (returns `ArrayBuffer`) |
| `publish(zip, options?)` | `POST /skills` (`application/zip` body) |
| `update(id, { metadata? | zip? }, options?)` | `PUT /skills/:id` |
| `delete(id)` | `DELETE /skills/:id` |
| `request(method, path, init)` | escape hatch for any other `/api/v1/...` call |

For the complete contract see `docs/CONVENTIONS.md` and `/api/v1/openapi.json`.

## Status

First-cut TS SDK, read + write + download paths covered. Streaming endpoints (skill generation, playground chat) are not yet wrapped — callers can use `client.request` as an escape hatch, or wait for a dedicated streaming API on this client.

See the [Python SDK](../python/README.md) for the equivalent read.
