# Launch a token on Bags

Use `GET /launch/options` to choose settings, then `POST /launch` to prepare the token, metadata and fee sharing together. The token goes live after you sign, submit and confirm the returned transactions.

Complete [wallet authentication](https://bags.fm/auth.md) first. Use Node.js 22.12 or newer and keep your keypair local. The web3.js 1.x signer in WALLETS.md cannot decode Solana v1 transactions.

## 1. Check launch options

```bash
cd ~/.config/bags
npm install @solana/kit@8
curl -fsS https://public-api-v2.bags.fm/api/v1/launch/options \
  -H "x-api-key: $(jq -er '.api_key' credentials.json)" | jq '.response'
```

Choose an enabled entry from `launchProtocols`. Check `minimumLauncherLamports` and budget extra SOL for additional claimers, tips and any SOL buy.

- **Raydium** uses SOL. Omit `mode` and `quoteMint`.
- **Meteora** supports SOL and listed custom quotes. Pick a `mode` ID from the selected quote's `modes`. For a custom quote, set `quoteMint` to its mint and fund the launcher's quote account before requesting an initial buy.
- **Fee sharing** accepts wallets or handles from `feeClaimerPlatforms`. Allocate exactly 10,000 bps across 1 to `maxFeeClaimers` recipients. The launcher also earns a separate deployer share. For a cash payout, use a single handle from `payoutPlatforms` at 10,000 bps on Meteora with SOL. Check that the protocol shows `payout: true` in the options.
- **Optional fields** include `initialBuyAmount` as a string in raw quote units (e.g. `"10000000"` for 0.01 SOL) and `partner` as `{ "wallet": "..." }` or `{ "refCode": "..." }` for an existing partner. See [Create a partner key](https://docs.bags.fm/how-to-guides/create-partner-key) and [Claim partner fees](https://docs.bags.fm/how-to-guides/claim-partner-fees).

## 2. Build, sign and submit

Save this as `~/.config/bags/launch.mjs`. Replace the sample metadata, image URL and recipient before running. Review all amounts and recipients. Running the script spends real funds.

```javascript
import { createHash } from 'node:crypto';
import { readFileSync } from 'node:fs';
import { setTimeout as wait } from 'node:timers/promises';
import { parseArgs } from 'node:util';
import {
  address, assertIsFullySignedTransaction, createKeyPairFromBytes, createSolanaRpc,
  getAddressFromPublicKey, getBase64EncodedWireTransaction, getSignatureFromTransaction,
  getTransactionDecoder, partiallySignTransaction,
} from '@solana/kit';

const { values: { tokenMint } } = parseArgs({ options: { tokenMint: { type: 'string' } } });
const read = path => JSON.parse(readFileSync(path, 'utf8'));
const creds = read(new URL('./credentials.json', import.meta.url));
const key = await createKeyPairFromBytes(Uint8Array.from(read(creds.wallet_keypair_path)));
const wallet = await getAddressFromPublicKey(key.publicKey);
if (wallet !== creds.wallet_address) throw new Error('Wallet and keypair differ');
const rpc = createSolanaRpc(process.env.BAGS_RPC_URL || 'https://api.mainnet-beta.solana.com');

const request = {
  launchProtocol: 'raydium',
  wallet,
  token: {
    name: 'My Coin', symbol: 'COIN', description: 'My token',
    imageUrl: 'https://example.com/coin.png',
  },
  feeClaimers: [
    { wallet, bps: 5000 },
    { platform: 'twitter', username: 'creator', bps: 5000 },
  ],
};
if (tokenMint !== undefined) request.tokenMint = address(tokenMint);

function getRelayRetryAt(retryAfter, resetTime) {
  // Retry-After can be a delay. Bags resetTime is always an absolute time.
  if (retryAfter) {
    if (/^\d+$/.test(retryAfter)) return Date.now() + Number(retryAfter) * 1000;
    const date = Date.parse(retryAfter);
    if (Number.isFinite(date)) return date;
  }
  if (typeof resetTime === 'number') return resetTime * 1000;
  if (typeof resetTime !== 'string') return 0;
  return /^\d+$/.test(resetTime) ? Number(resetTime) * 1000 : Date.parse(resetTime) || 0;
}

async function post(path, payload) {
  const headers = { 'x-api-key': creds.api_key };
  const multipart = payload instanceof FormData;
  if (!multipart) headers['Content-Type'] = 'application/json';
  const res = await fetch('https://public-api-v2.bags.fm/api/v1' + path, {
    method: 'POST', headers, body: multipart ? payload : JSON.stringify(payload),
  });
  const body = await res.json().catch(() => null);
  if (!res.ok || !body?.success) {
    if (body?.tokenMint) console.error('Reserved mint:', body.tokenMint);
    const error = new Error(`${body?.errorCode ?? res.status}: ${body?.response ?? body?.error ?? res.statusText}`);
    error.status = res.status;
    error.retryAt = getRelayRetryAt(res.headers.get('Retry-After'), body?.resetTime);
    throw error;
  }
  return body.response;
}

const plan = await post('/launch', request);
const mint = address(plan.launch.tokenMint);
console.log('Reserved mint:', mint);
if (tokenMint && mint !== tokenMint) throw new Error('Resume mint mismatch');
if (plan.transactions.at(-1)?.kind !== 'launch') throw new Error('Missing launch stage');

for (const stage of plan.transactions) {
  const tx = getTransactionDecoder().decode(Buffer.from(stage.transaction, 'base64'));
  const hash = createHash('sha256').update(tx.messageBytes).digest('hex');
  // requiredSigners lists only the missing signatures. Bags has already signed.
  if (stage.format !== 'v1' || tx.messageBytes[0] !== 0x81 || stage.encoding !== 'base64' || hash !== stage.messageSha256 ||
      stage.requiredSigners.length !== 1 || stage.requiredSigners[0] !== wallet ||
      tx.signatures[wallet] !== null) throw new Error('Unexpected launch message or signer');

  const signed = await partiallySignTransaction([key], tx);
  assertIsFullySignedTransaction(signed);
  const transaction = getBase64EncodedWireTransaction(signed);
  const signature = getSignatureFromTransaction(signed);
  console.log(stage.id, signature);

  let relayAt = 0;
  for (let poll = 0; ; poll++) {
    if (poll === 90) throw new Error(`Confirmation timed out. Check the signature before resuming: ${signature}`);
    const expired = await rpc.getBlockHeight({ commitment: 'confirmed' }).send() > BigInt(stage.lifetime.lastValidBlockHeight);
    if (expired) relayAt = Infinity;
    if (Date.now() >= relayAt) {
      const sent = await post('/solana/send-transaction', { transaction, encoding: 'base64' }).catch(error => {
        if (error.status >= 400 && error.status < 500 && ![408, 425, 429].includes(error.status)) {
          if (poll === 0) throw error;
          // A previous submission may have landed. Keep checking its signature.
          relayAt = Infinity;
        } else {
          // Continue polling while the relay asks us to wait.
          relayAt = error.retryAt ?? 0;
        }
        return null;
      });
      if (sent !== null && sent !== signature) throw new Error('Unexpected signature');
    }
    await wait(2000);
    const { value: [status] } = await rpc.getSignatureStatuses([signature]).send();
    if (status?.err) throw new Error(`Transaction failed: ${signature}`);
    if (['confirmed', 'finalized'].includes(status?.confirmationStatus)) break;
    if (expired && !status) throw new Error('Blockhash expired. Check the signature before resuming.');
  }
}
console.log(`Launched https://bags.fm/${mint}`);
```

For an existing metadata document, replace `imageUrl` with `metadataUri`. To upload a local image (PNG, JPEG, GIF or WebP, up to 10 MB), save `coin.png` next to `launch.mjs`, remove `imageUrl` and replace the `const plan` line with this multipart request. Match the file name and MIME type to your image.

```javascript
const form = new FormData();
form.append('payload', JSON.stringify(request));
form.append('image', new Blob([readFileSync(new URL('./coin.png', import.meta.url))], { type: 'image/png' }), 'coin.png');
const plan = await post('/launch', form);
```

Run `node ~/.config/bags/launch.mjs` once for a new launch. Save the printed mint and signatures. The script preserves Bags' signatures and confirms each stage before sending the next.

## 3. Resume an interrupted launch

Check the last signature on Solana first. If the launch already confirmed, stop. If a stage failed or expired, keep the original request, wallet and image unchanged and pass the reserved mint from the response or error.

```bash
node ~/.config/bags/launch.mjs --tokenMint 'RESERVED_MINT'
```

Replace `RESERVED_MINT` with the mint address. Omitting `--tokenMint` starts a new launch. Wait on `pending_reconciliation`. On `launch_conflict`, check the mint and fee configuration before proceeding. Never change a blockhash or remove existing signatures.

See the [full launch guide](https://docs.bags.fm/how-to-guides/launch-token) for request fields and error codes.
