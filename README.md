# Nextial Form Events

**ChatGPT handles every new form entry on your WordPress site.** Contact Form 7, WPForms, Fluent Forms, Gravity Forms, Formidable and Ninja Forms: each new submission is sent to ChatGPT (or another MCP client) as a signed **MCP Events** notification (`form.submitted`), so the assistant sorts the lead, drafts the reply or flags spam on its own — following instructions you write in plain language.

> Gravity Forms support follows its developer documentation and has not been tested with the real plugin yet (paid only). The other five are tested with the real plugins.

Free on WordPress.org: **https://wordpress.org/plugins/nextial-form-events/**
2-minute setup video: **https://youtu.be/Tr4-CdZGUyI**

```
"When someone fills in my contact form, tell me if it is a real lead and draft a reply in my tone."
"When a quote request arrives, estimate the budget and list what is missing."
```

## What it does

- **Real time**: your site notifies the assistant the moment a form is submitted. No Zapier, no polling, no code.
- **MCP tools** (read-only in the free plugin): `list_forms`, `list_recent_submissions` (with `since`, so a client without events can ask "what's new since last time"), `get_submission`.
- **Any MCP client**: ChatGPT for the automatic events; Claude, Claude Code, VS Code and Cursor connect too and ask for what is new.
- **Privacy by design**: per-form switch and excluded fields; password, upload, payment and CAPTCHA fields are never sent. Entries are only kept while a client is connected.
- **Safe delivery**: OAuth 2.1 sign-in or secret URL, Standard Webhooks signatures, SSRF-safe delivery with retries.

## Before you install

One of the supported form plugins, a ChatGPT account with **Work** chats that can add custom MCP servers (ChatGPT on the web: Plugins → Add → Add custom MCP server) for the automatic events, and a site on **HTTPS**. In December 2026 OpenAI's help page names Business and Enterprise/Edu and does not mention Plus or Pro: check for that button first.

## Pro: Lead Desk

[Nextial Form Events Pro – Lead Desk](https://nextial.it/form-events/) adds the actions: reply to a lead from your site, mark handled or spam, add notes, a `lead.unanswered` event after X hours, and the lead source (UTM, gclid, landing page, referrer).

## MCP Registry

Listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.nextial/form-events) as `io.github.nextial/form-events`. The server runs on your own WordPress site, so the registry entry is a URL template: `https://{site}/wp-json/nextial-form-events/v1/mcp` (install the free plugin first; sign-in is OAuth, no keys). Metadata: [`server.json`](server.json).

## Other Nextial plugins

- [Nextial Order Events for WooCommerce](https://github.com/nextial/nextial-order-events-for-woocommerce) — new orders, stock and refunds to ChatGPT in real time ([WordPress.org](https://wordpress.org/plugins/nextial-order-events-for-woocommerce/))
- [Nextial Order Archive](https://github.com/nextial/nextial-order-archive) — archive old WooCommerce orders and keep the Orders screen fast ([WordPress.org](https://wordpress.org/plugins/nextial-order-archive/))

License: GPL-2.0-or-later
