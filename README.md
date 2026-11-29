# RPO DEX

Swap RPO and USDT on the RPO network.

**Demo — no real liquidity yet.** This is a front-end demo: swaps and liquidity positions are simulations stored in your browser (localStorage) only. No real funds move here.

## What works (demo)

- **Swap** RPO ↔ USDT at a demo rate (1 RPO = 0.05 USDT, example only). Fee 0.3%, slippage tolerance 0.5%. Demo swaps are recorded in local history.
- **Pool** RPO / USDT: no liquidity yet. Add liquidity (demo) to create a demo position and see your pool share.
- **Connect wallet**: EVM (MetaMask / Rabby, BNB Chain) + Solana (Phantom / Solflare / MetaMask). Wallet is required before swapping or adding liquidity.
- Hero stats: TVL ($0 until real liquidity), 24h volume (demo swaps only), pairs (1: RPO / USDT).

## Rate

The demo rate (1 RPO = 0.05 USDT) is an example so the swap can be tried. Once real liquidity arrives, the live rate will be set by the pool itself. No official RPO price is set here.

## Site

Single static `index.html` — no libraries, no frameworks, no CDN, no external fonts, no images. Live at https://javi77777.github.io/rpo-dex/

Part of the RPO project (mining site: https://javi77777.github.io/rpo-mining/).
