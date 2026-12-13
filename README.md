<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/arva-mark-white.png" />
    <img src="docs/img/arva-mark.png" width="96" alt="ARVA" />
  </picture>
</p>

<h1 align="center">ARVA</h1>

<p align="center">
  <b>Open credit for digital grain warrants, on Solana.</b><br/>
  A producer locks a tokenized grain warrant as collateral and receives USDC in seconds from an open liquidity pool, without selling the harvest.
</p>

<p align="center">
  <a href="https://github.com/alejandrocol-dev/Arva/actions/workflows/tests.yml"><img src="https://github.com/alejandrocol-dev/Arva/actions/workflows/tests.yml/badge.svg" alt="Program tests" /></a>
  <img src="https://img.shields.io/badge/Solana-devnet-6355F6?style=flat-square&logo=solana&logoColor=white" alt="Solana devnet" />
  <img src="https://img.shields.io/badge/Anchor-1.1.2-1B1440?style=flat-square" alt="Anchor" />
  <img src="https://img.shields.io/badge/Next.js-16-17132B?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/USDC-test%20funds-22D3EE?style=flat-square" alt="Test USDC" />
  <img src="https://img.shields.io/badge/status-unaudited-FFB38A?style=flat-square" alt="Unaudited" />
</p>

<p align="center">
  <a href="https://arva-devnet.vercel.app"><b>Live app (devnet)</b></a> ·
  <a href="https://www.youtube.com/watch?v=U3BmPIDHUDw"><b>Demo video</b></a> ·
  <a href="https://explorer.solana.com/address/AERC53ZiqizgjYdJK9hCeGtSk6PfzwnEn2z3wkMKiqiJ?cluster=devnet"><b>Program on Explorer</b></a> ·
  <a href="docs/SPEC.md"><b>Technical spec</b></a> ·
  <a href="#run-it-locally"><b>Run it</b></a>
</p>

> [!IMPORTANT]
> ARVA runs **only on Solana devnet** (Solana's test network: funds come from a faucet and have no real value). The certifier and the price oracle are **simulated**, and warrant tokens are **test representations** of a warrant, not registered legal titles. The code is **not audited**.

<p align="center">
  <a href="https://www.youtube.com/watch?v=U3BmPIDHUDw">
    <img src="docs/img/landing-hero.jpg" alt="ARVA landing hero — watch demo video" />
  </a><br/>
  <sub>Click the image above to watch the <a href="https://www.youtube.com/watch?v=U3BmPIDHUDw">demo video</a>, or open the <a href="https://arva-devnet.vercel.app">live devnet app</a>.</sub>
</p>

---

## The harvest exists. The capital doesn't.

Stored grain is a real asset, but an illiquid one. A producer can have 100 tons of soy sitting in a silo bag, roughly USD 35,000 of goods, and still lack working capital for the next season. Seed, fuel and debt are due on the planting calendar, not the selling one.

Argentina already has a legal instrument over that asset: the **warrant**, a credit title that represents stored goods (**Law 9,643**, modernized by **DNU 70/2023** to enable electronic warrants and lot splitting). In practice, using it as collateral is limited to banks and brokers: bilateral deals, manual paperwork and approval times that don't match the season.

**ARVA turns the warrant into programmable collateral.** The warrant is represented on-chain as one token per ton (in this demo, a test token issued by a simulated certifier; linking it to a registry such as A3 Mercados or Matba Rofex is the next milestone). The producer locks it in the program's vault, and an open USDC pool originates the loan. Repay, and the collateral is released. If the grain price breaks the liquidation threshold, anyone can liquidate the position under public rules.

<p align="center">
  <img src="docs/img/landing-problem.jpg" alt="The harvest exists. Now, so does the capital." />
</p>

---

## How it works

```
 Certified warrant  ──►  ARVA program vault  ──►  Open USDC pool
  (1 token = 1 t)        (PDA, no private key)     (anyone can supply)
```

| | Step | What happens on-chain |
|---|---|---|
| 1 | **Certify** | The certifier registers a warrant (silo ID, grain, tons) and mints tokens to the producer. |
| 2 | **Supply** | Anyone deposits USDC into the liquidity pool. |
| 3 | **Borrow** | The producer locks the full warrant and receives **70%** of its value (fixed in this MVP), minus a **0.75%** origination fee. |
| 4 | **Repay** | Principal plus simple interest (accrued per second) is paid back and the tokens are returned. |
| 5 | **Liquidate** | If debt exceeds **80%** of the collateral value, anyone can liquidate: the warrant tokens move from the vault to the pool treasury, and the liquidator earns **5%** of them as a bonus. |

**Example:** 100 t of soy at 350 USDC/t = 35,000 USDC of collateral → 24,500 USDC loan → **≈ 24,316 USDC** received after the fee. The position becomes liquidatable if soy falls below **306 USDC/t**.

---

## Why on-chain

- **Programmable collateral.** It locks itself, releases itself on repayment, and once a loan is unhealthy anyone can liquidate it under rules enforced by code.
- **Public audit trail.** Every loan, repayment and liquidation is a transaction anyone can inspect.
- **No custodian.** The collateral sits in a program-derived vault with no private key.
- **Seconds and cents.** Solana's speed and fees make lending to smaller producers viable.

---

## Market context

- **Growing instrument:** warrants worth **US$2,079M were issued in Argentina in 2025 (+93% YoY)**, with digital warrant platforms already launched by A3 Mercados and Matba Rofex.
- **Where ARVA fits:** ARVA does not digitize warrants; it acts as the **open liquidity and credit layer on top** of digital warrants, targeting tickets (US$20-50k, self-service, in seconds) that bespoke institutional structures (~US$1M deals) cannot economically serve.

| | Existing players | How ARVA differs |
|---|---|---|
| A3 Mercados / Matba Rofex | Issue and register digital warrants | They are issuance. ARVA can be their liquidity layer |
| Banks and brokers | Lend against warrants bilaterally | ARVA uses an open pool and public rules |
| Agrotoken, Nera, SiloReal | Tokenize or monitor grain and silo bags | Different instrument. ARVA works on the legal warrant |

---

## The app

<p align="center">
  <img src="docs/img/dashboard.png" alt="ARVA dashboard reading live data from devnet" /><br/>
  <sub>Pool, loans and tokenized tons are read from the deployed program on devnet. Simulated in this MVP: the certifier, the price oracle and the global market view. Test funds only.</sub>
</p>

- **Landing** that explains the product in plain language, with an interactive **liquidation simulator** (move tons, LTV and price).
- **Dashboard** with pool liquidity, outstanding debt, tokenized tons, charts and the latest program transactions linked to Solana Explorer.
- **Review screen before every signature:** what you give, what you get, the fee and the liquidation price.
- **Risk in plain language:** four tiers (Healthy, Watch, At risk, Liquidatable) plus how far the price can drop.
- **Guided tour** on every screen, in **English and Spanish**.
- **Role-separated UI:** regular wallets see the producer flow (Overview, Borrow, Earn) with a one-click starter kit; Certifier and Admin panels only appear for operator wallets enforced on-chain.

### Real vs. simulated

| Real (on devnet) | Simulated |
|---|---|
| The program, accounts, signatures and public record | The certifier (in production, a licensed warehouse) |
| The collateral vault, repayment and permissionless liquidation | The price oracle (in production, a market feed) |
| SPL warrant tokens and the USDC liquidity pool | What the tokens represent: test warrants, not registered titles |
| | Test USDC and the labeled "global market" view in the UI |

---

## Try it

- **Landing (no wallet needed):** [arva-devnet.vercel.app](https://arva-devnet.vercel.app) — includes the interactive liquidation simulator and product overview.
- **Live app (Solana devnet):** [arva-devnet.vercel.app/app](https://arva-devnet.vercel.app/app)

To test an on-chain loan on devnet:

1. On a desktop browser, install **Phantom** and switch it to **devnet** (Settings → Developer Settings → Testnet mode → Solana devnet).
2. Open **[arva-devnet.vercel.app/app](https://arva-devnet.vercel.app/app)** and connect Phantom.
3. Click **Get starter kit**: it sends your wallet devnet SOL for fees, test USDC and a 100 t demo warrant.
4. Go to **Borrow**, review the loan (LTV, fee, liquidation price) and sign it in Phantom.
5. Open the transaction in Solana Explorer, then **Repay** and watch the warrant return to your wallet.
6. Check **Your activity** on the Overview: every step with its real signature.

Moving the price and certifying warrants are operator roles enforced on-chain, so they don't appear for regular wallets. The [demo video](https://www.youtube.com/watch?v=U3BmPIDHUDw) shows the operator flow: a 30% price drop and a permissionless liquidation.

---

## Security and known limitations

What the program enforces:

- **Custody without keys.** Collateral sits in an ATA owned by the `["warrant_vault", warrant]` PDA; only the program can move it.
- **Full collateral.** `borrow` sizes the loan on `warrant.tons` and requires the borrower to lock exactly that many tokens (`CollateralMismatch` otherwise).
- **Permissionless liquidation.** When `value × 80% < debt`, anyone can call `liquidate`: collateral moves to the pool treasury (`["pool_vault"]` PDA) and the caller earns a 5% bonus. A loan can only be liquidated once.
- **Price circuit breaker.** Each `set_price` update can at most halve or double the current price (`PriceChangeTooLarge`).
- **Checked math.** All amounts are integers with `u128` intermediates and checked operations.

Known limitations of this MVP:

- **Single price authority** with no maximum price age (so anyone can test the devnet app at any time).
- **Seized collateral stays in the pool treasury** (no auction or sale instruction yet to convert it back to USDC).
- **Lender side:** deposits do not mint LP shares or support withdrawals yet; interest and fees accrue to the pool as a whole.
- **Fixed 70% LTV** and **classic SPL Token** (Token-2022 freeze/encumbrance is planned).
- **Single-signer admin keys** and **unaudited code**.

---

## Roadmap

1. **Real certification:** licensed warehouse signs issuance and links tokens to registered warrants.
2. **Real prices:** dedicated price authority with maximum price age and market feed.
3. **Complete liquidation:** auction or sell seized warrants back into USDC for the pool.
4. **Lender side:** LP shares on deposit, `withdraw_liquidity`, and protocol fee routing.
5. **On-chain encumbrance & multisig:** Token-2022 frozen warrant mint and Squads multisig for operator authorities.
6. **Legal review and security audit** before any mainnet use.

---

## Built with

| Layer | Stack |
|---|---|
| On-chain program | Anchor 1.1.2 + SPL Token (classic), single program |
| Tests | Rust + LiteSVM (`cargo test`), 18 tests covering instructions and negative cases |
| Frontend | Next.js 16 + TypeScript + Tailwind + Solana Wallet Adapter (Phantom) |
| Scripts | TypeScript (devnet setup, full cycle, inspection) |

**Instructions:** `initialize` · `set_price` · `register_warrant` · `deposit_liquidity` · `borrow` · `repay` · `liquidate`

**Program ID (devnet):** [`AERC53ZiqizgjYdJK9hCeGtSk6PfzwnEn2z3wkMKiqiJ`](https://explorer.solana.com/address/AERC53ZiqizgjYdJK9hCeGtSk6PfzwnEn2z3wkMKiqiJ?cluster=devnet)<br/>
**Test USDC mint:** `12KPRGKraqyydu8favsGtMGqqm23YUEwgc3TVHGwjuef`

```
programs/arva/   Anchor program (src/, tests/)
app/             Next.js frontend (landing at public/index.html, app at /app)
scripts/         Devnet scripts (TS)
docs/SPEC.md     Technical specification
docs/DESIGN.md   UI design brief
docs/img/        Screenshots and brand assets
```

<a id="run-it-locally"></a>
### Run it locally

```bash
# Program
anchor build
cargo test
anchor deploy --provider.cluster devnet

# Frontend → http://localhost:3000
cd app
npm install
NEXT_PUBLIC_USE_REAL=true npm run dev
```

- `NEXT_PUBLIC_USE_REAL=true` reads and writes on devnet; without it, the app uses in-memory mock data.
- `NEXT_PUBLIC_RPC_URL` overrides the RPC (default `https://api.devnet.solana.com`).
- Requires **Phantom set to devnet** to sign transactions.

---

<p align="center"><sub>ARVA · built on Solana · devnet · not audited · Colosseum Crypto World's Fair (Superteam Argentina)</sub></p>
