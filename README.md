# Bovika Token (BVK)

Token dan game on-chain di Polygon Mainnet. Semua smart contract sudah terverifikasi (Sourcify, Etherscan, Blockscout).

## Smart Contracts

| Contract | Address | Polygonscan |
| --- | --- | --- |
| Bovika Token | `0x5E64272e4eED4F7Dd62Bb967cF42CC806DC64D89` | [View](https://polygonscan.com/address/0x5E64272e4eED4F7Dd62Bb967cF42CC806DC64D89#code) |
| Mining | `0x64e88eb01CC046c82E02AC7e45f5d89Bf9caF9B1` | [View](https://polygonscan.com/address/0x64e88eb01CC046c82E02AC7e45f5d89Bf9caF9B1#code) |
| DuckHuntStreak | `0x1d8aD5221Fa6Ca95127b2C603b1Bcb0ccE5fd8eF` | [View](https://polygonscan.com/address/0x1d8aD5221Fa6Ca95127b2C603b1Bcb0ccE5fd8eF#code) |

## Network

- **Chain**: Polygon Mainnet
- **Chain ID**: 137
- **Explorer**: https://polygonscan.com

## DuckHuntStreak

Game tap bebek + check-in harian, reward langsung BVK dari smart contract.

### Tap Bebek
- Tap bebek dapet **1 BVK** per tap
- Maksimal **10x tap per hari** per wallet (maks 10 BVK/hari)
- Reset tiap hari (UTC), besok bisa tap lagi

### Check-in Harian & Streak
Check-in tiap hari berturut-turut buat naikin streak:

| Streak | Reward |
| --- | --- |
| Hari ke-1 | 1 BVK |
| Hari ke-3 | 5 BVK |
| Hari ke-7 | 50 BVK |
| Tiap kelipatan 7 hari | 50 BVK |
| Hari lainnya | 1 BVK |

Kalau bolong sehari, streak reset balik ke hari ke-1.
## Bovika Mining

Mining harian + bonus referral 20 level, reward langsung BVK dari smart contract.

### Mining
- Klik mine dapet **50 BVK**
- Cooldown **24 jam** per wallet, habis itu bisa mine lagi

### Referral / Affiliate
Daftar sekali pakai alamat referrer, referrer nggak bisa diganti. Tiap downline kamu mining, kamu dapet bonus:

| Level | Bonus | Dari 50 BVK |
| --- | --- | --- |
| Level 1-5 | 5% | 2.5 BVK |
| Level 6-10 | 2% | 1 BVK |
| Level 11-20 | 0.5% | 0.25 BVK |

Total bonus maksimal **20 BVK (40%)** per mining kalau upline-nya full 20 level.

Bonus nggak langsung masuk wallet, numpuk dulu di `pendingBonus`, terus di-claim manual pakai `claimBonus()`.
