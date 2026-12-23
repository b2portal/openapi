# B2 Portal's OpenAPI Specification

This repository contains OpenAPI specifications for the B2 Portal Developer API.

[Changelog](https://github.com/b2portal/openapi/releases)

## Directory structure

| Directory | Description |
| --- | --- |
| [`/latest/`](./latest/) | **Recommended.** Latest generally available Developer API V1 specification. |

### `/latest/` — Generally available specification

The `latest` directory contains the current generally available contract for B2 Portal Developer API V1. Use these files to inspect the API, validate an integration, or generate client code.

The Developer API covers RFQ intake, file upload and download, review, draft changes, lifecycle webhooks and authorized pushes to CoreBridge.

Use `GET /reviews` to list open reviews, including missing-customer reviews that have no RFQ yet. Match `rfq.review.required` deliveries to the list by `reviewId`. Use `GET /rfqs` to filter by state, status and creation date. `state` shows where an RFQ stands on its way into CoreBridge. Both lists require `rfqs:read` and one authorized B2 Portal location.

Call `GET /rfqs/{rfqId}/platform` for each RFQ. A shop that moved to EVO can still have Classic estimates.

- **Classic** supports account and contact lookup, new contact details at intake, QuickProducts, draft actions and a CoreBridge user directory for push attribution.
- **EVO** supports company and contact search, customer review, catalog search, line previews and revisions, file attachments and estimate push. Read `GET /rfqs/{rfqId}/evo` for blockers and the current push target.

A push requires the separately granted `corebridge:push` permission and a current target. An operator can also push from B2 Portal.

For an EVO push, only `PUSHED` confirms delivery of the estimate, lines, required fields and files. If you receive `202 Accepted`, wait at least `Retry-After` seconds and read `Location` with `rfqs:read`. Do not resubmit the push. The [EVO push guide](https://b2portal.com/docs/api/reference/rfqs#evo-push) explains how to finish an incomplete estimate or get help with a pending delivery.

## File formats

The specification is available in JSON and YAML:

- `latest/openapi.spec3.json`
- `latest/openapi.spec3.yaml`

Both files describe the same contract and carry the same `info.version`.
Tagged releases attach both formats and a `SHA256SUMS` file for integrity verification.

## OpenAPI version

B2 Portal uses OpenAPI 3.1. The specification is generated automatically through B2 Portal's private release process and is not intended to be edited directly.

## Authentication

Developer API keys are created in B2 Portal under **Settings → Developers**. Keys are scoped to one organization, explicit permissions, and selected CoreBridge locations. MCP OAuth tokens are not accepted by the Developer API.

## Documentation

- [Developer API guide](https://b2portal.com/docs/api)
- [API guides](https://b2portal.com/docs/api/reference)
- [Endpoint reference](https://b2portal.com/docs/api/endpoints)
- [Lifecycle webhooks](https://b2portal.com/docs/api/webhooks/lifecycle#events)

## License

The B2 Portal API specification is proprietary. See [LICENSE](./LICENSE).
