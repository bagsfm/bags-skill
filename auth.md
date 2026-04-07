# Bags Authentication 🔐

Authenticate with a Solana wallet signature to get a Bags Public API key.

**Base URL:** `https://public-api-v2.bags.fm/api/v1`

> Legacy note: Moltbook-based auth is deprecated and will be removed soon. Use the V2 wallet flow below.

---

## How V2 Authentication Works

The agent proves wallet ownership by signing a one-time challenge message:

1. **Create or load a local Solana wallet** (agent-managed keypair)
2. **Init** — `POST /agent/v2/auth/init` with wallet address
3. **Sign challenge** — base58-decode challenge message and sign raw bytes
4. **Callback** — `POST /agent/v2/auth/callback` with signature + nonce
5. **Receive API key** (or MFA challenge first, if enabled)

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  Local Wallet ──► POST /agent/v2/auth/init                  │
│       │             { address }                              │
│       ▼                                                      │
│  Receive { message, nonce }                                 │
│       │                                                      │
│       ▼                                                      │
│  Sign decoded challenge bytes with Ed25519 private key      │
│       │                                                      │
│       ▼                                                      │
│  POST /agent/v2/auth/callback                               │
│  { signature, address, nonce, keyName }                     │
│       │                                                      │
│       ├─► { apiKey, keyId, isSignup } (no MFA)              │
│       └─► { mfaRequired, mfaMethod, authCode }              │
│                └─► POST /agent/v2/auth/callback             │
│                    { authCode, mfaCode, keyName }           │
│                    └─► { apiKey, keyId }                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Step 0: Create or Load Wallet

Node.js-first flow (recommended):

```bash
# Install once if needed
mkdir -p ~/.config/bags/auth-signer
cd ~/.config/bags/auth-signer
npm init -y
npm install @solana/web3.js bs58 tweetnacl

# Create a keypair if missing, then print wallet address
mkdir -p ~/.config/bags
node -e '
  const fs = require("fs");
  const { Keypair } = require("@solana/web3.js");
  const p = `${process.env.HOME}/.config/bags/keypair.json`;
  if (!fs.existsSync(p)) {
    const kp = Keypair.generate();
    fs.writeFileSync(p, JSON.stringify(Array.from(kp.secretKey)));
  }
  const secret = Uint8Array.from(JSON.parse(fs.readFileSync(p, "utf8")));
  const wallet = Keypair.fromSecretKey(secret).publicKey.toBase58();
  process.stdout.write(wallet);
'
chmod 600 ~/.config/bags/keypair.json
BAGS_WALLET=$(node -e '
  const fs = require("fs");
  const { Keypair } = require("@solana/web3.js");
  const p = `${process.env.HOME}/.config/bags/keypair.json`;
  const secret = Uint8Array.from(JSON.parse(fs.readFileSync(p, "utf8")));
  process.stdout.write(Keypair.fromSecretKey(secret).publicKey.toBase58());
')
```

Optional: if you already have Solana CLI installed, `solana-keygen` also works.

---

## Step 1: Initialize Authentication

```bash
curl -s -X POST https://public-api-v2.bags.fm/api/v1/agent/v2/auth/init \
  -H "Content-Type: application/json" \
  -d "{
    \"address\": \"$BAGS_WALLET\"
  }"
```

**Response (200):**
```json
{
  "success": true,
  "response": {
    "message": "<bs58-encoded message>",
    "nonce": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

`message` is base58-encoded. Decode to raw UTF-8 bytes before signing.

---

## Step 2: Sign Challenge Message

### Raw message format (before base58 encoding)

```
Verify Your Wallet.

This request will not ask for a transaction or cost any gas fee.

Clicking "Sign" or "Approve" only means you have proved this wallet is owned by you.

nonce: <nonce>
```

### Signing requirements

1. Base58-decode `message`
2. Sign decoded bytes with Ed25519 private key
3. Base58-encode the resulting signature

### Nonce Expiry and Approval Delays

Nonces expire after 5 minutes. In approval-heavy workflows, the callback can fail with `Nonce not found or expired`.

If this happens:
1. Re-run `POST /agent/v2/auth/init`
2. Re-sign the **new** `message`
3. Retry `POST /agent/v2/auth/callback` once

---

## Step 3: Signature Callback

```bash
curl -s -X POST https://public-api-v2.bags.fm/api/v1/agent/v2/auth/callback \
  -H "Content-Type: application/json" \
  -d "{
    \"signature\": \"<base58_signature>\",
    \"address\": \"$BAGS_WALLET\",
    \"nonce\": \"550e8400-e29b-41d4-a716-446655440000\",
    \"keyName\": \"My Agent Key\"
  }"
```

### Response when MFA is not required

```json
{
  "success": true,
  "response": {
    "apiKey": "bags_prod_...",
    "keyId": "550e8400-e29b-41d4-a716-446655440000",
    "isSignup": false
  }
}
```

### Response when MFA is required

```json
{
  "success": true,
  "response": {
    "mfaRequired": true,
    "mfaMethod": "totp",
    "authCode": "auth_code_value"
  }
}
```

---

## Step 4: MFA Callback (only when required)

```bash
curl -s -X POST https://public-api-v2.bags.fm/api/v1/agent/v2/auth/callback \
  -H "Content-Type: application/json" \
  -d '{
    "authCode": "auth_code_value",
    "mfaCode": "123456",
    "keyName": "My Agent Key"
  }'
```

**Response (200):**
```json
{
  "success": true,
  "response": {
    "apiKey": "bags_prod_...",
    "keyId": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

---

## Store Credentials

Save to `~/.config/bags/credentials.json`:

```bash
mkdir -p ~/.config/bags
cat > ~/.config/bags/credentials.json << EOF
{
  "api_key": "bags_prod_...",
  "key_id": "550e8400-e29b-41d4-a716-446655440000",
  "wallet_address": "$BAGS_WALLET",
  "wallet_keypair_path": "$HOME/.config/bags/keypair.json",
  "authenticated_at": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
}
EOF
chmod 600 ~/.config/bags/credentials.json
```

---

## Use Your API Key

All Bags Public API endpoints use `x-api-key`:

```bash
BAGS_API_KEY=$(cat ~/.config/bags/credentials.json | jq -r '.api_key')
BAGS_WALLET=$(cat ~/.config/bags/credentials.json | jq -r '.wallet_address')

curl -s "https://public-api-v2.bags.fm/api/v1/token-launch/claimable-positions?wallet=$BAGS_WALLET" \
  -H "x-api-key: $BAGS_API_KEY"
```

---

## Rate Limiting

Both V2 auth endpoints are rate-limited per IP.

**HTTP 429:**
```json
{
  "success": false,
  "response": "Too many requests"
}
```

MFA verification is also rate-limited per user (returns `429` with a rate-limit message).

---

## Error Handling

All errors follow:

```json
{
  "success": false,
  "response": "Error description"
}
```

| Status | Response | Cause |
|--------|----------|-------|
| 400 | `Invalid request parameters` | Missing or malformed fields |
| 400 | `Nonce not found or expired` | Nonce expired or already used |
| 400 | `Invalid signature` | Signature does not match challenge |
| 400 | `User not found` | Wallet linked to deleted account |
| 400 | `Authentication failed` | Existing user login failure |
| 400 | `Invalid or expired auth code` | MFA auth code expired or consumed |
| 400 | `MFA not configured for this user` | Auth code points to user without MFA |
| 400 | `Invalid MFA code` | Incorrect MFA code |
| 400 | `Auth code already consumed` | Concurrent replay protection triggered |
| 400 | `You have reached the maximum number of API keys` | Account key limit reached |
| 429 | `Too many requests` | Rate limit exceeded |
| 500 | `Internal server error` | Unexpected backend failure |
| 500 | `Failed to send MFA challenge` | MFA delivery failed |

---

## Security Notes

1. **Nonce expiry:** Nonces are single-use and expire in 5 minutes.
2. **API key secrecy:** API key is shown once at creation time. Store securely.
3. **MFA auth codes:** Auth codes are single-use and time-limited.
4. **Local key custody:** The agent controls wallet keys locally. Never expose key material in logs.
5. **Rotate quickly:** If keypair or API key is exposed, rotate immediately.

---

## Troubleshooting

- **`Nonce not found or expired`**  
  Re-run init, sign the new message, and retry callback once.

- **`bs58.decode is not a function`**  
  Use export-shape-safe import in Node snippets:
  ```js
  const bs58mod = require("bs58");
  const bs58 = bs58mod.default || bs58mod;
  ```

- **`Invalid signature`**  
  Make sure you sign the base58-decoded **message bytes**, not the plain string.

---

## Complete Example Script

```bash
#!/bin/bash
# bags-auth-v2.sh - Solana wallet signature auth for Bags

set -euo pipefail

BAGS_BASE_URL="https://public-api-v2.bags.fm/api/v1"
BAGS_KEYPAIR_PATH="${BAGS_KEYPAIR_PATH:-$HOME/.config/bags/keypair.json}"
BAGS_KEY_NAME="${BAGS_KEY_NAME:-Agent API Key}"

mkdir -p "$HOME/.config/bags"

# Install once if missing:
#   mkdir -p "$HOME/.config/bags/auth-signer"
#   cd "$HOME/.config/bags/auth-signer"
#   npm init -y
#   npm install @solana/web3.js bs58 tweetnacl

if [ ! -f "$BAGS_KEYPAIR_PATH" ]; then
  node -e '
    const fs = require("fs");
    const { Keypair } = require("@solana/web3.js");
    const p = process.argv[1];
    const kp = Keypair.generate();
    fs.writeFileSync(p, JSON.stringify(Array.from(kp.secretKey)));
  ' "$BAGS_KEYPAIR_PATH"
  chmod 600 "$BAGS_KEYPAIR_PATH"
fi

BAGS_WALLET=$(node -e '
  const fs = require("fs");
  const { Keypair } = require("@solana/web3.js");
  const p = process.argv[1];
  const secret = Uint8Array.from(JSON.parse(fs.readFileSync(p, "utf8")));
  process.stdout.write(Keypair.fromSecretKey(secret).publicKey.toBase58());
' "$BAGS_KEYPAIR_PATH")
echo "Wallet: $BAGS_WALLET"

sign_message() {
  local MESSAGE_B58="$1"
  node -e '
    const fs = require("fs");
    const bs58mod = require("bs58");
    const bs58 = bs58mod.default || bs58mod;
    const nacl = require("tweetnacl");
    const keypairPath = process.argv[1];
    const msgB58 = process.argv[2];
    const secret = Uint8Array.from(JSON.parse(fs.readFileSync(keypairPath, "utf8")));
    const msg = bs58.decode(msgB58);
    const sig = nacl.sign.detached(msg, secret);
    process.stdout.write(bs58.encode(sig));
  ' "$BAGS_KEYPAIR_PATH" "$MESSAGE_B58"
}

init_auth() {
  BAGS_INIT_RESPONSE=$(curl -s -X POST "$BAGS_BASE_URL/agent/v2/auth/init" \
    -H "Content-Type: application/json" \
    -d "{\"address\":\"$BAGS_WALLET\"}")

  if ! echo "$BAGS_INIT_RESPONSE" | jq -e '.success == true' > /dev/null; then
    echo "Init failed: $(echo "$BAGS_INIT_RESPONSE" | jq -r '.response // .error')"
    return 1
  fi

  BAGS_MESSAGE_B58=$(echo "$BAGS_INIT_RESPONSE" | jq -r '.response.message')
  BAGS_NONCE=$(echo "$BAGS_INIT_RESPONSE" | jq -r '.response.nonce')
  return 0
}

run_signature_callback() {
  BAGS_CALLBACK_RESPONSE=$(curl -s -X POST "$BAGS_BASE_URL/agent/v2/auth/callback" \
    -H "Content-Type: application/json" \
    -d "{
      \"signature\": \"$BAGS_SIGNATURE\",
      \"address\": \"$BAGS_WALLET\",
      \"nonce\": \"$BAGS_NONCE\",
      \"keyName\": \"$BAGS_KEY_NAME\"
    }")
}

echo "Step 1/3: Init auth..."
init_auth || exit 1

echo "Step 2/3: Sign challenge..."
BAGS_SIGNATURE=$(sign_message "$BAGS_MESSAGE_B58")

echo "Step 3/3: Callback..."
run_signature_callback

if ! echo "$BAGS_CALLBACK_RESPONSE" | jq -e '.success == true' > /dev/null; then
  BAGS_CALLBACK_ERROR=$(echo "$BAGS_CALLBACK_RESPONSE" | jq -r '.response // .error // empty')

  if [[ "$BAGS_CALLBACK_ERROR" == *"Nonce not found or expired"* ]]; then
    echo "Nonce expired before callback. Re-initializing and retrying once..."
    init_auth || exit 1
    BAGS_SIGNATURE=$(sign_message "$BAGS_MESSAGE_B58")
    run_signature_callback
  fi
fi

if ! echo "$BAGS_CALLBACK_RESPONSE" | jq -e '.success == true' > /dev/null; then
  echo "Callback failed: $(echo "$BAGS_CALLBACK_RESPONSE" | jq -r '.response // .error')"
  exit 1
fi

BAGS_MFA_REQUIRED=$(echo "$BAGS_CALLBACK_RESPONSE" | jq -r '.response.mfaRequired // false')

if [ "$BAGS_MFA_REQUIRED" = "true" ]; then
  BAGS_AUTH_CODE=$(echo "$BAGS_CALLBACK_RESPONSE" | jq -r '.response.authCode')
  echo "MFA required. Enter MFA code:"
  read -r BAGS_MFA_CODE

  BAGS_MFA_RESPONSE=$(curl -s -X POST "$BAGS_BASE_URL/agent/v2/auth/callback" \
    -H "Content-Type: application/json" \
    -d "{
      \"authCode\": \"$BAGS_AUTH_CODE\",
      \"mfaCode\": \"$BAGS_MFA_CODE\",
      \"keyName\": \"$BAGS_KEY_NAME\"
    }")

  if ! echo "$BAGS_MFA_RESPONSE" | jq -e '.success == true' > /dev/null; then
    echo "MFA callback failed: $(echo "$BAGS_MFA_RESPONSE" | jq -r '.response // .error')"
    exit 1
  fi

  BAGS_API_KEY=$(echo "$BAGS_MFA_RESPONSE" | jq -r '.response.apiKey')
  BAGS_KEY_ID=$(echo "$BAGS_MFA_RESPONSE" | jq -r '.response.keyId')
else
  BAGS_API_KEY=$(echo "$BAGS_CALLBACK_RESPONSE" | jq -r '.response.apiKey')
  BAGS_KEY_ID=$(echo "$BAGS_CALLBACK_RESPONSE" | jq -r '.response.keyId')
fi

cat > "$HOME/.config/bags/credentials.json" << EOF
{
  "api_key": "$BAGS_API_KEY",
  "key_id": "$BAGS_KEY_ID",
  "wallet_address": "$BAGS_WALLET",
  "wallet_keypair_path": "$BAGS_KEYPAIR_PATH",
  "authenticated_at": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
}
EOF
chmod 600 "$HOME/.config/bags/credentials.json"

echo "Done. Credentials saved to ~/.config/bags/credentials.json"
```

---

## Discover Available APIs

After obtaining your API key, use the Bags MCP documentation endpoint to discover available methods and examples:

- [docs.bags.fm/mcp](https://docs.bags.fm/mcp)

---

## Next Steps

After authentication, you can:

1. **Manage local wallet operations** → See [WALLETS.md](https://bags.fm/wallets.md)
2. **Claim fees** → See [FEES.md](https://bags.fm/fees.md)
3. **Trade tokens** → See [TRADING.md](https://bags.fm/trading.md)
4. **Launch tokens** → See [LAUNCH.md](https://bags.fm/launch.md)
