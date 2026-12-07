# U-b-e-r (URUS)

**What it is:** a front-end-only prototype of a two-sided ride-hailing and delivery marketplace, named URUS in the code (`package.json` name `urus`, repo name `U-b-e-r`). It is a React + TypeScript + Vite app of about 20,000 lines with no backend. **What it does:** it runs one simulated city (Bogotá) as a single shared world and shows six products over it: Rides, Eats, Driver, Merchant, Business and Ops. A ride requested in Rides becomes a real job in the dispatch engine, shows up as an offer in Driver and moves a vehicle along a routed path that Ops sees on its map. **Status:** working prototype. `npm run dev` serves it, and I ran the tests here: all 99 passed (4 files). All 10 commits are from 2026-08-30.

## Where it fits

Standalone. It is a model of how an Uber-style marketplace works, written to be config-driven, and is not part of the box (no Ghost, approvals, Paperclip or phone). The product doc `user-owned-environment-briefing` lists `U-b-e-r` as a "surface" that consumes the warehouse and never writes it, but nothing in this code connects to the warehouse. Its only external contract is the REST data adapter scaffold.

## How it works

1. `src/main.tsx` boots the app. `src/app/router.tsx` builds routes from `config/app.config.ts` (`rider`, `eats`, `driver`, `merchant`, `business`, `admin`; a disabled surface disappears). `Shell.tsx` provides the header and surface switcher, `DeviceFrame.tsx` draws phone chrome for consumer and earner surfaces, `ConsoleLayout.tsx` is the full-width layout for Merchant, Business and Ops, and `WorldControls.tsx` holds the clock (pause, speed 0.5x to 12x, Reseed).
2. All business values come from `config/` (brand, app, market, products, pricing, fleet, catalog, payments, org, seed). The README claim is "no business values in `src/`"; the last commit moved four leaked values into config and pinned them with tests.
3. `src/data/seed/` generates the whole world from one seed (`places`, `zones`, `people`, `merchants`, `orgs`, `history`). `src/data/ports/index.ts` defines `WorldState` and the `DataProvider` contract. The memory adapter keeps state in `localStorage` (debounced, version-checked); the REST adapter implements the same methods against `GET/PUT/DELETE /world` and `POST /world/seed` and falls back to local generation if the API is unreachable.
4. `src/platform/store.ts` (zustand) holds the one `WorldState`; `simLoop.ts` ticks it; `hooks.ts` gives selectors; `actions/` has the human actions per surface (`rider`, `eats`, `driver`, `merchant`, `business`, `admin`).
5. `src/core/` is the pure domain: `geo` (haversine, bearings, polygons), `routing` (generated road graph, A* router), `pricing` (one itemised quote engine for rider price, courier pay, merchant commission and invoices), `dispatch` (eligibility, weighted scoring, offer waves), `lifecycle` (trip and order state machines with actor permissions), `events` (typed bus with an audit log), `sim` (`tick()` as a pure reducer: movement, queues, offers, demand, settlement), `types` and `util` (seeded RNG, ids).
6. `src/surfaces/*` are the six UIs; `src/ui/` is the design system (`primitives`, `components`, `Icon`, `Map` SVG renderer with a `MapProvider` seam for a real basemap, `styles.css`).

## What's inside

| Path | Contents |
|---|---|
| `config/` | 10 config files plus `index.ts`: `brand`, `app` (surfaces, feature flags, locale, currency, simulation, data adapter, `restBaseUrl` `/api`), `market` (Bogotá zones, landmarks, road parameters), `products` (ride and delivery tiers), `pricing` (rate cards, surge, pay split), `fleet`, `catalog` (merchant archetypes, modifiers), `payments`, `org`, `seed` |
| `src/core/` | Pure domain engines described above (about 3,000 lines; `sim/index.ts` is 1,153) |
| `src/data/` | Ports, memory and REST adapters, seed generators |
| `src/platform/` | Store, tick loop, theming (`theme.ts`), formatting, hooks, per-surface actions |
| `src/surfaces/` | `rider` (search, booking flow, trip tracker), `eats` (item sheet, order tracker), `driver` (offer card, active job), `merchant`, `business`, `admin` |
| `src/ui/`, `src/app/` | Design system and map; shell, router, device and console chrome |
| `tests/` | Vitest: `pricing` (23), `routing` (17), `marketplace`, `actions` (99 tests in total across 4 files) |
| `index.html`, `public/favicon.svg`, `vite.config.ts` (aliases `@core`, `@data`, `@platform`, `@ui`, `@surfaces`, `@app`, `@config`; dev server host on port 5173), `vitest.config.ts`, `tsconfig.json`, `package.json`, `package-lock.json` | App shell and build config |
| `tsconfig.tsbuildinfo` | A committed TypeScript build cache file (generated) |

## Run / deploy

```
npm install
npm run dev        # http://localhost:5173
npm run build      # tsc -b && vite build
npm test           # vitest run
npm run typecheck
```

Dependencies: react 18, react-router-dom 6, zustand 4; dev: vite 5, vitest 2, typescript 5, playwright (listed but I found no use of it in the repo files). No Docker, CI or deploy config. No environment variables: configuration is in `config/*.ts`. To use a real backend, set `dataAdapter: 'rest'` and `restBaseUrl` in `config/app.config.ts`.

## Last month

No commits since 2026-11-07. The entire history is 10 commits by Matthew Johnson on 2026-08-30 (default branch `claude/uber-prototype-rebuild-wvt994`): scaffold of config and core engines; world generator, adapters, simulation and platform layer; design system, map and rider surface; eats and driver surfaces plus three marketplace fixes; merchant console; business console; operations console and a supply coverage fix; the README with a 93-case test suite; fee scoping and map fitting; and moving four leaked business values into config. The only other remote branch is `claude/repo-code-analysis-y4n1k7` (not inspected).

## Gaps and risks

- No accounts or auth (each surface has a "who am I" switcher), no real payment processing (`payment.captured` is an event and ledger row), no real geography (roads are generated), no backend (the REST adapter has no server behind it), English-only copy.
- Vehicles do not interact (no car-following or collisions); niche products (Assist, Moto, Black) can strand a request; batched deliveries are modelled but not driven by the simulator.
- The default branch is a `claude/...` branch, not `main`.
- The README previously said 93 tests; the current count is 99.
- No committed secrets seen.
