# BillingMan extension for Gemini CLI

Connect Gemini to your [BillingMan](https://billingman.in) shop and run it in plain words: today's sales and cash to hand over, GST for your
accountant, items sold below cost, dead and slow stock, khata dues, online orders, and setting up products, prices, stock and recipes.

This extension only points Gemini at BillingMan's remote MCP server (`https://mcp.billingman.in/mcp`). It contains no code and no keys.

## Install

```bash
gemini extensions install https://github.com/Kishore56578/billingman-gemini-extension
```

Then, in Gemini CLI:

```text
/mcp auth billingman
```

Sign in with your BillingMan (Google) account in the browser and approve what the assistant may do.

## Safe by design

- You choose what it may see and do when you connect (read only, or read and set up your shop).
- Every change waits for your approval in BillingMan › Integrations › AI assistants; product changes can be undone for 24 hours.
- It cannot make, cancel or refund bills, move money, or change payment, staff or messaging settings.
- Customers' names and phone numbers are hidden unless you turn them on. Patient details are never shared.
- Remove the connection any time in BillingMan; it stops at once.

## Try asking

- "How much did we sell today, and how much cash should be in the drawer?"
- "Which items are we selling below cost?"
- "Give me the GST summary for this month for my accountant."
- "What is not selling? Show dead and slow stock."

## Documentation, privacy and support

- Documentation: https://billingman.in/ai-assistant
- Privacy policy: https://billing.techliftdigital.in/privacy (section 5A covers AI assistants)
- Terms: https://billing.techliftdigital.in/terms
- Support: support@techliftdigital.in (security reports: same address, subject "Security")

BillingMan is made by TechLift Digital, Chennai, India. This extension is not made or endorsed by Google.
