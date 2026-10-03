# Custom widgets and portable packages

G12 adds custom HTML/CSS/JavaScript widgets, configurable settings and portable
overlay/widget packages. Use a build containing [G12 (PR #16)](https://github.com/TechDaddyKB/tdsblive/pull/16);
the original MVP v0.1.0 release predates these features. Full StreamElements
compatibility remains separate G13 work.

## Create your first custom widget

1. Open Visual Overlay Editor and create or select an overlay.
2. Choose **Add custom**, then select the new widget.
3. Use the **HTML**, **CSS**, **JavaScript** and **Settings JSON** tabs. Monaco
   loads locally, without a CDN.
4. For settings, enter a JSON field array and click **Apply settings schema**.
   Fill in the resulting controls; their values become `SBX.getConfig()`.
5. Enter comma-separated **Subscribed event types**. Review the source and
   enable only the necessary **Explicit permissions**. A subscription alone
   does not grant chat, financial or raw-data access.
6. Choose referenced media in **Widget assets**, save, check Editor save status
   and test in Preview. For audio/video, grant **audio** and enable preview audio.
7. Add the copied overlay URL to OBS and verify actual rendering and audible
   playback. A browser preview or audio meter alone does not prove sound.

See [Overlays and alerts](Overlays-and-Alerts) for canvas and OBS setup.

A minimal HTML body for the examples below is:

```html
<div id="message">Custom widget</div>
```

In Settings JSON, apply this field array, then enter a Label value:

```json
[
  { "key": "label", "label": "Label", "type": "text" }
]
```

## Authoring and settings

Add **custom** in the visual editor. Local, lazily loaded Monaco edits HTML,
CSS, JavaScript and a Settings JSON array without a CDN. Version-1 manifests
include a semantic `packageVersion`, author, source, fields, configured values,
subscriptions, explicit permissions, exact HTTPS domains and declared asset IDs.
Existing overlay revisions preserve custom source and configuration.

Fields use `{ "key": "label", "label": "Label", "type": "text" }` entries;
values live separately in `config`. The G11 typed renderer handles all field
types. Group nesting is limited to four levels, with at most 100 unique keys.
Subscriptions accept canonical names, arbitrary available/future event names,
or `*`. Discovery offers current Streamer.bot native names; normalization may
map these to canonical names, so choose the canonical type shown in the event
inspector for normalized events. Neither subscriptions nor discovery grant
permission to run bot actions.

## Execution and API

Each visible custom widget owns an `allow-scripts` iframe with an opaque origin,
no same-origin/top-navigation/popup/form grants and a fresh frame capability.
Its trusted renderer runs custom JavaScript in a dedicated worker with a
LinkeDOM virtual `document` and `window`. The browser compiles the custom program
inside a dedicated blob worker; the sandbox does not grant `eval`, `Function`
or `unsafe-eval`. HTML script tags/event attributes, links, nested frames,
objects and unauthorized media are removed. Direct
browser DOM access is intentionally unavailable. Custom code uses virtual DOM
methods such as `getElementById`, `querySelector`, `textContent`, `innerHTML`
and DOM event listeners; the renderer preserves unchanged media nodes during
updates. Click/input/change listeners on elements with IDs are mediated back
to the virtual DOM. Layout measurements, browser navigation, real Window APIs,
external script imports and direct media `.play()` are unsupported. This is
a security boundary, not a full browser/StreamElements compatibility claim.

```javascript
window.addEventListener('sbx:load', event => {
  document.getElementById('message').textContent = event.detail.config.label ?? 'Custom widget';
});
SBX.on('chat.message', event => {
  document.getElementById('message').textContent = event.message?.text ?? '';
});
const config = SBX.getConfig();
const session = SBX.getSession(); // connected and preview; no tokens or ledger
// Requires the storage permission.
(async () => {
  const state = await SBX.store.get();
  await SBX.store.set({ count: (state.count ?? 0) + 1 });
})().catch(() => {
  document.getElementById('message').textContent = 'Widget storage unavailable';
});
```

Top-level `await` requires an async function. `SBX.on` returns an unsubscribe
function. `sbx:load`, `sbx:event`, `sbx:session`, and `sbx:config` lifecycle
events carry `detail`. `SBX.render(html)` replaces the virtual body. Storage
promises reject descriptively on denied permission, busy/unavailable storage,
invalid values or timeout. State is one JSON object per overlay/widget identity,
limited to 32 KiB; setting it replaces the previous object. Production and
preview stores are separate. State survives process restart and full backup
restore, but is deliberately excluded from portable packages. New/copied/
imported widget identities get independent stores.

## Capabilities and networking

All custom permissions default off:

| Permission | Granted capability |
| --- | --- |
| `chat` | Receive subscribed chat events |
| `financial` | Receive support/financial events and monetary/support facts |
| `raw` | Receive recursively credential-redacted raw event fields |
| `storage` | Read/write this widget's scoped persistent object |
| `audio` | Render declared audio/video media; silent preview still removes this grant |
| `network` | HTTPS fetch/images/media to explicitly named domains, subject to media permission |

Networking defaults disabled by CSP in both frame and inherited blob worker.
Exact lowercase DNS names only: no wildcards, ports, IP literals, localhost or
local/internal suffixes. There are no external script origins. The worker has
no frame navigation API; sanitized HTML cannot navigate the frame either. This
avoids the self-navigation gap in iframe-only CSP implementations. Explicit
network grants permit data transmission to those domains; review widget code
before granting them. The application origin and privileged endpoints are
never automatically added to the network allowlist.

Declared assets are fetched by the parent through authenticated headers and
passed as bounded data URLs that work in opaque frames. Use an asset ID as an image/audio/video `src`, or
`sbx-asset:ASSET_ID` in CSS URLs. Tokens, cookies, CSRF values and host credential
configuration are not sent to the worker or its source document. The parent
validates exact frame identity, opaque origin, fresh capability, operation,
payload size and current storage permission. It rejects sibling/spoofed/stale
messages. Declared media data is bounded to 64 MiB per widget. Rendering is bounded to 128 KiB/2,000 elements and worker messages to
60/second; storage permits at most eight concurrent requests.

## Portable containers

**Export overlay** creates `.sbxoverlay`; **Export selected widget** creates
`.sbxwidget`. **Import portable package** imports a full overlay as a new overlay,
or appends a widget to the selected overlay. Widget IDs and group IDs are remapped
on import, with group relationships retained. Custom permissions/network grants
are disabled on import; review source and opt into each capability explicitly.

ZIP containers include `manifest.json`, `widgets/UUID.json`, referenced
`assets/SHA256`, and `overlay.json` for overlay packages. Format version is 1;
unknown versions are rejected. Packages exclude widget state, revisions, access
tokens, integration credentials and application configuration. Credential-bearing
JSON and known sensitive values are rejected, as are rooted filesystem path
values. Do not put credentials into custom code/configuration.

Admission validates the whole archive before persisting objects: at most 32 MiB
compressed, 64 MiB expanded, 512 entries, 20 MiB per asset and 2 MiB per JSON
member. Streaming reads verify actual expanded lengths. Traversal, absolute
member paths, backslashes, drive paths, symlinks, duplicate/case-colliding names,
unexpected members, unresolved assets, invalid MIME/signatures, modified asset
hashes and contradictory widget definitions are rejected. Nothing is extracted
using archive-supplied filesystem paths. Asset admission reuses the application's
SVG/font/license checks. A late import conflict can leave unreferenced,
content-addressed asset metadata; no overlay is overwritten and retry is safe.

## Verified behavior

2026-10-03: focused real-browser qualification passes local Monaco model editing,
opaque frame/worker execution, blocked network/parent/navigation/cookie access,
arbitrary available-event delivery, preview-isolated persisted state, spoof
rejection and both package UI round-trips. Actual-process restart and backup
restore pass custom code/state restoration with the overlay browser reconnecting.
Local backend admission/storage/package tests pass. Source `416db6f` passes
Windows run [37104260203](https://github.com/TechDaddyKB/tdsblive/actions/runs/37104260203),
including native portable/installed EXE recovery, 482 backend tests without skips,
201 frontend tests and the Sonar quality gate (80.7% new-code coverage).
CodeQL passes. Actual OBS renders owned custom text, persisted state, image and
playing video; actual host restart/backup restore retain custom code and state.
Prior OBS state is restored and owned sources/hosts removed. The operator confirms the owned OBS tone was heard, closing the sound gate.
Documentation checkpoint `c86b45d` also passes Windows CI run 37105481853,
SonarQube and CodeQL. G12 is Complete; the implementation plan records the
acceptance evidence.

## Which export should I use?

| Need | Use | What moves |
| --- | --- | --- |
| Share or reuse a complete layout | **Export overlay** (`.sbxoverlay`) | Overlay settings, widgets, custom code and referenced assets |
| Add one widget to another layout | **Export selected widget** (`.sbxwidget`) | Selected widget settings/code and referenced assets |
| Recover saved data and persistent widget state | Full backup/restore | Saved application data, custom code and widget state; credentials are retained separately |

Save before exporting. For a widget import, select the destination overlay first.
An overlay import creates a new overlay; it does not overwrite your existing one.
Imported widgets have fresh IDs and empty stores. Review their code and re-enable
each permission deliberately. Preview state is separate from production state.
See [Backup and recovery](Backup-and-Recovery) for full backup instructions.

## Common problems

- **No events:** check subscriptions, canonical event names and the matching
  chat/financial/raw grants. Discovery lists native bot names that may normalize
  to different canonical names. Preview events reach preview viewers only.
- **No media or sound:** declare the asset under Widget assets, use its ID in
  `src`, grant audio for audio/video, and enable preview audio when previewing.
  Then check the actual OBS source and its audio routing. Direct `.play()` is unsupported.
- **Storage denied or empty:** grant storage; check whether you are in preview
  or production. Importing/copying creates a new identity and an independent store.
- **External request blocked:** grant network and list the exact lowercase DNS
  domain without a scheme, port or wildcard. This does not allow external scripts.
- **JavaScript failed:** review syntax and use the supported virtual DOM/SBX APIs.
  Wrap asynchronous code in an async function; top-level await is unsupported.
- **Export failed:** save changes, remove credentials and absolute paths, and
  check referenced assets and package limits.
- **Import failed:** select an overlay for `.sbxwidget`, keep the correct filename
  extension, and check manifest version, assets, archive entries and size limits.

Developer contracts: [G12 reference](https://github.com/TechDaddyKB/tdsblive/blob/main/docs/g12-custom-widgets.md).
