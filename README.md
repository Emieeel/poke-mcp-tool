# Pokémon Champions MCP Server

A small [MCP](https://modelcontextprotocol.io) server that gives an AI assistant accurate,
up-to-date data for competitive **Pokémon Champions**. Hook it up to Claude (or any MCP
client) and you can ask things like:

> *"Does my Choice Band Mega Staraptor OHKO Garchomp?"*
> *"Is Sneasler legal in Regulation M-D, and who else can run Fake Out there?"*
> *"What Fairy moves are usable this format?"*

It covers damage calculation, type matchups, Pokédex and item lookups, move search, and
regulation legality. Everything runs locally — normal queries never hit the network.

## Setup

You'll need **Node 18+**. Clone the repo, then:

```bash
npm install
npm run build
```

That compiles everything into `dist/`. Quick check that it works:

```bash
npm test
```

## Connecting it to your assistant

This is a standard stdio MCP server, so any MCP client can launch it — you just point it at
the built `dist/index.js`.

1. Grab the absolute path to the entry point (you'll paste this into your client):

   ```bash
   node -e "console.log(require('path').resolve('dist/index.js'))"
   ```

2. Add it to your client's MCP config:

   ```json
   {
     "mcpServers": {
       "pokemon-champions": {
         "command": "node",
         "args": ["/absolute/path/to/poke-mcp-tool/dist/index.js"]
       }
     }
   }
   ```

   - **Claude Desktop** — Settings → Developer → Edit Config, then merge in the block above.
   - **Claude Code** — `claude mcp add pokemon-champions node /absolute/path/dist/index.js`.
   - **Anything else** — add an equivalent stdio entry (`command: node`, `args: [path]`).

3. Restart the client. It should now list tools like `calculate_damage` and
   `find_pokemon_by_move`. Try asking it one of the questions up top.

Use the **absolute** path — the client runs from its own working directory, so a relative
one won't resolve.

## Hosting it online (Cloudflare Workers)

Want people to use it without installing anything — or from Claude on the web or your phone?
Deploy it as a remote HTTP server and they just paste a **URL**. It runs on Cloudflare
Workers' free tier.

Every tool is read-only over public data, so the hosted server is **stateless and needs no
login or API key** — there's no OAuth to set up. Workers has no filesystem, so the datasets are
bundled into the Worker ([`src/worker.ts`](src/worker.ts)) instead of read from disk; the local
stdio server is untouched.

```bash
npm install
npx wrangler login          # one-time: authorize Wrangler with your free Cloudflare account
npm run dev:worker          # optional: test locally (real Workers runtime, no account needed)
npm run deploy:worker       # deploy — prints your public URL
```

The MCP endpoint is the printed URL plus **`/mcp`** (e.g.
`https://pokemon-champions-mcp.<you>.workers.dev/mcp`); a plain `GET /` is a health check.
Add that `/mcp` URL as a **custom connector** in Claude (Settings → Connectors; requires a paid
plan, or one connector on Free) or as a remote MCP server in Cursor. Config lives in
[`wrangler.toml`](wrangler.toml).

## Tools

| Tool | What it answers |
| --- | --- |
| `calculate_damage` | "Does my Mystic Water Blastoise OHKO that Garchomp?" — full damage/percent range, hits-to-KO, and the human-readable calc string. Runs on @smogon/calc's Pokémon Champions mode: the Champions roster (Champions-only Megas like Mega Eelektross included), rebalanced moves (Snipe Shot 85 BP, ...), Champions-only abilities (Mega Sol, Dragonize, Aura Guard, ...) and Stat Points. Species outside the Champions Pokédex are rejected. Handles items, weather, terrain, crits (pass `isCrit` for a critical hit; Sniper and screen-ignoring included), multi-hit, and Doubles spread reduction. Every result also reports **how effective the hit was**, in the game's own words (`It's super effective!`). |
| `type_effectiveness` | The multiplier (0–4x) of an attacking type against 1–2 defending types. |
| `get_pokemon` | Base stats, typing, abilities, weight, and full **movelist** for a Pokémon or any of its forms, by either spelling (`Mega Raichu X` / `Raichu-Mega-X`, `Alolan Ninetales` / `Ninetales-Alola`, `Indeedee-F`, `Rotom-Wash`). Always includes a **`defensiveProfile`**: all 18 attacking types with their multipliers, split into weaknesses / resistances / immunities, plus a table per ability that changes damage taken (Levitate, Thick Fat, Heatproof, …). Pass a `regulation` id to also get legality and regulation-legal moves. |
| `get_item` | Effect, how-to-obtain, and category (Hold Item / Mega Stone / Berry) for a held item, e.g. `Choice Scarf`, `Garchompite`, `Lum Berry`. Pass a `regulation` id to also check legality. |
| `list_items` | Browse the held-item catalog, optionally filtered by `category` or a `nameContains` substring (held-only by default; `includeNonHeld` adds tickets). Pass a `regulation` id to mark which items are legal. |
| `check_legality` | Whether a Pokémon — and optionally listed moves and/or held `items` — is legal in a regulation. |
| `find_pokemon_by_move` | "Who can run Fake Out in M-D?" — every Pokémon legal in a regulation that can learn a given move, with the move's type/category/base power. Name-tolerant (`willowisp` → Will-O-Wisp). Defaults to `m-d`. |
| `list_legal_moves` | The pool of moves usable in a regulation (everything learnable by at least one legal Pokémon), each with type, category, base power, and how many Pokémon learn it. Filter by `type`, `category`, or a `nameContains` substring. Defaults to `m-d`. |
| `list_legal_pokemon` | The regulation's legal roster, every form as its own entry (Megas, regional forms, Rotom-Wash, …), each with its dex number, typing, base stats, and abilities. Filter by `type` (e.g. `Dragon`) or a `nameContains` substring. The complement to `list_legal_moves`. Defaults to `m-d`. |
| `get_move` | A move as it works in Champions: type, category, power, accuracy, PP, the in-game description, target and flags (contact, slicing, …), plus **what Champions changed from Scarlet/Violet** (`Base power 80 -> 85`) and the changed status rules for what it inflicts (paralysis is 12.5% in Champions). |
| `get_ability` | An ability's Champions description, whether it's new in Champions (Mega Sol, Aura Guard, …), and which Pokémon can have it — optionally only those legal in a regulation. |
| `list_regulations` | Which regulations are available locally, with each one's metadata and counts. |

## Good to know

A few things that reflect how the format actually works, and which the tools tell you about
in their output rather than hiding:

- **There are no per-move bans.** A move is "legal" if a legal Pokémon can learn it, so
  `list_legal_moves` is really the pool of learnable moves — and a move with no legal learners
  (e.g. Spore in M-D) shows up as unusable.
- **Forms follow the base species.** Every form — Megas, regional forms (Alolan Ninetales),
  Rotom-Wash, Indeedee-F, … — is legal when its species is, unless that specific form is
  separately excluded: M-B dropped Mega Garchomp Z and Mega Lucario Z, both of which M-C
  enables. M-C and M-D exclude none. Each form has its own typing, stats, abilities and learnset.
- **The current regulation is `m-d`** (Dec 2, 2026 – Mar 3, 2027), and it's the default for every
  regulation-scoped tool. Earlier regulations stay queryable by passing their id (`m-b`, `m-c`);
  their files are frozen snapshots of what was legal then.
- **The engine lags the game.** @smogon/calc 0.12 predates M-D, so its Champions data lacks
  the M-D additions (Heatran, Tatsugiri, the Regis, …) and their signature moves (Magma Storm,
  Order Up, Crush Grip, …). Calcs still work: the species come from the Champions dex, and the
  moves from their Scarlet/Violet mechanics with Champions' type, category and power. The output
  notes when either fallback was used.
- **Type matchups are never left to be worked out by hand.** `get_pokemon` returns the whole
  defensive table (all 18 types), and `calculate_damage` reports the multiplier the engine
  actually used — so it reflects retypes (Aerilate's Flying Double-Edge, Weather Ball in sun)
  and move exceptions like Freeze-Dry hitting Water for 2x. When a hit does 0 damage
  for a non-type reason (Levitate, Flash Fire, Air Balloon, Protect), the output says so instead
  of blaming the type chart.
- **There is no Terastallization in Champions**, so `calculate_damage` has no Tera input.
- **Two Champions sources, cross-checked.** Damage calcs and move flags use @smogon/calc's
  Champions data; move numbers and descriptions, abilities and learnsets use Serebii's. The test
  suite compares the two and lists every known disagreement (e.g. Growth is Grass-type in
  Champions, the engine still says Normal), so a patch that lands on one side first shows up as
  a failing test.

## Refreshing the data

The server only ever reads its data files; the scrapers below are run by hand when the game
changes. They pull from [Serebii](https://www.serebii.net/pokedex-champions/).

```bash
npm run scrape -- m-d      # regulation legality (roster + bans + legal items)
npm run scrape:items       # held-item catalog (effects, locations, categories)
npm run scrape:dex         # per-Pokémon stats, typing, abilities, learnsets + ability text
npm run scrape:moves       # move numbers + descriptions, changes from Scarlet/Violet
```

Pass a different id to the first one for future regulations (`npm run scrape -- m-e`). The
scrapers are deliberately forgiving — if a page changes shape they warn and write what they
found instead of crashing.

Only the **current** regulation can be scraped. The roster and item catalog come from live pages
showing the game as it is today, so re-running the scraper against an expired regulation would
inflate its legal lists with things added afterwards; the scraper detects this and refuses.

When a new regulation starts, three things need updating beyond running the scrapers:

1. `CURRENT_REGULATION` in [`src/server.ts`](src/server.ts) — the default and the id named in
   every tool description.
2. An `import` + `provideRegulationData()` line in [`src/worker.ts`](src/worker.ts) — Workers
   can't enumerate a directory, so a new `regulations/*.json` is invisible to the hosted server
   until it's added there.
3. `KNOWN_EXCLUSIONS` in [`scripts/scrape-regulation.ts`](scripts/scrape-regulation.ts), if the
   regulation excludes specific Mega forms — the source page doesn't encode those. That file
   documents how to re-derive the list from the dex.

## Layout

```text
src/server.ts       the 12 MCP tools (transport-agnostic; no Node-only or filesystem code)
src/index.ts        stdio entry — mounts server.ts on stdio (the local default)
src/worker.ts       Cloudflare Workers entry — mounts server.ts on HTTP, with data bundled in
src/diskdata.ts     Node-only: reads the JSON datasets from disk and registers them (stdio)
src/calc.ts         @smogon/calc (Champions mode) wrapper + type effectiveness
src/dex.ts          Pokémon lookups (data/champions-dex.json; injected or disk-loaded)
src/items.ts        item lookups (data/champions-items.json; injected or disk-loaded)
src/movedata.ts     move lookups (data/champions-moves.json; injected or disk-loaded)
src/abilitydata.ts  ability lookups (data/champions-abilities.json; injected or disk-loaded)
src/movedex.ts      move search, regulation-scoped
src/regulations.ts  legality checks over regulations/*.json (injected or disk-loaded)
src/names.ts        Pokémon-name normalization (Mega word order, base species)
scripts/            the standalone scrapers
data/, regulations/ generated data (committed; bundled into the Worker)
test/smoke.ts       in-memory MCP client exercising every tool
wrangler.toml       Cloudflare Workers config (hosted deployment)
```
