# CENTEL Bot — CNT Wallet Demo

This is a **demo-only Telegram Mini App wallet UI**.

## Included
- CENTEL Bot branding
- CNT Wallet dashboard
- BNB Smart Chain selector
- BNB, USDT, USDC, FDUSD and CAKE demo token list
- Total USD balance
- Send / Receive / Scan / Bridge buttons
- Receive screen with the configured demo address
- Telegram Web App compatibility
- No real blockchain transactions

## Configured demo address
`0x2aCfC25e3EE7C4E52ac9Bce7b95DA81b155ECC79`

The same address is shown for the demo receive screen for all listed tokens.

## Run locally
1. Install Node.js 18+.
2. Open this folder in a terminal.
3. Run:
   `npm install`
4. Run:
   `npm start`
5. Open:
   `http://localhost:3000`

## Connect to Telegram
A Telegram Mini App normally needs an HTTPS public URL. After deploying this project:
1. Create/configure your Telegram bot with BotFather.
2. Add the deployed HTTPS URL as the Mini App/Web App URL.
3. Add an "Open CNT Wallet" Web App button to the bot.
4. For production, verify Telegram `initData` on the backend before trusting user identity.

## Important
This version is intentionally non-custodial/demo UI only: it does not read blockchain balances, generate wallets, sign transactions, or process withdrawals.
