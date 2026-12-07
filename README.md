# Ankur Zilpelwar

Tech lead and product manager in Toronto. I design, build and run full-stack apps end to end.

**[zilpelwar.com](https://zilpelwar.com)**

## What I'm building

| App | What it does |
|---|---|
| [GTA Atlas](https://atlas.zilpelwar.com) | Compare neighbourhoods across Toronto, Mississauga, Brampton and Durham using public data. Pick what matters and the map ranks every area. |
| [CapitalPulse](https://capitalpulse.app) | One view of investments across Canadian, US and Indian brokers, in the currency you choose, with an AI assistant. |
| [Stepwise](https://stepwise.zilpelwar.com) | Learn classic coding-interview problems through step-by-step animated walkthroughs, with the code beside each step. |
| [FormCoach](https://health.zilpelwar.com) | A webcam fitness coach that tracks your pose in the browser, counts reps and corrects your form. Video never leaves your device. |

## Code you can read

- [gatehouse](https://github.com/azilpelwar/gatehouse): ticketing API with inventory locking, refunds, waitlists and signed webhooks, load-tested with k6
- [capitalpulse-web](https://github.com/azilpelwar/capitalpulse-web) and [capitalpulse-backend](https://github.com/azilpelwar/capitalpulse-backend): CapitalPulse web app and API with its AI agent

## How I build

Each project starts from a written spec and is built inside my own coding-agent harness: tests first, an
independent review after every slice, and a red-team pass against the running app before release. Every plan
and decision is committed alongside the code.

**Stack:** TypeScript, React, Node.js (Fastify), PostgreSQL, Docker, AWS, LLM integrations
