# BDAY airdrop

- **100 wallets** from the Pump.fun leaderboard (top traders by 1-day PnL),
  collected on the morning of 2026-12-05.
- **1,000,000 BDAY each** (a few received a little more: 5M / 6M).
- Total: 100,000,000 BDAY (5% of supply) for the base airdrop.
- The list is in [`data/airdrop-burning-day.csv`](../data/airdrop-burning-day.csv)
  (`address,amount`, 100 rows).
- The bulk send is done by the creator himself — nothing here sends tokens.

## How the list was built

- Source: https://pump.fun/leaderboard (top traders by 1-day PnL).
- Each address was taken from the profile-photo alt text and cross-checked
  against the truncated address on the leaderboard.
- All 100 addresses were validated: distinct, valid base58, decoding to
  32 bytes.
- Note: the leaderboard is live — ranks and PnL change every minute.
  This is a snapshot of 2026-12-05 morning.
- Follower counts did not always load; noted only when shown.

## Status

- ~27 sends of ~1M confirmed on-chain by ~06:50 on 2026-12-05, plus one
  5M send and one 6M send. The remaining sends are the creator's to execute.
