> **Moved.** This guard is now `abacus` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# abacus

**Quantities validated before a cart is priced — the negative-amount business-logic flaw proven blocked both ways in CI.**

Not every vulnerability is an injection. A checkout that sums `price x quantity`
without checking the quantity has a business-logic hole: submit a line with a
**negative** quantity and the total drops — an attacker adds
`{item: giftcard, qty: -5}` to credit themselves or zero the charge. Fractional,
boolean or absurdly large quantities cause their own damage. `abacus` shows the
total **going negative**, then shows validation rejecting the bad line — on every
push.

```
price_unsafe([{book,1},{giftcard,-5}])          ─► total = 1200 - 25000 = -23800  → SELF-CREDIT (the risk)
price_safe(  same cart)                          ─► InvalidQuantity                → REJECTED
price_safe(  qty = 0 / 2.5 / True / 10000)       ─► InvalidQuantity                → REJECTED
price_safe(  [{book,2},{pen,3}])                 ─► 2400 + 450 = 2850              → OK
```

## How it works

[`abacus.py`](abacus.py):

- **`price_safe(cart, prices, max_qty)`** — before any arithmetic, each line's
  quantity must be a real integer (rejecting `bool`, which is an `int` subclass,
  and floats), strictly positive, and within `max_qty`. Only then is the line
  priced. A bad line raises `InvalidQuantity`.
- **`price_unsafe`** — totals whatever is sent, included only to demonstrate the
  abuse in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_qty.sh
```

Expected tail:

```
 abacus negative quantity: 8 passed, 0 failed
```

## Layout

```
abacus.py            price_safe (validated) + price_unsafe (the demo)
tests/test_abacus.py the two-way proof (negative total demonstrated, then rejected; benign cart prices correctly)
tests/run_qty.sh     runs it in a pinned Python image
.github/workflows/   CI: the negative-quantity proof + shellcheck
```

## Limits (what this does and does not prove)

- **Validate on the server, from the catalog.** Quantities *and* prices must be
  checked server-side; never trust a price sent by the client, and look item
  prices up from your own catalog (as `abacus` does) rather than accepting a
  `price` field.
- **Business logic needs its own tests.** This is the quantity case; the same
  discipline applies to coupons (stacking, reuse), currency rounding, refund
  amounts and inventory. Each rule deserves a two-way test like this one.
- **Bound the aggregate too.** Per-line `max_qty` is not a cap on the whole
  order; also bound total items, total amount, and per-customer limits where the
  domain needs it.
- **`price_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
