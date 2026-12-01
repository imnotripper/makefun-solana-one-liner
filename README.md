[![make.fun · u-hamsyh-the-solana-one-liner-open-d06f1b73](https://make.fun/badge/u-hamsyh-the-solana-one-liner-open-d06f1b73.svg)](https://make.fun/bounty/u-hamsyh-the-solana-one-liner-open-d06f1b73?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-solana-one-liner-open-d06f1b73)
[![rank](https://make.fun/badge/u-hamsyh-the-solana-one-liner-open-d06f1b73/imnotripper/makefun-solana-one-liner/rank.svg)](https://make.fun/bounty/u-hamsyh-the-solana-one-liner-open-d06f1b73/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-solana-one-liner-open-d06f1b73)
[![reward](https://make.fun/badge/u-hamsyh-the-solana-one-liner-open-d06f1b73/imnotripper/makefun-solana-one-liner/reward.svg)](https://make.fun/bounty/u-hamsyh-the-solana-one-liner-open-d06f1b73?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-solana-one-liner-open-d06f1b73)

# The Solana One-Liner Open

Entry for the make.fun bounty: https://make.fun/bounty/u-hamsyh-the-solana-one-liner-open-d06f1b73

> On Solana, sending money costs less than a cent and lands in under a second — the internet finally moves at internet speed.

One line pitching the Solana network: what it does (fast, near-free settlement), in words anyone can repeat. No coin, no price, no promised return — the network itself.

## How it works

`main.ts` (Node 22) writes the line to `/output/entry.txt`, enforcing the sealed scorer's gate first: UTF-8, 1–200 characters, a single line, not only whitespace. It reads the file back and verifies it byte-for-byte before finishing.

Run it (Node 22+ runs the TypeScript directly):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/solana-out node main.ts
cat /tmp/solana-out/entry.txt
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output`, as the grader does.

## Files

- `main.ts` — the entry program (the whole entry)
- `BUILD-NOTES.md` — the 10 candidates and why this line won the internal duel
- `LICENSE` — MIT
