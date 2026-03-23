# Airdrop - BEAM Voucher Distribution dApp

Create and claim token vouchers on BEAM Privacy blockchain. Distribute any Confidential Asset (BEAM, FOMO, BEAMX, or custom tokens) via shareable voucher codes.

## Features

- **Create Batches** -- Generate 1-100 voucher codes in a single transaction
- **Share Codes** -- Distribute XXXX-XXXX-XXXX-XXXX formatted codes to recipients
- **Claim Vouchers** -- Recipients enter codes to claim tokens directly to their wallet
- **Check Codes** -- Validate voucher status before claiming
- **Cancel Batches** -- Reclaim unclaimed voucher funds at any time
- **Multi-Asset** -- Works with BEAM, FOMO, BEAMX, or any Confidential Asset

## Contract

- **Contract ID:** `00c0dc81e42908805d8beeb05f08eab0445e1793813fa10f37bafed6795d5ef9`
- **Creation Fee:** 1% on batch creation (covers contract maintenance)

## How It Works

1. **Creator** selects an asset, voucher count, and value per voucher
2. Codes are generated client-side (XXXX-XXXX-XXXX-XXXX format)
3. SHA-256 hashes are computed and packed into a blob
4. The blob + total funds (value + 1% fee) are sent to the contract
5. **Recipients** enter their code -- the contract hashes it on-chain and verifies the preimage
6. Funds are unlocked directly to the claimer's wallet

Security: Only code hashes are stored on-chain. The original code (preimage) is required to redeem, preventing anyone from reading contract state to steal vouchers.

## Install in BEAM Desktop Wallet

### From .dapp Package

```bash
cd Airdrop
zip -r airdrop.dapp app/index.html app/BeamDappConnector.js app/shaders/ manifest.json
```

1. Open BEAM Desktop Wallet
2. DApp Store -> Install DApp from file
3. Select `airdrop.dapp`

### Development

Open `app/index.html` directly in BEAM Desktop Wallet's built-in browser, or load via the dApp store.

## File Structure

```
Airdrop/
├── manifest.json              # dApp metadata
├── app/
│   ├── index.html             # Complete dApp (single file, inline CSS/JS)
│   ├── BeamDappConnector.js   # BEAM wallet connection library
│   └── shaders/
│       └── airdrop_app.wasm   # App shader (client-side contract ABI)
├── LICENSE                    # MIT
└── README.md
```

## Voucher Code Format

Codes use the format `XXXX-XXXX-XXXX-XXXX` where X is uppercase alphanumeric (A-Z, 0-9). This gives 36^16 possible combinations (approximately 7.96 * 10^24), making brute-force attacks infeasible.

## License

MIT
