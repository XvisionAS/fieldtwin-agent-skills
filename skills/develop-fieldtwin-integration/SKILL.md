---
name: develop-fieldtwin-integration
description: Develop, debug, test, and review FieldTwin integrations. Use for FieldTwin API v1.10/v2.0, resource schemas and metadata, manifests and Account Settings, iframe/pop-out postMessage and JWTs, deployment headers and Tilt/Kubernetes debugging, processing services, Operate search, time-series charts and shared views, system highlighting, integration settings, automations, and webhooks.
license: ISC
metadata:
  author: FutureOn AS
  version: "0.19.0"
---

# Develop FieldTwin integrations

Read only the reference needed for the task. Use the [documentation map](references/documentation-map.md)
for other topics and the [integration guide](integration/README.md) for host examples.
The target release's public contract takes precedence. For a protocol change, update both sides,
document compatibility, and test the changed exchange.

On first use in a task, run `node <skill-dir>/scripts/check-update.mjs`. If it finds a newer
release, tell the user the installed and available versions and the update command for
their installer. Continue if the check is unavailable. Install updates only on request.

## REST API

1. Use the trusted `loaded.backendUrl` (including its base path), `APIVersion`, scope, and current
   bearer JWT. Account Settings may provide a JWT without project API context.
2. Use the [API catalog](references/api-attributes.md) to discover the exact method and path,
   then require one match with `--exact-path`. For v2 stream writes, also query the exact
   stream, resource, and method. Read only the fields you need.
3. Identify where each input comes from and verify its location, scope, type, format, optionality,
   defaults, and constraints. Encode only after choosing the right identifier or value. If the
   catalog omits a required detail, check the matching release's docs or source. Surface any
   unresolved input before issuing the request.
4. For v1.10 metadata definitions, use the REST row's `metaDatumId` or the host `getResources`
   row's `id`. If you have only `definitionId`, use the
   [definitions collection](references/backend-api-v1.10.md#read-metadata-for-a-selection).
5. Follow the [API request and error rules](references/backend-api.md) and
   [batch contract](references/backend-api-batch.md) when applicable. Verify permissions,
   readiness, response status and media type, and empty bodies.
6. To move existing v1.x calls to v2.0, use `upgrade-fieldtwin-integration` and its endpoint
   mapping. Never translate a v1.10 path or payload by naming symmetry. FieldTwin 9.0 still
   reports v1.10 in `loaded`, so v2.0 is a deliberate configuration choice. In v2.0 a `200` is
   not proof of effect: an unknown query key filters a stream GET, and an unknown type or field
   in a batch body is dropped, so read writes back.

## Browser integration

- [Bridge](references/bridge-and-api.md): register before document load. Accept `loaded` only
  from the allowlisted exact origin and expected parent or opener. Pin both. Keep the JWT in
  memory, replace it on `tokenRefresh`, and remove listeners and cancel requests at teardown.
- [Message catalog](references/postmessage-attributes.md): query by direction, event, and
  variant for exact field placement, instance targeting, and correlation. Keep selection and
  camera focus independent. A repeated `select` with the same items must not leave a half-loaded view.
- For [Operation Search](references/operation-mode.md#matching-equipment-across-sources),
  put aliases for one piece of equipment in the result's `tags`. A document or survey
  can reference equipment through `modelLink.tags` on supported hosts without joining
  the equipment row. Keep the original result IDs and actions.
- For [time-series charts in Operate](references/operation-mode.md#time-series-windows),
  publish series with `timeSeriesInfo`, then pin a floating chart with `showTimeSeriesWindow`.
  Saved and shared views restore charts, so answer every `getTimeSeriesData` from `loaded`,
  in every instance.
- [Manifest and loading](references/manifest-and-loading.md): follow iframe and pop-out
  response-header requirements. Use [security and testing](references/security-and-testing.md)
  for credential handling, malformed inputs, and real host verification.
- For hosted static deployments, use `create-fieldtwin-integration` and
  `scripts/ft-integrations.mjs`. Deploy through the CLI and use the browser for sign-in.
- A static integration needs no backend for a remote API key or its settings. FieldTwin stores
  the key and makes the call, from a request described with `url`, `method`, `query`, `headers`
  and one of `json`, `form`, `multipart` or `body`. Before writing a settings page or remote API
  call, read that skill's `references/integration-secrets.md`.

## Test in FieldTwin

Whenever a FieldTwin instance and a browser tool are available, test in the real application
before reporting the work done. Unit tests and a page opened on its own do not prove the bridge.

- Open a project the user names, open the integration's tab, and exercise what was built or
  changed: the load, a selection, each API call, and the pop-out when it matters.
- Let the user sign in themselves. Never ask for or type a password.
- Read the console and network errors, fix them, and test again.
- Change project data only when the test needs it and the user agrees.
- If it cannot be tested this way, say so and give the user the steps to check it.

Report in plain words first: what changed for the user, how to see it in FieldTwin, and what they
or an admin still have to do. Then list the checks run and any release-specific compatibility
limits. When something fails, say what it means and the next step.
