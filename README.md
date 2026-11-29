# BlinkShop

**Social attention → Blink → Checkout → On-chain escrow.**
BlinkShop turns a product into a shareable Solana Blink, so people can buy
right where they see it, and protects every payment with an on-chain escrow.

## The problem

In social commerce, a buyer sees a product in a post and wants it now. But the
path from "I want it" to "I paid" is long: click a link, leave the app, open
another storefront, find the product again, pick a variant, fill in details.
For crypto users it is worse: merchants paste wallet addresses or bolt on a
payment gateway. Every context switch loses buyers. And once the buyer pays a
stranger, nothing guarantees the product will ship.

## The solution

- **Every product is a Blink.** A merchant creates a product (USDC price, stock,
  variants) and gets one link to share where customers already are.
- **Checkout happens at the point of attention.** The buyer picks a variant and
  quantity and pays in USDC on Solana, from Phantom through the Blink or from an
  email-login embedded wallet. Product, price, variants, inventory, order
  lifecycle and on-chain payment live in one flow.
- **Payment proof is verified on-chain.** The server checks the real Solana
  state before it confirms an order, instead of trusting the UI.
- **New for Dev3pack: escrow.** Payments are locked in an Anchor program on
  Solana. The buyer confirms delivery to release the funds, and gets a refund if
  the merchant never ships. Embedded-wallet buyers do not need SOL: BlinkShop
  sponsors the network fee.

Target users: creators and small merchants selling apparel, merchandise,
cosmetics, event passes or digital goods, and buyers who already use Solana
wallets such as Phantom. BlinkShop does not replace a full e-commerce stack. It
shortens the gap between social attention and a completed transaction.

- **Live demo:** https://blinkshop.up.railway.app
- **Demo video:** https://youtu.be/nAneUGq1Vxg
- **Network:** Solana Devnet
- **Escrow program ID:** `3T1GHqWTm8DhvwsoxoYRy5mRDoHgR4zCoEuf2nVxZcmw`
  ([view on Solana Explorer](https://explorer.solana.com/address/3T1GHqWTm8DhvwsoxoYRy5mRDoHgR4zCoEuf2nVxZcmw?cluster=devnet))
- **Payment:** SPL USDC (Devnet)
- **Auth and wallets:** Phantom through a Solana Action (Blink); Privy email
  login with an embedded Solana wallet

## Try it

1. **Merchant:** open the live demo, sign in with email and create a product.
2. **Share:** copy the product's Blink link (`/blink/<product-id>`) and open it.
3. **Buyer:** pick a variant and quantity and pay in USDC, with the email-login
   embedded wallet or with Phantom. The payment is locked in escrow.
4. **Merchant:** in the dashboard's Orders view, click **Mark shipped** on the
   order.
5. **Buyer:** open **Track your order** (`/order/<order-id>`) and click
   **Confirm receipt**. The USDC is released to the merchant.

### Notes for testers

- **A new merchant must receive Devnet USDC once.** Send a small amount of
  Devnet USDC to the merchant's payout wallet (shown in Settings), for example
  from https://faucet.circle.com with Solana Devnet selected. Until then,
  checkout fails with "The merchant Devnet USDC token account is not
  configured."
- **Buyers need Devnet USDC in their own wallet.** The embedded wallet needs no
  SOL, because BlinkShop pays the network fee.
- **Only the merchant who owns the product sees Mark shipped.** Buyers follow
  their order on `/order/<order-id>`.
- **Claim refund cannot be tried quickly on the live site.** The real windows
  are 7 days to ship and 3 days of protection after shipping. The demo video
  uses 120-second windows.
- **Old data on the live site predates escrow.** Older products and orders are
  test data from before escrow, and those old orders paid the merchant
  directly.

## What was built for this hackathon

BlinkShop started at UniHackfest 2026 (2nd place, Best Product & Business) as a
Blink checkout that verified USDC payments on-chain. For Dev3pack we added:

- the `blinkshop_escrow` Anchor program (create order, mark shipped, confirm
  receipt, claim after the protection window, refund), deployed on Devnet;
- sponsored checkout with embedded wallets, with strict server-side
  verification and sponsor limits;
- merchant dashboard actions, a buyer order-tracking page and revenue split
  into released vs. in escrow.

Known limitation: buyers who pay through Phantom are funded through escrow too,
but the buyer-side confirm and refund buttons currently work only for
embedded-wallet buyers.

## How the escrow checkout works

```text
Buyer opens Blink → server builds one create_order instruction
      → buyer signs with Privy wallet → BlinkShop sponsor co-signs (pays fee + rent)
      → USDC locked in the order's escrow vault → server verifies the PDA and vault on-chain
      → merchant marks shipped → buyer confirms receipt (or protection window ends)
      → USDC released to merchant           (or refunded to buyer)
```

The server never trusts identity, wallet, amount or mint values sent by the
browser. The sponsor key co-signs only a transaction that contains exactly the
escrow instruction the server computed. Details:

- [Architecture: checkout flow, escrow lifecycle, fee and rent payers](./docs/ARCHITECTURE.md)
- [Payment verification, sponsor limits and known limitations](./docs/PAYMENT_VERIFICATION.md)
- [Security tests](./docs/SECURITY_TESTS.md)
- [Demo walkthrough](./docs/DEMO.md)

## Repository layout

| Path | Contents |
| --- | --- |
| [`Frontend/`](./Frontend) | Next.js app: dashboard, Blink checkout, order tracking, API routes, tests |
| [`program/`](./program) | Anchor escrow program `blinkshop_escrow` and its TypeScript tests |
| [`docs/`](./docs) | Architecture, verification, security and demo notes |

## Run the app

Requires Node.js 20+.

```bash
cd Frontend
cp .env.example .env.local   # then fill in the values (see below)
npm install
npm run dev                  # http://localhost:3000
```

Checks: `npm test`, `npm run lint`, `npx tsc --noEmit`.

### Environment variables

Set these in `Frontend/.env.local` locally, or in Railway. Never commit real
values. `Frontend/.env.example` lists the defaults for the non-secret settings.

| Variable | Required | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_URL` | yes | Public base URL, used in Blink metadata |
| `NEXT_PUBLIC_PRIVY_APP_ID` | yes | Privy app id (public) |
| `PRIVY_APP_SECRET` | yes, **secret** | Server-side Privy token verification |
| `SOLANA_CLUSTER` | yes | Must be `devnet` |
| `SOLANA_RPC_URL` | yes | Devnet RPC endpoint |
| `SOLANA_USDC_MINT` | yes | Devnet USDC mint |
| `ESCROW_PROGRAM_ID` | yes | The escrow program ID above |
| `SOLANA_SPONSOR_SECRET_KEY_BASE64` | yes, **secret** | Devnet sponsor keypair (fee and rent payer) |
| `SHIP_WINDOW_SECONDS` | no | Time the merchant has to ship |
| `PROTECTION_WINDOW_SECONDS` | no | Buyer protection after shipping |
| `MIN_ORDER_USDC` | no | Smallest sponsored order |
| `BUYER_MAX_PENDING_ORDERS` | no | Unpaid checkouts per buyer |
| `BUYER_MAX_ORDERS_PER_24H` | no | Orders per buyer per day |
| `SPONSOR_MIN_BALANCE_LAMPORTS` | no | Sponsor stops signing below this SOL balance |
| `GLOBAL_MAX_SPONSORED_ORDERS_PER_24H` | no | Sponsored orders per day, all buyers |
| `DATA_STORE` | yes | `json` |
| `DATA_DIR` | yes in production | Directory for the JSON store (a persistent volume) |

`PRIVY_MERCHANT_USER_ID`, `MERCHANT_WALLET` and the `SUPABASE_*` variables are
optional. They are used only for legacy data or the inactive Supabase adapter.

### Demo windows vs. real windows

The real configuration gives the merchant **7 days** to ship and the buyer
**3 days** of protection after shipping. For a live demo, set both windows to a
couple of minutes so that refund and claim can be shown on stage. Each order
keeps the windows it was created with, so changing them later affects only new
orders.

## Build and test the program

Pinned toolchain: Rust 1.79.0 (`program/rust-toolchain.toml`), Solana CLI
1.18.17, Anchor 0.30.1. Do not run `cargo update`, because `Cargo.lock` is
pinned on purpose.

```bash
cd program
npm install
anchor keys sync            # fresh clone only: matches declare_id to your local program keypair
anchor build --no-idl
python3 scripts/gen_idl.py  # writes the IDL and types (anchor's IDL build fails on this toolchain)
anchor test --skip-build
```

The program deployed on Devnet is `3T1GHqWTm8DhvwsoxoYRy5mRDoHgR4zCoEuf2nVxZcmw`.
On a fresh clone, `anchor keys sync` changes `declare_id!` to the address of
your own local keypair, for local testing only. Do not commit that change.

## Deployment notes

The hackathon deployment runs on Railway with **one replica**, `DATA_STORE=json`
and a persistent volume mounted at `DATA_DIR`. The JSON store is not safe with
more than one replica.

## Known limitations

- **Single-replica JSON store.** Reservations, signature uniqueness and sponsor
  limits are only safe within one process.
- **No `close_order`.** The order account's rent (about 0.00235 SOL per order)
  is never recovered. The vault's rent is returned at release or refund.
- **No buyer buttons for Phantom orders.** Buyers who pay through Phantom are
  in escrow too, but Confirm receipt and Claim refund in BlinkShop work only
  for embedded-wallet buyers.
- **Public Devnet RPC can be slow.** Confirmations and status updates may lag.
  The app retries the status sync a few times.
- **Dependency audit.** `npm audit` in `Frontend/` reports 55 vulnerabilities
  (25 moderate, 29 high, 1 critical). They have not been addressed yet.

## License

[MIT](./LICENSE)
