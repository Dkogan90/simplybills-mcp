# simplybills-mcp

Connect ChatGPT, Claude or any MCP-capable client to your [SimplyBills](https://simplybills.de) account. Your own AI can then read your data and create invoice, quote and cancellation drafts, customers and expenses, and (on the Max plan) send and delete documents. Every send or delete asks you for confirmation first.

SimplyBills runs a remote MCP server (Streamable HTTP, OAuth 2.1):

| Address | For |
|---------|-----|
| `https://app.simplybills.de/api/mcp` | Claude, Claude Code, Codex and other clients |
| `https://app.simplybills.de/api/mcp/openai` | ChatGPT. Same tools, but bank details, tax number and VAT ID are neither accepted nor returned (OpenAI does not allow them in apps). Enter them in SimplyBills under Einstellungen, Firma. |

You log in once in your browser and allow access, no tokens to copy. Clients that support remote MCP servers connect directly, so there is nothing to install.

This repository also contains a small local bridge (stdio) for clients that can only launch a local command. Most people do not need it. See [Local bridge](#local-bridge-for-stdio-only-clients) below.

> Requires a SimplyBills account on the Pro or Max plan (the 30-day Pro trial of a new account counts). The Free plan has no access. Step-by-step guide with screenshots (German): [simplybills.de/ki-schnittstelle/anleitung](https://simplybills.de/ki-schnittstelle/anleitung).

## What your AI can do

- Read invoices, quotes, cancellations, customers (with delivery addresses), company data and expenses, and search across them
- Create and update drafts: invoices, quotes, cancellations, customers, delivery addresses, expenses, company profile (Pro and Max)
- Record payments, including partial payments (Pro and Max)
- Look up SimplyBills help, terms, privacy policy, news, e-invoicing guides and the meaning of KoSIT/Peppol error codes (Pro and Max)
- Send invoices, quotes, cancellations and reminders, and delete documents, customers, expenses, catalog items and payments (Max only, always with your confirmation)
- Find overdue invoices and draft reminders (the payment-coach flow)
- Max also adds receivables management, business figures, a service catalog, batch work and attaching receipts to expenses (see [Max features](#max-features))

Amounts, tax and the running invoice number are calculated by SimplyBills, so the AI cannot miscalculate them. New documents are always created as drafts; nothing leaves your account without a confirmed send.

### Plans and scopes

The server grants OAuth scopes by plan and checks your current plan on every request. A downgrade removes `send` and `delete` immediately, even for connections that are already open.

| Scope | Allows | Plan |
|-------|--------|------|
| `read` | Look up and search invoices, quotes, cancellations, customers, expenses, company profile, plan, and SimplyBills help | Pro, Max |
| `write` | Create and edit drafts, customers, expenses, the company profile, and record payments | Pro, Max |
| `send` | Send documents and reminders by email, confirmation required | Max |
| `delete` | Delete drafts, customers, expenses, catalog items and payments, confirmation required | Max |

A tool that needs Max answers on Pro with `status: not_in_plan` instead of an error, even if its scope is `read` or `write`.

### Tools

SimplyBills currently exposes 62 tools (server version 1.6.0): 29 with `read`, 19 with `write`, 6 with `send` and 8 with `delete`. 28 of them need Max. The complete list with titles, scopes and example prompts is on [simplybills.de/ki-schnittstelle/funktionen](https://simplybills.de/ki-schnittstelle/funktionen).

| Scope | Pro and Max | Max only |
|-------|-------------|----------|
| `read` (29) | `list_invoices`, `get_invoice`, `list_overdue_invoices`, `list_quotes`, `get_quote`, `list_cancellations`, `get_cancellation`, `list_customers`, `get_customer`, `list_customer_delivery_addresses`, `list_expenses`, `get_expense`, `get_company`, `get_usage`, `search`, `fetch`, `get_product_help`, `get_legal_text`, `get_subscription_status`, `get_news`, `get_einvoice_guide`, `explain_einvoice_error` | `get_receivables`, `search_items`, `get_item`, `get_revenue_report`, `get_vat_summary`, `get_profit`, `get_customer_stats` |
| `write` (19) | `create_invoice_draft`, `update_invoice_draft`, `record_payment`, `create_quote_draft`, `create_cancellation_draft`, `create_customer`, `update_customer`, `create_customer_delivery_address`, `update_customer_delivery_address`, `create_expense`, `update_expense`, `update_company` | `create_invoices_batch`, `import_historical_invoices`, `mark_invoices_paid`, `update_dunning_settings`, `upsert_item`, `import_items`, `attach_expense_receipt` |
| `send` (6) | none | `send_invoice`, `send_invoices_batch`, `send_reminder`, `send_reminders_batch`, `send_quote`, `send_cancellation` |
| `delete` (8) | none | `delete_invoice` (drafts only), `delete_quote`, `delete_cancellation`, `delete_customer`, `delete_customer_delivery_address`, `delete_expense`, `delete_item`, `delete_payment` |

`search` and `fetch` follow the format ChatGPT expects for search.

### Confirmation before sending or deleting

All `send_*` and `delete_*` tools, and `import_items`, work in two steps. The first call changes nothing and returns a summary plus a `confirm_token`. The AI has to show you the summary and ask. Only a second call with the same token and identical arguments runs the action. The token is bound to you and to that one call, is valid for 5 minutes and works once. The AI cannot confirm for you.

Sending also goes through SimplyBills' usual checks against misuse (for example limits for new accounts). `create_invoice_draft`, `update_invoice_draft` and `send_*` additionally point out thin service descriptions or a missing service date, so the AI can mention them before anything goes out.

Calls are limited to 120 per minute and user.

## Max features

Four areas, plus receipts, are Max only. Their tools also use the scopes above, so a `read` tool here still needs the Max plan. Full descriptions and example prompts: [Forderungsmanagement](https://simplybills.de/ki-schnittstelle/funktionen#mahnungen), [Geschäftszahlen](https://simplybills.de/ki-schnittstelle/funktionen#zahlen), [Leistungskatalog](https://simplybills.de/ki-schnittstelle/funktionen#katalog), [Stapel und Umzug](https://simplybills.de/ki-schnittstelle/funktionen#stapel).

### Receivables management

Shows who pays late and for how long, and reminds in three stages (payment reminder, first reminder, final reminder). Late-payment interest under § 288 BGB can be included: 9 percentage points above the base rate plus a 40 euro flat fee for businesses, 5 points for consumers.

- `get_receivables` (read): open items by age, average payment time per customer, next reminder stage with an interest preview
- `send_reminders_batch` (send): remind up to 20 overdue invoices at once, one confirmation for the whole batch
- `update_dunning_settings` (write): your own reminder texts and whether late-payment interest is included by default

`list_overdue_invoices` for single invoices is available on Pro and Max, `send_reminder` on Max.

### Business figures

Revenue, VAT and profit in the chat, calculated from the same numbers as your ELSTER and EÜR exports. This does not replace tax advice.

- `get_revenue_report` (read): net, VAT and gross by month, quarter, year or customer, with prior-period comparison
- `get_vat_summary` (read): VAT, input tax and payable amount, on an accrual (Soll) or cash (Ist) basis
- `get_profit` (read): profit as EÜR, income by payment date, expenses by category
- `get_customer_stats` (read): revenue and share per customer

### Service catalog

Your services and prices in one place. The AI takes prices from the catalog instead of guessing, and `create_invoice_draft` can use them.

- `search_items`, `get_item` (read): find and open catalog items
- `upsert_item`, `import_items` (write): add or change items, import a price list from CSV or a list after a preview
- `delete_item` (delete): remove an item; existing invoices and quotes stay unchanged

### Batch work and importing old invoices

For people who write many invoices at once or move over from another program.

- `create_invoices_batch` (write): up to 50 invoice drafts in one call
- `import_historical_invoices` (write): up to 50 invoices from your previous tool, with original number, date and status. No email goes out and no new PDF is created.
- `mark_invoices_paid` (write): up to 50 invoices set to paid, each with its own payment date
- `send_invoices_batch` (send): up to 10 drafts sent after a single confirmation

### Receipts

- `attach_expense_receipt` (write): attach a file (PDF, JPEG or PNG, up to 10 MB) to an expense. ChatGPT passes the file from the chat directly. Other clients get a one-time upload link (valid 10 minutes) and upload the file with `curl -X PUT`.

## Setup

### Claude (claude.ai and the Claude apps)

1. Open claude.ai (or the Claude desktop app), go to Customize, then Connectors.
2. Under Add, choose "Add custom connector".
3. Enter `SimplyBills` as the name and `https://app.simplybills.de/api/mcp` as the URL, then continue.
4. Log in to SimplyBills and allow access.

A custom connector also works on the free Claude plan.

### ChatGPT

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins), click Add, then "Add custom MCP server".
2. Enter `SimplyBills` as the name and `https://app.simplybills.de/api/mcp/openai` as the server URL. Leave authentication on OAuth.
3. Log in to SimplyBills and allow access.

As far as we know, custom MCP servers need a paid ChatGPT plan.

### Claude Code

```bash
claude mcp add --transport http --scope user simplybills https://app.simplybills.de/api/mcp
```

Then type `/mcp` in Claude Code, select SimplyBills and log in. If you already connected SimplyBills on claude.ai, it is available in Claude Code with the same Claude account.

### Codex

```bash
codex mcp add simplybills --url https://app.simplybills.de/api/mcp
codex mcp login simplybills
```

The second command opens the login in your browser. The Codex app and editor extension use the same configuration.

### Other clients

If your client can add a remote MCP server by URL (Streamable HTTP with OAuth), point it at `https://app.simplybills.de/api/mcp` and follow the login. Clients that only start local commands (for example Cursor, Cline or Windsurf, depending on version) can use the [local bridge](#local-bridge-for-stdio-only-clients).

### SimplyBills app

In the SimplyBills web app and the mobile app, Einstellungen, KI-Schnittstelle shows the addresses, a short guide and your connected applications. Connecting itself always happens in the browser.

## Local bridge for stdio-only clients

Only needed for clients that cannot connect to a remote MCP server and can only launch a local command. The bridge runs as a local MCP server and forwards everything to `https://app.simplybills.de/api/mcp` over an authenticated connection.

> The bridge is not published on npm yet, so `npx simplybills-mcp` does not work. Build it from source for now.

```bash
git clone https://github.com/ESBM-Solutions/simplybills-mcp.git
cd simplybills-mcp
npm install
npm run build
```

Then add it to your client's MCP configuration, using the absolute path to `dist/index.js`:

```json
{
  "mcpServers": {
    "simplybills": {
      "command": "node",
      "args": ["/absolute/path/to/simplybills-mcp/dist/index.js"]
    }
  }
}
```

Restart the client. On first use a browser window opens, you log in to SimplyBills and allow access.

### How the login works

On first run the bridge:

1. registers itself with SimplyBills (OAuth 2.1 Dynamic Client Registration, a public PKCE client, no secret),
2. opens your browser to the SimplyBills consent screen,
3. catches the redirect on a local loopback address,
4. stores the resulting tokens under `~/.simplybills/`.

After that it reuses and refreshes those tokens silently. You never paste credentials, and the AI only ever receives a short-lived token bound to your account, which you can revoke any time under Einstellungen, KI-Schnittstelle.

### Configuration

Environment variables, all optional:

- `SIMPLYBILLS_MCP_URL` overrides the server URL (default `https://app.simplybills.de/api/mcp`). Useful for local development.
- `SIMPLYBILLS_SCOPE` overrides the requested scopes (default `read write send delete`). The server only grants what your plan permits: Pro gets `read` and `write`, Max also gets `send` and `delete`.

You can also pass the server URL as the first argument:

```json
{ "command": "node", "args": ["/absolute/path/to/simplybills-mcp/dist/index.js", "http://localhost:3001/api/mcp"] }
```

## Security

- The connection uses OAuth 2.1 with PKCE (S256) and is audience-bound to the SimplyBills MCP endpoint. Access tokens are short-lived (10 minutes), refresh tokens last 30 days and rotate.
- You choose the permissions (scopes) on the consent screen, and the server offers only what your plan allows.
- Sending and deleting always require a confirmation step that the AI must surface to you before it runs.
- Revoke any connected AI at any time in SimplyBills under Einstellungen, KI-Schnittstelle.
- The local bridge stores its tokens under `~/.simplybills/` (files `0600`), never in the config you share.

## Development

```bash
npm install
npm run build      # tsc -> dist/
SIMPLYBILLS_MCP_URL=http://localhost:3001/api/mcp node dist/index.js
```

## License

MIT
