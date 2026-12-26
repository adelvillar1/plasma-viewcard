# viewcard

Use when a Blood `pkg/ui` app needs a generic modal view-card toolkit —
scrim/backdrop-close shell, centred fixed panel, corner absolute positioning,
key/value info rows, segmented control, chips, clickable rows/cells with the
correct `on_click` attach order, or a screen-space callout overlay (anchor
markers, leaders, pills, chrome culling, candidate-slot declutter).

Status: **v0.1.0** (Blood 0.0.19, macOS arm64). Adapter library over `ui`
(`Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks:
["blood_ui_live_relayout_cb"] }`), `geom` and `overlay` (pure layout uses
`geom` types and `overlay.declutter` for chrome collisions). No app or domain
vocabulary: callers supply all messages, tags, geometry, copy and styles.
No `needs { … }`, no `fails { … }`, no traps.

## Contract

All items live in `namespace viewcard`. Message type `Msg` is supplied by the
caller (any concrete type satisfies `std.Clone` structurally; `draw_shell`
requires the `std.Clone` bound because the close message is attached to both
the scrim and the Escape key). `ui.Style` values passed to helpers are
interned inside the helper; `ui.StyleId` is frame-scoped and never stored.

### Modal shell and helpers (`src/shell.blood`)

| Signature | Meaning |
| --- | --- |
| `Shell.new(key: str, panel_w: f32, panel_h: f32, scrim: ui.Color, panel_style: ui.Style) -> Shell` | Build the shell config. `Shell { pub key: str, pub panel_w: f32, pub panel_h: f32, pub scrim: ui.Color, pub panel_style: ui.Style }`. |
| `draw_shell<Msg: std.Clone>(mut v: ui.View<Msg>, shell: Shell, move close_msg: Msg, body: \|mut ui.View<Msg>\| -> ())` | Root overlay stack keyed `shell.key`: full-fill scrim rect (`on_click(close_msg)`, `decorative`, no focus) inside an `overlay: true, blocks_input: true` stack; centred fixed panel (`shell.key` + `_center`/`_middle`/`_panel`, overlay + block-input + `clip_children`); `.Escape` sends `close_msg`; `body` is drawn inside the panel. Call as a direct child of the root stack/zstack. |
| `corner_pad(corner: Corner, insets: ui.Insets) -> ui.Insets` | Pure inset mapping for a corner (see below). |
| `corner_justify(corner: Corner) -> ui.Justify` / `corner_align(corner: Corner) -> ui.Align` | Pure axis mapping (Start for top/start, End for bottom/end). |
| `corner<Msg>(mut v: ui.View<Msg>, key: str, corner: Corner, insets: ui.Insets, body: \|mut ui.View<Msg>\| -> ())` | Full-fill absolute-position wrapper (`Box.pad` + justify/align) inside a fixed panel; non-interactive (no handler, no style → never a hit target). Insets: `TopStart` uses `left`/`top`; `TopEnd` uses `right`/`top`; `BottomStart` uses `left`/`bottom`; `BottomEnd` uses `right`/`bottom`. |
| `close_style() -> ui.Style` | Neutral dark close-button surface (bg 10,14,22 @0.85, hover 0.14 white, ink 238,234,224, hairline border, radius 7, 15 pt medium font). |
| `close_button<Msg>(mut v: ui.View<Msg>, key: str, move msg: Msg)` | 28×28 “✕” `button_box` with `close_style()`. |
| `close_button_styled<Msg>(mut v: ui.View<Msg>, key: str, move msg: Msg, style: ui.Style)` | 28×28 “✕” with caller style. |
| `panel<Msg>(mut v: ui.View<Msg>, key: str, w: f32, style: ui.Style, body: \|mut ui.View<Msg>\| -> ())` | Fixed-width hug-height column (`gap: 3.0`) with caller surface style (bg/border/radius/pad). |
| `KvWidths.new(key_w: f32, src_w: f32) -> KvWidths` | `KvWidths { pub key_w: f32, pub src_w: f32 }` — fixed key and source column widths for `kv_row`. |
| `KvStyles.new(key: ui.Style, value: ui.Style, source: ui.Style) -> KvStyles` | `KvStyles { pub key: ui.Style, pub value: ui.Style, pub source: ui.Style }`. |
| `kv_row<Msg>(mut v: ui.View<Msg>, key: str, k: str, val: str, src: str, widths: KvWidths, styles: KvStyles)` | Fill-width row (`gap: 4.0`, align Start) with text leaves keyed `k` (fixed `key_w`), `v` (Fill), `s` (fixed `src_w`). |
| `section<Msg>(mut v: ui.View<Msg>, key: str, label: str, style: ui.Style)` | Styled section-label text leaf. |
| `SegmentedStyles.new(base: ui.Style, on: ui.Style) -> SegmentedStyles` | `SegmentedStyles { pub base: ui.Style, pub on: ui.Style, pub gap: f32 = 4.0 }`. |
| `segmented<Msg>(mut v: ui.View<Msg>, key: str, items: [str], selected: u64, pick: \|u64\| -> Msg, styles: SegmentedStyles)` | Hug-width row (`gap = styles.gap`, align Center) of `button_box` cells keyed `<key>_<i>`; the cell at index `selected` uses `styles.on`, others `styles.base`; cell `i` sends `pick(i)`. |
| `ChipStyles.new(off: ui.Style, on: ui.Style) -> ChipStyles` | `ChipStyles { pub off: ui.Style, pub on: ui.Style }`. |
| `chip<Msg>(mut v: ui.View<Msg>, key: str, label: str, on: bool, move msg: Msg, styles: ChipStyles)` | Hug-width chip button using `on`/`off` style; sends `msg`. |
| `chips_row<Msg>(mut v: ui.View<Msg>, key: str, hint: str, hint_style: ui.Style, body: \|mut ui.View<Msg>\| -> ())` | Hug-width centred row (`gap: 5.0`); optional hint text keyed `<key>_hint` when `hint` is non-empty, then `body` (typically `chip` calls). |
| `ClickStyles.new(rest: ui.Style, selected: ui.Style) -> ClickStyles` | `ClickStyles { pub rest: ui.Style, pub selected: ui.Style }`. |
| `click_row<Msg>(mut v: ui.View<Msg>, key: str, box: ui.Box, move msg: Msg, selected: bool, styles: ClickStyles, body: \|mut ui.View<Msg>\| -> ())` | Clickable row container. **`v.on_click(msg)` is the FIRST statement inside the container block**, so the handler attaches to the container node itself; `box` layout is kept and its style replaced by `styles.selected` when selected else `styles.rest`. |
| `click_cell<Msg>(mut v: ui.View<Msg>, key: str, box: ui.Box, move msg: Msg, selected: bool, styles: ClickStyles, body: \|mut ui.View<Msg>\| -> ())` | Fixed-size cell variant of `click_row`; same container-level attach order and styling contract. |

`Corner` is `@derive(Copy, Eq, Show)` with variants `TopStart`, `TopEnd`,
`BottomStart`, `BottomEnd`.

### Callout overlay (`src/viewcard.blood`, `src/callout.blood`)

| Signature | Meaning |
| --- | --- |
| `LabelBox.new(x: f32, y: f32, w: f32, h: f32) -> LabelBox` | `LabelBox { pub x, pub y, pub w, pub h: f32 }` canvas box (`@derive(Copy, Eq, Show)`). |
| `Callout.new(name: str, cls: str, x: f32, y: f32, pri: u32) -> Callout` | `Callout { pub name: str, pub cls: str, pub x: f32, pub y: f32, pub pri: u32, pub hi: bool }` (constructor sets `hi = false`; flip the field to highlight). |
| `ChromeRect.new(x: f32, y: f32, w: f32, h: f32) -> ChromeRect` | `ChromeRect { pub x, pub y, pub w, pub h: f32 }` chrome obstacle (`@derive(Copy, Eq, Show)`). |
| `SlotRule.pill_side() -> SlotRule` | Pill-side rule: up-right pill, up-left on attempt 2. |
| `SlotRule.candidate_slots() -> SlotRule` | Ten-around candidate rule: alternates sides on odd index, blocks all projected anchors, always places `hi`. |
| `layout_callouts(projected: [Callout], chrome: [ChromeRect], rule: SlotRule) -> Vec<PlacedCallout>` | Pure layout (see rules below). |
| `callout_pill_width(name: str, rule: SlotRule) -> f32` | `rule.text_pad + byte_len(name) * rule.char_w` (default 12 + 6.8·bytes). |
| `callout_pill_box(x: f32, y: f32, name: str, left: bool, rule: SlotRule) -> LabelBox` | Up-right (`x + dx`, `y - up`) or up-left (`x - dx - w`, `y - up`) box, height `rule.pill_h`. |
| `callout_anchor_box(x: f32, y: f32) -> LabelBox` | 12×12 anchor box (`x - 6`, `y - 6`). |
| `callout_slot_box(x: f32, y: f32, name: str, slot: u64, rule: SlotRule) -> LabelBox` | Ten candidate boxes (slot mod 10): 0 `(+dx, -up)`, 1 `(-dx-w, -up)`, 2 `(+dx, +dx)`, 3 `(-dx-w, +dx)`, 4 `(+dx+12, -up-28)`, 5 `(-dx-12-w, -up-28)`, 6 `(+dx+12, +up+4)`, 7 `(-dx-12-w, +up+4)`, 8 `(+dx+4, -13)`, 9 `(-dx-4-w, -13)`. |
| `callout_slot_index(index: u64, attempt: u64, alternate_sides: bool) -> u64` | Candidate order: identity when `alternate_sides` is false; odd `index` swaps pairs 0↔1, 2↔3 … 8↔9 (attempts 0..9). |
| `callout_box_hit(a: LabelBox, b: LabelBox, pad: f32) -> bool` | Reference one-sided gap-tolerance collision: `a.x < b.x+b.w+pad && a.x+a.w+pad > b.x && a.y < b.y+b.h+pad && a.y+a.h+pad > b.y`. |
| `callout_point_in(x: f32, y: f32, b: LabelBox, pad: f32) -> bool` | Closed containment of `(x, y)` in `b` expanded by `pad` on all sides. |
| `callout_chrome_blocked(b: LabelBox, chrome: [ChromeRect], pad: f32) -> bool` | True when `b` collides with any chrome rect (delegates to `overlay.declutter` with one candidate; no chrome → false). |
| `callout_leader(kind: SlotKind, x: f32, y: f32, box: LabelBox, left: bool) -> Leader` | Leader endpoints: PillSide from `(x ∓ 2.8, y - 2.8)` to the pill’s bottom corner inset 1.5; CandidateSlots starts 2.8 px radially toward the pill centre and ends clipped to the pill edge (1.5 px inset per axis). |
| `draw_callouts<Msg>(mut v: ui.View<Msg>, key: str, placed: [PlacedCallout], styles: CalloutStyles)` | Draw leaders (6 dashes), markers, optional highlight ring, and pills inside the enclosing fixed panel (canvas pixels). Node keys `<key>_<i>_…`; no handlers (never hit targets). |

`SlotKind` is `@derive(Copy, Eq, Show)` with `PillSide` and
`CandidateSlots`. `SlotRule` fields (all `pub`): `kind: SlotKind`,
`text_pad: f32`, `char_w: f32`, `pill_h: f32`, `dx: f32`, `up: f32`,
`gap: f32`, `dot_pad: f32`, `anchor_pad: f32`, `chrome_pad: f32`,
`min_x/max_x/min_y/max_y: f32`, `block_all_anchors: bool`,
`alternate_sides: bool`, `always_place_hi: bool`. Both constructors use
`text_pad 12`, `char_w 6.8`, `pill_h 26`, `dx 14`, `up 38`, `gap 3`,
`dot_pad 5`, `anchor_pad 3`, `chrome_pad 2`, bounds
`[4..1094] × [4..824]`; `pill_side` sets `block_all_anchors=false,
alternate_sides=false, always_place_hi=true`; `candidate_slots` sets
`true/true/true`.

`Leader { pub sx, pub sy, pub tx, pub ty: f32 }` (`@derive(Copy, Eq, Show)`).
`PlacedCallout { pub name: str, pub cls: str, pub pri: u32, pub hi: bool,
pub x: f32, pub y: f32, pub box: LabelBox, pub left: bool, pub leader: Leader }`.

`CalloutStyles` fields (all `ui.Style` except the two class tags):
`pill`, `pill_alt`, `pill_ring`, `pill_hi`, `text`, `text_alt`, `text_ring`,
`text_hi`, `dot_halo`, `dot_keyline`, `dot_gap`, `dot_ink`, `dot_hi`,
`dot_ring`, `dot_ring_inner`, `leader`, `leader_ring`; plus
`ring_cls: str`, `alt_cls: str` (empty disables). `ring_cls` selects a ring
marker (outer ring + inner hole) and the `*_ring` pill/text/leader styles;
`alt_cls` selects `pill_alt`/`text_alt` (marker stays the ink dot); `hi`
overrides the pill/text with `pill_hi`/`text_hi` and adds the 14 px highlight
ring behind the marker. Marker sizes are the exported constants:
`MARKER_HI 14`, `MARKER_HALO 10.8`, `MARKER_KEYLINE 8.4`, `MARKER_GAP 6.4`,
`MARKER_INK 4.2`, `MARKER_RING 9.6`, `MARKER_RING_IN 4.4`,
`LEADER_SEGMENTS 6`, `LEADER_W 1.5`.

### `layout_callouts` rules

1. Callouts are processed in input order (the caller is expected to sort by
   its own priority; `pri` is carried through unchanged). No sorting is done.
2. An anchor whose 12×12 anchor box collides with a chrome rect (pad
   `chrome_pad`) is skipped.
3. Candidate attempts: `PillSide` tries up-right then up-left (2); for
   `CandidateSlots`, up to 10 slots in `callout_slot_index` order.
4. A candidate is accepted when its pill box is inside
   `[min_x..max_x] × [min_y..max_y]`, misses every chrome rect (pad
   `chrome_pad`), does not collide (`gap`) with a placed pill, does not
   contain any placed anchor (`dot_pad`), does not contain the current anchor
   in a placed pill in `PillSide` mode (`dot_pad`), and — when
   `block_all_anchors` is true (candidate mode) — does not contain any
   projected anchor (`anchor_pad`).
5. If no candidate fits and the callout is `hi` and `always_place_hi` is
   true, the primary candidate is used anyway (`slot 0` / up-right). Others
   are dropped.
6. `left` is the attempt side in `PillSide` mode, or
   `box centre x < anchor x` in candidate mode. A placed callout records its
   pill box, `left`, and `leader` endpoints from `callout_leader`.

### `ui.on_click` rule encoded by `click_row` / `click_cell`

`pkg/ui` v0.0.19 `View.on_click(msg)` attaches to the **last declared node**
in the current scope (`last_scoped_node`), not to the last-closed container.
After a trailing `{ … }` block that last node is the block’s **last child
leaf**, so a common `v.col("cell") { …children… }; v.on_click(msg)` pattern
puts the handler on a tiny child (e.g. a code label or `›` chevron) and
clicks on the cell/row centre fall through. `click_row` / `click_cell` open
the container and call `v.on_click(msg)` **as the first statement inside
the block**, before any child is declared, so the handler attaches to the
container node itself and the whole rect is hoverable/clickable. Callers
must not write a trailing `view.on_click` after the helper.

### Guarantees

- Pure geometry and layout functions are total, deterministic, allocation
  bounded by inputs (no services, no failures, no traps; NaN f32 coordinates
  follow ordinary IEEE comparisons).
- `corner` wrappers and `draw_callouts` nodes declare no handlers and no
  `on_input`, so headless hit testing ignores them and clicks reach controls
  beneath (pinned by tests).
- `draw_shell` always installs `overlay: true, blocks_input: true` on the root
  stack and panel, `clip_children: true` on the panel, and binds Escape and
  the scrim to `close_msg`.
- `click_row` / `click_cell` replace `box.style` with the selected/rest style
  and attach `on_click` to the container.

## Limits

- Text width for pills is the byte-length heuristic `text_pad + len·char_w`
  (no font metrics/shaping); Unicode names or wide glyphs can drift. Pill text
  never wraps; a long name produces a wide box.
- Screen-space only: callers project world→screen and supply chrome rects;
  no occlusion test against scene content or HUD outside `chrome`.
- Layout preserves input order and does not sort by `pri`; dropped labels are
  not re-tried after later labels are placed.
- Collision padding is the reference one-sided `callout_box_hit` tolerance,
  not a symmetric per-side expansion; `callout_chrome_blocked` uses the same
  predicate through `overlay.declutter`.
- Marker/leader sizes, 6 leader segments and 10 candidate slots are fixed
  constants; callers can style colours/fonts/radii but not change dash count
  or candidate positions beyond the `SlotRule` geometry fields.
- `draw_shell` requires `Msg: std.Clone` (two attachments of `close_msg`).
  `click_*`/`chip`/`close_button` take `move msg` and do not need `Clone`.
- `draw_callouts` requires `CalloutStyles` with every field supplied and
  draws positions relative to the enclosing fixed panel (window-relative
  callers add the panel origin via their projected coordinates).
- Headless tests verify hit routing/messages and layout geometry; painting,
  hover colours and real-window chrome are verified in the consuming app.
- One entry point per view: `draw_shell` is a root overlay; compositing a
  second modal at the same time is the caller's responsibility.

## Non-goals

Text editing, scrolling panels/virtual lists, focus traversal or accessibility
announcements beyond what `pkg/ui` gives `button_box`/`on_click`, animation
and transitions, 3D projection/camera math, image decoding/upload, scroll
bars, multi-line pills, leader curves, generic popovers/tooltips, theme token
systems, or any app/domain vocabulary (the library has no label kinds baked
in beyond the configurable `ring_cls`/`alt_cls` tags).

## Named second consumers

- `skiesabove-blood` `packages/sky.hud/src/picker_draw.blood` — modal shell,
  fixed panel, footer/search rows; its `res_${i}` result rows carry the same
  `on_click` attach bug and are expressible with `click_row`.
- `skiesabove-blood` `packages/sky.hud/src/card_draw.blood` — constellation
  card modal shell/corner layout/close button.
- Primary hoist source (the same repo): `packages/sky.views/src/views_draw.blood`
  and `solar_draw.blood` (title/info/readout/controls corners, segmented
  presets/tabs, chips, clickable rows, callout label overlay).

## Runnable / test-backed example

The synthetic card in `tests/viewcard_tests.blood` (`draw_synth`) is the
runnable example: a shell with a title corner (segmented control + clickable
cell), close corner, info panel (`section`, `kv_row`, `click_row`), bottom
corner chips row, a full-fill `on_input` surface, and a callout overlay drawn
last. Core shape:

```blood
let shell = Shell.new("view_overlay", 1100.0, 830.0, scrim, panel_style)
draw_shell(mut v, shell, TMsg.Close) { mut v =>
    // ... corner(.TopStart, insets) { panel / segmented / kv_row / ... }
    click_row(mut v, "row_a", ui.Box { w: .Fill, h: .Hug, gap: 4.0, align: .Center },
        TMsg.Row(7u64), false, click_styles) { mut v =>
        v.text("n", "Row A", row_text)
        v.space()
        v.text("chev", "›", row_text)
    }
    draw_callouts(mut v, "callout", placed.view_of(), callout_style_bundle)
}
```

```sh
cd ~/Projects/plasma/viewcard
blood check .
BLOOD_NO_VERDICT_CACHE=1 blood test .        # 15 tests
blood test . -k "headless click routing"     # 4 click-routing harness tests
blood test . -k "fixture table"              # 3 fixture-table tests
```

## Testing

`tests/viewcard_tests.blood` has 15 tests:

- Pure geometry: corner padding/axis mapping; pill width/box formulas; ten
  candidate slots and alternate slot order; box hit/point containment/chrome
  culling; leader endpoints; layout pill-side/candidate/chrome/bounds/collision
  rules; `hi` forced placement; layout determinism.
- Fixture tables (provenance in `tests/fixtures/NOTES.md`, regenerated by
  `python3 tests/fixtures/generate_fixtures.py`): `pill_geometry.tsv`
  (56 rows), `slot_geometry.tsv` (120 rows), `layout_cases.tsv` (9 cases with
  expected name/left/box/leader).
- Headless click harness (`ui.Scene.open(64, 1280, 880)`, `prefer(Instant)`,
  `FakeShell`, `OutlineText`, no window/GPU): draws the synthetic card and
  dispatches real Move/Down/Up at each interactive node’s centre and corner
  via `w.rect_of(id)` + `w.input_with(mut h, …, draw_synth, on_rec)`,
  asserting the exact recorded message (`Close`, `Preset(i)`, `Chip(false)`,
  `Extra`, `Row(7)`, `Cell(3)`) — never empty and never a surface
  `on_input` passthrough. Also covers scrim click → `Close`, Escape →
  `Close`, empty-panel surface input (`SurfaceDown`/`SurfaceUp`), callout
  overlay drawn on top of controls without swallowing their clicks (pill over
  row centre, anchor marker over cell centre), and two identical scenes
  producing identical rects/messages.

Known issues and dispositions: `docs/known-issues.md`.
