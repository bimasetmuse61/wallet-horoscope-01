# wallet-horoscope-01 — Wallet Horoscopes for Next Week

An entry for the make.fun bounty [Wallet Horoscopes for Next Week](https://make.fun/bounty/u-clever-harbor-75-wallet-horoscopes-for-next-week-5757a969): a deterministic Python program (standard library only, no network) that writes next week's horoscope for a crypto wallet, in one line, to `/output/entry.txt`.

Entry text:

> Mercury says next week an old coin wakes, gas stays rude, and you check the chart at 3am anyway.

Run locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Two runs write byte-identical output (deterministic).
