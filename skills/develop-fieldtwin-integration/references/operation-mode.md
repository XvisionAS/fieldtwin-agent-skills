# Operation Mode integrations

Operation Mode lets integrations contribute searchable content, progress, visual
filters, viewport context-menu commands, panels, and time-series data. FieldTwin
routes user interactions back only to the integration instance that contributed
the relevant result, filter, or menu entry; a time-series request can reach another
instance of the same integration page.

Read [message-catalog.md](message-catalog.md) for the base envelopes and
[bridge-and-api.md](bridge-and-api.md) for a secure `sendToHost(message,
transferables?)` implementation. The samples below assume messages are already
received through a bridge that pins both the exact host origin and source window.

## Exact envelope map

Operation Mode deliberately mixes top-level and nested fields:

| Direction | Event | Exact field location |
| --- | --- | --- |
| Host → integration | `operationSearch` | `query` and `clear` are top-level |
| Integration → host | `operationSearchResults` | `data.results` |
| Integration → host | `operationSearchProgress` | `data.status`, `data.progress`, `data.isComplete` |
| Host → integration | `operationSearchAction` | `integrationId`, `resultId`, `actionId`, `action`, and `args` are top-level |
| Host → integration | `operationSearchDoubleClick` | `integrationId`, `resultId`, optional `action`, and `args` are top-level |
| Integration → host | `visualFilteringUpdate` | `data.filters` |
| Host → integration | `visualFilterToggle` | `data.id`, `data.state`, optional `data.subFilterId` |
| Integration → host | `visualLegendUpdate` | optional `data.title`, `data.position`, `data.items`, and `data.visible` |
| Integration → host | `contextMenuUpdate` | `data.entries` |
| Host → integration | `contextMenuAction` | `integrationId`, `action`, `args`, and optional `cursorPosition` are top-level |
| Integration → host | `openOperationPanel` | `data.integrationId` and `data.path` |
| Host → integration | `operationPaneClosed` | `customTabId` is top-level |
| Integration → host | `displayTimeSeries` | event-only |
| Integration → host | `timeSeriesInfo` | `data.series` and optional `data.replaceExisting` |
| Host → integration | `getTimeSeriesData` | request fields are under `data` |
| Integration → host | `timeSeriesData` | reply fields are under `data` |
| Integration → host | `showTimeSeriesWindow` | `data.id`, `data.seriesIds`, `data.anchor`, optional `data.title` |
| Integration → host | `closeTimeSeriesWindow` | `data.id` |
| Integration → host | `listTimeSeriesWindows` | event-only |
| Host → integration | the three window replies | `success` with `chart`, `id` or `charts`, or `error`, all top-level |

Do not include a client-supplied integration identity unless an event explicitly
documents one. The host derives the sender from its registered source window and
uses that identity to scope results and replies.

## Search lifecycle

The host broadcasts `operationSearch` when the user submits a query. Clearing the
input, or submitting an empty input, sends the same event with `query: ''` and
`clear: true`.

```javascript
{
  event: 'operationSearch',
  query: 'fictional valve',
  clear: false
}
```

```javascript
{
  event: 'operationSearch',
  query: '',
  clear: true
}
```

On clear, cancel outstanding search work and publish an empty result set. Also mark
progress complete if the integration had published progress:

```javascript
function clearOperationSearch() {
  searchAbortController?.abort()
  searchAbortController = null

  sendToHost({
    event: 'operationSearchResults',
    data: {
      results: []
    }
  })

  sendToHost({
    event: 'operationSearchProgress',
    data: {
      status: '',
      isComplete: true
    }
  })
}
```

Progress is scoped to the sending integration and expires automatically after 30
seconds without an update. Send explicit completion instead of waiting for expiry:

```javascript
sendToHost({
  event: 'operationSearchProgress',
  data: {
    status: 'Searching fictional maintenance records…',
    progress: 35,
    isComplete: false
  }
})
```

## Result schema

An `operationSearchResults` message replaces the previous result tree from the
sending integration:

```javascript
sendToHost({
  event: 'operationSearchResults',
  data: {
    results: []
  }
})
```

Each result can contain:

| Field | Purpose |
| --- | --- |
| `id` | Stable ID unique within the integration's current result tree; required for interactive results |
| `category` | Fallback group for results without a shared tag |
| `tags` | Optional array of equipment identifiers for the same object |
| `modelLink` | Optional `{ tags: string[], actionId?: string }` for a 3D match on supported hosts |
| `html` | Display markup; the host sanitizes it, but the integration must still escape untrusted values |
| `action` | Legacy normal-row action; `select` links a normal click to selection |
| `args` | Arguments for the row interaction and generic double-click fallback |
| `actions` | Short list of inline icon-button descriptors |
| `doubleClickAction` | Optional `{ action, args }` descriptor returned on double-click |
| `target` | Optional `core` for a legacy host action; otherwise an integration event |
| `noPanel` | If `true`, an ordinary row click does not open/focus the integration panel |
| `subItems` | Nested result rows supporting the same interaction fields |

Child-row `icon` is a row decoration and accepts `file`, `cube`, `cloud`, or
`circle` (default). It is separate from the Font Awesome icon used by an inline
action.

### Matching equipment across sources

On hosts that support merging, **All** can show one expandable result when
different sources return the same equipment. Send the original rows in
`data.results` and let the host match them. Each source tab retains its own rows.
Expanding the match exposes the other sources and their actions. A local match
provides the primary selection and focus.

If several dynamic pages match the same tag, return each page's result with its
own stable `id`, `dynamicPagePath` and action. Let Operate group them in **All**
so users can still open each page directly from the integration tab.

Use top-level `tags` only for identifiers of the equipment the row represents.
For example, send `tags: ['P-42']` for a pump tagged `Plant::Area::P-42` locally.
In All, hosts supporting hierarchy matching compare the last segment of each
path (`::` or `>>`), ignoring case and surrounding whitespace. A single colon
stays part of the identifier. Include aliases for other confirmed identifiers.
There is no need to enumerate paths. If two local pumps share the same final
segment, the host keeps both available instead of choosing one.

Keep category names, search terms, display names and filenames out of `tags`.
A drawing for two pumps or a survey filmed near a pump is a separate record.
Omit row-level `tags` for those records. Use `modelLink.tags` for explicit
3D references, or `subItems` for related content under an equipment result.
Proximity and keyword matches alone do not establish a model link.

Keep a stable `id` and the original actions on every interactive row. Hosts
can show ambiguous matches separately, and older hosts may only group by tag.

### 3D model presence

On a result or child row, send one to eight nonempty tag aliases matching the
identifiers used by `selectByTag`. A match on any alias counts, even outside the
camera view. Row-level `tags` control grouping independently. Omit `modelLink` for
rows without explicit model tags, including untagged documents and time series.
Never infer tags from the query, display text or record IDs.

```javascript
modelLink: { tags: ['Plant::P-42', 'P-42'], actionId: 'focus' }
```

Use the `id` of an existing inline focus action for `actionId`. Omit it if there
is no such action. The host can report an unknown state while the scene is
incomplete. It warns on a confirmed miss when the row or named action is clicked
and still sends the usual messages. Older hosts ignore `modelLink`.

### Inline actions

Each inline action has:

```javascript
{
  id: 'focus',
  label: 'Focus on valve',
  icon: 'faLocationCrosshairs',
  action: 'focusOnValve',
  args: {
    type: 'stagedAsset',
    id: 'asset-fictional-001'
  }
}
```

`id`, `label`, `icon`, and `action` must be non-empty strings. `icon` is a Font
Awesome name such as `faLocationCrosshairs`, `faFileLines`, or the equivalent
kebab-case spelling. Unknown icons and incomplete descriptors are ignored. Send
only the icon name; never send SVG or icon HTML.

## Keep the three row interactions separate

### 1. Ordinary click: select without focus

A result linked to a FieldTwin graph resource can use the legacy `select` row
action. The host selects the linked resource without moving the camera. `noPanel`
keeps a compact search-only click from opening the integration panel.

```javascript
{
  id: 'asset-fictional-001',
  category: 'Fictional assets',
  html: '<strong>V-001</strong> — Water injection valve',
  action: 'select',
  args: {
    type: 'stagedAsset',
    id: 'asset-fictional-001'
  },
  noPanel: true
}
```

For integration-initiated selection elsewhere, make the same intent explicit:

```javascript
sendToHost({
  event: 'select',
  data: {
    items: [
      {
        type: 'stagedAsset',
        id: 'asset-fictional-001'
      }
    ],
    focusSelection: false
  }
})
```

Do not use camera movement as an incidental consequence of ordinary selection.

### 2. Inline button: an explicit secondary command

Inline buttons do not also trigger the row click and do not open the panel. When the
user clicks one, the contributing integration receives this top-level envelope:

```javascript
{
  event: 'operationSearchAction',
  integrationId: 'asset-inspector-fictional',
  resultId: 'asset-fictional-001',
  actionId: 'focus',
  action: 'focusOnValve',
  args: {
    type: 'stagedAsset',
    id: 'asset-fictional-001'
  }
}
```

Handle the integration-defined action, then request focus explicitly:

```javascript
function handleOperationSearchAction(message) {
  if (message.action !== 'focusOnValve') {
    return
  }

  sendToHost({
    event: 'zoomOn',
    data: {
      type: message.args.type,
      id: message.args.id
    }
  })
}
```

This is the preferred pattern for a visible “focus” affordance: the row remains an
ordinary selection, while the crosshair button owns camera movement.

### 3. Double-click: focus or open

Double-clicking a row sends a separate top-level event. If the result links to a
FieldTwin graph resource, the host also selects and focuses that resource. The
second browser click is suppressed so the legacy normal-row action is not repeated.

With a declared `doubleClickAction`:

```javascript
{
  event: 'operationSearchDoubleClick',
  integrationId: 'asset-inspector-fictional',
  resultId: 'asset-fictional-001',
  action: 'openValveDetails',
  args: {
    valveId: 'external-valve-fictional-001'
  }
}
```

Without a declared descriptor, `action` is omitted and `args` falls back to the
result's ordinary `args`:

```javascript
{
  event: 'operationSearchDoubleClick',
  integrationId: 'asset-inspector-fictional',
  resultId: 'asset-fictional-001',
  args: {
    type: 'stagedAsset',
    id: 'asset-fictional-001'
  }
}
```

Use `doubleClickAction` when a double-click has integration-specific behavior, such
as opening details for an external record. Do not send a second `zoomOn` for a
linked FieldTwin graph resource unless a different camera behavior is intentional.

## Complete fictional search implementation

The following client handles search, clear, inline focus, double-click, and progress.
It assumes `sendToHost` comes from the secure bridge and that `fetchFictionalAssets`
is the integration's own data function.

```javascript
let searchAbortController = null

function escapeHtml(value) {
  return String(value)
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;')
    .replaceAll("'", '&#039;')
}

function toSearchResult(asset) {
  const displayTag = escapeHtml(asset.tag)
  const displayName = escapeHtml(asset.name)

  return {
    id: asset.fieldTwinId,
    category: 'Fictional assets',
    tags: [asset.tag],
    html: `<strong>${displayTag}</strong> — ${displayName}`,
    action: 'select',
    args: {
      type: 'stagedAsset',
      id: asset.fieldTwinId
    },
    noPanel: true,
    actions: [
      {
        id: 'focus',
        label: `Focus on ${asset.tag}`,
        icon: 'faLocationCrosshairs',
        action: 'focusOnAsset',
        args: {
          type: 'stagedAsset',
          id: asset.fieldTwinId
        }
      },
      {
        id: 'open-record',
        label: `Open record for ${asset.tag}`,
        icon: 'faFileLines',
        action: 'openAssetRecord',
        args: {
          externalId: asset.externalId
        }
      }
    ],
    doubleClickAction: {
      action: 'openAssetRecord',
      args: {
        externalId: asset.externalId
      }
    },
    subItems: asset.documents.map((document) => ({
      id: `document:${document.id}`,
      html: escapeHtml(document.name),
      icon: 'file',
      noPanel: true,
      actions: [
        {
          id: 'open-document',
          label: `Open ${document.name}`,
          icon: 'faFileLines',
          action: 'openAssetDocument',
          args: {
            documentId: document.id
          }
        }
      ]
    }))
  }
}

async function runOperationSearch(query) {
  searchAbortController?.abort()
  const controller = new AbortController()
  searchAbortController = controller

  sendToHost({
    event: 'operationSearchProgress',
    data: {
      status: 'Searching fictional asset records…',
      progress: 10,
      isComplete: false
    }
  })

  try {
    const assets = await fetchFictionalAssets(query, {
      signal: controller.signal
    })

    if (controller !== searchAbortController) {
      return
    }

    sendToHost({
      event: 'operationSearchResults',
      data: {
        results: assets.map(toSearchResult)
      }
    })
  } catch (error) {
    if (controller === searchAbortController && error.name !== 'AbortError') {
      sendToHost({
        event: 'toast',
        data: {
          type: 'danger',
          message: 'The fictional asset search could not be completed.'
        }
      })
    }
  } finally {
    if (controller === searchAbortController) {
      searchAbortController = null
      sendToHost({
        event: 'operationSearchProgress',
        data: {
          status: '',
          isComplete: true
        }
      })
    }
  }
}

function clearOperationSearch() {
  searchAbortController?.abort()
  searchAbortController = null

  sendToHost({
    event: 'operationSearchResults',
    data: {
      results: []
    }
  })

  sendToHost({
    event: 'operationSearchProgress',
    data: {
      status: '',
      isComplete: true
    }
  })
}

function handleTrustedOperationMessage(message) {
  switch (message.event) {
    case 'operationSearch': {
      if (message.clear) {
        clearOperationSearch()
        return
      }
      if (typeof message.query !== 'string') {
        return
      }

      const query = message.query.trim()
      if (!query) {
        clearOperationSearch()
        return
      }

      void runOperationSearch(query)
      return
    }
    case 'operationSearchAction': {
      if (message.action === 'focusOnAsset') {
        sendToHost({
          event: 'zoomOn',
          data: {
            type: message.args.type,
            id: message.args.id
          }
        })
      } else if (message.action === 'openAssetRecord') {
        openFictionalAssetRecord(message.args.externalId)
      } else if (message.action === 'openAssetDocument') {
        openFictionalAssetDocument(message.args.documentId)
      }
      return
    }
    case 'operationSearchDoubleClick': {
      if (message.action === 'openAssetRecord') {
        openFictionalAssetRecord(message.args.externalId)
      }
      return
    }
  }
}
```

Every interactive parent and child result has a stable `id`. Inline action IDs are
stable within their result. Untrusted names are HTML-escaped before inclusion in
`html`; action labels remain plain text even though FieldTwin sanitizes displayed
HTML.

## Host system highlights are not visual filters

Operation Mode's built-in Highlight systems renderer is host-owned. When one physical connection contains several metadata-selected connection definitions, use [system-highlighting.md](system-highlighting.md) to model logical channels, independent directions, flow phases, and multi-band rendering.

Do not overload `visualFilteringUpdate` with those channels. Visual filters remain integration-owned filter state and optional tag highlights; they do not redefine a physical connection as a multi-color bundle.

## Visual filters

Register or replace the sending integration's filters with `data.filters`:

```javascript
sendToHost({
  event: 'visualFilteringUpdate',
  data: {
    filters: [
      {
        id: 'fictional-condition',
        label: 'Condition',
        state: true,
        subFilters: [
          {
            id: 'healthy',
            label: 'Healthy',
            state: true
          },
          {
            id: 'attention',
            label: 'Needs attention',
            state: false
          }
        ]
      }
    ]
  }
})
```

The host returns the requested state under `data` and targets only the contributing
integration:

```javascript
{
  event: 'visualFilterToggle',
  data: {
    id: 'fictional-condition',
    state: true,
    subFilterId: 'attention'
  }
}
```

Update the integration's filter state, apply the visual effect, then republish
`visualFilteringUpdate` so the host reflects the authoritative state. Omit
`subFilterId` for a parent filter toggle.

## Viewport context menu

Publish integration-defined entries under `data.entries`. Entries can have nested
`subItems` with the same shape:

```javascript
sendToHost({
  event: 'contextMenuUpdate',
  data: {
    entries: [
      {
        id: 'fictional-asset-tools',
        label: 'Fictional asset tools',
        tooltip: 'Commands supplied by the fictional integration',
        icon: 'faWrench',
        subItems: [
          {
            id: 'create-inspection',
            label: 'Create inspection',
            icon: 'faClipboardCheck',
            action: 'createInspection',
            args: {
              templateId: 'inspection-template-fictional-001'
            }
          }
        ]
      }
    ]
  }
})
```

Clicking an entry returns top-level fields:

```javascript
{
  event: 'contextMenuAction',
  integrationId: 'asset-inspector-fictional',
  action: 'createInspection',
  args: {
    templateId: 'inspection-template-fictional-001'
  },
  cursorPosition: {
    x: 477348.43,
    y: 6664023.98,
    z: -107.04,
    latitude: 60.1234,
    longitude: 4.5678
  }
}
```

`cursorPosition` can be omitted when no point is resolved. `latitude` and
`longitude` are optional and appear only when WGS84 reprojection succeeds. Do not
assume geographic coordinates are always present.

## Operation panels

Open or focus a panel with a nested `data` object. Omit `integrationId` to target the
sending integration. For a dynamic page, `path` must match the path published by
the dynamic-pages endpoint:

```javascript
sendToHost({
  event: 'openOperationPanel',
  data: {
    integrationId: 'asset-inspector-fictional',
    path: 'asset-details'
  }
})
```

When the right-side panel closes, the owning integration receives:

```javascript
{
  event: 'operationPaneClosed',
  customTabId: 'asset-inspector-fictional'
}
```

Stop polling, subscriptions, and panel-only rendering work on this event. The
integration document may remain loaded, so do not confuse panel closure with full
bridge teardown.

## Time series

Time series use a metadata registration followed by windowed binary requests. The
series appear in the Time Series panel and in floating charts pinned to the 3D view.

### Register and display series

Publish metadata under `data.series`. `replaceExisting: true` first removes series
previously registered by this integration; the default `false` merges by series ID.

```javascript
sendToHost({
  event: 'timeSeriesInfo',
  data: {
    replaceExisting: true,
    series: [
      {
        id: 'fictional-wellhead-pressure',
        name: 'Fictional wellhead pressure',
        unit: 'bar',
        xMin: 0,
        xMax: 86400,
        sampleCount: 86401,
        xAxisTitle: 'Time (s)',
        yAxisTitle: 'Pressure',
        color: '#2f80ed'
      }
    ]
  }
})

sendToHost({ event: 'displayTimeSeries' })
```

### Receive a window request

The host asks one loaded instance of the integration page that owns the series,
not always the one that published it, and charts restored from a saved or shared
view ask before you publish anything. Handle the request in every instance from
`loaded`, fetch by `seriesId` without requiring it to be published in this session,
and always answer:

```javascript
{
  event: 'getTimeSeriesData',
  data: {
    seriesId: 'fictional-wellhead-pressure',
    reqId: 'fictional-wellhead-pressure::request-001',
    xMin: 3600,
    xMax: 7200,
    sampleCount: 1200
  }
}
```

Echo `data.reqId` exactly. Never correlate time-series responses by arrival order.

### Return a transferable binary buffer

Stride 2 encodes `[x, y]` pairs. Stride 4 encodes `[x, mean, min, max]` envelopes.
The latter preserves peaks after downsampling.

```javascript
function buildFictionalPressureEnvelope(xMin, xMax, sampleCount) {
  const count = Math.max(1, Math.min(4096, Math.floor(sampleCount)))
  const samples = new Float64Array(count * 4)
  const step = count === 1 ? 0 : (xMax - xMin) / (count - 1)

  for (let index = 0; index < count; index += 1) {
    const x = xMin + index * step
    const mean = 145 + Math.sin(x / 900) * 4
    const spread = 0.8 + Math.abs(Math.cos(x / 600))
    const offset = index * 4

    samples[offset] = x
    samples[offset + 1] = mean
    samples[offset + 2] = mean - spread
    samples[offset + 3] = mean + spread
  }

  return samples.buffer
}

function handleTimeSeriesRequest(message) {
  if (
    message.event !== 'getTimeSeriesData' ||
    !message.data ||
    typeof message.data !== 'object'
  ) {
    return
  }

  const { seriesId, reqId, xMin, xMax, sampleCount } = message.data
  if (typeof reqId !== 'string') {
    return
  }

  const hasSamples =
    seriesId === 'fictional-wellhead-pressure' &&
    Number.isFinite(xMin) &&
    Number.isFinite(xMax) &&
    Number.isFinite(sampleCount) &&
    sampleCount > 0
  // An unanswered request leaves the chart waiting: send an empty buffer instead.
  const buffer = hasSamples
    ? buildFictionalPressureEnvelope(xMin, xMax, sampleCount)
    : new ArrayBuffer(0)
  sendToHost(
    {
      event: 'timeSeriesData',
      data: {
        reqId,
        buffer,
        stride: 4
      }
    },
    [buffer]
  )
}
```

Transfer the `ArrayBuffer` instead of copying it. The integration must not reuse a
transferred buffer because its local instance becomes detached. Validate request
numbers and cap generated samples to a documented local limit; this sample uses
4096 to prevent an untrusted request from allocating an arbitrarily large buffer.
Only the window that received the request may answer it; the host ignores a reply
from another window.

### Time-series windows

In Operate, show published series in a floating chart over the 3D view, with a
line to the equipment, resource or point it is about:

```javascript
sendToHost({
  event: 'showTimeSeriesWindow',
  data: {
    id: 'fictional-pump-p-42',
    seriesIds: ['fictional-wellhead-pressure'],
    anchor: { kind: 'floc', tag: 'Plant::Area::P-42' },
    title: 'Pump P-42'
  }
})
```

- `data.id` is your chart ID, 1 to 120 characters. A new ID opens a new window;
  an existing one updates its series, anchor and title where the user placed it.
  A 3D view holds at most 16 charts from all integrations, stacked ones included:
  past that a new ID is refused, but existing ones can still be updated.
- `data.seriesIds` lists 1 to 8 series already published with `timeSeriesInfo` by
  the same integration page. `data.title` is optional, 1 to 120 characters, and
  defaults to the series names.
- `data.anchor` is `{ kind: 'floc', tag }`, `{ kind: 'resource', type: 'stagedAsset', id }`,
  `{ kind: 'world', x, y, z }` in project coordinates, or
  `{ kind: 'geographic', latitude, longitude, z }` in WGS84, where `z` defaults to 0.
  A FLOC matches equipment and model parts whose full tag or last `::` or `>>`
  segment equals `tag`, ignoring case, and the line points at the centre of all
  matches: give a qualified tag or a resource anchor to pin one piece of equipment.
- The direct reply is `{ event: 'showTimeSeriesWindow', success: true, chart }`, with
  `chart` holding `id`, `title`, `seriesIds`, `anchor` and `windowId`, or
  `success: false` with an `error`. Outside Operate every request is refused.
- `closeTimeSeriesWindow` with `data.id` removes a chart and replies `id`.
  `listTimeSeriesWindows` replies `charts`; charts the user stacked share a `windowId`.

The host owns the windows: users move, resize, stack and detach them, and can move
single series of a chart to other windows. It stays one chart for the integration:
an update keeps each series in its window and adds new ones to the first, a close
removes them all, and the list has it once, with the first `windowId`. The user's
view keeps them across reloads, and a shared view captures them as they were when
shared. Charts belong to the integration page (its tab, or one dynamic page) that
showed them, so its pop-out or another instance lists and manages the same charts,
never another integration's. An integration that owns a chart stays loaded, shown or
not, and must answer `getTimeSeriesData` from `loaded`.

## Validation checklist

- Submit and clear search; stale results and progress disappear.
- Return the same equipment tag from two sources with different case and spacing.
  Check one match in All on a merging host, the original rows in each source tab,
  and correct action routing after expanding a late match.
- Match a plain tag against a local hierarchy. Verify that a parent segment
  alone does not match and that two local objects sharing a leaf stay selectable.
- Keep a document whose filename matches a pump tag separate from the pump.
- Verify ordinary click selects a linked resource without moving the camera.
- Verify keyboard Enter/Space on a row follows ordinary-click behavior.
- Verify an inline button sends exactly one `operationSearchAction` and no row click.
- Verify double-click sends exactly one `operationSearchDoubleClick`, does not repeat
  the legacy row action, and focuses linked graph resources.
- Test stable IDs for parent and child results across refreshed result sets.
- Test unknown or incomplete Font Awesome action descriptors are ignored safely.
- Test filter and context-menu actions are routed only to the contributing instance.
- Test a context-menu action both with and without geographic coordinates.
- Test dynamic and standard panel opening, panel closure cleanup, and pop-out routing.
- Test time-series request correlation, stride 2 and stride 4 decoding, timeout/error
  behavior, and transferred-buffer ownership.
- Reload Operate with a chart shown and check that the chart fills before the
  integration publishes its series again; an unknown series gets an empty buffer.
- Publish a series from one instance, such as a background copy, and check that
  another instance answers the chart's `getTimeSeriesData`.
- Test two instances of the same integration so their results, filters, actions,
  and menus cannot cross-route.
