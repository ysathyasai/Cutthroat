# Cutthroat

A team-built Cardano donation **prototype** using Next.js, React, Tailwind CSS, and the Mesh SDK. The campaign and update pages use fixed sample data. They do not accept donations, publish live updates, or run subscriptions.

[Project screenshots](./Screenshots/) · [Presentation](./Screenshots/Presentation1.pptx) · [MIT license](./LICENSE)

## Run locally

Use a supported Node.js LTS release and npm. From the repository root:

```bash
npm ci
npm run dev -- --hostname 127.0.0.1
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000). A successful `GET /api/hello` confirms that the local server responds. It does not check wallet connectivity, blockchain access, or IPFS. No environment file, wallet, seed phrase, or API credential is needed for these steps.

The previous hosted demo is unavailable. Use the local setup or the screenshots.

## Explore the prototype

| Route | What it shows |
| --- | --- |
| `/` | The landing page and a separate testnet-only wallet form. |
| `/campaigns` | Three non-transactional campaign cards with example amounts, dates and funding progress. |
| `/updates` | A read-only sample feed. It does not collect email or post updates. |
| `/dashboard` | A disconnected state until a wallet is connected, plus a wallet asset view. The refresh logic has been checked with simulated wallets. |
| `/api/hello` | Local server health as JSON. |

The file-based routes live in [`src/pages/`](./src/pages/), with the demo UI in [`src/components/`](./src/components/). Mesh connects the wallet-facing components; campaign and update content comes from the local component data, not from Cardano or a database. A separate metadata API and IPFS helpers are present in source but are not exercised by the quick start.

This is not a live fundraising service. Real payments, on-chain confirmation, production reliability, and IPFS uploads are not covered by the local checks. Do not use a mainnet or funded wallet to test this prototype. Keep private API credentials and recovery phrases out of the repository and browser-visible configuration.

## Development checks

```bash
npm run check   # ESLint and TypeScript, with no credentials needed
npm run build   # Build the local production artifact without publishing it
```

Use the committed lockfile. For a local smoke test, check the four page routes and `GET /api/hello` without connecting a wallet or sending a transaction.

## 👥 Contributors

We're grateful to our amazing team of contributors who made Cutthroat possible:

- **Sathya Sai** - Blockchain Integration Specialist
- **Adithya** - Project Architect
- **Surya Guttapalli** - Frontend Developer & UI/UX Designer
- **Sai Charan Koganti** - Smart Contract Developer
- **Saketh Mantol** - Infrastructure Manager
- **Varshith** - Resource Finder

## License

[MIT](./LICENSE). Report issues in the [GitHub issue tracker](https://github.com/ysathyasai/Cutthroat/issues).
