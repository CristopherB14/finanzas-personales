# 0008 — Remove the Mercado Pago integration

> Supersedes [0006](0006-mercadopago-checkout-pro.md).

## Context

ADR 0006 added Mercado Pago Checkout Pro so a tracked expense could be paid from inside the app.
In practice the flow was never used in production: it was ARS-only, it needed a public HTTPS
origin plus webhook secrets to work end to end, and the sandbox credentials had stopped working.
Meanwhile it was the largest security surface in the app: a public webhook route, a service-role
client that could write to `transactions`, `accounts` and `recurring_expenses`, and two extra tables.

Klaro's job is to make personal finances clear. Moving money is a different product.

## Decision

Remove the integration completely:

- Deleted `src/lib/payments/`, `src/components/payments/`, `src/app/api/payments/` and the
  `/pagos/resultado` page.
- Removed the "Pay with Mercado Pago" buttons from the expense form and recurring expenses.
- Removed the public webhook exception from the auth middleware.
- Narrowed the service-role client's typed schema to `user_google_integrations` only.

The migration `20260711184932_mercadopago_payments.sql` stays in history so existing databases keep
a consistent migration log. The `payment_attempts` and `payment_webhook_events` tables are unused
and can be dropped with a follow-up migration once the Supabase project is active again.

## Consequences

- Less code to maintain and a much smaller attack surface: no public write endpoint remains.
- The service-role key is now used only for Google OAuth token storage.
- `MERCADOPAGO_*` environment variables are no longer read and can be deleted from Vercel.
- If payments come back, they should be a separate service, not part of the ledger app.
