# Security policy

## Reporting a vulnerability

Do not open a public issue for a security problem.

Write to hello@faxforagents.com with what you found, how to reproduce it and what an attacker could
do with it. We answer within 72 hours and keep you informed until it is fixed.

## Scope

In scope: this repository, the client libraries and tools published by the `faxforagents`
organization, and the `api.faxforagents.com` and `mcp.faxforagents.com` services.

Out of scope: findings that need a compromised machine or a leaked API key you already hold. Also out
of scope: rate limit exhaustion of your own key, and scanner output without a demonstrated impact.

## Handling your API key

Keys look like `ffa_live_...` and `ffa_test_...`. A live API key spends your prepaid wallet.

- Keep keys in environment variables, never in source control.
- The official clients read `FAXFORAGENTS_API_KEY` and send it to `api.faxforagents.com` only.
- Rotate an exposed key at once with `POST /v1/api-keys/{key_id}/rotate`. The old API key keeps working
  for 24 hours so a deploy can catch up, then stops.
- Give an agent a key of its own with the scopes it needs and nothing more. An agent's API key can never
  carry `approval:decide`, `key:admin`, `policy:admin`, `agent:admin`, `billing:write` or
  `webhook:admin`.

## Known advisories without a fix (checked 23 Dec 2026)

- orjson up to 3.13.0, the latest release: GHSA-x24x-6cph-g679 (critical), GHSA-8w9h-qcf8-jg86,
  GHSA-gxwc-9pfr-x84p and GHSA-xx49-6mph-j9xm. They are memory errors in `orjson.dumps` and `orjson.loads`
  with certain input shapes. No fixed release exists yet. This package does not import or pin orjson. It
  comes in through `langchain-core`, whose LangSmith client serializes runs with it only when LangSmith
  tracing is turned on. `langgraph-sdk` brings it too, through the `examples` extra. With tracing on, the
  inputs and outputs of the fax tools pass through `orjson.dumps`. The lockfile picks up the fix through the
  weekly Dependabot update once it is released.
