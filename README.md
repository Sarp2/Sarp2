# Hello, I'm Sarp

Looking for an internship, or a small team where I can own real work.

sarppehlivan35@gmail.com

## About me

I'm a second-year software engineering student at Amsterdam Tech. I build tools for coding agents, and backend code that checks what AI agents are allowed to do.

What I use:

- **Languages:** TypeScript, JavaScript, Python, Rust, SQL
- **Frontend:** React, Next.js, Vite
- **Backend:** Django REST Framework, Node.js, Bun
- **Data and infra:** PostgreSQL, MongoDB, DynamoDB, AWS, Docker
- **Testing and CI:** pytest, Vitest, Playwright, GitHub Actions

## Work

**[Artecks](https://artecks.com)**, Software Engineer (part-time), July to September 2026. A store, chess and games platform. 15 merged PRs, private repos.

- Put server-side checks around the store's AI agent. It can't change a price without fresh supplier research, and it can't create a discount without staff approval.
- Built the owner, admin and seller dashboards and their APIs, plus seller orders and shipment tracking.
- Moved backend CI to the same Postgres version as production and fixed the broken endpoints and migrations that turned up.
- Took the store frontend from 191 lint errors to 0.

Django, Next.js, Postgres

## Projects

**[Miko](https://github.com/Sarp2/miko)**: a local web app for running Claude Code and Codex in separate git worktrees, with chat, diffs, terminals and PR status. On npm as [`miko-code`](https://www.npmjs.com/package/miko-code). Parts of the server started as a port of [Kanna](https://github.com/jakemor/kanna). TypeScript, Bun, React.

**[Internal AI Gateway](https://github.com/Sarp2/internal-ai-gateway)**: a Rust proxy for the Anthropic and OpenAI APIs with API keys, rate limits and token budgets. Integration tests run against a real AWS stack with mock providers. Rust, AWS CDK, DynamoDB, SQS.

**[Confable](https://github.com/Sarp2/confable)**: a Claude Code plugin that saves notes and checkpoints to disk so long sessions can pick up where they left off.

## Open source

[Rozo](https://github.com/RozoAI/rozo-intents-contracts/pull/18): added CI for their Stellar contracts, which had tests but nothing running them.
