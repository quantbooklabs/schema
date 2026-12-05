# Schema changelog

One entry per schema version bump. The schema set's version is not an independent number — it
tracks the quantbook wire protocol's own `version` field directly. See `README.md`'s "Versioning"
section for the full policy.

## Unreleased

Nothing yet.

## 1.1 — initial snapshot

Initial authoring of the full schema set against protocol version `1.1`, covering every envelope
and payload type on the wire, plus the route-config type:

- `envelope.schema.json` (`Envelope`, plus `RoutingMeta`/`AckMeta`/`ReplayMeta` as nested `$defs`)
- `control/stored.schema.json` (`ControlStoredPayload`), `control/error.schema.json`
  (`ControlErrorPayload`)
- `payloads/trade.schema.json` (`TradePayload`), `order.schema.json` (`OrderPayload`),
  `book_level.schema.json` (`BookLevel`), `snapshot.schema.json` (`SnapshotPayload`),
  `ohlcv.schema.json` (`OHLCVPayload`), `ticker.schema.json` (`TickerPayload`),
  `service_connection.schema.json` (`ServiceConnectionPayload`), `changes.schema.json`
  (`ChangesPayload`), `position.schema.json` (`PositionPayload`), `account.schema.json`
  (`AccountPayload`), `account_volume.schema.json` (`AccountVolumePayload`),
  `node_volume.schema.json` (`NodeVolumePayload`), `billing_notice.schema.json`
  (`BillingNoticePayload`), `agent_message.schema.json` (`AgentMessagePayload`),
  `agent_tool_call.schema.json` (`AgentToolCallPayload`)
- `venue_status.schema.json` (`VenueStatusData`)
- `route_config.schema.json` (`store.RouteConfig`)

No prior version existed — this is the baseline every future entry diffs against.

### Non-breaking clarifications (still protocol 1.1)

- Added `manifest.schema.json`: the `manifest.json` of a package (`service`, `logic` or `node`),
  with example manifests under `testdata/manifest/`. A new type file, so no protocol bump.
- `BillingNoticePayload`: reworded for the USDC Volume Premium (replacing the earlier metered-usage
  wallet wording) and documented the known `code` values (`setup_required`, `not_configured`,
  `allowance_low`, `allowance_exhausted`, `relay_failed`, `hub_unreachable`). `code` stays a free-form
  string, so no consumer validation changes.
- `PositionPayload`: added optional `funding_rate`, `next_funding_time` (unix ms) and `next_funding_amount`
  (estimated signed amount at the next funding settlement). Additive, so no consumer validation changes.

### Module manifest: `protocol` field (still protocol 1.1)

A Hub module's `manifest.json` now must declare the protocol version it targets as `"protocol": "major.minor"`
(compatible when majors are equal and the module's minor is not newer than the server's), and its `version` must be
strict semver. This does not change any envelope or payload schema.

### Connector handshake: `X-Protocol-Version` (still protocol 1.1)

A connector that identifies itself with `X-Service-Name` must also send `X-Protocol-Version: <major>.<minor>`
on its `/ws` dial. A missing, malformed, or incompatible value (different major, or a minor newer than the
server's) is rejected with HTTP `426` before the upgrade. Anonymous (browser UI) dials are unaffected.

### Notification envelope and `node` service name (still protocol 1.1)

- New `type: "notification"` envelope (`payloads/notification.schema.json`, `NotificationPayload`): a durable
  operator-facing notice on `notification.<source>[.<detail>]`. Additive; no existing shape changed.
- The operator billing notice topic is now `changes.service.node.billing` (was `changes.service.server.billing`) and the
  node's own frames use `source: "node"`: the Quantbook server's self-managed service entry is named `node`. Payload
  shapes are unchanged.
