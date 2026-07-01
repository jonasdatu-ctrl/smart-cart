# Proposal: Cart drawer + editorial page — sync / flicker / race hardening
- slug: cart-sync-hardening
- date: 2026-07-01
- status: proposed

## Approach
In-place hardening of the two section files plus small CSS, no new files, and
**no change to the public API or the `data-*` / `cart:updated` / `CartMoney`
contract** the tiered bar and Rebuy rely on. Full pass over findings 1–7 from
`explore.md`. The tiered announcement snippet stays untouched (it already
self-heals off `cart:updated` and exposes `updateBar()`).

Decision on your Q2: **keep `/cart` links opening the drawer, and let the
"View all items in cart" button reach the editorial page.** That button is the
drawer's primary CTA in `view_cart` mode — it lives *inside* `smart-cart-drawer`
and the opener handler already skips in-drawer links, so it navigates to `/cart`
(the editorial template) while every other `/cart` link opens the drawer. We
just tighten the opener so it matches the cart path precisely and honors a
`data-no-drawer` escape hatch; no behavior change needed for the CTA itself.

## Options considered
- **A — Edit both section files in place (recommended):** smallest blast radius,
  each section stays standalone (works whether or not the other is on the page),
  keeps the intentional duplicated `CartMoney`. All fixes are localized to the
  two `{%- raw -%}` JS blocks + a few CSS rules.
- B — Extract shared JS into one common snippet to dedupe: cleaner in theory but
  changes the load model, couples the two sections, and risks one section
  breaking when the other isn't rendered. Rejected for now.

## Steps

### Drawer — `smart-cart-drawer.liquid`
1. **Request id at enqueue time (fixes flicker/race #1).** Allocate the
   monotonic id inside `enqueue()` (synchronously, at call time) and pass it into
   the op: `enqueue(fn)` → `const id = ++this._reqId; …then(() => fn(id))`.
   Change `changeRequest(key, qty)` → `changeRequest(key, qty, id)` and
   `refresh()` → `refresh(id)` (allocate its own id if called without one, for
   the error path). Update `flush`, `removeItem`, `addItem`, and the rebuy
   handler to go through `enqueue((id) => …)`. Net effect: a queued-but-not-yet-
   started edit already advances `_reqId`, so a stale in-flight response fails
   the `id === this._reqId` gate and is dropped instead of repainting.
2. **Lifecycle-safe listeners (fixes leak #2).** Split binding: element-level
   delegated click + first-paint init run once behind a `this._bound` guard;
   the three `document`-level groups (all `rebuy:*`, the global opener click, the
   add-to-cart `submit` interceptor) become named bound handlers added in
   `connectedCallback` and removed in a new `disconnectedCallback` (which also
   releases the body scroll lock). Prevents duplicate refresh storms / double
   AJAX-adds when the theme editor reconnects the element.
3. **Coalesce Rebuy refreshes (#4).** The rebuy handler sets a ~120ms trailing
   timer that enqueues a single `refresh`, so a burst of Rebuy events collapses
   into one `/cart/update.js` round-trip instead of several.
4. **Smooth removal + no blank gap (#3).** `removeItem` captures the row height,
   forces a reflow, then collapses height/padding to 0 alongside the existing
   opacity fade; add the matching transition + `overflow:hidden` to
   `.scd-removing` in CSS. Server repaint replaces the node afterward. Drive
   `[scd-empty]` on only when the optimistic count reaches 0 (never off
   optimistically, to avoid a flash); the empty message still comes from the
   fast, non-debounced repaint.
5. **Optimistic compare-at subtotal (#5).** Add `data-compare-price` to each line
   row in Liquid; in `paintTotals` sum `compare × qty` and update the subtotal
   `.scd-was` text, removing it when compare ≤ subtotal (server repaint re-adds
   it if needed). Keeps the strikethrough from going stale mid-edit.
6. **Tighten the `/cart` opener + honor `view_cart` CTA (your Q2).** Replace the
   broad `a[href$="/cart"]` match with a handler that resolves the link's
   pathname and only intercepts an exact cart path (`/cart` or `/cart?…`,
   root-aware), still skipping in-drawer links, modifier/middle clicks, and any
   `[data-no-drawer]`. This preserves "View all items in cart" → editorial page
   while every other `/cart` link opens the drawer, and stops false matches like
   `/account/cart`.
7. **A11y / polish (#7).** On `open()` record `document.activeElement`, focus the
   close button, and add a lightweight Tab focus-trap within the panel; on
   `close()` restore focus to the opener. Raise the accordion pre-JS `max-height`
   fallback so tall first-panels don't clip for a frame (JS still sets the exact
   `scrollHeight`).
8. **(Optional) HTML money formats (#6).** If the store's `shop.money_format`
   contains markup, write the optimistic subtotal via `innerHTML` and emit the
   format attribute quote-safe but tag-intact. Gated: skip if the store uses a
   plain `${{amount}}` format. Will confirm before doing this one.

### Editorial page — `smart-cart-editorial-page.liquid`
9. **Request id at enqueue time (#1).** Same refactor as step 1 (this file has no
   document-listener leak, so no step-2 equivalent needed).
10. **Smooth removal + no blank gap (#3).** Same height-collapse treatment on
    `.sce-removing`; toggle `[sce-empty]` on at optimistic count 0.
11. **Optimistic compare-at subtotal (#5).** `data-compare-price` on rows +
    `.sce-was` update in `paintTotals`, mirroring step 5.
12. **(Optional) HTML money formats (#6).** Same gated treatment as step 8.

### Shared / sanity
13. Re-read both `{%- raw -%}` blocks to confirm no `{{ }}` leaked outside raw,
    the `data-*` hooks and `cart:updated`/`updateBar` contract are unchanged, and
    `applyCart` still cherry-picks only `[data-cart-items]` + `[data-cart-foot]` /
    `[data-order-summary]` (never the Rebuy slot or tiered-bar instance).

## Verification
- **Flicker/race (#1):** with network throttled to ~Slow 3G, rapid +/- on a line
  and a second edit during an in-flight request — count/qty/subtotal must settle
  monotonically with no 3→2→3 bounce; only the trailing response repaints.
- **Listener leak (#2):** in the theme editor, toggle/refresh the section a few
  times, then click add-to-cart once → exactly one add, one drawer open, one
  refresh (check Network + console).
- **Removal (#3):** remove a middle line → row collapses smoothly, no leftover
  gap; remove the last line → footer/summary hide immediately, empty state shows
  on the (fast) repaint.
- **Rebuy (#4):** trigger a Rebuy cart change → a single `/cart/update.js`, one
  repaint.
- **Q2 routing (#6-opener):** a header/mini `/cart` link opens the drawer; the
  drawer's "View all items in cart" button navigates to the editorial `/cart`
  page; `/account`-style links are unaffected.
- **Totals parity:** after every edit the optimistic subtotal (incl. strikethrough)
  matches the server-rendered `| money` value; free-shipping bar fill/message
  track the same total in both surfaces.
- **A11y (#7):** open drawer → focus lands on close, Tab stays trapped, Esc/close
  returns focus to the opener.

## Rollback
- All changes are contained to the two section files (+ their inline CSS). Revert
  with `git checkout -- smart-cart-drawer.liquid smart-cart-editorial-page.liquid`
  (or a full `git revert` of the apply commit). No schema keys are renamed and no
  new settings/blocks are required, so existing section instances keep working.
- The optional money-format step (8/12) is independently revertable and will only
  be applied with explicit confirmation.
```

## Open confirmations before apply
1. OK to proceed with the full pass (steps 1–13), treating the HTML-money-format
   step (8/12) as optional pending a check of the store's money format?
2. Any objection to adding a `data-no-drawer` escape hatch as the supported way to
   force a `/cart` link to navigate instead of opening the drawer?
