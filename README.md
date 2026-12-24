# Polkadot — QMoosa PQC Project Collection (`qmoosa-polkadot`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **Polkadot** (`polkadot`)
- **Ecosystem / VM:** Parachain Hub · `Wasm / PolkaVM`
- **Primary Wallets:** Polkadot.js / Talisman
- **PQC Migration Note:** Forkless runtime upgrades enable PQC agility
- **Total Unique Projects in this Repo:** **2,500** (theologian: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-polkadot/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **Polkadot**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 22 | `AUG` | Augustine Prime | `theologian` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 62 | `ORI` | Origen Prime | `theologian` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 102 | `VAS` | Vasubandhu Prime | `theologian` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 142 | `ALGH` | Al-Ghazali Alpha | `theologian` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 182 | `LAOZ` | Laozi Alpha | `theologian` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 222 | `KABI` | Kabir Alpha | `theologian` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 262 | `IAHN` | Eckhart Alpha | `theologian` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 302 | `PDWL` | Ramanuja Beta | `theologian` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 342 | `WHLJ` | Kierkegaard Beta | `theologian` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 382 | `DLAH` | Philo Beta | `theologian` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 422 | `KOPF` | Maimonides Gamma | `theologian` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 462 | `RSED` | Calvin Gamma | `theologian` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 502 | `YVTB` | Tulsidas Gamma | `theologian` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 542 | `FZHZ` | Merton Gamma | `theologian` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 582 | `NCWX` | Nagarjuna Delta | `theologian` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
