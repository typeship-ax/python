# typeship

Python SDK for the Typeship API. [API reference](./api.md)

Resolve an OpenAPI or GraphQL Spec and keep every selected CLI, MCP, and SDK Target current.

## Installation

```sh
python -m pip install typeship
```

Requires Python 3.11+. The package has no runtime dependencies.

## Quickstart

```python
import os

from typeship import Typeship

client = Typeship(
    bearer_token=os.environ.get("TYPESHIP_TOKEN"),  # the default; can be omitted
)

result = client.packages.create(type="cli", source={"type": "url", "url": {"href": "https://typeship.dev/examples/petstore/openapi.yaml"}})
print(result)
```

## Authentication

- **Bearer token**: `bearer_token=` (a string, or a callable for tokens that expire; after a 401 a callable with a `rejected` parameter is called once with `rejected=True`), sent as `Authorization: Bearer <token>`.

`client.with_credentials(...)` takes the same credential arguments and returns a client that sends only those: nothing is inherited and no environment variable is read. It shares the original client's connections and other settings.

The async client also accepts `async def` token callbacks. When a request sent with a callback token gets a 401, the client resolves the credential again and resends once; a static credential is never resent.

`default_headers=` adds headers to every request (API version headers, tenant ids).

## Responses

Methods return typed models: read fields as attributes (`result.id`), with nested objects as models, `date-time` strings as `datetime`, and an absent optional field as `None`. A response that adds fields or enum values never breaks a call, and `to_dict()` and `to_json()` give back the JSON exactly as received, undeclared fields included. A union of models resolves to the member whose literal fields (such as `type`) match. Checking that field (`if item.type == "..."`) or `isinstance` narrows the type to that member. An object of a kind the API added after this release is an `UnknownVariant`: its fields still read as attributes, `None` when absent, so end such checks with an `else`. Inputs are plain dicts, typed as `...Param` TypedDicts. Every type lives in `typeship.models`:

```python
from typeship import models
```

## Async

`AsyncTypeship` has the same methods, awaitable; pages and streams are `async for`. Requests run natively on the event loop over the standard library's asyncio streams, with pooled keep-alive connections, so there is still nothing to install:

```python
import asyncio
import os

from typeship import AsyncTypeship


async def main() -> None:
    async with AsyncTypeship(
        bearer_token=os.environ.get("TYPESHIP_TOKEN"),  # the default; can be omitted
    ) as client:
        result = await client.organization.get()
        print(result)


asyncio.run(main())
```

Cancelling a call's task cancels its request. `timeout` bounds each attempt, not one wall-clock deadline across retries. A custom `transport=` is a function from an `HttpRequest` to an `HttpResponse`, for a proxy, tracing, or tests; the async client runs a synchronous one in a worker thread, so pass an `async def` transport to stay on the loop.

## Errors

Every method raises on failure:

```python
from typeship import ApiError, NotFoundError, RateLimitError, ResponseParseError, TransportError

try:
    result = client.organization.get()
except NotFoundError:
    ...             # every 404, documented or not
except RateLimitError as exc:
    exc.rate_limit  # when to retry
except ApiError as exc:
    exc.code        # stable API code, or http_<status> fallback
    exc.status      # the HTTP status
    exc.body        # the parsed error payload
    exc.request_id  # the API's request id, when it sent one
    str(exc)        # API detail and a suggested next step
except ResponseParseError as exc:
    exc.body        # malformed successful JSON, preserved as text
except TransportError:
    ...             # no response at all: network, DNS, timeout
```

Each status family has one class, raised whether or not the operation documents the status: `BadRequestError` (400), `UnauthorizedError` (401), `ForbiddenError` (403), `NotFoundError` (404), `ConflictError` (409), `UnprocessableEntityError` (422), `RateLimitError` (429), and `ServerError` (5xx). All are `ApiError` subclasses.

All SDK exceptions expose `code`, `status`, `request_id`, `body`, and an actionable message. Transport failures have no HTTP status or API body.

## Runtime validation

Types catch mistakes when you compile; they cannot see an API that has drifted from its spec at runtime. `validate=True` checks JSON request and response bodies against the spec's own schemas, with no dependencies, since the schema tables ship as plain data in this package:

```python
client = Typeship(validate=True)      # raises ValidationError on mismatch
client = Typeship(validate="warn")    # logs a warning and proceeds
```

A request body is checked before it reaches the wire, so a call that would have been rejected never leaves the process. `ValidationError.violations` lists each path and what was wrong with it. Off by default: validation costs a walk of every body.

## Configuration

```python
client = Typeship(
    base_url="https://typeship.dev/api/v1",  # default
    timeout=60.0,      # per attempt
    max_retries=2,     # retries after the first attempt
    debug=True,        # one line per attempt on stderr, never headers or bodies
)
```

Configuration also reads from the environment (`TYPESHIP_BASE_URL`, `TYPESHIP_TOKEN`).

For a parameter or field this SDK does not list yet, pass `extra_query` or `extra_body` in `request_options`. `client.with_options(timeout=120)` returns a client with different defaults. `client.request("GET", "/path", query={...})` calls an endpoint the SDK has no method for, with the same credentials, retries, and errors. `with_response(client.x.get, ...)` returns a method's result with the response's status, headers, and request ID.

Timeouts apply to each attempt. By default, the client makes up to two retries for `408`, `429`, `500`, `502`, `503`, and `504`; non-idempotent calls retry only on `429`, when the operation declares an idempotency key, or when explicitly enabled. `Retry-After` takes precedence over exponential backoff.

## Versioning

Releases follow [semantic versioning](https://semver.org/). Until 1.0.0, a minor release can change the public API, so depend on a single minor version.

Generated from the OpenAPI spec by [Typeship](https://typeship.dev).
