# Typeship: agent guide

Instructions for coding agents that call the Typeship API through this Python SDK (API version 1.0.0, package version 0.30.0).

Resolve an OpenAPI or GraphQL Spec and keep every selected CLI, MCP,
and SDK Target current.

Every operation outside Packages requires a bearer credential: an organization
API key from the console, or an OAuth access token carrying the operation's
read, generate, or write capability and the organization selected during
consent. OAuth grants cannot switch organizations after consent. A browser
session is not a credential for this API. The exceptions are Packages:
createPackage works anonymously with the free plan's limits, and the
token it returns reads that one Package.

Examples use Parcel, a fictional delivery service. Replace its domains,
repository names, and resource identifiers with your own. The hosted
petstore Spec is a runnable sample.

## Before writing code
- `api.md` is the method reference; `api.json` is the machine-readable contract: every operation's inputs, outputs, errors, `safety` (`read`, `write`, or `destructive`), and an example. Look up exact names there instead of guessing.
- `README.md` covers installation and setup.
- Zero runtime dependencies: everything is built on the standard library (`urllib`), so `pip install` pulls in nothing else.

## Authentication
- Bearer token: `TYPESHIP_TOKEN` env var, or the `bearer_token` client argument.

## Using the SDK
```python
from typeship import Typeship

client = Typeship()  # auth options above
```
- Methods raise rather than returning a result object: catch `ApiError` for any documented failure, `ResponseParseError` for malformed successful JSON, or `TransportError` when no response arrived.
- Responses are typed models read by attribute: `item.id`, not `item["id"]`. Nested objects are models, `date-time` strings are `datetime`, an absent optional field is `None`, an object of a kind the API added later is an `UnknownVariant` read the same way, and `to_dict()` returns the JSON exactly as received. Inputs are plain dicts (`...Param` TypedDicts). Types live in the `models` module.
- Paginated methods return a `SyncPage`: `for item in client.x.list():` walks every item on every page, fetching each page as needed; `page.items` is one page, and `page.has_next_page()` / `page.get_next_page()` step manually. On the async client, `await client.x.list()` returns the first `AsyncPage` and `async for` walks every item.
- Every method takes `request_options={"timeout": ..., "max_retries": ..., "headers": {...}}` for per-call overrides, plus `extra_query` and `extra_body` for a parameter or field the SDK does not list. `client.request(method, path, query=..., body=...)` calls an endpoint it has no method for, and `with_response(client.x.get, ...)` adds the response's status, headers, and request ID.
- The same surface exists awaitable on the `Async...Client` (`await client.x.get()`, `async for` over pages and streams).
- Uploads take `bytes`, a `pathlib.Path`, an open binary file, or a `(filename, data, content_type)` tuple.

## Safety
- Read credentials from the environment or a secret store. Never hard-code them, print them, or put them in URLs or command arguments.
- Check an operation's `safety` and `confirmation_required` in `api.json` before calling it. Confirm with the user before running a `write` or `destructive` operation they did not ask for.
- The client already retries transient failures, honoring `Retry-After`, and retries a write only when that is safe. Do not wrap calls in another retry loop: a repeated write can apply twice.

## Documentation
- The reference for this exact package: `api.md` (offline, always current with the code).
- Conceptual guides live on the docs site, and `https://typeship.dev/docs/llms.txt` lists its pages. For questions about how the API's concepts fit together (flows, ordering, environments), fetch the index and read only the pages you need. Relative links in the spec resolve against `https://typeship.dev/docs`.
