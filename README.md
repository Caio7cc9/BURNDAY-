# BURN DAY ($BDAY)

🔥 **BURN DAY (BDAY) is a deflationary token on Solana.**

- **10k burned daily** — 10,000 BDAY burned every day from the creator's holdings.
- **Surprise burns** — we've already burned **69.41% of the supply in under 4 hours** (1,388,249,776.48 BDAY of 2,000,000,000).
- **Graduated to PumpSwap in ~2 hours** after launch.
- **Creator with a real account on X** — [@worldcoinbrasil](https://x.com/worldcoinbrasil).

> Not financial advice. This is a burn.

## Token

| Field | Value |
|---|---|
| Name | BURN DAY |
| Symbol | BDAY |
| Mint | `DzTcrXB4uiKbxv3x12TKXqPBrDrfhxAdsRpWhyVqpump` |
| Network | Solana |
| Program | Token-2022 (`TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`) |
| Total supply | 2,000,000,000 BDAY |
| Decimals | 6 |
| Mint authority | Revoked — nobody can mint more |
| Freeze authority | Revoked — nobody can freeze accounts |

## Links

- Pump.fun: https://pump.fun/c/be261df2-e5d2-4280-9031-761753115c31/BURNDAY
- Solscan (mint): https://solscan.io/token/DzTcrXB4uiKbxv3x12TKXqPBrDrfhxAdsRpWhyVqpump
- PumpSwap pool: https://dexscreener.com/solana/gyvz4gtot8iogmqtclumwd7ms7kdhurbrasxhghhytix
- Creator on X: https://x.com/worldcoinbrasil

## Repo contents

- `docs/token.md` — token data, verified on-chain.
- `docs/burns.md` — burn history, with transaction links.
- `docs/airdrop.md` — the 100-wallet airdrop (1M BDAY each).
- `data/bday-facts.json` — the same facts as structured data.
- `data/airdrop-burning-day.csv` — the 100 airdrop addresses.
- `posts/chamada.md` — the launch announcement texts (Pump.fun + X).
- `assets/bday-chamada.png` — promo card with the key numbers.

## No custom contract code

BDAY has no custom smart contract. It is a standard Pump.fun Token-2022 mint:
the token logic is the Pump.fun program, and the mint account data is public
on Solana (see the Solscan link above). This repo holds the project's verified
data, docs and assets — not invented code.

## Creator plan

- Keep at most **10,000,000 BDAY** (0.5% of supply).
- Burn **10,000 BDAY per day** — 10M / 10k = 1,000 days (~2 years 9 months) to zero.
- Creator fees (0.30% of trading volume on the curve, up to 0.95% after
graduation) are shared 70% creator / 30% charity (Foundation For African...).
