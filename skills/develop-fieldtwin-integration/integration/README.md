# FieldTwin integration guide

This is the public entry point for developing an external FieldTwin integration. It combines the released integration contract with secure, fictional samples that an agent can adapt to a real integration repository.

The message guidance was reconciled with FieldTwin integration-guide revision 65 and its matching
host contract on 2026-10-01; backend guidance was reconciled with public API material and v1.10/v2.0
contracts on 2026-11-13. Verify newer messages on the target deployment. Its current documented
contract takes precedence.

For an implementation sequence that covers repository conventions, Environment Modules, Tilt,
Helm, local HTTP, iframe loading, server JWT profiles, and live diagnosis, use the
[development workflow](../references/development-workflow.md).

## What an integration is

A FieldTwin integration is a web application rendered in a custom-tab iframe or, when enabled, a pop-out window. The host and integration communicate with structured-cloneable `window.postMessage` envelopes. The host also provides a short-lived JWT and API context after the page loads.

```text
FieldTwin host
├── sends loaded, tokenRefresh, selection, search, and lifecycle events
├── renders integration results, actions, filters, panels, and notifications
└── serves the FieldTwin API using the current integration JWT
        ⇅ exact-origin, exact-source postMessage
Integration page
├── keeps bootstrap state and the JWT in memory
├── calls the FieldTwin API with the current token
├── publishes results and user actions through documented envelopes
└── removes listeners, timers, requests, and pending replies on teardown
```

## Start with the manifest

Serve a stable JSON manifest that requests only the access and browser capabilities the integration
needs. Require HTTPS outside an explicitly HTTP-only local development mode:

```json
{
  "name": "Equipment Insights",
  "url": "https://integration.example/app",
  "logo": "https://integration.example/assets/logo.png",
  "tabPosition": "property-panel",
  "showInDesigner": true,
  "showInOperation": true,
  "resourceTypes": ["stagedAssets"],
  "projectWideAccess": false,
  "allowAccessToClipboard": false,
  "allowPopout": true
}
```

Use [manifest-and-loading.md](../references/manifest-and-loading.md) for every supported placement and flag, dynamic page endpoints, background instances, GET versus POST loading, and pop-out topology.

The HTML response must support both placements. For HTTPS iframe mode, set CSP `frame-ancestors`
to the exact FieldTwin origins and omit blocking `X-Frame-Options`. For pop-out mode, omit
`Cross-Origin-Opener-Policy` or send `unsafe-none` so the cross-origin opener bridge survives.
Verify the final response through ingress because security middleware or a proxy can inject
`same-origin` or `noopener-allow-popups`. `X-IFrame-Allow`/`X-Frame-Allow` are non-standard and do
not make the response compatible; the iframe `allow` attribute controls capabilities, not whether
embedding or opener messaging works.

## Bootstrap securely

FieldTwin sends `loaded` after the integration document loads. The integration does not need to announce readiness first.

Register the receiver before the document-load boundary, before a framework mounts or hydrates.
FieldTwin does not wait for a client readiness handshake, so starting in `onMount`, `useEffect`, or
SvelteKit's asynchronously imported `hooks.client` can miss the bootstrap. In SvelteKit, load a
parser-time capture module from `app.html` before the framework body/bootstrap. If the full bridge
starts later, preserve only a bounded number of early `loaded` candidates in that module closure,
then revalidate and drain them after the bridge's normal listener is attached.

Before accepting `loaded`:

1. Require `event.origin` to equal an approved FieldTwin frontend origin.
2. In an iframe, require `event.source === window.parent`.
3. In a pop-out, require `event.source === window.opener`.
4. Validate the fields used by the integration.
5. Pin that exact source window and exact origin for the lifetime of the bridge.

Keep `token` only in instance memory. Replace it atomically when a trusted `tokenRefresh` arrives and build every API `Authorization` header at request time.

Validate only the bootstrap fields the current surface needs. Account Settings may omit project API
context; accept a trusted token for same-origin authenticated control-plane calls, while keeping the
FieldTwin project API helper unavailable until `backendUrl` and `APIVersion` are present.
Validate any supplied `backendUrl` under the same explicit TLS/local scheme policy as the parent
and preserve its base path when building API URLs.

```javascript
const allowedOrigins = new Set(['https://fieldtwin.example'])
let hostWindow = null
let hostOrigin = null
let token = null

function expectedHostWindow() {
  if (window.parent !== window) {
    return window.parent
  }
  return window.opener && !window.opener.closed ? window.opener : null
}

function receiveFieldTwinMessage(event) {
  const message = event.data
  if (!message || typeof message !== 'object' || typeof message.event !== 'string') {
    return
  }

  if (!hostWindow) {
    if (
      message.event !== 'loaded' ||
      !allowedOrigins.has(event.origin) ||
      event.source !== expectedHostWindow() ||
      typeof message.token !== 'string'
    ) {
      return
    }

    hostWindow = event.source
    hostOrigin = event.origin
    token = message.token
    return
  }

  if (event.source !== hostWindow || event.origin !== hostOrigin) {
    return
  }

  if (message.event === 'tokenRefresh' && typeof message.token === 'string') {
    token = message.token
  }
}

function sendToFieldTwin(message, transfer = []) {
  if (!hostWindow || hostWindow.closed || !hostOrigin) {
    throw new Error('FieldTwin bridge is not ready')
  }

  hostWindow.postMessage(message, hostOrigin, transfer)
}

window.addEventListener('message', receiveFieldTwinMessage)
```

Always send through the pinned `hostWindow`; do not replace this with
`window.parent.postMessage(...)`. The parent is FieldTwin while the integration is embedded, but a
pop-out is top-level and its parent is itself. Its pinned host window is the opener. If a top-level
integration has no live opener, it has no authenticated FieldTwin bridge and must remain
disconnected.

For a complete dependency-free bridge, authenticated API helper, reply correlation, API-path validation, and cleanup, use [bridge-and-api.md](../references/bridge-and-api.md).

## Call the backend API

Use `postMessage` to coordinate with the open FieldTwin client and the REST API to read or mutate
FieldTwin data. Build the API root from the trusted `backendUrl` plus `APIVersion`, preserving any
backend base path. For an interactive integration, send only
`Authorization: Bearer <current loaded JWT>`; never place an account API token in browser code.

The two supported API designs are intentionally different:

| v1.10 | v2.0 |
| --- | --- |
| Widest current tenant compatibility | Verify the target tenant's live v2 OpenAPI first |
| Dedicated account/configuration and individual resource routes | One normalized GET/POST/PATCH/DELETE endpoint per users/account/project/subproject/workflow stream |
| Subproject path includes project ID and qualified `{subProject}:{stream}` | Subproject path uses the qualified ID and the authenticated gateway derives project context |
| Collection response shapes vary by endpoint | GET returns plural type maps keyed by resource ID |
| Explicit `/batch` and per-type batch routes | Every stream mutation is a type-keyed batch |

Use the version sent by FieldTwin unless the target tenant explicitly supports and the integration
selects another contract. FieldTwin 9.0 serves both versions and still sends v1.10 in `loaded`, so
v2.0 is always a deliberate, configurable choice. Moving existing v1.10 calls to v2.0 is a
call-by-call mapping, never a prefix change; the `upgrade-fieldtwin-integration` skill carries the
mapping. Keep a batch inside one stream, create parents before dependent children,
and do not blindly retry a timed-out POST: it may have committed. Successful PATCH/DELETE can have
an empty body, while specialized operations can return SVG, files, or chunked data, so parse by
status and `Content-Type`.

In v2.0 a `200` is not proof of effect: an unrecognised query key on a stream GET acts as a filter,
and an unknown type or field in a batch body is dropped. Build queries from named keys and read
writes back.

Read [backend-api.md](../references/backend-api.md) for authentication, routing, readiness, errors,
and retries; [backend-api-v1.10.md](../references/backend-api-v1.10.md) and
[backend-api-v2.0.md](../references/backend-api-v2.0.md) for their endpoint catalogs; and
[backend-api-batch.md](../references/backend-api-batch.md) for complete batch envelopes. Use
[api-attributes.md](../references/api-attributes.md) to list the exact fields returned or accepted
by a version, operation, stream, resource type, and method.

## Call a remote API with a stored secret

A page that runs only in the browser cannot keep an API key. FieldTwin can: an account admin
stores the key once, bound to an `https` URL prefix and a request header, and the integration
asks the FieldTwin backend to make the call. The answer is streamed back and the page never holds
the key. This works for every integration, hosted by FieldTwin or not.

Routes are under `<backendUrl>/integrations/accounts/<account>/integrations/<customTabId>`, with
the current JWT as `Authorization: Bearer`:

| Route | Who | Purpose |
| --- | --- | --- |
| `GET /secrets` | Users of the integration, account admins | Which secrets are set, never their values |
| `PUT /secrets/<name>` | Account admins | Store `{ value, urlPrefix, header, format? }` |
| `DELETE /secrets/<name>`, `DELETE /secrets` | Account admins | Remove one secret, or all |
| `POST /request` | Users of the integration, account admins | Call the remote API with named secrets |

Describe the request with fields and let FieldTwin build it:

```json
{
  "url": "https://api.example.com/v1/items",
  "method": "POST",
  "query": { "limit": 20, "status": ["open", "late"] },
  "headers": { "X-Trace": "abc" },
  "json": { "name": "Pump A" },
  "secrets": ["apiKey"]
}
```

| Field | What the remote API receives |
| --- | --- |
| `query` | Query parameters, added to any already in `url`; a list repeats its name |
| `headers` | Request headers |
| `json` | Any JSON value as the body |
| `form` | An object as a URL-encoded form body |
| `multipart` | An object as `multipart/form-data`; a file is `{ filename, contentType, base64 }` |
| `body` | A string sent as is; set its `Content-Type` in `headers` |

Send at most one of `json`, `form`, `multipart` and `body`. `url` must start with the `urlPrefix`
of every secret it names, redirects are not followed, and the response carries
`X-FieldTwin-Upstream-Status` only when it comes from the remote API.

Keep settings that are not secret in `vendorAttributes` of the account or the project, under one
key named after the integration.

The `create-fieldtwin-integration` skill's `references/integration-secrets.md` has the settings
page to build, every rule and the error table.

## Preserve the exact message contract

Every message has an `event` string, but payload placement varies by event. Do not move a documented top-level field under `data`, or the reverse.

Common host-to-integration events include:

| Event | Purpose |
| --- | --- |
| `loaded` | Bootstrap token, API context, project scope, integration identity, and initial state. |
| `tokenRefresh` | Replace the in-memory JWT. |
| `select` / `unselect` | Notify the integration when the host selection changes or clears. |
| `operationSearch` | Ask integrations for Operation Mode results or clear existing results. |
| `operationSearchAction` | Run an integration-defined inline result action. |
| `operationSearchDoubleClick` | Run an integration-defined double-click action. |
| `visualFilterToggle` | Notify the owning integration that a filter changed. |
| `getTimeSeriesData` | Request samples for a series and viewport window, even before `timeSeriesInfo`; always answer. |
| `waterCurrentRequest` | A walk successfully starts; answer with a current snapshot if available. |
| `shareViewCapture` / `shareViewRestore` | Operate shared views: answer with this instance's state, or restore a saved one. |

Common integration-to-host events include:

| Event | Purpose |
| --- | --- |
| `select` | Select graph resources; use `focusSelection: false` for selection only. |
| `zoomOn` | Explicitly move the camera to one resource. |
| `getResources` | Query resources by ID using canonical plural `resourceType` values. |
| `toast` | Show a user notification. |
| `displayDocument` | Open a supported URL; optional `data.fileName` overrides only the File Viewer tab label. |
| `operationSearchResults` | Replace this integration's Operation Mode result tree. |
| `operationSearchProgress` | Publish or clear progress for the current search. |
| `visualFilteringUpdate` | Register integration-owned visual filter chips. |
| `timeSeriesInfo` / `timeSeriesData` | Register a series and return correlated binary samples. |
| `showTimeSeriesWindow` / `closeTimeSeriesWindow` / `listTimeSeriesWindows` | Show, close and list [floating charts](../references/operation-mode.md#time-series-windows) of published series pinned to a tag, resource or point in Operate. |
| `waterCurrentUpdate` | Replace or clear this integration's water current for walking and swimming. |
| `shareViewState` | Answer `shareViewCapture` with `data.requestId` and a versioned `data.state`. |

Water current is a walking/swimming feature in Designer and Presenter, including Operation Mode.
Send `data.stations` with project-CRS `x`/`y` and true-depth profiles (`z` in metres, `east`/`north`/`up`
in m/s); do not exaggerate the depth. The most recently accepted integration field wins without
blending. Empty stations clear only the sender, and invalid input preserves its previous field.
See [water-current.md](../references/water-current.md) for every field and limit, exact replies,
time changes, and the explicit-clear requirement before closing a pop-out.

Integrations that set `supportShareView` are asked for their state when a user shares an Operate
view, and receive it with `shareViewRestore` right after `loaded` when the view is opened. Put a
`version` in every state and check it on restore; links outlive releases. See
[shared-views.md](../references/shared-views.md).

`updateTagStyles` rules require a user-toggleable `category`; categories start disabled. Roberto
uses `style.backgroundColor`, falling back to `style.color`, for status outlines rather than surface
recolouring. A `data.requestId` update targets a File Viewer and does not replace model contributions.
See [integration-to-host-events.md](../references/integration-to-host-events.md) for category,
snapshot, pattern-priority, and inline-SVG rules.

Use [postmessage-attributes.md](../references/postmessage-attributes.md) to query every event
variant, nested field, required flag, surface, delivery path, correlation rule, and reply. Use
[message-catalog.md](../references/message-catalog.md) for explanatory bidirectional envelopes,
[integration-to-host-events.md](../references/integration-to-host-events.md) for the complete host-handler matrix and exact resource-type vocabulary, and [recipes.md](../references/recipes.md) for copy-ready flows.

## Operation Mode sample

Send an array of results with display markup in `html`. On supported hosts, the pump's
`tags` let Operate [merge matching equipment](../references/operation-mode.md#matching-equipment-across-sources)
across sources. Use `category` for general grouping. The host identifies the sender from its
registered source window, so do not send `customTabId` or `integrationId` yourself. A row links to
the graph through `type`/`id` (or `resourceType`/`resourceId`) on the row or in `args`. Rows need a
non-empty `id` before any inline action is rendered. On supported hosts, `modelLink` checks
the pump's tags in 3D and associates the existing Focus button with the check. The untagged
datasheet needs no model link.

```javascript
bridge.send({
  event: 'operationSearchResults',
  data: {
    results: [
      {
        id: 'asset-42',
        category: 'Equipment',
        tags: ['P-42'],
        modelLink: { tags: ['Plant::P-42', 'P-42'], actionId: 'focus' },
        html: '<strong>P-42</strong> — Injection pump',
        action: 'select',
        args: { type: 'stagedAsset', id: 'asset-42' },
        noPanel: true,
        actions: [
          {
            id: 'focus',
            label: 'Focus',
            icon: 'faLocationCrosshairs',
            action: 'focusResource',
            args: { type: 'stagedAsset', id: 'asset-42' }
          }
        ],
        doubleClickAction: {
          action: 'openEquipment',
          args: { equipmentId: 'asset-42' }
        },
        subItems: [
          { id: 'asset-42:datasheet', icon: 'file', html: 'Datasheet.pdf', noPanel: true }
        ]
      }
    ]
  }
})
```

Handle `operationSearchAction` and `operationSearchDoubleClick` only after the normal origin/source checks. Keep selection and camera focus distinct: ordinary row selection should not zoom unless the interaction explicitly asks for it.

Use [operation-mode.md](../references/operation-mode.md) for search clearing, progress, nested results, inline actions, double-click behavior, filters, context menus, navigation, and time series.

## Minimum validation matrix

Test at least:

- trusted iframe bootstrap and trusted pop-out bootstrap;
- trusted bootstrap posted before framework mount, with no token exposed by the handoff;
- Account Settings bootstrap without unused project API fields;
- rejection of a wrong origin, a wrong source window, and malformed messages;
- outbound iframe messages sent to the pinned parent and outbound pop-out messages sent to the
  pinned opener, with no fallback when an opener is unavailable;
- final integration-document headers through ingress: exact HTTPS `frame-ancestors`, no blocking
  `X-Frame-Options`, and COOP absent or `unsafe-none`;
- token replacement while requests are in flight and current-token headers on later calls;
- exact top-level versus `data` payload placement;
- correlation, timeout, late replies, and duplicate replies;
- multiple integration instances without cross-routing;
- Operation Mode click, keyboard activation, inline action, and double-click as separate behaviors;
- selection without focus and explicit focus through `zoomOn`;
- listener, timer, request, transferable-buffer, and pending-promise cleanup.

Read [security-and-testing.md](../references/security-and-testing.md) before implementation handoff.

## Documentation map

| Topic | Reference |
| --- | --- |
| Source priority, invariants, and public-sample policy | [documentation-map.md](../references/documentation-map.md) |
| End-to-end implementation, local development, and troubleshooting | [development-workflow.md](../references/development-workflow.md) |
| Manifest, loading, dynamic pages, and pop-outs | [manifest-and-loading.md](../references/manifest-and-loading.md) |
| Secure bridge, bootstrap, API access, replies, teardown | [bridge-and-api.md](../references/bridge-and-api.md) |
| Backend/API auth, routing, readiness, errors, retries | [backend-api.md](../references/backend-api.md) |
| API v1.10 endpoint catalog and qualified project/subproject paths | [backend-api-v1.10.md](../references/backend-api-v1.10.md) |
| API v2.0 stream CRUD, filters, resource ownership, specialized endpoints | [backend-api-v2.0.md](../references/backend-api-v2.0.md) |
| v1.10/v2.0 batch payloads, ordering, atomicity, recovery | [backend-api-batch.md](../references/backend-api-batch.md) |
| Complete API request/response attributes and lookup commands | [api-attributes.md](../references/api-attributes.md) |
| Complete host-client postMessage attributes and lookup commands | [postmessage-attributes.md](../references/postmessage-attributes.md) |
| Common event catalog and exact envelopes | [message-catalog.md](../references/message-catalog.md) |
| Walking/swimming water-current snapshots, limits, ownership, and replies | [water-current.md](../references/water-current.md) |
| Operate shared views: opt-in, capture/restore messages, versioned state | [shared-views.md](../references/shared-views.md) |
| Integration-to-host events and resource-type vocabulary | [integration-to-host-events.md](../references/integration-to-host-events.md) |
| Operation Search, actions, filters, panels, time series | [operation-mode.md](../references/operation-mode.md) |
| Selection, resources, settings, notifications, focus | [recipes.md](../references/recipes.md) |
| Threat model, review checklist, and protocol tests | [security-and-testing.md](../references/security-and-testing.md) |

All domains, IDs, tags, assets, coordinates, and measurements in this guide are fictional. Never publish a JWT, API token, customer payload, private endpoint, internal source path, or unpublished protocol field.

## Projector, convertor and raster analysis

Use [processing-services.md](../references/processing-services.md) for exact service HTTP contracts
and JavaScript examples. Projector comes from trusted `loaded.projectorUrl` and preserves native
CRS axis order. Convertor and analysis use separately configured URLs and the current bearer JWT.
Convertor downloads an existing vector file and returns GeoJSON. Analysis reads a band-1 raster
for profiles, signed difference volumes, heat-map metadata and base64 float32 tiles. These calls
return directly and do not create FieldTwin resources or start an import job.
