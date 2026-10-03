# Advanced editor and widgets

G11 adds grouped canvas editing, Event List, Goal Bar and Progress Bar. These
features are merged into the project through [PR #15](https://github.com/TechDaddyKB/tdsblive/pull/15).
Use a build containing that change; an older MVP package may not include them.
Local HTTP remains supported without a certificate.

## Select and group layers

1. Open **Visual Overlay Editor** and select your overlay.
2. Select a layer on the canvas or in **Layers**. Shift/Ctrl-click to add or
   remove layers from the selection, or press Ctrl+A to select all.
3. Use **Group selection** to make the selected layers act together.
4. Move, rotate or resize the selection. Group resizing scales member sizes
   and their relative positions. Rotation uses the selection's center.
5. Use **Ungroup selection** when you want to edit the members separately.

Selecting one group member selects its whole group. Groups are flat: regrouping
merges selected groups rather than creating nested groups. Canvas groups are
separate from alert queue groups.

## Arrange a layout

Use the controls above the canvas to align, distribute, rotate, resize, lock,
hide and change the order of selected layers. Alignment treats a group as one
unit and preserves the spacing between its members. One selected unit aligns
against the canvas; several align against their shared bounds. Distribution
requires at least three independent layers or groups.

Front/back controls change which layer appears over another. A hidden layer
does not render. A locked selection cannot move, rotate, resize, regroup,
delete or change its order; unlock it with the selection lock control first.
Operations that would exceed the supported canvas geometry are rejected.

Grid visibility and 10-pixel snapping have separate controls. Zoom ranges from
10% to 200%. Turn on **Pan canvas**, or drag with the middle mouse button, to
scroll the viewport. Panning and zooming do not change overlay positions.

## Keyboard shortcuts

Shortcuts apply while working with the canvas, rather than typing in a field.

| Shortcut | Action |
|---|---|
| Ctrl+A | Select all layers |
| Ctrl+C / Ctrl+V | Copy / paste using the editor's local clipboard |
| Ctrl+D | Duplicate selection |
| Ctrl+G / Ctrl+Shift+G | Group / ungroup selection |
| Arrow keys | Move selection one pixel |
| Shift+arrow keys | Move selection ten pixels |
| Delete | Delete unlocked selection |
| Ctrl+Z | Undo |
| Ctrl+Shift+Z or Ctrl+Y | Redo |

Copied groups receive independent IDs, so editing a copy does not change its
original. A canvas is limited to 100 widgets; a paste exceeding that limit is
rejected.

## Event List

Add **Event List**, then select it to configure its properties:

- Choose event types and platforms, and optionally ignore specified users.
  An empty platform selection includes all platforms; `*` includes all event types.
- Set the number of entries, newest/oldest order, display duration and font.
- Set a text template using `{user}`, `{type}`, `{platform}` and `{message}`.
  Templates display escaped text, so they do not execute HTML or JavaScript.

Event List displays up to 100 entries. The runtime and reconnect history are
bounded to the newest 500 events. An older matching event outside that window
will not reappear after reconnect. Repeated event IDs are deduplicated, and
transient entries expire using their received timestamp.

Live history includes only events matching visible Event List widgets. Preview
events are temporary, do not enter live history and do not replay alerts. Use
the isolated preview workflow in [Overlays and alerts](Overlays-and-Alerts) to
test a layout.

## Goal Bar and Progress Bar

Both bar types support the same settings:

1. Add **Goal Bar** or **Progress Bar**, then select it.
2. Choose a manual value or a supporter ledger total in USD.
3. Set the target, label, colors and horizontal/vertical orientation.
4. Choose whether to show the value and percentage, then save.

For example, a manual value of 25 with a target of 50 displays 50%. A ledger
total of $12.50 against a $100 target displays 12.5%. Fill stops at 100%, while
the displayed value can show an amount above the target.

Ledger bars use the existing financial period, platform, support-kind and
minimum-supporter filters. Unvalued and gated amounts are excluded; estimate
warnings remain visible. Review [Supporter totals](Supporter-Totals) when a
value differs from your expectation. Preview does not read production totals.

## Settings, saving and recovery

The new widget properties use typed text, numeric, slider, checkbox, choice,
color, font, asset, duration and grouped controls. Event/action/user choices
depend on the caller's available integrations. Previously configured IDs remain
visible when an integration is disconnected. Settings buttons do not
automatically dispatch live actions.

Changes use the existing autosave, version conflict and revision history flow.
Check **Editor save status** and use **Save now** before closing. Undo/redo
handles committed editing operations. Groups, transforms and advanced widget
settings are saved and included in [backup and recovery](Backup-and-Recovery).

## OBS and current scope

Use **Copy OBS URL** and match the Browser Source size to your canvas. All
widgets share one reconnecting connection, and the runtime excludes editor and
settings UI code. Invisible widgets do not subscribe. Overlay-scoped access
does not expose privileged event history or raw/monetary event payloads.

G11 qualification included actual OBS transparent rendering, video, live
updates, host reconnect, backup restore and operator-confirmed audible tones.
Native Windows CI separately verified the portable and installed EXE, recovery,
reinstall and uninstall. Those checks do not replace testing your own streaming
PC and OBS audio routing.

Existing Alert Box, Combined Chat, donor widgets, Latest Supporter and media
widgets remain available. Custom HTML/CSS/JS authoring, local Monaco editing and portable overlay/widget
packages are delivered in G12. See [Custom widgets and portable packages](Custom-Widgets-and-Portable-Packages)
for authoring, permissions, persistent state and import/export.

See the [G11 implementation and acceptance evidence](https://github.com/TechDaddyKB/tdsblive/blob/main/docs/implementation-plan.md#g11)
and [developer capability reference](https://github.com/TechDaddyKB/tdsblive/blob/main/docs/g11-advanced-editor.md).
