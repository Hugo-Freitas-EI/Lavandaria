# Lavandaria

A fast, touch-friendly **management platform for a laundry business**: orders, items and prices, delivery calendar, customers, cash register, printed receipts, SMS notifications and invoice drafts, all in a single-page web app on top of Supabase.

**Live demo:** https://lavandaria.onrender.com (login required)

---

## About

Lavandaria was designed around the day-to-day workflow of a laundry counter: register an order in a few taps, know what is due today, tell the customer when their clothes are ready, and close the cash register at the end of the day. The interface is in Portuguese (pt-PT) and built for a touch-screen billing computer, with large buttons and no horizontal scrolling.

## Features

**Orders**
- Create an order by choosing the customer, item types and services, with per-item pricing
- Decimal quantities with different billing units (per item, per m², per kg), for example rugs priced by area
- Sequential order numbers, delivery date per order and status tracking (including cancellation)
- Payment method selection with large buttons (cash, Multibanco, MB Way); orders default to "paid", matching shops that collect payment upfront

**Dashboard and calendar**
- Home screen with what is due for delivery, what is ready for pickup and what is still in progress, for a selectable period
- Monthly calendar and day view of expected deliveries

**Customers**
- Customer records with sequential customer numbers, Portuguese tax ID (NIF) validation and order history

**Notifications**
- Automatic **SMS to the customer's phone** when an order is ready for pickup (Supabase Edge Function using the Vonage API)

**Receipts and invoicing**
- 80 mm thermal receipt printing with store letterhead and a legal footer, clearly marked as a non-fiscal document
- Invoice **drafts** created in **InvoiceXpress** through an Edge Function, so certified invoicing stays in a certified system (drafts are finalised there, never in this app)

**Cash register ("Caixa")**
- Daily closing report and revenue by day, month, service and item, with Excel/CSV export

**Settings**
- Store name, receipt certification line and footer text, in a responsive card layout

## Tech stack

| Area | Technology |
|---|---|
| Frontend | Vanilla JavaScript, HTML and CSS in a single `index.html` (no build step) |
| Backend as a service | [Supabase](https://supabase.com): PostgreSQL, Auth and Row Level Security |
| Client library | `supabase-js` v2 (via CDN) |
| Serverless | Supabase Edge Functions: `send-sms` (Vonage) and `create-invoice-draft` (InvoiceXpress) |
| Hosting | Render |

## Architecture

```
Browser (index.html)
   |-- supabase-js ---> Supabase Auth + PostgreSQL (RLS)
   |                      clientes, pedidos, pedido_pecas, tipos_peca,
   |                      servicos, precos_peca_servico, definicoes, v_pedidos (view)
   |
   |-- functions.invoke --> Edge Function: send-sms --------------> Vonage SMS API
   |-- functions.invoke --> Edge Function: create-invoice-draft --> InvoiceXpress API
```

**Security notes**
- The app only embeds the Supabase project URL and the public `anon` key, which are designed to be public. Access to data is enforced by Supabase Auth and Row Level Security policies.
- Third-party credentials (Vonage, InvoiceXpress) are stored as Edge Function secrets and never reach the browser.
- If the Supabase connection is not configured, the app shows a setup notice instead of failing silently.

## Roadmap

- Add the SQL schema and the Edge Functions to this repository, with a step-by-step setup guide
- Split the single `index.html` into modules and add automated tests
- Per-item barcode labels and automatic reminders for orders that were not collected

## Author

**Hugo Freitas**: BSc in Computer Engineering, ESTGV / IPV
[LinkedIn](https://www.linkedin.com/in/hugohenriquefreitas/) · [GitHub](https://github.com/Hugo-Freitas-EI)

## License

No open-source license has been applied to this repository.
