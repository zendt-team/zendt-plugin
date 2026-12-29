# Zendt plugins

This repository holds two plugins from Zendt.

| Plugin | For whom | What it holds |
|---|---|---|
| `zendt` (this folder) | A seller who uses Zendt | One remote MCP server that connects Grok Build or Cursor to the seller's Zendt account |
| [`zendt-api`](plugins/zendt-api) | A developer who calls the Zendt API | One skill and a read-only docs connector for coding agents. Install in Claude Code: `claude plugin marketplace add zendt-team/zendt-plugin`, then `claude plugin install zendt-api@zendt` |

## Zendt plugin for Grok Build and Cursor

Zendt is a payments account for freelancers and exporters in India. Clients in other countries pay
them by invoice, payment link or global account. They receive rupees in their own bank account
through RBI-authorised payment partners.

This plugin connects your Grok Build or Cursor agent to your Zendt account. It adds one remote MCP server. It
has no code, no rules and no secrets.

## What the assistant can do

- See your invoices, payment links and payments received, with totals per currency.
- See your clients, recurring invoices and milestone plans.
- See your onboarding status.
- Prepare a new invoice or payment link for a client.
- Prepare a new client.
- Pause, skip or resume a recurring invoice. Change a milestone plan.

## What the assistant cannot do

- It cannot send money.
- It cannot withdraw money.
- It cannot refund a payment.
- It cannot change your bank account.

Your clients pay on Zendt's own payment page, outside the coding tool.

## Approval in the Zendt app

You choose what the assistant can do. When you connect, you switch on each permission.

At first, every change that the assistant asks for waits for your approval in the Zendt app.
Nothing is emailed to a client until you approve it. Later you can let some changes run without
asking, for existing clients and small amounts only. Some changes always ask you, such as deleting
a client.

You can remove the assistant at any time in the Zendt app, in Settings.

## Before you start

- You need a Zendt account. Sign up at https://www.zendtpayments.com or in the Zendt app.
- Most tools need an approved account.
- Keep the Zendt app or the web dashboard near you to approve changes.

## How to connect

1. Install the plugin from the plugin marketplace. Or add this server to `~/.cursor/mcp.json`:

   ```json
   {
     "mcpServers": {
       "zendt": {
         "url": "https://agents.zendtpayments.in/mcp"
       }
     }
   }
   ```

2. Open the MCP settings and connect the `zendt` server.
3. Your browser opens the Zendt sign-in page. Sign in to Zendt.
4. Read the list of permissions. Switch on only the permissions that you want.
5. Press **Connect**. The tool gets access to your account through OAuth. You do not copy a key or a
   password into the tool.

## Example prompts

- "Which of my Zendt invoices are unpaid, and what is the total per currency?"
- "How much did I receive through Zendt last month?"
- "Make a Zendt invoice for Acme Ltd for USD 400 for November design work, due in 15 days."
- "Is the payment link I sent to Riverstone yesterday paid yet?"
- "Pause my monthly retainer invoice for Northwind for December."

## Network and credentials

The plugin calls one endpoint: `https://agents.zendtpayments.in/mcp` (the Zendt MCP server), with its
OAuth sign-in on the same host and on `dashboard.zendtpayments.in`. It needs no API key. It runs no
code on your computer, has no hooks and sends no telemetry.

## Help, support and privacy

- Help page: https://www.zendtpayments.com/ai-assistants
- Support: hello@zendtpayments.com or https://www.zendtpayments.com/contact
- Privacy policy: https://www.zendtpayments.com/privacy
- Terms: https://www.zendtpayments.com/terms

## License

The files in this repository are under the MIT License (see `LICENSE`). The license does not cover
the Zendt service, the Zendt MCP server or the Zendt name and logo.
