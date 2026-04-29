---
title: Example SDK
description: Learn how to set up and use the Example SDK
---

Build modern applications faster with the **Example SDK**.
This guide walks you through installation, usage, and core features.

---

## Status

| Stable | v1.2.3 | Node 18+ |
| ------ | ------ | -------- |

---

## Getting started

1. **Install dependencies**

   ```bash
   npm install @example/sdk
   ```

2. **Initialize your project**

   ```bash
   npx example init
   ```

3. **Start the development server**

   ```bash
   npm run dev
   ```

---

## Core features

| Feature | Description |
| ------- | ----------- |
| API Client | Built-in client for interacting with the Example API. |
| Authentication | Secure authentication using API keys and OAuth. |
| Caching | Automatic caching layer for improved performance. |
| Type Safety | Full TypeScript support with generated types. |

---

## Why choose this SDK

| Metric | Value |
| ------ | ----- |
| Average response time | 10ms |
| Uptime SLA | 99.9% |
| Supported languages | 50+ |

---

## Usage examples

**JavaScript**

```js
import { createClient } from "@example/sdk";

const client = createClient({
  apiKey: process.env.EXAMPLE_API_KEY,
});

const users = await client.users.list();
console.log(users);
```

**Python**

```python
from example_sdk import Client

client = Client(api_key="your-api-key")

users = client.users.list()
print(users)
```

**cURL**

```bash
curl https://api.example.com/users \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

## Important notes

:::note
Create an API key in your dashboard before making requests.
:::

:::tip
Store secrets in a `.env` file and never commit them to version control.
:::

:::caution
Rate limits apply to all API requests — 100 requests/min by default.
:::

:::danger
Never expose your API key in client-side code.
:::

---

## Project structure

```
src/
├── lib/
│   └── client.ts
└── routes/
    └── users.ts
.env
package.json
```

---

## Plan comparison

| Feature          | Free Plan | Pro Plan |
| ---------------- | --------- | -------- |
| API Access       | ✅        | ✅       |
| Rate Limit       | 100/min   | 1000/min |
| Caching          | ❌        | ✅       |
| Priority Support | ❌        | ✅       |

---

## Summary

In this guide you learned how to:

- Install and configure the SDK
- Authenticate requests
- Use the API client
- Structure your project

You're now ready to start building with the **Example SDK**.