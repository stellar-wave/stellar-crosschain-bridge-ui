# Stellar Crosschain Bridge UI

A modular frontend and TypeScript SDK for bridging assets between Stellar and EVM-compatible chains. Pluggable adapters for Axelar and Wormhole — one interface, multiple bridge backends.

## Features

- Bridge XLM and Stellar assets to/from Ethereum, Polygon, Avalanche, and more
- Pluggable SDK adapters for Axelar GMP and Wormhole token bridge
- Real-time cross-chain transaction status tracking
- Fee breakdown before confirmation
- Transfer history panel indexed from both chains

## Technical Architecture

- **TypeScript SDK:** Unified `bridge({ from, to, asset, amount, adapter })` function. The `axelar` adapter uses Axelar's JS SDK for GMP calls originating from Stellar. The `wormhole` adapter handles VAA (Verified Action Approval) fetching and redemption on the destination chain. Shared `utils/` for fee estimation and transaction status polling.
- **Frontend:** Next.js 14 + Tailwind CSS. Chain selector with logos and network names. Asset picker filtered by the selected source chain. Fee summary card showing bridge fee, gas estimate, and estimated arrival time. Transaction tracker polling the indexer for status updates.
- **Indexer:** Node.js + `stellar-sdk` + `ethers.js`. Watches Horizon for Stellar-side bridge events and EVM RPC for destination-chain redemptions. Stores transfer records in Postgres with `txHash`, `status`, `fromChain`, `toChain`, `amount`, and `timestamp`.

## Project Structure
```
stellar-crosschain-bridge-ui/
├── frontend/
│   └── src/
│       ├── components/
│       ├── hooks/
│       ├── lib/
│       └── pages/
├── sdk/
│   └── src/
│       ├── axelar/
│       ├── wormhole/
│       ├── utils/
│       └── index.ts
├── indexer/
│   └── src/index.ts
├── tests/
│   ├── unit/
│   └── integration/
├── scripts/deploy.sh
└── docs/bridge-architecture.md
```

## Getting Started

### Prerequisites
- Node.js >= 18
- Freighter browser wallet
- MetaMask (for EVM destination chains)

### Install & Run
```bash
cd sdk && npm install && npm run build
cd indexer && npm install && npm start
cd frontend && npm install && npm run dev
```

## Drips Wave Program

This repository participates in the [Drips Wave Program](https://drips.network) — an on-chain funding mechanism that routes rewards directly to contributors who solve scoped GitHub issues.

### How to Earn Rewards as a Contributor

1. **Create a Drips account** — Go to [drips.network](https://drips.network), connect your wallet (MetaMask or WalletConnect), and complete account setup.
2. **Browse open issues** — Check the [Issues tab](../../issues) of this repo. Each issue is tagged with a complexity label:
   - `complexity: trivial` — Docs, chain logo assets, UI copy, test stubs (~low reward)
   - `complexity: medium` — New chain adapter, transfer history UI, fee calculator improvement (~mid reward)
   - `complexity: high` — New bridge protocol adapter, indexer Postgres migrations, security review (~high reward)
3. **Claim your issue** — Comment on the issue you want to work on. The maintainer will assign it to you via Drips.
4. **Submit a PR** — Fork the repo, create a branch `git checkout -b feat/your-feature`, and open a PR referencing the issue number.
5. **Get paid** — Once the PR is merged and verified, rewards are streamed directly to your wallet via Drips.

### Contribution Guide
- Fork the repo and create a branch: `git checkout -b feat/your-feature`
- Write tests for any new adapter or indexer logic
- Open a PR with a clear description and link to the claimed issue

## License

MIT