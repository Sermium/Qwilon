<div align="center">

<img src="rwa-WebApp/public/icon-192.png" alt="Qwilon logo" width="96">

# Qwilon

**Tokenize real-world assets, raise funds for them, and trade them, with KYC built into the token.**

[![CI](https://github.com/Sermium/Qwilon/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sermium/Qwilon/actions/workflows/ci.yml) ![Networks: 4 testnets](https://img.shields.io/badge/networks-4%20testnets-D4AF37) ![Next.js 16](https://img.shields.io/badge/Next.js-16-black) ![Solidity 0.8.20](https://img.shields.io/badge/Solidity-0.8.20-363636) [![License: BUSL-1.1](https://img.shields.io/badge/license-BUSL--1.1-blue)](LICENSE)

[Website](https://qwilon.com) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Contracts](#smart-contracts) · [Status](#project-status)

<a href="https://qwilon.com"><img src="Documents/images/qwilon-home.png" alt="Qwilon home page: Tokenize real-world assets. Unlock global value." width="800"></a>

</div>

Qwilon (developed as *RWA Experts*) is a platform for turning real estate, commodities, company equity, art and other assets into compliant security tokens. An asset owner applies, a reviewer approves, and the contracts deploy a permissioned token. Verified investors then fund the project in stablecoins or by card.

> [!IMPORTANT]
> Qwilon runs on **testnets only**. This repository contains no published audit report, so don't use the contracts with real funds. See [Project status](#project-status) for what is finished and what isn't.

## How it works

```mermaid
flowchart LR
    A[Owner applies,<br/>admin reviews] --> B[Token and escrow<br/>deployed on-chain]
    B --> C[Verified investors<br/>fund the escrow]
    C -->|completed| D[Investors claim tokens,<br/>owner paid by milestone]
    C -->|cancelled<br/>or stalled| E[Investors<br/>claim refunds]
```

1. **Verify.** Users submit identity documents and a liveness check. A reviewer decides, and an approval produces a signed proof that the wallet registers on-chain.
2. **Apply.** The asset owner describes the asset, uploads documents and pays any submission fee.
3. **Deploy.** After approval, a factory contract deploys the security token, and an escrow vault for projects raising funds. The factory keeps no role on the token.
4. **Fund.** Investments sit in the escrow vault, booked separately for each project.
5. **Release or refund.** Once the project is completed, investors claim their tokens and the owner is paid milestone by milestone. If a funded project isn't completed within 90 days, investors can claim refunds instead.

## Features

| Area | What it does |
|---|---|
| **Tokenization** | Application, document upload, admin review, payment and on-chain deployment |
| **Crowdfunding** | Project pages, stablecoin and Stripe investments, milestone proofs and reviews |
| **KYC** | Four tiers, document reading (OCR and MRZ), face liveness, linked wallets, GDPR export and deletion |
| **Compliance** | KYC enforced on token transfers, plus country, accreditation, lock-up and maximum-balance modules |
| **Trading** | Markets for security tokens and crypto pairs, plus trade deals with escrow and disputes |
| **Administration** | KYC reviews, project approval, funding validation, fees, disputes, roles and an activity log |
| **Mobile** | Expo app with an encrypted in-app wallet and biometric unlock |

### KYC tiers

These are the defaults seeded by [`schema.sql`](rwa-WebApp/database/schema.sql). They are stored in the database and can be changed there.

| Tier | Total investment limit | Intended for |
|---|---|---|
| Bronze | $10,000 | Basic verification |
| Silver | $50,000 | Enhanced verification |
| Gold | $500,000 | Accredited investors |
| Diamond | Unlimited | Institutions |

## Architecture

```mermaid
flowchart TB
    W[Web app<br/>Next.js 16, wagmi, viem] --> API[API routes<br/>signed wallet sessions]
    M[Mobile app<br/>Expo, React Native] --> API
    API --> DB[(Supabase<br/>Postgres)]
    API --> S[Stripe]
    API --> P[IPFS via Pinata<br/>KYC files in Google Drive]
    W --> SC[EVM contracts<br/>Solidity 0.8.20]
    M --> SC
    API -->|KYC proofs, escrow operations| SC
```

| Folder | Contents |
|---|---|
| [`rwa-WebApp/`](rwa-WebApp) | The main product: web app, API routes and database schema |
| [`rwa-evm/`](rwa-evm) | Solidity contracts, tests and deployment scripts (Hardhat) |
| [`rwa-mobile/`](rwa-mobile) | Mobile app (Expo SDK 54) |
| [`rwa-solana/`](rwa-solana) | Early Anchor prototype; doesn't build yet |
| [`rwa-sui/`](rwa-sui) | Move prototype; not connected to the apps |
| [`Documents/`](Documents) | API reference, go-to-market notes and pitch material |

Each project has its own `package.json`; there is no shared workspace.

## Quick start

You need [Node.js](https://nodejs.org) 20 or later, and a [Supabase](https://supabase.com) project for the web app.

```bash
git clone https://github.com/Sermium/Qwilon.git
cd Qwilon
```

### Web app

1. In a new Supabase project, run [`database/schema.sql`](rwa-WebApp/database/schema.sql), then the files in [`database/migrations/`](rwa-WebApp/database/migrations).
2. Create `rwa-WebApp/.env.local`:

   ```ini
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   # Signs login sessions: 32+ random characters (openssl rand -base64 48)
   SESSION_SECRET=
   NEXT_PUBLIC_APP_URL=http://localhost:3000
   # From https://cloud.reown.com
   NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=
   # Avalanche Fuji; without this the app defaults to Polygon mainnet, which has no contracts
   NEXT_PUBLIC_DEFAULT_CHAIN_ID=43113
   ```

3. Install and run:

   ```bash
   cd rwa-WebApp
   npm ci
   npm run dev
   ```

4. Open <http://localhost:3000>. To reach `/admin`, add your wallet address **in lowercase** to the `admin_roles` table with the role `super_admin`.

> [!NOTE]
> Payments also need `database/2026-10-25-payment-verification.sql`. `schema.sql` doesn't include the fundraising tables yet, so on a new database remove the two `uq_fundraising_investments_*` statements from that file before running it. The fundraising page, `/raise`, won't work without those tables.

<details>
<summary><b>Optional services and their variables</b></summary>

Never prefix a secret with `NEXT_PUBLIC_`: those values are sent to the browser.

| Feature | Variables |
|---|---|
| KYC proofs and encryption | `VERIFIER_PRIVATE_KEY`, `KYC_WALLET_HASH_SECRET`, `KYC_AUDIT_HASH_SECRET`, `KYC_ENCRYPTION_KEY` (64 hex characters) |
| KYC document storage | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REFRESH_TOKEN`, `GOOGLE_DRIVE_FOLDER_ID` |
| Card payments | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` |
| IPFS uploads | `PINATA_API_KEY`, `PINATA_SECRET_KEY` |
| Admin escrow operations | `ADMIN_PRIVATE_KEY` |
| Exchange deposits | `EXCHANGE_DEPOSIT_ADDRESS` (deposits are refused until it is set) |
| Testnet payments in production | `ALLOW_TESTNET_PAYMENTS=true` |
| Email | `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`, `EMAIL_FROM` |
| Scheduled and internal calls | `CRON_SECRET`, `INTERNAL_API_KEY` |

</details>

### Smart contracts

```bash
cd rwa-evm
npm ci
npm test
```

To deploy to a testnet, put `PRIVATE_KEY` (a funded test wallet) in `rwa-evm/.env`, then run for example `npm run deploy:amoy`. Set `ETHERSCAN_API_KEY` as well to verify the contracts.

### Mobile app

```bash
cd rwa-mobile
npm ci
cp .env.example .env   # fill in the required values
npm start
```

The app shows a configuration error at startup if a required value is missing.

## Smart contracts

The token follows the ERC-3643 model: transfers go through KYC and compliance checks. KYC data stays off-chain; the contracts only verify an EIP-712 proof signed by the platform.

| Contract | Role |
|---|---|
| [`KYCVerifier`](rwa-evm/contracts/KYCVerifier.sol) | Checks signed KYC proofs and collects the registration fee |
| [`RWASecurityToken`](rwa-evm/contracts/core/RWASecurityToken.sol) | Permissioned token with freezing, forced transfer and wallet recovery |
| [`ModularCompliance`](rwa-evm/contracts/compliance/ModularCompliance.sol) | Runs the transfer rules an issuer chooses |
| [`RWALaunchpadFactory`](rwa-evm/contracts/core/RWALaunchpadFactory.sol) | Deploys crowdfunding projects |
| [`RWAEscrowVault`](rwa-evm/contracts/core/RWAEscrowVault.sol) | Holds investments, releases milestones and pays refunds |
| [`RWATokenizationFactory`](rwa-evm/contracts/tokenize/RWATokenizationFactory.sol) | Deploys standalone asset tokens |
| [`RWATradeEscrow`](rwa-evm/contracts/tokenize/RWATradeEscrow.sol) | Settles peer-to-peer token trades in stablecoins |
| [`RWASecurityExchange`](rwa-evm/contracts/RWASecurityExchange.sol) | On-chain order book for security tokens |
| [`DisputeManager`](rwa-evm/contracts/core/DisputeManager.sol) | Handles disputes on completed projects |
| [`DividendDistributor`](rwa-evm/contracts/core/DividendDistributor.sol) | Distributes income to token holders |

### Testnet deployments

| Network | KYC verifier | Launchpad factory | Tokenization factory | Exchange |
|---|---|---|---|---|
| Avalanche Fuji | [`0x3CA5…de7B`](https://testnet.snowtrace.io/address/0x3CA5b7e66cF25E8C761aA07f318e06B83d0bde7B) | [`0x90FF…6Bd3`](https://testnet.snowtrace.io/address/0x90FF863603b9450F185E3641c6EF3df469886Bd3) | [`0x4a8F…FF66`](https://testnet.snowtrace.io/address/0x4a8FBb0F4927094ab5caD161D90E7d68eB1eFF66) | [`0x35F9…C673`](https://testnet.snowtrace.io/address/0x35F9aeFb01C0098532c2eD5D8DB27FcBDc35C673) |
| Polygon Amoy | [`0xee84…4D6f`](https://amoy.polygonscan.com/address/0xee84Effbdb909Daef5e8D6184C64953d7cE04D6f) | [`0xA175…FBB1`](https://amoy.polygonscan.com/address/0xA17550d09BB649cF889Ce03A1cA21a9A1ffaFBB1) | [`0xdd9D…6587`](https://amoy.polygonscan.com/address/0xdd9DE39D830DBA48935ac8640e796E362C696587) | [`0x30ff…D918`](https://amoy.polygonscan.com/address/0x30ff1F658622EF61c694eB9D376B4137530aD918) |
| BNB Testnet | [`0x6974…c7d8`](https://testnet.bscscan.com/address/0x697430F860eC4eC6506317B0225861860B76c7d8) | [`0x0F0b…7bDF`](https://testnet.bscscan.com/address/0x0F0b2B1763C49758423f952dEf41d638C8dE7bDF) | [`0x9Aad…2438`](https://testnet.bscscan.com/address/0x9Aad3BbaDc5ACa3Edf15285E0Fc8C8229d202438) | [`0xe233…5D9c`](https://testnet.bscscan.com/address/0xe233382adAb62B569D2b392FdeE5000457135D9c) |
| Cronos Testnet | [`0x502e…9482`](https://cronos.org/explorer/testnet3/address/0x502e3c88828db1b478c38CD251Bfe861429b9482) | [`0x02D0…43D9`](https://cronos.org/explorer/testnet3/address/0x02D074440967709a56E91cDACfdB37f8Ca2843D9) | [`0xA79b…961b`](https://cronos.org/explorer/testnet3/address/0xA79bdd0f2B60F1af34Bf35a9cf05b1e31714961b) | [`0xd24e…A2dF`](https://cronos.org/explorer/testnet3/address/0xd24e102B207f55a7B13F2d269de5ebC2B526A2dF) |

The app reads these from [`deployments.ts`](rwa-WebApp/src/config/deployments.ts). Deployed versions can lag behind the source. Ethereum, Polygon, Avalanche, Arbitrum, Base, Optimism, BNB Chain, Cronos and Sepolia are configured, but nothing is deployed on them.

## Security

- **Sign-in.** A wallet signs a message once, and the server sets an `httpOnly` session cookie valid for 8 hours. Admin roles are checked again on every request.
- **Payments.** Deposits and investments are recorded only after the server has checked the transaction or the Stripe payment itself.
- **Personal data.** Sensitive KYC fields are encrypted with AES-256-GCM, and wallets are indexed by a keyed hash.
- **Escrow.** Each project's funds are booked separately, and emergency withdrawals can't touch money owed to users.
- **Mobile wallet.** The recovery phrase is encrypted with XChaCha20-Poly1305, using a key derived from the PIN and a secret kept on the device.

Found a vulnerability? Please email <security@qwilon.com> rather than opening a public issue.

## Tests

| Project | Command | Covers |
|---|---|---|
| Web app | `npx vitest run` | Access control on API routes, KYC, payments |
| Contracts | `npm test` | Token, KYC verifier, factories, escrow, exchange |
| Mobile | `npm test` | Wallet encryption, PIN and biometric unlock |

[CI](.github/workflows/ci.yml) runs the web app and contract tests on every pull request, and stops the number of TypeScript errors from growing.

## Project status

| Part | State |
|---|---|
| Tokenization, crowdfunding, KYC, admin | Implemented, on testnets |
| Exchange | In progress: placeholder balances on crypto pairs, and withdrawals aren't processed yet |
| Trade deals | In progress: deals can be created, but the deal pages still show sample data |
| Dividends | Contract only; no claim page yet |
| Mobile app | In progress: the home and messages screens show sample data |
| Solana and Sui | Prototypes |
| Security audit | No report published |

## Documentation

- [API overview](Documents/API-sumup.md) and [full API reference](Documents/API.md). Both predate signed sessions: where they mention the `x-wallet-address` header for authentication, use [wallet sign-in](rwa-WebApp/README.md#wallet-sign-in) instead.
- [How the platform works](RWA-experts-how-it-works.docx) and the [white paper](RWA-EXPERTS-whitepaper.docx)
- [Guides for investors and asset owners](https://qwilon.com/docs)

## Contact and license

Questions or partnerships: <contact@qwilon.com>

Qwilon is source-available under the [Business Source License 1.1](LICENSE). You may read, copy, modify and test the code, but production use needs a commercial license from Qwilon Ltd. Each version becomes available under the GPL v2.0 or later on December 24, 2030, or four years after it was first published under this license, whichever comes first.

Files with a different SPDX identifier keep that license. These are the contract interfaces, the test mocks and four compliance contracts modelled on ERC-3643 (`ModularCompliance`, `AbstractModule`, `ClaimTopicsRegistry` and `TrustedIssuersRegistry`), plus the abandoned contracts in `contracts useless/`.

*Nothing here is investment advice or an offer to sell securities.*
