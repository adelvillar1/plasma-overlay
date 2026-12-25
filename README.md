# overlay

Use when a 2D screen needs HUD/label declutter, rectangle or point hit
testing, and click-versus-drag classification — with the caller supplying
priority ranks instead of any app vocabulary.

Status: **v0.1.0** (Blood 0.0.19). Pure library, depends on `geom` only; no
services, failures, or traps.

## Contract

All items live in `namespace overlay`. `RectItem.rect` is a `geom.Rect` in
minimum-corner form; convert a centred label anchor with
`geom.Rect.new(cx - w / 2.0, cy - h / 2.0, w, h)` before calling.

### Public types

- `RectItem { pub id: u64, pub rect: geom.Rect, pub priority: i32 }` —
  `@derive(Copy)` rectangle candidate. Higher `priority` wins.
- `PointItem { pub id: u64, pub x: f64, pub y: f64, pub radius: f64,
  pub priority: i32 }` — `@derive(Copy)` point target with a drawn hit radius
  and injected rank.

### Functions and constants

| Signature | Meaning |
| --- | --- |
| `RectItem.new(id: u64, rect: geom.Rect, priority: i32) -> RectItem` | Build a rectangle candidate. |
| `PointItem.new(id: u64, x: f64, y: f64, radius: f64, priority: i32) -> PointItem` | Build a point target. |
| `declutter(items: [RectItem], obstacles: [geom.Rect], pad: f64) -> Vec<u64>` | Greedy keep pass: ids of placed items in placement order. |
| `hit_box(items: [RectItem], x: f64, y: f64) -> Option<u64>` | Topmost rectangle containing `(x, y)`, or `.None`. |
| `pick_point(items: [PointItem], x: f64, y: f64) -> Option<u64>` | Id of the point target picked at `(x, y)`, or `.None`. |
| `is_click(dx: f64, dy: f64, ms: f64) -> bool` | Click vs drag test using the reference distance/duration limits. |
| `pub const MAX_CLICK_DISTANCE: f64 = 6.0` | Maximum pointer travel accepted by `is_click`. |
| `pub const MAX_CLICK_MS: f64 = 400.0` | Maximum press duration accepted by `is_click`. |

### Exact rules

- **`declutter` order**: priority descending (larger first), then rectangle
  centre `y` ascending, then centre `x` ascending, then earlier input. Walk
  that order and keep an item only if its rectangle collides (with `pad`)
  with neither any obstacle nor any previously kept rectangle. Returns kept
  ids in that placement order. Obstacles block every priority.
- **Collision with `pad`** mirrors the reference `intersects(a, b, pad)`
  exactly: collide when `a.x < b.x + b.w + pad`, `b.x < a.x + a.w + pad`,
  `a.y < b.y + b.h + pad`, and `b.y < a.y + a.h + pad`. This is a gap
  tolerance on the right/bottom edges of each rectangle, not a symmetric
  per-side expansion; exact touching at the threshold does not collide
  (strict `<`), `pad` may be zero, negative, or fractional, and empty/zero
  extent rectangles follow the same inequalities (a zero-width rect inside
  another can collide).
- **`hit_box`**: closed `geom.Rect.contains` test (edges and degenerate rects
  count). Highest priority wins; equal priorities resolve to the later input
  item (painted on top).
- **`pick_point`**: candidate when `hypot(px - x, py - y) <= radius`
  (boundary included); score `priority * 1_000_000.0 + (radius - distance)`;
  strictly highest score wins, exact ties keep the earlier input item.
- **`is_click`**: `hypot(dx, dy) <= 6.0 && ms >= 0.0 && ms <= 400.0`.

### Guarantees

- Pure and total: no `needs { ... }`, no `fails { ... }`, no panics, no I/O,
  no allocation beyond returned `Vec`s. Every function returns for every
  input.
- Priorities are ordinary `i32` values injected by the caller; negative,
  zero, and large values are valid ranks with no enum or label table baked
  into the library.
- Finite rects/points produce deterministic results independent of input
  order except where the documented tie-breaks say otherwise. NaN inputs
  compare false in predicates and never crash; sorting with NaN coordinates
  is deterministic but not meaningful.
- `is_click` accepts distance exactly 6 and duration exactly 0 or 400;
  `pick_point` accepts a point exactly on the radius boundary.

### Explicit limits

- **Single-threaded, O(n²)** in the worst case: declutter uses stable
  insertion sort and scans kept rectangles/obstacles linearly; intended for
  per-frame label/HUD counts, not millions of rectangles.
- **`pick_point` score bleed**: the 1e6 scale means radii/distances differing
  by more than 1_000_000 units can outweigh a one-step priority difference;
  within normal screen ranges priority dominates. This mirrors the reference
  score rather than a lexicographic rank.
- **No rect serialization/union, no clipping, no occlusion depth, no label
  text measurement or layout.** `hit_box` uses one rule for all rectangles;
  there is no per-kind exemption.
- **Non-finite coordinates** are not sanitized; predicates return false for
  NaN comparisons and arithmetic propagates NaN/Infinity.
- **No async/streaming state**: stateless functions, caller owns ordering and
  storage.

## Non-goals

Rendering, DOM/event wiring, camera projection, text measurement, label
animation, collision resolution (items are dropped, never moved), spatial
indexing for huge scenes, physics, and app-specific kind/priority tables.

## Named second consumer

A chart-annotation or tactical-map editor can reuse `overlay` with its own
priority numbers: `declutter` drops colliding marker labels around toolbars
supplied as `geom.Rect` obstacles, `hit_box` selects the frontmost annotation
box, and `pick_point`/`is_click` separate marker clicks from pan drags. It
needs no sky or planet vocabulary.

## Runnable Example

Exact body of the `readme example` test in `tests/overlay_tests.blood`:

```sh
blood test . -k "readme example"
```

```blood
test "readme example" {
    let items = [
        RectItem.new(1, geom.Rect.new(0.0, 0.0, 40.0, 20.0), 2),
        RectItem.new(2, geom.Rect.new(10.0, 5.0, 40.0, 20.0), 5),
        RectItem.new(3, geom.Rect.new(200.0, 0.0, 40.0, 20.0), 1)
    ]
    let obstacles = [geom.Rect.new(300.0, 0.0, 50.0, 50.0)]
    let kept = declutter(items, obstacles, 2.0)
    let want: [u64; 2] = [2, 3]
    assert same_ids(kept.view_of(), want)
    if hit_box(items, 12.0, 6.0) is .Some(id) {
        assert id == 2
    } else {
        assert false
    }
    let targets = [
        PointItem.new(10, 100.0, 100.0, 12.0, 3),
        PointItem.new(11, 100.0, 100.0, 30.0, 1),
        PointItem.new(12, 300.0, 300.0, 8.0, 4)
    ]
    assert pick_point(targets, 100.0, 100.0) == .Some(10)
    assert pick_point(targets, 400.0, 400.0).is_none()
    assert is_click(6.0, 0.0, 400.0) && !is_click(6.0, 0.0, 401.0)
}
```

## Testing

```sh
blood check .    # ok: check
blood test .     # fixture tables + hand/property cases
blood lint .    # ok: 0 lint findings
```

`tests/overlay_tests.blood` reads the committed fixture tables under
`tests/fixtures/` (`declutter.tsv`, `pick_point.tsv`, `is_click.tsv`),
generated by running the original skiesabove TypeScript functions, and adds
hand-checked cases for disjoint ordering, overlap priority, obstacle blocking,
strict pad thresholds, box hit ties, point boundaries/ties/negatives, and
click thresholds. Provenance and regeneration details are in
`tests/fixtures/NOTES.md`.
