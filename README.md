# LAZYPOS Transparency - Don't trust us. Check us.

Figures are read straight from the Solana blockchain and updated daily.

Last updated: 2026-12-21 21:56 UTC and 2026-12-21 15:56 CST (US Central). Supply slot 484358373.

| Metric | Tokens | Share |
| --- | ---: | --- |
| Current supply | 882,972,387.693392 | 100% of current supply |
| Burned | 117,027,612.306608 | 11.70% of original 1,000,000,000 |
| Jupiter locked | 489,105,657.819328 | 55.39% of current supply |
| [Sent to burn address (incinerator)](https://solscan.io/account/2iNpTbuGPxyiTbHKn3jj6GJtk75k3acB3BfiAERP9EMh) | 1,020,000 | 0.12% of current supply |
| Circulating estimate | 392,846,729.874064 | 44.49% of current supply |

Burned tokens are already removed from current supply (original supply minus `getTokenSupply`). Jupiter-locked tokens are still inside current supply. Tokens sent to the incinerator are still inside current supply too: no one holds the key for `1nc1nerator11111111111111111111111111111111`, so the 1,020,000 in token account [`2iNpTbuGPxyiTbHKn3jj6GJtk75k3acB3BfiAERP9EMh`](https://solscan.io/account/2iNpTbuGPxyiTbHKn3jj6GJtk75k3acB3BfiAERP9EMh) can never move, but they were not burned via the token program and are not part of Burned. Circulating estimate = current supply − Jupiter locked − incinerator. This is an estimate. Staking pools are not separately identified yet, so staked tokens are still included. Liquidity-pool balances are still included too.

Original supply used for the burn figure: 1,000,000,000 tokens. On-chain decimals: 6.

## Jupiter Lock

Program `LocpQgucEQHbqNABEYvBvwoxCPsSbG91A1QaQhQQqjn` (executable account, confirmed this run). Lock program account is executable. Reference escrow 51EH7rNnbU5ZRvcCNNDuk16kevwbQE22uV9AZsRan7om is owned by that program and is included in the scan.

These are escrow token-account balances. They are not burned. 2 Jupiter Lock accounts for this mint have a zero token balance and are not included in the locked total.

Unlock times are shown only when the escrow account matches the Jupiter Lock vesting layout and the timestamps decode cleanly. The projection rule is: nothing is unlocked before `cliff_time`; after that, unlocked = cliff amount + amount per period × completed periods, and completed periods = min(number of periods, floor((now − cliff time) / frequency)). A root escrow, or any account that does not match that layout, is listed with its amount only.

| Escrow | Amount | % of supply | Unlock schedule |
| --- | ---: | ---: | --- |
| `7upKqUpChoancUwHCEv7RWYnyrjqhq8U44syv1nV42kB` | 130,000,003.99992 | 14.72% | Cliff 2028-11-27 03:30 UTC unlocks 0; then 1,083,333.366666 every 2,628,000 seconds (365/12 days) for 120 periods; fully unlocks 2038-11-25 03:30 UTC; next unlock 2028-12-27 13:30 UTC; claimed 0 |
| `Fi5k3MW1ycvx3cq2sXA7SxYyUPErjkZMfLNuGgA7fWU1` | 101,000,000 | 11.44% | Cliff 2026-06-18 13:40 UTC unlocks 0; then 50,500,000 every 365 days for 2 periods; fully unlocks 2028-06-17 13:40 UTC; next unlock 2027-06-18 13:40 UTC; claimed 0 |
| `Gg2FhWHQwQAkjgGdEsq1JKWpPXVCtHL4FAwXpfe8HMyh` | 55,594,527.375084 | 6.30% | Cliff 2026-10-17 18:40 UTC unlocks 0; then 156,164.402739 every 7 days for 365 periods; fully unlocks 2033-10-15 18:40 UTC; next unlock 2026-12-26 18:40 UTC; claimed 1,405,479.624651 |
| `51EH7rNnbU5ZRvcCNNDuk16kevwbQE22uV9AZsRan7om` | 50,000,000 | 5.66% | Cliff 2025-12-04 17:30 UTC unlocks 0; then 50,000,000 every 365 days for 1 period; fully unlocks 2026-12-04 17:30 UTC; claimed 0 |
| `2uJKBDNLRVeHX2x5xdEMsBEgjpVP2pSsFLTv3kQ3CyXZ` | 39,583,333.333327 | 4.48% | Cliff 2026-06-26 22:30 UTC unlocks 0; then 2,083,333.333333 every 2,628,000 seconds (365/12 days) for 24 periods; fully unlocks 2028-06-25 22:30 UTC; next unlock 2026-12-26 10:30 UTC; claimed 10,416,666.666665 |
| `6UTqKpUNe1NxThAfdF1HMXqw8TtLTDzuzrwTwvQNC9zZ` | 24,999,999.999996 | 2.83% | Cliff 2026-05-23 09:30 UTC unlocks 0; then 4,166,666.666666 every 2,628,000 seconds (365/12 days) for 12 periods; fully unlocks 2027-05-23 09:30 UTC; next unlock 2026-12-22 07:30 UTC; claimed 24,999,999.999996 |
| `X8ACD4nKbSvurcgZR67yQkdTHjwYy9rwW6qhVGZaqpz` | 22,500,000 | 2.55% | Cliff 2026-06-11 23:19 UTC unlocks 0; then 3,750,000 every 2,628,000 seconds (365/12 days) for 12 periods; fully unlocks 2027-06-11 23:19 UTC; next unlock 2027-01-10 21:19 UTC; claimed 22,500,000 |
| `8CJPhy7xg4FAjeM7FqSBGMg9VeV28ELkbMmoab2i3MN1` | 17,777,777.77776 | 2.01% | Cliff 2026-08-04 05:15 UTC unlocks 0; then 555,555.555555 every 2,628,000 seconds (365/12 days) for 36 periods; fully unlocks 2029-08-03 05:15 UTC; next unlock 2027-01-03 07:15 UTC; claimed 2,222,222.22222 |
| `F8cfionqBpGYSEdk5KbFBAfazvD2v9YE8ciZYdvCcP1q` | 17,733,333.333296 | 2.01% | Cliff 2026-08-13 20:15 UTC unlocks 0; then 316,666.666666 every 2,628,000 seconds (365/12 days) for 60 periods; fully unlocks 2031-08-12 20:15 UTC; next unlock 2027-01-12 22:15 UTC; claimed 1,266,666.666664 |
| `6RjCHSkGut6yqyYCq94qhQCCkFSJdw3RWvJ3piMWwMc2` | 9,499,999.999962 | 1.08% | Cliff 2026-08-25 16:35 UTC unlocks 0; then 166,666.666666 every 2,628,000 seconds (365/12 days) for 60 periods; fully unlocks 2031-08-24 16:35 UTC; next unlock 2026-12-25 08:35 UTC; claimed 499,999.999998 |
| `iwYecboj4ndmXFJesGX5ojcPyxH8X9exX4eJSoHgoAo` | 6,416,670.333326 | 0.73% | Cliff 2026-09-30 08:30 UTC unlocks 0; then 291,666.833333 every 2,628,000 seconds (365/12 days) for 24 periods; fully unlocks 2028-09-29 08:30 UTC; next unlock 2026-12-30 14:30 UTC; claimed 583,333.666666 |
| `83WKDEjBzQtZDLWYHXJfhfh5QxgU4FfMwDGY8ojc6hBq` | 5,250,003.75 | 0.59% | Cliff 2026-09-08 15:13 UTC unlocks 0; then 583,333.75 every 2,628,000 seconds (365/12 days) for 12 periods; fully unlocks 2027-09-08 15:13 UTC; next unlock 2027-01-08 07:13 UTC; claimed 1,750,001.25 |
| `4mEe3AnkBJ4w8WCrwd1DK1APrSt5NMUuQDDZ3J9HVpyr` | 5,000,004.16666 | 0.57% | Cliff 2026-09-23 12:09 UTC unlocks 0; then 500,000.416666 every 2,628,000 seconds (365/12 days) for 12 periods; fully unlocks 2027-09-23 12:09 UTC; next unlock 2026-12-23 18:09 UTC; claimed 1,000,000.833332 |
| `9qZCyEWdmZhyC8S4UJEUnjGDbw8tkZ6rmFf3BGzHmZr3` | 3,750,003.749997 | 0.42% | Cliff 2026-09-16 22:10 UTC unlocks 0; then 416,667.083333 every 2,628,000 seconds (365/12 days) for 12 periods; fully unlocks 2027-09-16 22:10 UTC; next unlock 2027-01-16 14:10 UTC; claimed 1,250,001.249999 |

## Top 20 holders

Largest token accounts were taken from a full getProgramAccounts scan of this mint, sorted by balance, because getTokenLargestAccounts was rate limited on the public RPC. The owner is read from each token account. Percent is of current supply. A Jupiter Lock label means that owner is one of the escrows above. A StakePoint label means the owner account is owned by the StakePoint program. Those balances are not split into staking versus locks here, and they are not removed from the circulating estimate. An Incinerator label means that owner is the Solana incinerator address. That balance is subtracted in the circulating estimate and is not part of Burned.

| # | Token account | Owner | Amount | % of supply | Label |
| ---: | --- | --- | ---: | ---: | --- |
| 1 | `CqB9eSKWoLszxYQVihafRggeJmEq96TqdiGwb9Xg1H6n` | `7Z82HCGMkKh1z9aXEduPTnZc42aRV3R3ruCxeh1XZgqn` | 265,069,894.402743 | 30.02% | Liquidity pool (PumpSwap) |
| 2 | `8gMyiQthfzx4t1LyBJHQbZD5469P4CbW3wS4rW28KMrG` | `7upKqUpChoancUwHCEv7RWYnyrjqhq8U44syv1nV42kB` | 130,000,003.99992 | 14.72% | Jupiter Lock |
| 3 | `4Sk5rB4TBFWvkDWFspbK3JWHwjsyUPiQSrcbcnTLJheD` | `Fi5k3MW1ycvx3cq2sXA7SxYyUPErjkZMfLNuGgA7fWU1` | 101,000,000 | 11.44% | Jupiter Lock |
| 4 | `8pmngsdWyttyJPXoxTPLo4UYN9WgWHEYyouRgGNRAXvg` | `Gg2FhWHQwQAkjgGdEsq1JKWpPXVCtHL4FAwXpfe8HMyh` | 55,594,527.375084 | 6.30% | Jupiter Lock |
| 5 | `EyqLVoWiQCSAGPyzDE3g2AvcpD1SDv6znysCA6U2kFqu` | `51EH7rNnbU5ZRvcCNNDuk16kevwbQE22uV9AZsRan7om` | 50,000,000 | 5.66% | Jupiter Lock |
| 6 | `5gxYUPNtdY2qrnsA4FtEHP79UQjPsPYmCEJrAkVu7Asn` | `2uJKBDNLRVeHX2x5xdEMsBEgjpVP2pSsFLTv3kQ3CyXZ` | 39,583,333.333327 | 4.48% | Jupiter Lock |
| 7 | `8wxsYwXzkZRGE7NBWGaMSLSF9LHp1BRQyzM9epAYaGuJ` | `G6qqhy358WzBfHAsUnnj3puPfUC6i7Ev3QaVBaaLMqoj` | 29,808,859.138273 | 3.38% | StakePoint |
| 8 | `D8jPjPFTKVzy72beqpT9DmAzFCvT4Ta66sdRzZmWzUYe` | `2x62yXUrTWdwFssmmyyaioz7uoLrcGNnZUuCW9Pej9D7` | 28,164,576.443887 | 3.19% | — |
| 9 | `5RRj2qz6BowFPUpLD6XP9UjPXqwaFRMXrfhxzTfHbipJ` | `6UTqKpUNe1NxThAfdF1HMXqw8TtLTDzuzrwTwvQNC9zZ` | 24,999,999.999996 | 2.83% | Jupiter Lock |
| 10 | `5u1SSnsf3kVXV1GzLNuWHm7mNQnJvSo1yqUiRvAxMjQg` | `X8ACD4nKbSvurcgZR67yQkdTHjwYy9rwW6qhVGZaqpz` | 22,500,000 | 2.55% | Jupiter Lock |
| 11 | `Fxot2Q3NDDCm9jZ59hhT7HQA7o7DsjjjxZmjzdHpDBtE` | `G6qqhy358WzBfHAsUnnj3puPfUC6i7Ev3QaVBaaLMqoj` | 21,909,260.953699 | 2.48% | StakePoint |
| 12 | `E1GJvJpjshycim3nyaa2whdbx1pnnDVPQZD8JwokNGt1` | `8CJPhy7xg4FAjeM7FqSBGMg9VeV28ELkbMmoab2i3MN1` | 17,777,777.77776 | 2.01% | Jupiter Lock |
| 13 | `9ot5APgSYobTfTyHVb1pFSiGyd7EaFdCF5m9kx7MBWXH` | `F8cfionqBpGYSEdk5KbFBAfazvD2v9YE8ciZYdvCcP1q` | 17,733,333.333296 | 2.01% | Jupiter Lock |
| 14 | `23cj9KNLZ9mQVT7CDu94iERPfDxtErLcC1gpzJ5m2fxq` | `6RjCHSkGut6yqyYCq94qhQCCkFSJdw3RWvJ3piMWwMc2` | 9,499,999.999962 | 1.08% | Jupiter Lock |
| 15 | `C6ZCS4uRcBiGnGUEHNb6q4qKbJC9fKTEZKTmVehAqQKm` | `iwYecboj4ndmXFJesGX5ojcPyxH8X9exX4eJSoHgoAo` | 6,416,670.333326 | 0.73% | Jupiter Lock |
| 16 | `6Sb1p5YV5XnYP3or1vAZSw66W5f8xSqGeUDnFihSx2ny` | `tTvpTo2EkdupVkUq9DF476MHHWce9J6WH11ojK8AKQQ` | 5,304,180.146695 | 0.60% | — |
| 17 | `5PVsW1G398TS7UhX28qpG8Mdvua4DBY5F46B4SDncXtW` | `83WKDEjBzQtZDLWYHXJfhfh5QxgU4FfMwDGY8ojc6hBq` | 5,250,003.75 | 0.59% | Jupiter Lock |
| 18 | `45xxmToxGLYT2hpLnjaMqK8QLMnc3c7VdPTfQeiaSV4D` | `4mEe3AnkBJ4w8WCrwd1DK1APrSt5NMUuQDDZ3J9HVpyr` | 5,000,004.16666 | 0.57% | Jupiter Lock |
| 19 | `3g6h9h64nEuVdafNA5xZcDNg6zJyPKG26pGSC7SSy7M7` | `9qZCyEWdmZhyC8S4UJEUnjGDbw8tkZ6rmFf3BGzHmZr3` | 3,750,003.749997 | 0.42% | Jupiter Lock |
| 20 | `6UR1cYJBszpMHoYzUtjd2qrXFnQvRUV1GQhz4RM5rK9P` | `AFs7qiiid5rh22RLxS9miXxFVCUxRUq8qE9QJMDuwH1J` | 3,120,012.514095 | 0.35% | — |

## Check the source

- [RugCheck](https://rugcheck.xyz/tokens/2pVmu5B3QAX7GdfDkq84dpbewGag1hZoEyYZcHFYpump)
- [Solscan mint](https://solscan.io/token/2pVmu5B3QAX7GdfDkq84dpbewGag1hZoEyYZcHFYpump)
- [Sent to burn address (incinerator)](https://solscan.io/account/2iNpTbuGPxyiTbHKn3jj6GJtk75k3acB3BfiAERP9EMh)
- [Latest JSON](data/latest.json)
- [Daily history](data/history.csv)
- [Update script](scripts/update_transparency.py)

History columns: date (UTC), supply, burned, locked, circulating estimate. Circulating estimate is current supply minus Jupiter locked minus the incinerator balance. Rows dated before 2026-12-07 subtract Jupiter locked only.

GitHub Actions runs [the update workflow](.github/workflows/update.yml) every day at 14:00 UTC and on manual dispatch. It reads the public Solana RPC endpoints `https://api.mainnet-beta.solana.com` and `https://solana-rpc.publicnode.com`. There is no API key.

This file is generated by `scripts/update_transparency.py`.

---

Not financial advice.
