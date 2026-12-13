# Content Editing in the Web Studio

`cr-admin-web` ("Studio web") edits the same content tables as Crystalline Rift Studio (the Unity
editor), through the same REST routes, from a browser. Every content type — items, creatures,
quests, dialogues, abilities, loot tables, spawners, and the rest — is described once, as a
**resource descriptor**, and two generic screens (a list, a detail/edit form) render whatever that
descriptor declares. A descriptor is a `.ts` file: a zod schema (the shape and the validation), a
table of columns for the list, and a `FieldMeta[]` that says how each field should be edited. Adding
a field to an existing resource, or a whole new resource, is almost never a new UI component — see
[For Developers](05-developer-guide.md).

This page covers the parts every resource shares: the form, the list, and the catalogue of editor
kinds a designer meets while filling one in. For the three content types with their own authoring
rules, see [Dialogue Editing](02-dialogue-editing.md), [Item Editing](03-item-editing.md), and
[Quest Editing](04-quest-editing.md).

## The detail / edit form

A resource's detail screen has a header (**← Back**, the title, record actions such as Duplicate or
Delete), a scrolling body, and a **pinned footer** that never scrolls out of view holding the save
state, **Cancel**, and **Save**.

- **Sections.** Fields are grouped by the descriptor's `group` into labelled sections with a
  divider between them. Within a section, fields sit in a two-column grid; a field whose editor is
  inherently block-shaped (`rows`, `object`, `map`, `textarea`, `typedParams`, a multi-reference
  chip list, or any field switched to raw JSON) spans both columns instead of sharing a row.
- **Validation summary.** A failed Save does not just redden fields — a summary panel above the
  footer lists every failing leaf by path (`Entries › #2 › Quantity — At least one.`). Each line is
  a button: clicking it scrolls to and focuses the actual invalid control, however deeply nested.
  (A failing field inside a *folded* row card is a known gap — the jump lands on the card, not the
  unfolded cell; unfold the row by hand to see it.)
- **Advanced tab.** Next to **Form** is an **Advanced** tab: the whole record as raw JSON, still
  validated against the same schema. It exists for two reasons — a value the structured editors
  cannot represent (a legacy or hand-written blob; see [Item Editing](03-item-editing.md) for the
  common case), and a quick multi-field edit an experienced operator would rather type than click
  through. Switching back to Form is disabled while the JSON does not parse.
- **Per-field raw-JSON toggle.** Independent of the Advanced tab, every `object`, `rows`, and `map`
  field has its own small "Raw JSON" toggle beside its label, off by default, so one stubborn field
  can be hand-edited without leaving the structured form for everything else. The toggle back to the
  structured editor is disabled while that field's text does not parse.
- **Read-only mode.** A descriptor with no `save` (and no `syncAll`) renders the same layout with a
  **Read-only** pill, every control inert, and **Close** instead of Save. A field with no editable
  control in this mode (because there is nothing to edit) shows its value as a definition list,
  table, or chip row — never raw JSON punctuation.
- **Round trip, by construction.** Opening a record and saving it with no edits sends back exactly
  what was loaded: objects and rows are copied, never rebuilt, so a member no editor covers survives
  unchanged. A cleared control stores `null` for a schema-nullable member, removes the key for a
  schema-optional member, and `""` / `0` otherwise — matching whatever shape the server itself
  writes. Enum selects always list the zod enum's own values; a stored value outside them renders as
  `value (unknown)` and is never silently rewritten.

## List screens

Every resource's list page shows a count pill that follows the active filter (`1 of 500`), a filter
box you can jump to by pressing **`/`** anywhere on the page and clear with **Escape** or an inline
✕, and a primary **+ New** button (hidden for a read-only descriptor). Two distinct empty states:
**no rows at all** ("No creatures yet." + *Create the first one*) and **no rows match the filter**
("No creatures match “x”." + *Clear filter*) — so an empty catalogue and an over-narrow search read
differently. Table rows open their detail screen on click or **Enter**.

## The editor kinds

A descriptor's `FieldMeta` (top level) or `RowColumn` (inside a `rows`/`object` field) names a
`kind`; `ResourceForm` and `RowsEditor` pick the control. Most of a descriptor's fields need no
`kind` at all — `fieldsFromSchema` infers one from the zod shape (a deep object → `object`, an array
of objects → `rows`, an enum → `select`) and the descriptor only overrides what needs a label,
reference target, or visibility rule.

| Kind | Renders | Notes |
|---|---|---|
| `text` / `number` / `boolean` / `textarea` | A plain input | `number` takes `min`/`max`/`step`, enforced in the browser the same way zod enforces them server-side |
| `select` | A dropdown over a zod enum's own values | Never hand-typed for an enum member — leave `kind` off and the options derive automatically |
| `reference` | `ReferencePicker`: a searchable dropdown over another resource | Leads with the operator's last 5 picks for that target, links **Open ⟶** to the picked row's own detail screen in a new tab, and prints the stored key under the chosen name. `multiple: true` edits an array of keys as removable chips. Clear stores the schema's blank (`null` if nullable, else `""`). A stored key the catalogue does not carry renders as `key (not found)` and is kept, not swapped. |
| `siblingRef` | `SiblingRefSelect`: a dropdown over the ids of *another array in the same record* | Reads that array live from the open form, so a node added a moment ago is already pickable. Used for a dialogue node's `next`, a document's `entry`, and similar in-record links. An id the sibling list no longer carries shows as `id (not found)`. |
| `assetKey` | `AssetKeyPicker`: a text field with the Addressables catalogue (`GET /api/v1/game-assets`) as suggestions | Free text stays allowed — content is often authored before the asset exists — but a key outside the catalogue is flagged "not in the asset catalogue — still stored." |
| `rows` | `RowsEditor`: one card per array element | Add, remove (confirms when the row has content), reorder by drag or **Alt+↑/↓** (focus follows the row), duplicate, and collapse to a one-line `summary` template. Columns are given explicitly or inferred from the row's zod schema. |
| `object` | `ObjectEditor`: a collapsible card | Controls inferred from the nested zod object schema, refined by a `fields` override list given relative to the object. |
| `map` | `MapEditor`: a `Record<string,string>` | Known keys (`mapKeys`, or `mapKeysBy` keyed off a sibling column) render as labelled fields above a free-form key/value row list for anything else; unknown keys are preserved. |
| `flags` | `FlagsEditor`: a bitmask integer as one labelled checkbox per bit | `options` name the bits; a `0` entry reads as "none"; a bit the descriptor does not name is kept, never dropped, on save. |
| `typedParams` | A sub-form chosen by a sibling discriminator field | How an item's `effectParameters`/`triggerParameters` are edited — see [Item Editing](03-item-editing.md). |
| `typedMeta` (row column only) | The same idea, one row-column cell at a time | How a quest objective's/reward's `metadata` is (not yet) edited — see [Quest Editing](04-quest-editing.md). |
| `json` | A plain JSON textarea with the parse error shown inline | The fallback for a shape with no structured control, and for any string the typed editors above cannot represent. |

See `cr-admin-web/src/components/editors/README.md` for the field-by-field API (`FieldMeta`,
`RowColumn`, `ReferenceTarget`, `SiblingRef`, `MapKeySpec`) that a descriptor writes against.

## System -> Game Config

Admin-only page with the global **Roaming spawners** switch (flips every spawner between Ambush and Roaming). It is not a content resource: it reads and writes `app_config` through `/api/v1/admin/app-config`. Details in [Roaming Encounters](?page=unity/43-roaming-encounters).

## Demo hold

> Status: built 2026-12-12 on `feature/demo-hold` (cr-admin-web #53); not merged or deployed. Component tests only: the pages have not been opened against a live server yet. Server side: [Demo Hold and Account Tags](?page=backend/34-demo-hold-and-account-tags).

**System -> Accounts: Tags.** Each row shows its tags as chips in a **Tags** column, and has a **Tags** button. The dialog "Tags for <account>" lists the live tags with who granted each, when and why, and a **Remove** button per tag. Below it: a tag box, a `full-game` shortcut (shown when the account lacks it), and a required **Reason** ("Recorded in the admin action log beside your account"). **Add tag** and **Remove** stay disabled until a reason is typed and the tag list has loaded. If the tag list cannot be read, the dialog says so with a **Retry** button instead of showing "no tags". The tag is trimmed and lower-cased; a tag that is not 1 to 64 lower-case letters, digits, colons or hyphens shows an error and cannot be added.

**System -> Game Config: Demo hold card.** Unlike the other settings on the page, this card saves only on its **Save** button. Fields: the **Demo hold** switch (its help line says how many accounts have `full-game`), **Allowed regions** and **Allowed quest lines** as comma-separated lists, and the **Return location** (a wagon stop key). Turning the switch on and pressing Save first refetches the count and asks "Turn on the demo hold?": "Every account without the full-game tag will be limited to the opening area. N accounts have full-game." with **Cancel** and **Turn on**. A 400 from the server (for example unknown region keys, which it names) shows under the fields; other failures show a toast. If another operator changes the settings while you have no unsaved edits, the form reloads their values.

## System -> Accounts: Trainers dialog (2026-10-24)

Each row on System -> Accounts has a **Trainers** button beside Merge into... (disabled when the row has no account id). It opens a dialog "Trainers for <account>" listing that account's player characters from the admin dossier (name, short id, currency; NPC identities are not listed).

- **Show** closes the dialog and deep-links to Live Ops -> Players with that trainer focused (`/live/players?account=<id>&trainer=<id>`).
- **Delete** needs the `admin` scope (hidden otherwise). It opens a reason dialog (reason required, destructive style) and calls `DELETE /api/v1/admin/players/{accountId}/trainers/{trainerId}`; the action is audited as `DeleteTrainer`. Success toasts "Deleted <name>" and refreshes the list.
- **404** toasts "Already gone" and refetches. **409 `trainer-has-open-listings`** keeps the reason dialog open with the server's sentence and an "Open Live Ops -> Market" link: remove the listing there, then delete again.

Route, audit and guard details: [Moderation](?page=backend/18-moderation).

## Conflicts (409)

Resources whose server rows carry a `row_version` (dialogues, quests and quest areas) send `expectedRowVersion` on save and delete.
`ResourceDetail` turns a `row-version-conflict` 409 into the conflict dialog (`ConflictDialog`: Compare, Reload, Overwrite
theirs, Recreate) and a `requirement_cycle` 400 into a loop message. A resource opts in by carrying `rowVersion` in its type
and calling `withExpectedRowVersion` in its upsert (`src/api/rowVersion.ts`; the 409 parser is `src/api/conflicts.ts`).
See [Optimistic Concurrency](../backend/28-optimistic-concurrency.md).

## Trainers and NPCs: P1a fields (2026-10-18)

The NPC/trainer editor gains the type option **Healer** (4), a **Loss allowed** toggle (group Trainer battle: a loss to this trainer is scripted and does not white out) and a **Region key** field (group Region: a Healer only heals in that region). Both also appear as list columns. Save sends `lossAllowed` and `regionKey`: null keeps the stored value, `""` clears the region. See [NPC System](../backend/02-npc-system.md#healers-and-heal-at-p1a).
