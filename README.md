# openrouter-alternative-recipes

Drop-in OpenRouter-compatible base_url recipes for Claude and GPT, with live pricing diffs and ZDR split-lane examples.

Jarbird exposes `POST /api/v1/chat/completions` for `anthropic/*` and `openai/*` text models. It is NOT the native Anthropic `/v1/messages` API.

## Live price spreads (USD per 1M tokens, in / out)

Prices as of 2026-12-19T00:31:24Z. Beta markup is 0% and Jarbird is never priced above the OpenRouter list price.

| Model | OpenRouter | Jarbird | Diff |
|---|---|---|---|
| openai/gpt-6.3-astra | 8.00 / 40.00 | 4.80 / 24.00 | 40.0% lower |
| openai/gpt-6.2-astra | 8.00 / 40.00 | 3.20 / 16.00 | 60.0% lower |
| anthropic/claude-fable-5.2 | 8.00 / 40.00 | 1.27 / 6.33 | 84.2% lower |
| anthropic/claude-opus-5.5 | 4.00 / 20.00 | 0.63 / 3.16 | 84.2% lower |
| openai/gpt-6.2-sol | 2.00 / 10.00 | 0.80 / 4.00 | 60.0% lower |

Live prices: https://jarbird.com/compare/
Offline CSV diff script: https://elevenyellow.github.io/openrouter-vs-jarbird-live/

## Setup (base_url = https://jarbird.com/api/v1)

OpenAI Python SDK:

```python
## Guides & Live Data

- [Live OpenRouter vs relay price spreads](https://jarbird.com/compare?utm_source=github&utm_medium=readme&utm_campaign=wave8_oss)
- [Sign up](https://jarbird.com/app/signup?utm_source=github&utm_medium=readme&utm_campaign=wave8_oss): $5 starter credit on Google sign-in; `chat/completions` only
- [Public Gist recipes](https://gist.github.com/jarbird-router-ops): Cline/Roo, USDC on Base, ZDR split-lane
- [Cline / Roo Code: 1-line base URL swap](https://telegra.ph/Cline--Roo-Code-1-Line-Base-URL-Swap-for-Cheaper-Claude--GPT-Calls-12-19)
- [Paying Claude / OpenAI APIs with USDC on Base](https://telegra.ph/Pay-Claude--OpenAI-APIs-with-USDC-on-Base-No-Card-Required-12-19)
- [Splitting ZDR private prompts from discounted public traffic on one API key](https://telegra.ph/Splitting-ZDR-Private-Prompts-vs-Discounted-Public-Traffic-on-One-API-Key-12-19)
- [openrouter-savings-calculator](https://github.com/jarbird-router-ops/openrouter-savings-calculator): CLI to estimate savings from your OpenRouter CSV export

Third-party relays see ordinary prompts. Setting `provider.zdr: true` pins private prompts to OpenRouter.

from openai import OpenAI
client = OpenAI(base_url="https://jarbird.com/api/v1", api_key="YOUR_JARBIRD_KEY")
```

## Guides & Live Data

- [Live OpenRouter vs relay price spreads](https://jarbird.com/compare?utm_source=github&utm_medium=readme&utm_campaign=wave8_oss)
- - [Sign up](https://jarbird.com/app/signup?utm_source=github&utm_medium=readme&utm_campaign=wave8_oss): $5 starter credit on Google sign-in; `chat/completions` only
  - - [Public Gist recipes](https://gist.github.com/jarbird-router-ops): Cline/Roo, USDC on Base, ZDR split-lane
    - - [Cline / Roo Code: 1-line base URL swap](https://telegra.ph/Cline--Roo-Code-1-Line-Base-URL-Swap-for-Cheaper-Claude--GPT-Calls-12-19)
      - - [Paying Claude / OpenAI APIs with USDC on Base](https://telegra.ph/Pay-Claude--OpenAI-APIs-with-USDC-on-Base-No-Card-Required-12-19)
        - - [Splitting ZDR private prompts from discounted public traffic on one API key](https://telegra.ph/Splitting-ZDR-Private-Prompts-vs-Discounted-Public-Traffic-on-One-API-Key-12-19)
          - - [openrouter-savings-calculator](https://github.com/jarbird-router-ops/openrouter-savings-calculator): CLI to estimate savings from your OpenRouter CSV export
           
            - Third-party relays see ordinary prompts. Setting `provider.zdr: true` pins private prompts to OpenRouter.
           
            - 
OpenAI Node SDK:

```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "https://jarbird.com/api/v1", apiKey: process.env.JARBIRD_API_KEY });
```

Cline / Roo Code: API Provider "OpenAI Compatible", Base URL `https://jarbird.com/api/v1`, paste your key, set the model id (for example `anthropic/claude-sonnet-5.5`).

OpenWebUI: Admin Settings > Connections > OpenAI API, URL `https://jarbird.com/api/v1`, add your key.

n8n: OpenAI Chat Model node > credentials > Base URL `https://jarbird.com/api/v1`.

## Cache-aware prefix pinning

Keep the stable part of your prompt (system prompt, tool definitions, few-shot examples) as an identical prefix across calls. Jarbird routes repeat prefixes to the same upstream so provider prompt caches can hit.

## Privacy: split lanes

Discount upstream relays can read ordinary prompts. For private traffic, pass `provider.zdr: true` or `provider.data_collection: "deny"`; those calls are pinned to OpenRouter only.

```python
client.chat.completions.create(model="openai/gpt-6.2-sol", messages=msgs, extra_body={"provider": {"zdr": True}})
```

Details: https://jarbird.com/safety/

## Pricing and credit

- $5 starter credit ($50/day pool) via Google sign-in: https://jarbird.com/app/signup
- Prepaid USDC from $1 on Base, Polygon or Arbitrum ($10 for ETH).
