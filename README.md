# Invoice Payment Automation

An end-to-end invoice and payment automation system built with **n8n**. A web form creates an invoice, the workflow generates a PDF invoice and emails it to the customer with a Stripe payment link, updates the invoice status automatically when payment is received, and sends reminder emails for overdue invoices.

Built and tested by **Adil Ahmed** as a portfolio project for AI automation freelancing.

## What it does

1. **Create invoice** — A Lovable-built web form posts invoice details to an n8n webhook.
2. **Save records** — Customer and invoice data are stored in Supabase (PostgreSQL).
3. **Payment link** — A Stripe Checkout session is created and the payment link is saved to the invoice.
4. **PDF invoice** — A Google Docs template is copied, filled with the invoice data, converted to PDF, and emailed to the customer as an attachment via Gmail.
5. **Payment confirmation** — A Stripe webhook (`checkout.session.completed`) marks the invoice as `paid` and sends a confirmation email.
6. **Overdue reminders** — A daily schedule checks pending invoices; past-due invoices are marked `overdue` and the customer receives a reminder email with the payment link.
7. **Payment result pages** — After checkout, customers land on a Payment Successful / Payment Cancelled page on the website.

## Tech stack

- **n8n** (self-hosted) — workflow automation (22 nodes)
- **Supabase** (PostgreSQL) — customers and invoices tables
- **Stripe** — Checkout payment links and payment webhooks (test mode)
- **Google Docs / Drive / Gmail** — PDF invoice generation and email delivery
- **Lovable** — invoice creation web form (frontend only, posts to the n8n webhook)

## Workflow structure

The workflow has three branches:

- **Invoice creation:** Webhook → Generate invoice number → Supabase (customer, invoice) → Stripe Checkout → Save payment link → Google Docs PDF → Gmail with PDF attachment → Respond
- **Payment handling:** Stripe webhook → Check paid → Mark invoice paid → Confirmation email
- **Overdue reminders:** Daily schedule → Get pending invoices → Filter overdue (Asia/Dhaka date) → Mark overdue → Reminder email

## Setup

1. Import `invoice-payment-automation-workflow.json` into n8n.
2. Create the Supabase tables `customers` and `invoices` (id, name, email, phone, company / customer_id, invoice_number, amount, currency, status, due_date, payment_link, paid_at).
3. Add your credentials in n8n: Supabase, Gmail, Google Drive, Google Docs, and an HTTP Header Auth credential for Stripe (`Authorization: Bearer YOUR_STRIPE_SECRET_KEY`).
4. Create a Google Docs invoice template with placeholders such as `{{invoiceNumber}}`, `{{customerName}}`, `{{amount}}`, `{{paymentLink}}`, and select it in the Google Drive copy node.
5. Replace `YOUR-WEBSITE-URL` in the Stripe node with your frontend URL (`?payment=success` / `?payment=cancelled`).
6. In Stripe, add a webhook endpoint pointing to the n8n production webhook URL and subscribe to `checkout.session.completed` only.
7. Activate the workflow and point your form to the production `create-invoice` webhook URL.

## Notes

- Stripe is used in **test mode** in this demo. For production in Bangladesh, a local gateway such as SSLCommerz can replace the Stripe nodes while keeping the same flow.
- No AI agent is used for amounts or payment status — money logic stays deterministic with Code and IF nodes.

## Author

**Adil Ahmed** — AI Automation Developer
Portfolio: https://adil-ahmed-portfolio.vercel.app
LinkedIn: https://www.linkedin.com/in/adil-ahmed-8362b6446
