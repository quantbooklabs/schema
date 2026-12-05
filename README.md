# Quantbook wire-protocol schemas

JSON Schema (draft 2020-12) description of the plain-JSON wire protocol spoken by the Quantbook
server — every envelope and payload type a connector sends or receives, plus
`RouteConfig`, the one route-binding type a connector touches directly. These schemas
describe **shape only**: field names, JSON types, `required`, and `enum` values pulled verbatim
from the Go source. They do not encode the server's procedural validation rules
(timestamp skew, ID format, topic regex) — the Quantbook server remains the sole validation
authority. A schema here only tells a connector in any language what a message *looks like*, not
whether the server will *accept* it.

## Layout

```
schema/
  envelope.schema.json         Envelope (+ RoutingMeta/AckMeta/ReplayMeta as nested $defs)
  control/
    stored.schema.json         ControlStoredPayload  (type: "control.stored")
    error.schema.json          ControlErrorPayload   (type: "control.error")
  payloads/
    trade.schema.json              TradePayload             (type: "trade")
    order.schema.json              OrderPayload             (type: "order")
    book_level.schema.json         BookLevel                (nested in snapshot/account)
    snapshot.schema.json           SnapshotPayload          (type: "snapshot")
    ohlcv.schema.json              OHLCVPayload             (type: "ohlcv")
    ticker.schema.json             TickerPayload            (type: "ticker")
    service_connection.schema.json ServiceConnectionPayload (control.connection.<name>)
    changes.schema.json            ChangesPayload           (type: "changes")
    position.schema.json           PositionPayload          (type: "position")
    account.schema.json            AccountPayload           (type: "account")
    account_volume.schema.json     AccountVolumePayload      (changes.account.<venue>.<id>)
    node_volume.schema.json        NodeVolumePayload         (changes.volume)
    billing_notice.schema.json     BillingNoticePayload      (changes.service.node.billing)
    agent_message.schema.json      AgentMessagePayload       (type: "agent.message")
    agent_tool_call.schema.json    AgentToolCallPayload      (type: "agent.tool_call")
  venue_status.schema.json     VenueStatusData  (changes.service.<venue>.venue_status)
  route_config.schema.json     store.RouteConfig
  manifest.schema.json         manifest.json of a package (service, logic or node release)
  testdata/manifest/           valid/ and invalid/ example manifests, for testing an implementation
```

One file per type, not one combined schema. A new connector in any language imports only the files
it actually needs — e.g. a feed-style connector needs `envelope.schema.json` plus
`ohlcv`/`ticker`/`snapshot`; a trading connector additionally needs `route_config.schema.json` plus
`order`/`position`/`account`/`trade`.

`snapshot.schema.json` and `account.schema.json` reference `book_level.schema.json` and
`position.schema.json` respectively via a relative `$ref` (`"$ref": "book_level.schema.json"`).
Point your validator's schema loader/retrieval function at this directory (or wherever you've
vendored these files) so relative refs resolve — both `ajv` and the Python `jsonschema` package
support this via a custom resolver/retrieve callback.

## Package manifest

`manifest.schema.json` is different from the wire-protocol schemas above: it describes the
`manifest.json` file that identifies one version of a package — a **service**, a **logic**, or a
**node** release — rather than a message on the wire. One schema covers all three kinds:

- `service` and `logic` require `category`; a service names its executable with `entry` or, for a
  multi-platform package, a `platforms` map keyed `linux-amd64` / `linux-arm64` (never both); a
  logic has no `platforms` or `admin`.
- `node` carries no catalogue fields (`category`, `entry`, `platforms`, `admin`, `venues`, `kind`,
  `models`); `data_format` is reserved for it.
- `version` is strict SemVer 2.0.0 and `protocol` is the wire-protocol version, `"major.minor"`,
  the package was built against.
- `publisherId`, `slug`, `_id`, `_rev` and `type` are set by whoever hosts the package and may
  not appear in a manifest.

`testdata/manifest/valid/*.json` must all validate and `testdata/manifest/invalid/*.json` must all
be rejected; run them against your implementation to check it agrees. Rules a schema cannot
express (the package identifier derived from `name` must be a valid slug; the zip's entry count,
safe paths, extension allow-list and decompressed size; that every entry the manifest names exists
in the zip) are not part of this file.

## What's not here yet

The `AgentThread` type (the stored shape of an AI agent conversation thread) does not have a schema yet.

## Validating a payload: no codegen, any language

These schemas are meant to be loaded and validated against at runtime — there is no code
generation in either direction. Two examples:

**Python** (`jsonschema`):

```python
import json
from jsonschema import Draft202012Validator
from referencing import Registry, Resource

# Load every schema file once and register them so relative $refs resolve.
schema_dir = "schema"
resources = []
for path in ["envelope.schema.json", "payloads/trade.schema.json"]:
    with open(f"{schema_dir}/{path}") as f:
        resources.append(Resource.from_contents(json.load(f)))
registry = Registry().with_resources((r.id(), r) for r in resources)

validator = Draft202012Validator(resources[1].contents, registry=registry)
validator.validate({
    "symbol": "BTC-USD", "price": 50000.0, "size": 0.1, "trade_id": "abc123",
})
```

**Node** (`ajv`):

```js
import Ajv2020 from "ajv/dist/2020.js";
import fs from "node:fs";

const ajv = new Ajv2020();
// Register every schema this connector needs so relative $refs resolve.
for (const path of ["envelope.schema.json", "payloads/trade.schema.json"]) {
  ajv.addSchema(JSON.parse(fs.readFileSync(`schema/${path}`, "utf8")));
}

const validate = ajv.getSchema("schema/payloads/trade.schema.json") ??
  ajv.compile(JSON.parse(fs.readFileSync("schema/payloads/trade.schema.json", "utf8")));

const ok = validate({ symbol: "BTC-USD", price: 50000.0, size: 0.1, trade_id: "abc123" });
```

(Go consumers inside this monorepo don't need either of these — they marshal/unmarshal the real
Go structs directly via `encoding/json`. These schema files are read only by the Go drift-guard
test described below, never by connector runtime code.)

## Drift guard

A Go test in the Quantbook server's own test suite marshals a realistic value of each type above via
`encoding/json` and validates the result against its `.schema.json` file. This is what keeps this
hand-authored contract honest against the real Go types without requiring codegen in either
direction — it catches divergence at `go test` time, not at authoring time, so it's still possible
for a schema and a struct to drift between test runs.

## Versioning

Schema version is **not** an independent number — it tracks the protocol's known versions
(the wire envelope's own `version` field, e.g. `"1.0"`, `"1.1"`) directly, rather than inventing a
second version axis to keep in sync by hand.

- A **non-breaking (minor) change** — a new optional field, a new enum value, a new type file for
  a payload the protocol already supports — lands on the current version with no new
  protocol version, matching how the server already treats additive envelope changes. No
  `$comment` update needed.
- A **breaking change** — removing/renaming a field, narrowing a type, adding something to
  `required` — requires a new protocol version (e.g.
  `"1.2"`) **and** a matching git tag wherever this schema set is published. The prior version's schema files stay reachable at their old tag; nothing here is
  deleted or silently rewritten in place under the same version number.
- Every schema file's top-level `"$comment"` names the protocol version it was authored against
  (e.g. `"$comment": "quantbook protocol 1.1"`) — informational only, not a JSON Schema keyword
  with runtime validation behavior. It is checked by the Go drift-guard test, which fails if a
  schema's `$comment` version isn't a live protocol version.
- See `CHANGELOG.md` for the log of version bumps.

**If you are not a Go consumer inside this monorepo: pin to an exact git tag or commit of wherever
this schema set is published — never `latest`/`main`.** The same discipline as pinning any other
third-party dependency. A later breaking bump must never silently change what your
already-deployed connector validates against.
