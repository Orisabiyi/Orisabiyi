## Hey, I'm David 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/orisabiyi)
[![Twitter](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/DevOrisabiyi)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@Orisabiyidavid)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=vercel&logoColor=white)](https://orisabyi.com)

Software engineer in Lagos 🇳🇬. I build payments, logistics and AI products end to end: the API
design, the data model, the interface, the tests and the deploy.

I like to understand how things work, break them apart, and build something better. Most of
what I ship sits where software meets messy reality: Nigerian road networks, payment gateways
that all disagree, documents that need real answers with sources.

---

### Featured work

#### [Kassa](https://github.com/Orisabiyi/kassa): open-source payments library

One TypeScript API for payment gateways in every market. A developer lists the gateways their
platform offers, the customer picks how to pay, pays on the gateway's hosted checkout, and the
payment is verified server-side. Paystack and Stripe today; built so anyone can add theirs.

- **Zero runtime dependencies.** Web Crypto and `fetch` only, so it runs on Node, Bun, Deno and
  edge runtimes. CI proves it on every push: Node 20/22/24 plus Bun and Deno smoke tests.
- **A contract every gateway must pass.** A shared conformance suite checks each adapter for
  retry classification, secret-key leakage, status mapping and webhook signature rejection.
- **Safe with real money.** Idempotency with request fingerprinting (a double click can't
  create two checkouts), `AmountMismatchError` when the amount paid isn't the order's amount,
  and webhook signatures checked with Web Crypto before an event is trusted.
- **Verified against reality, not just mocks.** Paid, declined, cancelled and expired checkouts
  were run end to end on real Paystack and Stripe sandbox accounts.

`TypeScript` `Web Crypto` `Vitest` `GitHub Actions`

#### Route optimisation at [Fez Delivery](https://fezdelivery.co)

A route optimisation microservice for deliveries in Nigeria: self-hosted OSRM on Nigerian road
data, with traffic-weighted heuristics.

#### [Novashelf](https://github.com/Orisabiyi/novashelf): read-later app for space ([live](https://novashelves.vercel.app))

A Vue 3 front end over an **ASP.NET Core (.NET 10)** API. The API is the only part that talks
to Spaceflight News and NASA: it normalises three sources into one shape, extracts readable
article text, resizes images, and stores accounts and articles in Postgres (Neon). Reading
history, followed topics and reader settings follow you between devices.

`Vue 3` `C# / .NET 10` `PostgreSQL` `Tailwind`

#### [AskDocs](https://github.com/Orisabiyi/askdocs): ask questions of your documents ([live](https://askdcs.vercel.app))

A RAG pipeline that answers from your own documents, with citations and streamed responses.

`Next.js` `LangChain` `Gemini` `Pinecone` `PostgreSQL / Prisma` `NextAuth`

#### [SpendLens](https://github.com/Orisabiyi/spendlens): receipts in, expense data out ([live](https://spendlenss.vercel.app))

Upload a photo of a receipt; Gemini extracts the merchant, line items and amounts, categorises
them, and feeds spending analytics.

`Next.js` `Gemini` `Prisma` `Recharts` `NextAuth`

#### Design engineering studies

- **[Alert](https://github.com/Orisabiyi/alert)** ([live](https://alert-ten-pi.vercel.app)): a
  payments microsite where the headline is a physics world. Every letter is a rigid body you
  can throw; the physics is hand-written, no library.
- **[Index of Instruments](https://github.com/Orisabiyi/instrument-index)**
  ([live](https://instrument-index-lyart.vercel.app)): an instrument shop where every item is
  playable in the browser (Tone.js) and every product image is a self-drawing technical plate.

#### Also built

- **[Redline](https://github.com/Orisabiyi/redline)**: a mobile app for exploring and comparing cars. Expo /
  React Native client and a Hono + Prisma API in one monorepo.
- **[cc-bot](https://github.com/Orisabiyi/cc-bot)**: turns a Notion content calendar into
  scheduled Discord posts, event announcements and cross-platform reminders, with Groq for copy.
- **[Slō Muse](https://github.com/Orisabiyi/muse-admin)**: full-stack luxury e-commerce
  (Next.js, Paystack, Framer Motion) and its admin dashboard.
- **[lipsync](https://github.com/Orisabiyi/lipsync)**: a Python desktop app that syncs video to
  audio with an AI model.

---

### Fundamentals

I keep going below the frameworks: C ([exercises](https://github.com/Orisabiyi/c-exercises),
[Head First C](https://github.com/Orisabiyi/head-first-c)), Go, Rust, Lua and
[C# / .NET](https://github.com/Orisabiyi/dotnet-lab), and rebuilding classic tools from scratch,
like [`wc`](https://github.com/Orisabiyi/ccwc) and a
[JSON parser](https://github.com/Orisabiyi/dragonparse).

### Community

Founder of **[Common Chronicles](https://github.com/common-chronicles)**, a Lagos community for
builders who make things and tell real stories.

---

### How I work

- **Test against the real thing.** Mocks prove the code agrees with itself; sandboxes and real
  data prove it works.
- **Small, reviewable changes.** Commits that each do one thing and pass on their own.
- **Docs are part of the product.** If another developer can't pick it up from the README, it
  isn't finished.

**Stack I reach for:** TypeScript, Node.js, Next.js, React, Vue, Fastify, Hono, C# / ASP.NET
Core, PostgreSQL (Prisma, Neon), LangChain, Gemini, Pinecone, Tailwind, Docker, Vercel.

---

📫 **orisabiyidavid@gmail.com**: always open to interesting problems.
