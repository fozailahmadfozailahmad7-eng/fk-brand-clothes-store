# FK Brand — Complete Clothes Store

## Included
- FK Brand logo
- Boys & girls clothing catalog
- Individual prices
- Sizes and stock
- Customer registration/login
- Shopping cart
- Admin dashboard
- Order management/statuses
- WhatsApp ordering: 0330 5979982
- Payment choices at checkout:
  - Easypaisa
  - JazzCash
  - Cash on Delivery (COD)

## Important: live payment activation
The website now contains the **Easypaisa, JazzCash and COD payment choices and server-side payment hooks**. COD can work without a gateway.

For real Easypaisa/JazzCash online payments, FK Brand still needs an approved merchant account and the provider-issued credentials/endpoints. The code intentionally does not pretend that a payment succeeded.

Easypaisa provides a merchant portal with online payments and payment-link options:
https://merchantportal.easypaisa.com.pk/

JazzCash provides an online payment gateway for merchants:
https://www.jazzcash.com.pk/accept-payments/payment-gateway

Keep merchant secrets only on the server in `.env`. Never put API keys, passwords, MPINs or payment secrets in browser JavaScript. Do not store customers' card numbers or CVV in this app.

## Run
1. Install Node.js 20+.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Change the admin password and JWT secret.
6. Run `npm start`.
7. Open `http://localhost:3000`.
8. Admin dashboard: `http://localhost:3000/admin`.

## Real clothes
Only the FK Brand logo was supplied in the chat. The sample product records use a placeholder image. Add your actual suit photos and update each product from the admin system.

## Production security
Use HTTPS, strong secrets, backups, rate limiting, secure cookie/session handling, server-side validation and payment-provider webhooks/signature verification before going live.
