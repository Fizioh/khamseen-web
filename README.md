# khamseen-web

Production landing page for **Khamseen** — the agent operating system for building and operating agentic organizations.

> **One human. Fifty agents. One operating system.**

This repository is the public-facing web surface for the Khamseen product narrative. It is intentionally separate from the [Khamseen OS open core](https://github.com/Fizioh/khamseen-os): no backend orchestration here, only structured demo data designed to be swapped for real API/event streams later.

## Design direction

Restrained, technical, premium — **Linear × Vercel × control-room**, not generic AI SaaS.

- Dark neutral palette, precise borders, mono labels
- Agent topology as the visual signature
- Motion that reflects system behavior (delegation pulses, lifecycle stages)
- No purple gradients, glassmorphism overload, or decorative “AI” chrome

## Architecture

```
src/
  app/              Next.js App Router (layout, page, globals)
  components/
    design-system/  Panels, CTAs, badges, section labels
    graph/          SVG agent topology, lifecycle rail, mobile timeline
    inspector/      Agent control-panel inspector
    execution/      KHA-142 demo flow
    sections/       Hero, narrative blocks, header/footer
  data/             Agents, edges, execution scenario (mock runtime)
  hooks/            Reduced motion, execution simulation
  motion/           Shared Framer Motion presets
  types/            Agent, Task, Run, RuntimeState, etc.
```

### Graph architecture

- **Nodes** — `Agent` records with normalized `x/y` layout coordinates
- **Edges** — `Edge[]` in `topology.ts`; pulse animation driven by `pulseEdgeIds`
- **Variants** — `full` | `compact` | `minimal` for responsive density
- **Mobile** — `MobileTimeline` when SVG topology is hidden

### Animation architecture

- Central presets in `src/motion/presets.ts`
- `usePrefersReducedMotion()` gates infinite loops and simulation timers
- Global CSS `@media (prefers-reduced-motion: reduce)` short-circuits transitions

### Relationship to Khamseen OS

| khamseen-web (this repo) | Khamseen OS |
|--------------------------|-------------|
| Marketing + visual language | Control plane, runs, tasks, budgets |
| Mock agent/runtime data | Source of truth for execution |
| Future: read-only dashboards | API + event audit trail |

## Khamseen Deep Tech Lab — research portfolio

Khamseen's research direction complements, but does not replace, the existing Khamseen OS product. These seven named programmes are planned research tracks, not claims of shipped products.

| Programme | Research scope |
|---|---|
| ATLAS | Geospatial intelligence, geodesy, GeoAI and spatial algorithms |
| NEOS | Satellite systems, orbital dynamics, coverage and network simulation |
| MARK | Robotics, embedded systems and autonomous physical prototypes |
| GRAVIS | Gravity, computational physics and physical simulation |
| QUANTA | Quantum computing and simulation |
| EOLE | Agent orchestration, distributed intelligence and scientific workflow verification |
| BIOS | Computational biology, biomimicry, swarm intelligence, biological navigation and neuromorphic systems |

**EOLE** is the agent orchestration research programme. Its research scope includes task scheduling, communication, memory, planning, verification, resource budgets and human approval gates. It is not a renaming of the existing Khamseen OS runtime. MARK is reserved for robotics and physical prototypes.

**BIOS — Computational Biology & Bio-Inspired Systems** starts with software-only experiments: BIOS-01 ant colony optimisation on spatial graphs; BIOS-02 insect-inspired navigation; BIOS-03 swarm simulation; BIOS-04 ecosystem mapping; BIOS-05 bio-inspired GNSS-denied navigation; BIOS-06 simulated neuromorphic robotics. BIOS connects to ATLAS (spatial optimisation and ecology), NEOS (Earth observation), MARK (navigation and robotics), GRAVIS (biophysics), QUANTA (long-term quantum biology literature review), and EOLE (swarm coordination). Initial work uses reproducible simulations and authorised open data, not wet-lab or clinical research. BIOS-01 is a proposed first experiment; existing P01–P06 milestones are unchanged.

### Website evolution

- Preserve the existing Khamseen OS narrative and distinguish it from the exploratory lab.
- Introduce a structured seven-programme catalogue with honest research status, scope and evidence links when available.
- Use the existing design system and data-driven components; show EOLE as a cross-cutting orchestration research track without claiming integrations are implemented.
- Keep simulations explicitly labelled; publish only reproducible results and authorized datasets. Programme names are working identifiers pending trademark/package checks.

## Local setup

```bash
git clone https://github.com/Fizioh/khamseen-web.git
cd khamseen-web
cp .env.example .env.local
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Purpose |
|---------|---------|
| `npm run dev` | Development server (Turbopack) |
| `npm run build` | Production build |
| `npm run start` | Serve production build |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript |
| `npm run test` | Vitest unit tests |
| `npm run format` | Prettier |

## Branch strategy

- `main` — deployable default branch
- Feature work on `feat/*` via pull requests
- CI runs on push to `main` and `feat/**`

## Deployment

Optimized for [Vercel](https://vercel.com):

1. Import `Fizioh/khamseen-web`
2. Set `NEXT_PUBLIC_SITE_URL` to production URL
3. Build command: `npm run build`

## Contribution workflow

1. Branch from `main` (`feat/your-change`)
2. Implement with structured data in `src/data/` — avoid hardcoding topology in JSX
3. Run `npm run lint && npm run typecheck && npm run test && npm run build`
4. Open a PR with objective, architecture notes, tests run, and screenshots

## License

Private / all rights reserved unless otherwise specified by the Khamseen project owners.
