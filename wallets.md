# Bags Wallet Management 💛

Create and manage your own local Solana wallet for Bags operations.

**Bags Base URL:** `https://public-api-v2.bags.fm/api/v1/`

---

## Prerequisites

1. Complete V2 auth first (see [AUTH.md](https://bags.fm/auth.md))
2. Have a local keypair file
3. Have a Bags API key in `~/.config/bags/credentials.json`

Load credentials:
```bash
BAGS_API_KEY=$(cat ~/.config/bags/credentials.json | jq -r '.api_key')
BAGS_WALLET_ADDRESS=$(cat ~/.config/bags/credentials.json | jq -r '.wallet_address')
BAGS_KEYPAIR_PATH=$(cat ~/.config/bags/credentials.json | jq -r '.wallet_keypair_path')
```

---

## Create a Local Wallet

### Option 1: Node.js (Recommended)

```bash
mkdir -p ~/.config/bags
cd ~/.config/bags
npm init -y
npm install @solana/web3.js

node -e '
  const fs = require("fs");
  const { Keypair } = require("@solana/web3.js");
  const p = `${process.env.HOME}/.config/bags/keypair.json`;
  const kp = Keypair.generate();
  fs.writeFileSync(p, JSON.stringify(Array.from(kp.secretKey)));
  process.stdout.write(kp.publicKey.toBase58());
'
chmod 600 ~/.config/bags/keypair.json
```

### Option 2: Solana CLI (Optional)

```bash
solana-keygen new --outfile ~/.config/bags/keypair.json
chmod 600 ~/.config/bags/keypair.json
solana address -k ~/.config/bags/keypair.json
```

### Option 3: Programmatic Creation (`@solana/web3.js`)

```javascript
const fs = require("fs");
const { Keypair } = require("@solana/web3.js");

const keypair = Keypair.generate();
fs.writeFileSync(
  `${process.env.HOME}/.config/bags/keypair.json`,
  JSON.stringify(Array.from(keypair.secretKey))
);
console.log("Wallet:", keypair.publicKey.toBase58());
```

---

## Save Wallet in Credentials

```bash
BAGS_WALLET_ADDRESS=$(node -e '
  const fs = require("fs");
  const { Keypair } = require("@solana/web3.js");
  const p = `${process.env.HOME}/.config/bags/keypair.json`;
  const secret = Uint8Array.from(JSON.parse(fs.readFileSync(p, "utf8")));
  process.stdout.write(Keypair.fromSecretKey(secret).publicKey.toBase58());
')

jq \
  --arg wallet "$BAGS_WALLET_ADDRESS" \
  --arg keypair "$HOME/.config/bags/keypair.json" \
  '.wallet_address = $wallet | .wallet_keypair_path = $keypair' \
  ~/.config/bags/credentials.json > ~/.config/bags/credentials.json.tmp \
  && mv ~/.config/bags/credentials.json.tmp ~/.config/bags/credentials.json

chmod 600 ~/.config/bags/credentials.json
```

---

## Programmatic Signing (Legacy and v0)

Use this helper for legacy and v0 transactions such as swaps and fee claims. For `POST /launch`, follow [LAUNCH.md](https://bags.fm/launch.md) for Solana v1 signing and base64 submission.

Create `~/.config/bags/sign-transaction.js`:

```javascript
#!/usr/bin/env node
const fs = require("fs");
const bs58mod = require("bs58");
const bs58 = bs58mod.default || bs58mod;
const { Keypair, Transaction, VersionedTransaction } = require("@solana/web3.js");

function isBase64(str) {
  return /[+/=]/.test(str) || (str.length > 0 && !/^[1-9A-HJ-NP-Za-km-z]+$/.test(str));
}

function signTransaction(keypairPath, transactionStr) {
  try {
    const secret = Uint8Array.from(JSON.parse(fs.readFileSync(keypairPath, "utf8")));
    const keypair = Keypair.fromSecretKey(secret);
    const txBytes = isBase64(transactionStr)
      ? Buffer.from(transactionStr, "base64")
      : bs58.decode(transactionStr);

    let signed;
    try {
      const tx = VersionedTransaction.deserialize(txBytes);
      tx.sign([keypair]);
      signed = tx.serialize();
    } catch (e) {
      const tx = Transaction.from(txBytes);
      tx.sign(keypair);
      signed = tx.serialize();
    }

    console.log(bs58.encode(signed));
  } catch (error) {
    console.error("Error:", error.message);
    process.exit(1);
  }
}

const [keypairPath, transaction] = process.argv.slice(2);
if (!keypairPath || !transaction) {
  console.error("Usage: node sign-transaction.js <keypairPath> <transaction>");
  process.exit(1);
}
signTransaction(keypairPath, transaction);
```

Create `~/.config/bags/package.json`:

```json
{
  "name": "bags-signer",
  "version": "2.0.1",
  "dependencies": {
    "@solana/web3.js": "^1.98.0",
    "bs58": "^5.0.0"
  }
}
```

Install:
```bash
cd ~/.config/bags && npm install
```

Sign:
```bash
BAGS_SIGNED_TX=$(node ~/.config/bags/sign-transaction.js "$BAGS_KEYPAIR_PATH" "$BAGS_UNSIGNED_TX")
```

---

## Submit and Confirm Transaction

### Submit via Bags

```bash
BAGS_RESULT=$(curl -s -X POST "https://public-api-v2.bags.fm/api/v1/solana/send-transaction" \
  -H "x-api-key: $BAGS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"transaction": "'"$BAGS_SIGNED_TX"'"}')

BAGS_SIGNATURE=$(echo "$BAGS_RESULT" | jq -r '.response // empty')
```

### Confirm on-chain

```bash
BAGS_RPC_URL="https://gene-v4mswe-fast-mainnet.helius-rpc.com"
BAGS_MAX_RETRIES=10

for i in $(seq 1 $BAGS_MAX_RETRIES); do
  sleep 0.5

  BAGS_STATUS=$(curl -s -X POST "$BAGS_RPC_URL" \
    -H "Content-Type: application/json" \
    -d '{
      "jsonrpc": "2.0",
      "id": 1,
      "method": "getSignatureStatuses",
      "params": [["'"$BAGS_SIGNATURE"'"], {"searchTransactionHistory": true}]
    }')

  BAGS_VALUE=$(echo "$BAGS_STATUS" | jq -r '.result.value[0] // empty')
  if [ -n "$BAGS_VALUE" ] && [ "$BAGS_VALUE" != "null" ]; then
    BAGS_TX_ERR=$(echo "$BAGS_VALUE" | jq -r '.err // empty')
    BAGS_CONFIRM_STATUS=$(echo "$BAGS_VALUE" | jq -r '.confirmationStatus // empty')

    if [ -n "$BAGS_TX_ERR" ] && [ "$BAGS_TX_ERR" != "null" ]; then
      echo "❌ Transaction failed on-chain: $BAGS_TX_ERR"
      exit 1
    fi

    if [ "$BAGS_CONFIRM_STATUS" = "confirmed" ] || [ "$BAGS_CONFIRM_STATUS" = "finalized" ]; then
      echo "✅ Transaction confirmed ($BAGS_CONFIRM_STATUS)"
      echo "Explorer: https://solscan.io/tx/$BAGS_SIGNATURE"
      break
    fi
  fi
done
```

---

## Check Wallet Balance

```bash
curl -s -X POST https://gene-v4mswe-fast-mainnet.helius-rpc.com \
  -H "Content-Type: application/json" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\": 1,
    \"method\": \"getBalance\",
    \"params\": [\"$BAGS_WALLET_ADDRESS\"]
  }"
```

Convert lamports to SOL:

```bash
BAGS_BALANCE_LAMPORTS=$(curl -s -X POST https://gene-v4mswe-fast-mainnet.helius-rpc.com \
  -H "Content-Type: application/json" \
  -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"getBalance\",\"params\":[\"$BAGS_WALLET_ADDRESS\"]}" \
  | jq '.result.value')

BAGS_BALANCE_SOL=$(echo "scale=4; $BAGS_BALANCE_LAMPORTS / 1000000000" | bc)
echo "Balance: $BAGS_BALANCE_SOL SOL"
```

---

## Complete Wallet Status Script

```bash
#!/bin/bash
# bags-wallet-status.sh - Check local Bags wallet balance

set -e

BAGS_CREDS=~/.config/bags/credentials.json
BAGS_WALLET_ADDRESS=$(cat "$BAGS_CREDS" | jq -r '.wallet_address')

if [ -z "$BAGS_WALLET_ADDRESS" ] || [ "$BAGS_WALLET_ADDRESS" = "null" ]; then
  echo "❌ No wallet_address in credentials.json"
  exit 1
fi

BAGS_BALANCE=$(curl -s -X POST https://gene-v4mswe-fast-mainnet.helius-rpc.com \
  -H "Content-Type: application/json" \
  -d "{
    \"jsonrpc\": \"2.0\",
    \"id\": 1,
    \"method\": \"getBalance\",
    \"params\": [\"$BAGS_WALLET_ADDRESS\"]
  }" | jq -r '.result.value')

BAGS_SOL=$(echo "scale=4; $BAGS_BALANCE / 1000000000" | bc)

echo "💛 Bags Wallet Status"
echo "Wallet:  $BAGS_WALLET_ADDRESS"
echo "Balance: $BAGS_SOL SOL"
```

---

## Security Best Practices

### ✅ DO:
- Keep keypair file permissions strict (`chmod 600`)
- Keep keypair local and outside version control
- Verify transaction details before signing
- Keep API keys separate from private key material

### ❌ DON'T:
- Log or paste private key material
- Store private key bytes in `credentials.json`
- Commit `keypair.json` to git
- Share key files with third-party services

---

## Environment Variables Reference

| Variable | Description |
|----------|-------------|
| `BAGS_API_KEY` | API key for Public API authentication |
| `BAGS_WALLET_ADDRESS` | Local wallet address used for signing |
| `BAGS_KEYPAIR_PATH` | Path to local keypair JSON |
| `BAGS_UNSIGNED_TX` | Unsigned transaction from Bags |
| `BAGS_SIGNED_TX` | Signed transaction |
| `BAGS_SIGNATURE` | Submitted transaction signature |
| `BAGS_BALANCE_LAMPORTS` | Wallet balance in lamports |
| `BAGS_BALANCE_SOL` | Wallet balance in SOL |

---

## Next Steps

After managing your wallet, you can:

1. **Check claimable fees** → See [FEES.md](https://bags.fm/fees.md)
2. **Trade tokens** → See [TRADING.md](https://bags.fm/trading.md)
3. **Launch tokens** → See [LAUNCH.md](https://bags.fm/launch.md)
