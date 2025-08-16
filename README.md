# PATCH v7 — Balance & PnL display
Adds an account line every loop:
```
[ACCOUNT] equity=$..., cash=$..., bp=$..., dayPnL=$...
```
- `equity` = current total equity (cash + market value)
- `cash`   = available cash in paper account
- `bp`     = buying power
- `dayPnL` = `equity - last_equity` reported by Alpaca (today's PnL)

All other features from v6 remain: continuous scanning, buys, trailing stops (regular-hours), tick-size rounding, listed-only universe.
