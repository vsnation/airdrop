# Airdrop - BEAM Voucher Distribution dApp

Create and claim token vouchers on the BEAM Privacy blockchain. Distribute any
Confidential Asset (BEAM, FOMO, BEAMX, or a custom token) as shareable voucher codes.

## Features

- **Create Batches** -- generate 1-100 voucher codes in a single transaction
- **Codes Saved Locally** -- generated codes are persisted in the wallet's local storage,
  survive a restart, and can be copied or exported as CSV at any time
- **Live Status** -- every code shows whether it is pending, available, claimed, or missing
- **Claim Vouchers** -- recipients enter a code and the tokens land in their own wallet
- **Cancel Batches** -- reclaim unclaimed voucher funds at any time
- **Multi-Asset** -- works with BEAM, FOMO, BEAMX, or any Confidential Asset;
  asset names and decimals are read from the connected wallet

## Contract

- **Contract ID:** `8737e0d39575d7015fdea259fa091e41fc293e6c3d54e80d529033c349b5b18e`
- **Creation Fee:** 1% on batch creation

The bundled `app/shaders/airdrop_app.wasm` is the client-side ABI for this contract.
The shader and the contract ID are a matched pair -- pointing the dApp at a contract
built from different sources produces malformed method arguments, and every
transaction fails.

## How It Works

1. The creator picks an asset, a voucher count, and a value per voucher
2. Codes are generated locally in the format `XXXX-XXXX-XXXX-XXXX`
3. Their SHA-256 hashes are packed into a blob (32-byte hash + 8-byte value per entry)
4. The blob and the total funds (value + 1% fee) go to the contract in one transaction
5. A recipient enters a code; the contract hashes it on-chain and verifies the preimage
6. Funds are unlocked directly to the claimer's wallet

**Security:** only hashes live on-chain. Redeeming requires the original code, so
reading the contract state does not let anyone steal vouchers.

**Backup:** the chain stores hashes, never codes. Codes are kept in the browser
profile of the wallet that created them. Export or copy them before clearing wallet
data -- a lost code can only be recovered by cancelling the whole batch.

## Install in the BEAM Desktop Wallet

### From the .dapp package

1. Open the BEAM Desktop Wallet
2. DApp Store -> "Install DApp from file"
3. Select `airdrop.dapp`

### Rebuilding the package

```bash
cd Airdrop
rm -f airdrop.dapp
zip -r airdrop.dapp manifest.json app -x '*.DS_Store'
```

### Development

Open `app/index.html` from the BEAM Desktop Wallet's built-in browser, or load it
through the dApp store.

## File Structure

```
Airdrop/
├── manifest.json              # dApp metadata
├── app/
│   ├── index.html             # Complete dApp (single file, inline CSS/JS)
│   ├── BeamDappConnector.js   # BEAM wallet connection library
│   ├── appicon.png            # dApp icon
│   ├── appicon.svg
│   └── shaders/
│       └── airdrop_app.wasm   # App shader (client-side contract ABI)
├── LICENSE                    # MIT
└── README.md
```

## Voucher Code Format

Codes use `XXXX-XXXX-XXXX-XXXX` drawn from `A-Z` and `2-9`, excluding the
easily-confused `I`, `O`, `0` and `1`. That is 32^16 combinations
(about 1.2 * 10^24), which makes guessing a valid code infeasible.

Codes are normalised (uppercased, non-alphanumerics stripped) before hashing,
so dashes, spaces, and lowercase input all resolve to the same voucher.

## Requirements

A BEAM wallet that is in sync. Contract state is served by the public mainnet
nodes, so no local node is needed. If the stats bar stays empty and calls time
out, the wallet has not caught up with the chain tip yet.

## License

MIT
