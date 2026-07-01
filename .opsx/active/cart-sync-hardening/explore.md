# Explore: Cart drawer + editorial page — sync / flicker / race hardening
- slug: cart-sync-hardening
- date: 2026-07-01
- status: explored

## Task
Study the cart drawer (`smart-cart-drawer.liquid`) and the cart editorial page
(`smart-cart-editorial-page.liquid`) and, from a senior-engineer lens, make the
whole thing as ironed-out as possible: buttons and background (AJAX) processes
stay in sync, no flickering, no race conditions, smooth and well optimized. The
shared free-shipping bar (`customcode-tiered-announcement.liquid`) is part of
the loop.

## Architecture (how it works today)
Both sections are hybrid Liquid + vanilla web components. First paint is
server-rendered; edits are **optimistic**, then reconciled against the
**Section Rendering API** (`/cart/change.js`, `/cart/update.js` with
`sections:[sectionId]`). Design:
- `_chain` = a single serialized promise queue so only one cart request is
  in flight at a time (avoids Shopify cart write races).
- `_pending` (key→qty) + `_timers` (key→debounce) coalesce rapid +/- clicks
  into one request (250ms drawer / 220ms editorial).
- `_reqId` / `_appliedId` + a `settled` gate decide when a server response is
  allowed to repaint, so stale mid-flight snapshots don't overwrite the UI.
- `paintTotals()` optimistically recomputes count/subtotal from
  `data-final-price × data-qty` and pings the tiered bar via `updateBar()`.
- `applyCart()` cherry-picks only regenerated regions (`[data-cart-items]`,
  `[data-cart-foot]` / `[data-order-summary]`) so the Rebuy widget and the
  tiered-bar instance keep their own lifecycle. Broadcasts `cart:updated`.
- Tiered bar also self-heals off the global `cart:updated` event.

The design intent is genuinely good; the issues below are edge/polish gaps.

## Findings (ranked)

### 1. `_reqId` gate can still flicker — id is assigned too late  [race, high]
`smart-cart-drawer.liquid:601` and `:665`, `smart-cart-editorial-page.liquid:916` & `:959`.
`++this._reqId` happens **inside** `changeRequest`/`refresh`, i.e. when the fetch
actually starts — not when the op is enqueued. Because the chain serializes,
a request that is *queued but not yet started* does NOT bump `_reqId`. So an
older in-flight response can satisfy `id === this._reqId && _pending.size === 0`
and repaint a stale snapshot.
Repro: click + (flush fires, request A in flight on a slow ~500ms connection),
click + again during A's flight, its debounce fires and queues B behind A →
A resolves → `id(1) === _reqId(1)` and pending is empty → **A repaints qty=2**,
then B repaints qty=3. User sees 3→2→3 flicker. The exact thing this machinery
is meant to prevent.
Fix direction: allocate the monotonic id at **enqueue time** (pass it into
`changeRequest`/`refresh`) so a queued op already advances `_reqId`; then the
stale response fails `id === _reqId` and is dropped.

### 2. Drawer leaks document-level listeners on reconnect  [correctness, high]
`smart-cart-drawer.liquid:454-530` (`bindEvents` in `connectedCallback`) adds
listeners to `document` (all `rebuy:*` events, the global opener-click handler,
and the `submit` add-to-cart interceptor) but there is **no
`disconnectedCallback`** and no idempotency guard. In the Shopify theme editor
(and any DOM move) the element disconnects/reconnects, so these stack up:
duplicate `refresh()` storms, multiple `open()` per click, and multiple AJAX
adds per form submit. Editorial is fine here (only binds to `this` + its own
promo form). Fix: move document listeners to named handlers, remove them in
`disconnectedCallback`, and/or guard with a `_bound` flag.

### 3. Removed rows leave a blank gap until the server repaint  [polish/flicker]
`.scd-removing` / `.sce-removing` only animate `opacity:0`
(`smart-cart-drawer.liquid:107`, `smart-cart-editorial-page.liquid:67`). The row
still occupies its full height until `applyCart` swaps innerHTML — and that swap
is gated by `settled`, so if another edit is mid-flight the empty gap lingers.
Also removing the **last** item does not flip `[scd-empty]`/footer or subtotal
optimistically; the empty state / hidden footer only appear after the round
trip. Fix direction: collapse height on remove (max-height/margin transition +
`transitionend` → detach) and/or drive the empty flag from the optimistic count.

### 4. Rebuy event burst → multiple back-to-back refreshes  [optimization]
`smart-cart-drawer.liquid:494-505` enqueues a full `refresh()` per Rebuy event.
Rebuy commonly fires several (`cart.change` + `line-item-*` + `ready`) in one
interaction, so several `/cart/update.js` round-trips + repaints queue up. Fix:
debounce/coalesce the rebuy-driven refresh into a single trailing call.

### 5. Optimistic subtotal skips the compare-at ("was") strikethrough  [polish]
`paintTotals()` updates `[data-cart-subtotal]` but never the sibling
`.scd-was` / `.sce-was` compare total, so during the optimistic window the
strike-through subtotal is stale until the server repaint. Low severity.

### 6. `shop.money_format` may contain HTML; written via `textContent`  [edge]
`CartMoney` returns the raw format string; `sub.textContent = ...`
(`smart-cart-drawer.liquid:565`, `smart-cart-editorial-page.liquid:875`). If the
store's money format includes markup (e.g. `<sup>`), the optimistic value shows
literal tags while the server-rendered `| money` value shows formatted — a brief
mismatch. Most stores use a plain format, so low priority.

### 7. Smaller polish / a11y
- Drawer dialog has `aria-modal` but no focus trap and doesn't restore focus to
  the opener on `close()` (`:533-546`).
- Body scroll lock via `document.body.style.overflow` is clobber-prone if another
  component also locks; no iOS rubber-band guard.
- Accordion first panel is inline-clamped to `max-height:600px` until JS sets the
  true `scrollHeight` (`:360`); content taller than 600px clips for one frame.
- Global opener selector `a[href$="/cart"]` also matches things like
  `/account/cart` and always hijacks the cart-page link into the drawer
  (`:509`) — confirm that's intended.
- `applyCart`'s `typeof id !== 'number'` branch is dead (all callers pass a
  number).

## Affected surface
- `smart-cart-drawer.liquid` — JS: request-id allocation, `connectedCallback`/
  new `disconnectedCallback`, `removeItem`/CSS remove transition, rebuy refresh
  debounce, optimistic empty/"was", focus handling.
- `smart-cart-editorial-page.liquid` — JS: request-id allocation, remove
  transition, optimistic empty/"was". (No document-listener leak here.)
- `customcode-tiered-announcement.liquid` — no change expected; it already
  self-heals off `cart:updated` and exposes `updateBar()`. Touch only if we
  change the totals contract.
- Shared JS contract: `window.CartMoney`, the `cart:updated` event, and the
  `data-*` hooks (`data-cart-items`, `data-cart-foot`, `data-order-summary`,
  `data-cart-count`, `data-cart-subtotal`, `data-qty`, `data-final-price`).

## Risks & edge cases
- All JS lives inside `{%- raw -%}` blocks; edits must stay inside raw and not
  reintroduce Liquid `{{ }}` that Liquid would try to parse.
- The `settled`/id gate is subtle — changing id timing must preserve the
  "trailing request always repaints, stale ones drop" invariant (add a repro
  before/after).
- Don't break the deliberate region-cherry-picking in `applyCart` (must never
  replace the Rebuy slot or the tiered-bar instance).
- Two `CartMoney` definitions are intentionally duplicated + guarded (each
  section must stand alone if the other isn't on the page); keep that.
- These are standalone section files (no theme repo here), so no build/deploy
  step to run — verification is by reasoning + manual QA in a store.

## Open questions
1. Scope: do you want the full pass (items 1–7) or just the correctness/race
   trio (1, 2, 3)? Recommend at least 1–4.
2. Is the global "any /cart link opens the drawer" behavior intended, or should
   the actual cart-page link still navigate to the editorial page?
3. Is there a live store / preview to QA against, or is this reason-only?
