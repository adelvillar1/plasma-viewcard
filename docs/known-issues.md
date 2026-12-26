# Known issues

## Burn-down status (2026-12-26)

Totals: **11 KI rows (KI-1..KI-11) — 1 fixed, 10 accepted/documented, 0 open**
(reviewed at the v0.1.1 build: 15/15 tests pass cache-free headless, fresh
workspace copy; `blood check .` ok). All remaining items are deliberate
boundaries or documented contracts of the v0.1.x API.

### Open (0)

None.

### Fixed (1)

- **KI-11** — `draw_shell` centred-panel contract: the v0.1.0 shell omitted the
  right/bottom Fill spacers and left the deferred container ends to function
  exit, so a panel in a larger window aligned to the bottom-right corner
  (1280×880: panel at 180,50 instead of 90,25) while headless click tests
  passed because they probe relative rects. v0.1.1 ends the panel and middle
  row explicitly, adds `<key>_right` and `<key>_bottom` spacers, and pins the
  90/25 centred rect in the click-routing test.

### Verified / resolved by investigation (0)

None.

### Accepted / documented (10)

- **KI-1** — `pkg/ui` v0.0.19 `View.on_click` attaches to the last declared
  node, not the last closed container; `click_row`/`click_cell` encode the
  container-first attach order and forbid trailing attachment.
- **KI-2** — Pill width is a byte-length estimate (`12 + bytes*6.8`), no text
  measurement/shaping, single-line only.
- **KI-3** — `draw_shell` requires `Msg: std.Clone` (close message attached to
  both scrim and Escape); `click_*`/`chip`/`close_button` avoid the bound.
- **KI-4** — Callout layout is screen-space and preserves caller input order;
  callers project, sort by priority and supply chrome rectangles.
- **KI-5** — Fixed marker sizes, 6 leader dashes and 10 candidate slots
  (constants); styles and slot-rule fields are configurable but geometry
  counts are not.
- **KI-6** — Node key conventions are derived (`<shell.key>_scrim/_center/_middle/_panel`
  `<key>_<i>` segmented cells, `<key>_<i>_…` callout nodes).
- **KI-7** — Headless tests verify hit routing/messages and geometry, not
  painted pixels or live-window chrome; app captures cover rendering.
- **KI-8** — Collision padding uses the reference one-sided gap tolerance
  (`callout_box_hit`), not symmetric expansion; chrome uses the same through
  `overlay.declutter`.
- **KI-9** — `draw_callouts` expects panel-local canvas coordinates and
  pre-placed `PlacedCallout` values; it never recomputes layout at draw time.
- **KI-10** — One modal per root: `draw_shell` is a full-viewport overlay and
  does not coordinate with other modals/pickers.

| ID | Found | Severity | What breaks | Where | How found |
| --- | --- | --- | --- | --- | --- |
| KI-1 | 2026-12-26 | High | **Accepted (encoded fix).** `ui.View.on_click` targets `last_scoped_node` (last declared node), so attaching after a container block targets its last child leaf (audit measured 13.9×10.6 px code leaf / 5.4×12.3 px chevron) and cell/row centres fall through to an `on_input` surface beneath. `click_row`/`click_cell` open the container and call `v.on_click(msg)` as the first statement; headless tests click each control centre, corner and child leaf and assert the exact container message, never a surface passthrough. | `src/shell.blood` (`click_row`, `click_cell`), README `ui.on_click` rule, `tests/viewcard_tests.blood` | `~/.hermes/cache/scratch/sky-views-probe/FINDINGS.md` Part A; harness tests |
| KI-2 | 2026-12-26 | Medium | **Accepted.** `callout_pill_width` is `rule.text_pad + name.len()*rule.char_w` (bytes, not glyphs/font metrics); very long or non-ASCII names can under/over-estimate the pill box, and pills are single-line. Hoisted verbatim from the app layout for parity; callers keep names short and can tune `char_w`/`text_pad`. | `src/viewcard.blood` (`callout_pill_width`), README Limits | API review / hoist source |
| KI-3 | 2026-12-26 | Low | **Accepted.** `draw_shell<Msg: std.Clone>` clones `close_msg` for the scrim click and Escape key. Concrete message enums (including ones with `str`/`Vec` fields) satisfy `std.Clone` structurally; unbounded generic `Msg` requires the bound. Other helpers pass messages once (`move msg`). | `src/shell.blood` (`draw_shell`) | Compiler convention checks during build |
| KI-4 | 2026-12-26 | Medium | **Accepted.** `layout_callouts` does no projection, priority sort or window chrome discovery: it processes `projected` in input order, carries `pri` unchanged, and uses only caller-supplied `ChromeRect`s. Labels under chrome not listed are not culled. | `src/callout.blood` (`layout_callouts`, `candidate_fits`), README Limits | Design boundary (hoisted `layout_labels` contract) |
| KI-5 | 2026-12-26 | Low | **Accepted.** Marker diameters (`MARKER_*`), leader segments (`LEADER_SEGMENTS=6`, `LEADER_W=1.5`) and candidate count (10) are fixed constants matching the reference. `CalloutStyles` changes colours/fonts/radii; `SlotRule` changes geometry fields but not the count of slots or dash segments. | `src/callout.blood`, README Contract/Limits | Scope v0.1.0 |
| KI-6 | 2026-12-26 | Low | **Accepted.** Node ids are derived from caller keys: shell `<key>_scrim`, `<key>_center`, `<key>_middle`, `<key>_panel`; segmented cells `<key>_<i>`; chips `<key>_hint`; callouts `<key>_<i>_…`. Callers referencing ids in tests/harness must use these conventions. | `src/shell.blood` (`draw_shell`, `segmented`), `src/callout.blood` (`draw_callouts`) | Implementation / tests |
| KI-7 | 2026-12-26 | Low | **Accepted.** Verification is headless `ui.Scene` + `FakeShell` + `OutlineText`: it proves rect layout, hit routing and emitted message sequences, not painted pixels, hover colours, font rasterisation or live window chrome. Visual checks stay with the consuming app and captive golden captures. | `tests/viewcard_tests.blood`, README Testing | Test design |
| KI-8 | 2026-12-26 | Low | **Accepted.** `callout_box_hit` keeps the reference one-sided gap tolerance (pad on right/bottom edges, strict `<`, edges touching at threshold do not collide), not symmetric per-side expansion; `callout_chrome_blocked` delegates to `overlay.declutter` with one candidate and the chrome rects as obstacles. Documented and fixture-tested; an asymmetric pad is intentional parity. | `src/viewcard.blood` (`callout_box_hit`, `callout_chrome_blocked`), `src/callout.blood` | Fixture tables / overlay contract |
| KI-9 | 2026-12-26 | Low | **Accepted.** Callout drawing is presentation-only: `draw_callouts` takes precomputed `PlacedCallout`s in panel-local canvas pixels and never recomputes layout; relayout is `layout_callouts` (pure) called by the app when projections/chrome change. `CalloutStyles` positions are fixed marker offsets from the anchor and pill box. | `src/callout.blood` (`draw_callouts`) | Implementation |
| KI-10 | 2026-12-26 | Low | **Accepted.** `draw_shell` emits one full-viewport overlay stack and knows nothing about other modals/pickers/cards; the app must enforce single-modal-at-a-time. The shell does not own focus trapping beyond pkg/ui's overlay hit isolation and its Escape binding. | `src/shell.blood` (`draw_shell`) | Scope v0.1.0 / app usage |
| KI-11 | 2026-12-26 | High | **Fixed in v0.1.1:** `draw_shell` omitted the right and bottom Fill spacers (deferred `v.end` kept the panel open until function exit), placing a 1100×830 panel at the bottom-right of a 1280×880 window; the app's committed view captures shifted and no longer matched. `draw_shell` now ends panel/middle explicitly and emits `<key>_right`/`<key>_bottom` spacers; the click-routing test asserts the 90,25 centred rect. | `src/shell.blood` (`draw_shell`), `tests/viewcard_tests.blood` | Skies Above Phase Stage A capture parity check |

## Testing

Fresh-cache-free copy of the whole Plasma workspace (rsync excluding `.blood` and
`.git`), then inside `viewcard/`:

```sh
blood check .                              # ok: check
BLOOD_NO_VERDICT_CACHE=1 blood test .      # 15/15 passed (listed=0 picked=15 executed=15)
```

Fixture provenance and regeneration: `tests/fixtures/NOTES.md`.
