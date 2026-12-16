[中文](README.md) · **English** · [한국어](README.ko.md) · [日本語](README.ja.md)

# Space Island Map | Muse Space Beach Skin & Space Map

**This is a Muse space template — the "Space Island Map" space-map template.** It is for people whose AI spaces keep multiplying while which ones connect to which lives only in memory; install it and you gain a sea-chart space: each space an island, each real connection a bridge, bridgeless lone islands surfacing on their own, and capability-chain status readable from the route itself. It belongs to the Muse space beach skin (Muse空间沙滩皮肤) family and is an unofficial personal project, not affiliated with Meta or Muse.

> Between islands, there are bridges. Capability lives on the chain. Turn your ever-growing AI spaces into a sea chart you can wander and govern.

**Space Island Map is a space-map playbook on a Muse space beach skin** (Muse beach theme skin): an inner archipelago where each space is an island, real connections are bridges, and bridgeless spaces surface as lone islands; plus an outer ring of capability islands where each "agent → bridge → external system" chain is an island and the route itself encodes status — golden and sailing when connected, half-fading when partial, grey-blue dashed with an anchor when parked, dissolving into fog when not connected.

Keywords: Muse space beach skin · space map · Muse beach theme skin · island map · capability map · personal AI workspace · space system template

> Unofficial: a personal independent project, not affiliated with or endorsed by Meta or Muse. Product names are used only to describe the applicable scenario.

![Space Island Map hero](assets/hero-bridges.jpg)

## Why a synthesis, not either/or

Synthesized from two real, daily-used spaces that still run independently; this package merges their methods into one portable map playbook, without pretending they are already one product:

- **Space Connections (inner archipelago)** answers "are my spaces connected?" — dozens of spaces grouped by domain, real connections recorded as bridges (what flows, why, evidence, maintainer), lone islands surfaced automatically, patrols only nominating candidate bridges for your collect / never-show-again vote.
- **Capability Map (outer islands)** answers "what can my agent actually reach?" — one island and one landmark per capability chain (board reef, book island, vault mountain, sailboat dock, broken-bridge islets, fog envelope — recognized by shape, not labels), route form as status, tap an island to dock and see context gained, what it enables, boundaries, and next step. Chains of chains are where value multiplies.

Either alone is incomplete: one lacks honest capability status, the other lacks lone-island governance. They share one beach skin, one two-choice veto, one patrol-nomination loop — so one sea chart: **inner layer governs space relations, outer layer governs capability boundaries.**

## Screenshots (desensitized)

| Inner: space archipelago, lone islands surfaced | Outer: capability islands, route as status |
|---|---|
| ![Space archipelago](assets/screenshots/space-bridges.jpg) | ![Capability islands](assets/screenshots/capability-islands.jpg) |

## Why it helps

- **Useful**: lone islands surface on their own; candidate bridges wait for your two-choice vote; capability status cannot flatter itself — parked is drawn anchored, unconnected is drawn into fog.
- **Playful**: not an admin graph but a sea you can wander — distinct island landmarks, sailboats on live routes, irrelevant islands sinking into fog when filtering, camera flying to dock on tap.
- **Valuable**: every bridge and chain carries evidence fields, so the map doubles as a governance ledger. Core idea: **AI without anxiety, comfort instead** — seeing the whole sea turns sprawl-anxiety into a stroll.

## Three steps

1. **Inventory your islands**: list all spaces (or capability chains), group by domain, one landmark each. Mark only what truly exists.
2. **Record bridges and routes** with [templates/island-map-data.json](templates/island-map-data.json): status plus evidence; bridgeless = lone island, unconnected = fog. Honesty first.
3. **Patrol and vote**: let your agent nominate candidates only; you collect or never-show-again. Or hand [templates/agent-prompt.md](templates/agent-prompt.md) plus this repo to your agent to build your version.

Design rationale: [docs/design.md](docs/design.md) (Chinese).

## FAQ

**What is this?** A space-map method and templates: inner archipelago (island = space, bridge = real connection, lone island = unconnected space) plus outer capability islands (route form = connected / partial / parked / unconnected), on a beach skin with two-choice governance. Real space inventories and data are not included.

**Beach skin vs. space map?** The skin is the visual/interaction layer; the map is the structural layer. The skin keeps the map from feeling like an admin panel; the map keeps the skin from being mere decoration.

**Who is it for?** Heavy personal-AI users whose spaces outgrew memory, and indie builders who want an explorable world instead of a stale graph. Under ten spaces, a list is enough — skip the map.

**How is this different from asking an AI to draw a graph?** A drawn graph expires. This is living governance: nomination-only patrols, your veto remembered forever, honest status, evidence and maintainers on every bridge.

**Is it free?** Personal use is free: AGPL-3.0 for code/templates, CC BY-NC-SA 4.0 for docs/design. Closed-source or commercial use needs a separate license — see [COMMERCIAL.md](COMMERCIAL.md).

**Contact / sponsorship?** No public personal email; use Issues/Discussions. One-off sponsorship from ¥1 (coming soon); sponsorship is not a commercial license.

## License

Code and templates: [GNU AGPL-3.0](LICENSE). Docs and original design (`docs/`, `assets/`): CC BY-NC-SA 4.0. Copyright Tan (@helix1998). Name and marks: [TRADEMARK.md](TRADEMARK.md).

## Unofficial notice

A personal independent project, not affiliated with or endorsed by Meta or Muse. Third-party names are nominative only.

---

Created by Tan (@helix1998) — Space Island Map
