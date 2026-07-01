# Apply: Cart drawer + editorial page — sync / flicker / race hardening
- slug: cart-sync-hardening
- date: 2026-07-01
- status: applied

## Changes

### `smart-cart-drawer.liquid`
- **Request id at enqueue time (#1):** `enqueue()` now allocates `++this._reqId`
  synchronously and passes the id into the op; `changeRequest(key, qty, id)` and
  `refresh(id)` take the id (refresh self-allocates on the error path). `flush`,
  `removeItem`, `addItem`, `addFromForm` all go through `enqueue((id) => …)`. A
  queued edit now advances `_reqId`, so a stale in-flight response fails the
  `settled` gate and is dropped — no 3→2→3 repaint bounce.
- **Lifecycle-safe listeners (#2):** split `bindEvents` into `bindLocal` (element
  click delegation, guarded once via `this._bound`) and `bindDocument` /
  `unbindDocument` (all `rebuy:*`, global opener click, add-to-cart `submit`).
  Added `disconnectedCallback` that unbinds document listeners, removes the
  keydown handler, clears the rebuy timer, and releases the body scroll lock.
- **Coalesced Rebuy refresh (#4):** `_onRebuyRefresh` debounces bursts into one
  trailing `refresh` (~120ms).
- **Smooth removal + optimistic empty (#3):** `removeItem` collapses row
  height/padding (reflow-forced) alongside the opacity fade; `.scd-removing` gets
  `overflow:hidden` and the `.scd-item` transition now animates height/padding.
  Flips `[scd-empty]` on when the optimistic count hits 0.
- **Optimistic compare-at subtotal (#5):** added `data-compare-price` to each line
  row; `paintTotals` sums `compare × qty` and updates/removes the subtotal
  `.scd-was`. Subtotal now written via `innerHTML`.
- **Tightened `/cart` opener + Q2 routing (#6):** `_onDocClick` resolves the
  link's pathname and only intercepts an exact cart path (`/cart` or root-aware
  `…/cart`) or explicit `[data-cart-drawer-open]`; still skips in-drawer links,
  modifier/middle clicks, and `[data-no-drawer]`. The "View all items in cart"
  CTA (inside the drawer) navigates to the editorial page; other `/cart` links
  open the drawer; `/account/cart`-style links are no longer hijacked.
- **A11y (#7):** `open(opener)` records the trigger and restores focus on
  `close()`; `_onKey` adds a Tab focus-trap (`trapFocus`) within the panel.
- **Money format (#8):** `data-money-format` emitted quote-safe but tag-intact
  (`| replace: '"','&#34;'`); optimistic subtotal via `innerHTML`. Backward
  compatible with plain `${{amount}}`.

### `smart-cart-editorial-page.liquid`
- **Request id at enqueue time (#9):** same `enqueue`/`changeRequest`/`refresh`
  refactor as the drawer.
- **Smooth removal + optimistic empty (#10):** height-collapse on `.sce-removing`
  + transition; added a `cartCount()` helper; flips `[sce-empty]` at count 0.
- **Optimistic compare-at subtotal (#11):** `data-compare-price` on rows +
  `.sce-value .sce-was` update in `paintTotals`; subtotal via `innerHTML`.
- **Money format (#12):** same quote-safe attribute + `innerHTML` treatment.

### `customcode-tiered-announcement.liquid`
- No change (already self-heals off `cart:updated` and exposes `updateBar()`).

## Verification
- `node --check` on all three extracted `{%- raw -%}` JS blocks → **OK** (3/3).
- `grep` confirms `bindEvents` fully removed; `++this._reqId` now only in
  `enqueue` + the `refresh` error-path fallback (both files); `cartCount` defined
  once per file → **pass**.
- `applyCart` region-cherry-picking unchanged (still only `[data-cart-items]` +
  `[data-cart-foot]` / `[data-order-summary]`; Rebuy slot + tiered bar untouched)
  → **pass** (visual read).
- Runtime/behavioral checks (throttled-network flicker, theme-editor reconnect,
  removal animation, Rebuy coalescing, focus trap, Q2 link routing, totals
  parity) require a live Shopify store — **not run here** (no store/preview in
  this repo). Listed in proposal for manual QA.

## Deviations from proposal
- The optional money-format step (8/12) **was applied** rather than deferred: the
  change is backward compatible with plain `${{amount}}` formats and needs no
  store inspection, so there was no reason to gate it. If undesired it reverts
  independently (one attribute + the `textContent`→`innerHTML` swaps).
- Editorial `[sce-empty]` has no CSS consumer today, so its optimistic toggle is
  a no-op visually (kept for parity with the existing `applyCart` behavior).
