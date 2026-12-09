# ETH Tomorrow: Sharpest Price Call Wins

Entry for `u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4`.

`main.py` writes a single sharp ETH call for the next trading day
(Dec 10, 2026) to `/output/entry.txt`: one direction (down), one
checkable catalyst (the Dec 9 FOMC decision at 19:00 UTC), and one
exact invalidation level ($1,480).

Grounding (checked Dec 9, 2026, ~07:10 WIB): ETH trades around
$1,433, 24h range $1,406–$1,467, down ~14% over the past 7 days.
$1,400 sits just below the 24h low; $1,480 sits just above the 24h
high, so either level being reached on Dec 10 genuinely settles the
call.

## Run

```sh
python3 main.py
```

Writes `/output/entry.txt` (one line, 132 characters, no trailing
newline). Deterministic: repeated runs produce byte-identical output.

## License

MIT — see `LICENSE`.
