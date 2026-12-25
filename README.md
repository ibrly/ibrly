# Ibrahim Aly

**Senior full-stack engineer · Commerce, SaaS and mobile apps**

I build storefronts, payment flows and tools for merchants. A checkout problem I like working on is what happens when a shopper changes their shipping address inside Apple Pay. The store has to check delivery options, recalculate tax and confirm inventory before the shopper approves the new total.

## Open source

### [Angular Backbone](https://github.com/ibrly/angular-backbone)

I maintain this MIT-licensed collection of working Angular examples, from component communication and forms to state management with NgRx.

One failed HTTP request used to stop the meetups store from processing every action that followed. I [fixed the error handling and added nine tests](https://github.com/ibrly/angular-backbone/pull/3), including a regression test for recovery after a failed request.

### Merged contributions

- **VueUse** · I added [`reset(true)` to `useIdle`](https://github.com/vueuse/vueuse/pull/5658) so callers can update the last activity time without changing how `reset()` works.
- **UnJS / nypm** · I [stopped dry runs from deleting lockfiles](https://github.com/unjs/nypm/pull/272) and [fixed a CLI flag that silently ignored requests to recreate them](https://github.com/unjs/nypm/pull/274).
- **Bot Crossing** · I [fixed missing thread titles in large transcripts](https://github.com/Station-Sciences/bot-crossing/pull/98) and [added support for multiple Claude CLI directories and improved the sidebar](https://github.com/Station-Sciences/bot-crossing/pull/106).
- **Sync Forge** · I [set up CI for type checks, tests and builds](https://github.com/MohammedRaslan/sync-forge/pull/2) and fixed how the app handles [SQL queries ending in comments](https://github.com/MohammedRaslan/sync-forge/pull/4), [timestamps stored as text](https://github.com/MohammedRaslan/sync-forge/pull/6), [comment delimiters in exported scripts](https://github.com/MohammedRaslan/sync-forge/pull/8) and [nested dates in expression results](https://github.com/MohammedRaslan/sync-forge/pull/10).

### Proposed changes

- **TypeORM** · I proposed [keeping one-to-one constraint names consistent when adding a join column](https://github.com/typeorm/typeorm/pull/12956) and [loading PostgreSQL tables sequentially to avoid concurrent queries on one connection](https://github.com/typeorm/typeorm/pull/12955).
- **Drizzle ORM** · I built on [@ondraulehla’s](https://github.com/drizzle-team/drizzle-orm/pull/6058) work to resolve inherited TypeScript path aliases relative to the configuration file that declares them ([#6549](https://github.com/drizzle-team/drizzle-orm/pull/6549), [#6569](https://github.com/drizzle-team/drizzle-orm/pull/6569)).

## Selected work

| Team | What I worked on |
| --- | --- |
| **Mars · M&M’S** | I lead frontend work on the Next.js storefront. I built a shared Adyen integration for Apple Pay and PayPal express checkout, including address, shipping, tax and inventory checks. |
| **commercetools** | I worked on the composable commerce platform and the mapping between headless API permissions and frontend permissions in Frontastic. |
| **Elevate AB** | I expanded a Shopify A/B testing app to support up to 25 page variants per experiment. I also improved reporting for large stores and added Playwright checks to the release pipeline. |
| **DEPOT** | I integrated Klarna payments and Findologic product search into the storefront. |

## Products I build

- **Stayla** brings health tracking and workout planning together. Its AI planner checks the exercise catalog against the equipment a person actually has before suggesting a routine.
- **Financly** helps people track spending, balances and upcoming bills in one place.
- **Barmaj** gives developers a place to practice working on a team through project briefs, tickets, pull requests and code reviews.

## Tools I use

| Area | Technologies |
| --- | --- |
| Web and mobile | TypeScript, React, Next.js, React Native, Expo, Angular, Vue |
| Services and data | Node.js, NestJS, GraphQL, PostgreSQL, Prisma, Redis, Python, FastAPI |
| Commerce and payments | commercetools, Shopify, Adyen, Klarna |
| Delivery and testing | Playwright, automated release checks, performance profiling |
| AI development | Claude Code, Codex, MCP |

I use coding agents for implementation and review. I keep the acceptance criteria in the repo, run automated checks and walk through the feature from the user's perspective before shipping.
