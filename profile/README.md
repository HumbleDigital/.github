# [humble]digital

[humble]digital is the software and developer tools home of Humble Digital LLC, a Raleigh, NC studio run by Heather Carolan and David Carolan.

## Live tools

### LFGBot

Wallet forensics and token scans for Solana agents. Try one wallet free, then pay $0.003 to $0.05 a call in USDC. No account, no API key, and no buy or sell signals.

LFGBot is a hosted MCP server and REST API with 19 tools. wallet_pnl is free. The other 18 are paid per call in USDC on Solana mainnet over x402 v2. It returns raw data and evaluation metrics only.

- Site: https://lfgbot.humbledigital.net
- MCP endpoint (StreamableHTTP): https://lfgbot.humbledigital.net/mcp
- REST: POST /api/tools/{tool}
- Tool list, prices, and payment steps for agents: https://lfgbot.humbledigital.net/llms.txt

Run the free call now. Swap in any Solana wallet address:

```sh
curl -s -X POST https://lfgbot.humbledigital.net/api/tools/wallet_pnl -H "Content-Type: application/json" -d '{"wallet":"<SOLANA_WALLET>"}'
```

A paid route answers with HTTP 402 and the price. Pay and retry with an x402 client such as AgentCash or the pay.sh CLI. The steps are in llms.txt.

### summonTheWarlord

An open-source, macOS-native Solana swap CLI. Swaps are quoted, built, and sent through SolanaTracker Raptor with no API key, and signed locally on your machine. Your private key rests in the macOS Keychain, and the raw key bytes are zeroed once the signing key is imported. A 0.4% platform fee is taken from the SOL side of each swap. MIT license.

```sh
npm install -g @vault77/summon
summon man
summon setup
```

Requires macOS and Node.js 24.24.0 or newer. `summon` executes live, irreversible on-chain swaps, so verify the mint address and amount before every trade.

- Source and docs: https://github.com/HumbleDigital/summonTheWarlord
- npm: https://www.npmjs.com/package/@vault77/summon

## Developer tools

### TADPOLE

A Node.js tool that reads a Solana liquidity pool and prints its spot price, either as a one-time snapshot or as a live feed. Give it a token mint, pick a pool, and it decodes the pool's on-chain state with Anchor IDLs and derives the price from the pool's reserves. Live mode also labels the pool's state and tracks reserve flow. It only reads. It holds no wallet and signs nothing.

```sh
git clone https://github.com/HumbleDigital/TADPOLE.git
cd TADPOLE
npm install
npm run app -- <TOKEN_MINT>
```

It needs an RPC endpoint and a SolanaTracker Data API key. Setup and the full command list are in the repository README.

- Source and docs: https://github.com/HumbleDigital/TADPOLE

## About Humble Digital LLC

Heather designs and markets. David builds systems. Small businesses work with the two of them directly, with no agency layer in between. Design, branding, and systems work are at https://humbledigital.net.

## Contact

- Email: humbledigital+github@mail.grokbot.com
- Humble Digital: https://humbledigital.net
- LFGBot: https://lfgbot.humbledigital.net
