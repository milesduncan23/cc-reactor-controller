# Insanite factory plugin

Keeps the ME system stocked with a balanced **kit** for crafting Insanite Blocks: insanite and
inanite ingots plus everything upstream of them, each in recipe ratio. It does this by
controlling three things:

1. **What goes into the reprocessor and fluidizer, and when.** One recipe at a time, in whole
   operations.
2. **How fast the four reactors burn.** Only the burn rate: **reactor fuel is fed by your own ME
   importer**, never by the plugin.
   - **All four are locked together:** one common rate, split in exact recipe ratio, set by the
     kit reserve. R6 and R8 burn blutonium (one magentite pool) and R5 and R7 burn verderium (one
     rossinite pool); each pool's share is split evenly between its two reactors.
   - **Other modes stay available per reactor:** `"stock"` (outside the lock, flat out for energy
     and surplus waste, stopping only under a fuel floor) and `"power"` (the core's energy-demand
     control). See "Reactors" below.
3. **Two AE2 craft requests, and nothing else:** liquid cyanite (from cyanite ingots) and liquid
   magentite (from magentite ingots). Each is requested only while ME holds
   less than its target, and only if `autocraft` in `/insanite.conf` allows it. Crafting the
   blocks out of the kit is up to you.

The plugin lives entirely in `src/plugins/insanite/` (plus this doc, `install-insanite.lua` and
`test/insanite_sim.lua`). No core file is modified: `src/scripts/main.lua` already loads every
file under `src/`, and `hook.lua` wraps the core `main()` so the factory runs as a second
coroutine beside the reactor control loop.

## The ratios

All numbers are derived at boot from the recipe table in `config.lua`, starting from one kit
(**8 insanite + 8 inanite + 1 netherite block** = 1 Insanite Block):

| Step | Machine | Per Insanite Block |
| --- | --- | --- |
| 16 benitoite + 2 B rossinite → insanite ingot | Reprocessor | 8 ops |
| 2 ridiculite + 1 B rossinite → inanite ingot | Reprocessor | 8 ops |
| 2 ludicrite + 1 B magentite → ridiculite | Reprocessor | 16 ops |
| 2 blutonium + 1 B cyanite fluid → ludicrite | Reprocessor | 32 ops |
| 2 cyanite + 1 B water → blutonium | Reprocessor | 92 ops |
| 2 uranium + 1 blutonium → 2 B verderium (ATM10's recipe) | Fluidizer (mixing) | 12 ops |
| 1 cyanite ingot → 1 B liquid cyanite | AE2 craft | 32 crafts |
| 1 magentite ingot → 1 B liquid magentite | AE2 craft | 16 crafts |
| verderium → rossinite (fluid) | Reactor 7 | 24 B burned |
| blutonium → magentite (ingots) | Reactors 5 + 6 + 8 (one pool) | 16 ingots burned, a third each |

Extreme Reactors burns uranium ingots exactly like yellorium. ATM10 replaces the fluidizer's
verderium recipe (2 yellorium ingots + 1 blutonium in the base mod) with 2 uranium ingots +
1 blutonium (`kubejs/server_scripts/mods/ExtremeReactors/Recipes.js`), so no yellorium is used
anywhere.

Raw inputs per block: **216 cyanite** (184 for blutonium, 32 for liquid cyanite; no reactor makes
cyanite, so it all comes from your MA crops), **24 uranium ingots** (into the fluidizer for
verderium), **128 benitoite, 92 B water**, and 1 netherite block, which AE2 crafts itself.

**Inputs, by how they reach ME** (`config.lua`, overridable in `/insanite.conf`):

- **Raw stock, not craftable:** benitoite, uranium and water (nothing here makes them), plus
  **cyanite** (`rawResources`: your MA crops supply it, and no reactor makes it). Recipes and
  AE2 crafts wait until ME holds them. The status screen lists them as `raw`, red under one
  block's worth, and a slowdown names them as the cause when they run out
  (`Blocked: blutonium needs cyanite`).
- **Autocrafted prerequisites** (`autocraftedInputs`): **netherite blocks.** AE2 crafts them itself
  inside the Insanite Block job, so the plugin never waits on them and doesn't show them. If AE2
  can't make them (out of netherite ingots, missing pattern), it refuses the craft and you get the
  `AE2 REFUSED …` alert.
Reprocessor time per block: 156 ops × 2 s ≈ 5.2 min. The reprocessor sets the maximum pace,
about 10.4 blocks/h at 90% utilization.

## Reserves: what "correct ratios in ME" means

For each material, **coverage** = ME stock ÷ per-block need = "how many Insanite Blocks' worth
ME holds". Every material produced here is held at `stockBlocks` coverage (default 2), so ME
always contains the chain in recipe ratio. The status screen shows each material as
`have/target` in blocks.

## Batch machines

Every 5 s, every product below target that has inputs available becomes a candidate. Candidates
are sorted by coverage, lowest first, so:

- The single reprocessor runs the recipe whose product is furthest behind, **full batches first**
  (see below).
- Other scarce shared inputs (blutonium feeds the reprocessor and the fluidizer; rossinite feeds
  two reprocessor recipes) go to whichever consumer's product is furthest behind.

**Full batches first.** A recipe whose ingredients only cover part of its batch, because one is
trickling in, waits while recipes with a full batch ready run. That way it can't take the
reprocessor for a 2-second job every cycle. A waiting priority recipe (blutonium) keeps holding
what it has, so its batch fills up, and if nothing else is ready it loads what it has. Without
this, cyanite arriving two ingots at a time gave blutonium the reprocessor every cycle for a
one-operation job, and insanite, inanite and ludicrite never ran. (Your screen in that state:
`waiting (reprocessor -> blutonium)` everywhere and a magentite pile-up.)

**Blutonium on its own AE2-driven reprocessor** (`autocraft.blutonium = true`, the default in the
repo's `insanite.conf`). Blutonium is 92 of the 156 reprocessor operations per block, so it gets
a reprocessor of its own, driven by an AE2 processing pattern (2 cyanite → 1 blutonium, with
water piped in separately; see the setup checklist). The
plugin then requests blutonium from AE2 like the liquids, and the shared reprocessor keeps only
ludicrite, ridiculite, inanite and insanite (64 operations per block). A one-recipe reprocessor
can't mix, needs no batch logic and runs flat out (about 1,800 blutonium/h, roughly 19 blocks/h
worth). With `autocraft.blutonium = false` the shared reprocessor makes blutonium as before. If
the pattern is missing, the status says `craft blutonium no AE2 pattern`; the shared reprocessor
doesn't fall back to it.

**Blutonium first for cyanite.** Machine recipes claim shared inputs before AE2 crafts, and among
AE2 crafts the blutonium craft claims them before liquid cyanite (shown as
`needs cyanite (held for craft blutonium)`). So
cyanite goes to the blutonium recipe before the liquid-cyanite craft. The blutonium recipe is also
marked `priority = true` in `config.lua`. When it's the reprocessor's pick (furthest behind) or
already running, it **holds its cyanite** (up to one full load, 10 ingots), even when there's only
one ingot and it needs two. The liquid-cyanite craft only gets cyanite beyond that: when more than
a full load is waiting, when blutonium is at target, or while the reprocessor runs another recipe.
The status screen shows the craft as `needs cyanite (held for blutonium)`. A held ingot doesn't
block the reprocessor: it runs other recipes while blutonium waits for its pair.

Priority never jumps the reprocessor's queue. An earlier version let blutonium go first whenever
it could run. Once MA crops made cyanite plentiful, while the fluidizer kept blutonium below target
filling R7, the reprocessor ran nothing but blutonium: ludicrite, ridiculite, inanite and insanite
starved and magentite piled up.

**All inputs or nothing.** A job is only planned for whole operations ME holds every input for.
Just before loading, the plugin reads ME again (an importer may have taken something since the
cycle began) and loads only what every input is still there for. It loads the scarcest input
first (fluidizer: blutonium before uranium; reprocessor: cyanite before water), so if that one
can't be moved, nothing has gone in. The status screen then says
`needs blutonium (gone before loading)`.

Loads are always whole operations into an empty machine, so recipes never mix. If a later input
still comes up short (another device took it in the moment between the two exports), the load is
topped up, and contents that sit unchanged for `stallSeconds` are treated as stalled and topped
up to whole operations.

None of this touches your ME importers: holds are only the plugin's own planning, nothing in ME
is locked, and the importers can take anything at full speed.

## Reactors: one locked rate (stock and power optional)

Reactors that make the same waste form a **pool**: R6 + R8 (magentite), R5 + R7 (rossinite).
Every reactor in a pool must have the same `rodControl` (the config check refuses a pool that
mixes `"stock"` and `"ratio"`); `"power"` members are simply left out of the pool's split. Their
waste still lands in ME, though, so a busy `"power"` reactor beside ratio reactors pushes that
waste over target, and trim and the overflow guard slow the plant to compensate.
Each reactor's `rodControl` decides how it runs:

| `rodControl` | Used by | Behaviour |
| --- | --- | --- |
| `ratio` | R5, R6, R7, R8 | Locked: burns exactly its recipe share of the common plant rate |
| `stock` | — (optional) | Outside the lock: burns flat out for energy and surplus waste; stops only under `stockFuelFloor` |
| `power` | — (optional) | Left on the core's energy-demand control |

### Stock pools (optional)

A pool whose reactors are all `"stock"`, e.g. two uranium reactors making surplus cyanite:

- **Burning:** they burn flat out. With `stockMaxBurn.<waste> = N`, they burn N mB/t together
  instead, split evenly unless one is at its max.
- **No waste cap:** however much of their waste piles up in ME, they keep burning. They're there
  for energy and surplus, so the waste in ME never stops them. (Older versions stopped at
  `stockCaps`; a leftover `stockCaps` block in `/insanite.conf` now only gives a warning.)
- **Fuel floor (required):** your importer feeds them straight from ME, so they stop whenever ME
  holds less of their fuel than `stockFuelFloor.<waste>` (e.g. `cyanite = 200000` uranium
  ingots), and resume `stockFuelResumePct` (5%) above it. The status line then reads
  `stopped: ME uranium … is under the 200000 floor (resumes at 210000)`.
- **Outside the safeguards meant for the lock:** the overflow guard ignores their waste (a surplus
  is the point, not a blockage), they aren't part of the slowest-reactor limit, and they have no
  `dev` value. The only alert they raise is running out of fuel while burning.
- **Status screen:** a `Stock R6+R8 (uranium) -> cyanite 35983 in ME: burning` line, the waste
  shown as `surplus`, and stock reactors in cyan with `max` as their target.
- **Fuel that the plant also makes** (blutonium) is a poor fit: the plant only keeps about two
  blocks' worth in ME, so a floor above that never lets them start, and one below it lets them
  burn what the recipes need.

### Locked pools (R6 + R8, R5 + R7)

```
demand     = clamp(demandGain × (stockBlocks − finished kit in ME), 0, 1)
plant rate = max pace × demand, then capped by overflow and by the slowest pool
pool p     = plant rate × its fuel per block × trim_p
trim_p     = clamp(1 + trimGain × (stockBlocks − its waste in ME), 1 − maxTrim, 1 + maxTrim)
```

- **The reserve drives the rate.** "Finished kit" is the smaller of insanite ÷ 8 and inanite ÷ 8.
  When you craft blocks and the kit drops, the plant speeds up. Full speed is reached once the kit
  is a block or more short. When the kit is back at `stockBlocks`, all four reactors stop.
- **Locked ratio.** Each ratio pool gets the same plant rate times its fuel per block: magentite
  pool : rossinite pool = 16 : 24 mB of fuel. At the plugin's max pace (with the AE2 blutonium
  reprocessor) that's about 5.6 mB/t of blutonium for R6 + R8 (2.8 each) against 8.4 mB/t of
  verderium for R5 + R7 (4.2 each).
- **Inside a pool** with several reactors, the target is split evenly. A member that can't reach
  its share is held at its maximum, and the others take the rest.
- **The slowest ratio pool sets the pace for all ratio pools.** If a reactor's rods are fully out for
  `capacitySeconds` and it still burns below its target, its measured burn is recorded as its max.
  Once every member of a pool is at its max, the plant rate drops so the pool's target equals its
  combined max, and the other pools drop with it. This works in both directions. While a reactor
  keeps up, its recorded max is raised 2% per cycle so the plant probes back up. It's forgotten
  once its rods are back above 20%. The status screen names the limit, e.g. `R6+R8 max burn`
  or `R5+R7 max burn`.
- **Trim (±25%).** This only corrects leftover imbalances, such as a pre-existing magentite
  surplus. Set `maxTrim = 0` for a strictly locked ratio.
- **Overflow guard.** If one reactor's waste piles up above `stockBlocks` (something downstream is
  blocked, e.g. no benitoite), the whole plant slows. It reaches a full stop at
  `stockBlocks + overflowBlocks`, instead of filling ME. A large alert says so and names the cause
  (see Alerts).
- **Fuel is not the plugin's job.** Your ME importer refuels the reactors. The plugin only reads
  each reactor's fuel level. A reactor with an empty tank holds its rods still, shows
  `out of fuel (ME importer?)`, and after `deviationAlertSeconds` raises an alert.

### How the rods are driven

The core steers rods for energy demand through `reactor:updateRods()`. For managed reactors,
`rods.lua` puts its own `updateRods` on the reactor object (no core file is edited).

Burn falls roughly in proportion to rod insertion. Each pass estimates the burn per % of rod
withdrawal at the reactor's current operating point (from the core's averaged
`fuelConsumedLastTick` and rod level), works out the rod level that gives the target, and moves
there with time constant `rodTau`. Because that estimate is re-measured where the reactor actually
is, the loop behaves the same for a 1 mB/t or a 100 mB/t reactor, and at high or low targets. Until
anything is burning, it steps at `rodKi`. It holds still while the reactor has no fuel, and always
lands exactly on 0% / 100% at the ends.

- **`rodControl = "ratio"`** (default for all four): part of the locked rate. Energy is a
  by-product and is **not** regulated.
- **`rodControl = "power"`**: left on the core's energy-demand law, not rate-locked. Reactors on energy control (including any reactor not in the plugin config) share
  only the grid drain the ratio reactors don't already cover.

Safety and fallbacks:

- **SCRAM / OFF** are unchanged: they write rods directly, and the core only calls `updateRods`
  while RUNNING.
- **Errors:** if the substituted law throws, that pass falls back to the core energy law. A plugin
  bug can't trip the core's "control loop exception" SCRAM.
- **Stale targets:** if the factory stops sending targets for `rodStaleSeconds` (bridge missing,
  plugin crashed), every reactor reverts to the core energy law.

## AE2 craft requests (four, and only four)

| Craft | Used for | Per Insanite Block |
| --- | --- | --- |
| `blutonium` | Everything blutonium feeds; made by your AE2-driven reprocessor (pattern: 2 cyanite → 1 blutonium; water piped in) | 92 (184 cyanite) |
| `cyanite_fluid` | The ludicrite recipe; made by AE2 from cyanite ingots | 32 B (32 ingots) |
| `magentite_fluid` | The ridiculite recipe; made by AE2 from magentite ingots | 16 B (16 ingots) |
| `insanite_block` | The finished block, from the kit (see "Insanite Block autocraft" below) | 1 block |

The first three keep ME stocked and follow the rules below.

- **When:** a craft is requested when ME holds less than `stockBlocks` worth, AE2 has a pattern,
  and AE2 isn't already crafting it. The amount is the shortfall, at most `maxCraftItems` (64)
  ingots or `maxCraftFluid` (16 B) per request.
- **Competing for cyanite:** the liquid-cyanite craft and the blutonium recipe both use cyanite
  ingots. The blutonium recipe gets them first (see "Blutonium first" above); the craft gets what's
  left over.
- **Turning one off:** `autocraft.<name> = false` in `/insanite.conf`.
- **Limit:** the allowlist is enforced in the model and again just before calling AE2, so nothing
  else can ever be requested, whatever the config says.
- **Missing pattern:** if a pattern is missing, the status screen says `no AE2 pattern` and a
  slowdown alert names it as the blocker.
- **Different recipe ratio:** if your pattern converts at a different ratio than 1 ingot →
  1000 mB, change `crafts.<name>.outQty` / `inputs` in `/insanite.conf` so the ratios stay right.

### Insanite Block autocraft

Once ME holds the **full kit target** (`stockBlocks` = 2 blocks' worth: 16 insanite and 16
inanite), the plugin asks AE2 for as many **Insanite Blocks** (`bigreactors:insanite_block`) as
the insanite and inanite cover, normally 2. It never waits on netherite blocks. AE2 does the
crafts from its patterns, making whatever ME lacks along the way:

- Netherite Block, from your pattern, when ME is short of them
- Inanite Block = 8 inanite ingots around 1 netherite block
- Insanite Block = 8 insanite ingots around 1 Inanite Block

That empties the kit, so the plant speeds back up and refills it, and the cycle repeats. Before
this, a full kit simply held the plant at `kit full`.

- **Only on the full target,** not on intermediates: the kit is what the block is made of, and the
  plant always finishes it from its stocked intermediates.
- **Never twice:** no request while AE2 is still crafting it.
- **Needs the AE2 patterns.** Without an Insanite Block pattern nothing is requested, and the
  alert `KIT FULL, but AE2 can't craft Insanite Blks: no AE2 pattern …` says so, since the plant
  would otherwise sit at `kit full`. If AE2 refuses the request (an Inanite Block or Netherite
  Block pattern missing, or no netherite ingots to make the blocks from), the refusal is logged once
  and, after `craftFailAlertCount` (3) refusals in a row, raises `AE2 REFUSED the Insanite Blk craft
  N times in a row: <AE2's reason>`. The alert clears once AE2 accepts again.
- **The machines stop button stops it** (`crafts stopped`), like the other crafts.
- **Status:** the `craft block` line shows `waiting: kit 1.4/2 blk`, `request 2`, `AE2 crafting`,
  `no AE2 pattern` or `crafts stopped`, plus how many blocks are in ME.
- **Off:** `autocraft.insanite_block = false`. The kit then just sits full, as before.

## Stop buttons

The **top row of the status monitor** holds two separate buttons, side by side with a gap. Each
one works on its own; tap it again to undo. A tap takes effect at once, without waiting for the
next 5 s cycle. A repeat tap on the same button within a second is ignored, since a held click
can fire twice.

| Button (gray = running) | When tapped (orange) | What it stops |
| --- | --- | --- |
| `[ STOP R5+R6+R7+R8 ]` | `[ R5+R6+R7+R8 STOPPED - START ]` | Every `"ratio"` reactor (all four) held at **exactly 100% rods**. Any `"stock"` reactors keep running exactly as before, fuel floor included. |
| `[ STOP MACHINES + CRAFTS ]` | `[ MACHINES STOPPED - START ]` | **Nothing goes into the reprocessor or fluidizer**, not even the stall top-ups, and **no AE2 crafts** are requested. A batch already inside finishes on its own; a half-loaded machine waits. |

- **The reactor stop always holds.** It doesn't depend on the ME Bridge or on the plugin's cycle:
  if the bridge disappears or a cycle errors, the ratio reactors stay fully in instead of falling back to the
  core's energy control after `rodStaleSeconds`. When a reactor reconnects (the core builds a
  fresh reactor object with its energy law), the stop is re-applied on that same event.
- **AE2 crafts** (liquid cyanite, liquid magentite) stop with the machines button, and the recipes
  read `crafts stopped`. The reactor button doesn't affect them.
- **Your ME importers** are untouched by both.
- **No alarms of their own:** while either stop is on there are no slowdown alerts, and the ratio
  reactors raise no off-target alerts while stopped. The screen shows an orange line for each stop that's
  on, recipes read `reprocessor loading stopped` (crafts: `crafts stopped`), and the ratio reactors read
  `stopped (rods in)`.
- **Survives reboots:** saved in `/insanite/paused` (`pauseFile`). Without a status monitor there
  are no buttons: delete that file and reboot to start everything again.

## Alerts and ratio deviation

Alerts appear in a **warning window over the bottom-right corner of the status monitor**. It shows
only while there's an alert and disappears when the last one clears. It has a yellow `!!! N ALERTS !!!`
title bar and a red body with each alert word-wrapped, is half the monitor wide (at least 30
columns) and as tall as its text. It never covers the stop buttons on row 1: if it doesn't fit,
its last row reads `... N more lines (/insanite/status.txt)`. The alerts are also listed at the top
of `/insanite/status.txt`. With `scadaAlarms` (default on), they're also raised in the core's alarm
list, so the main SCADA screen shows the alarm count and the alarm page lists them. Alerts never
SCRAM or stop anything.

| Alert | Raised when |
| --- | --- |
| `PLANT SLOWED to N%: <waste> piling up … Blocked: insanite needs benitoite` | The overflow guard has the plant `slowAlertPct` (25%) or more below what the kit reserve asks for. Raised immediately when a cause is found (a recipe waiting on a raw input, or a broken machine). With no cause found, only after `slowAlertSeconds` (10 min), since that's usually downstream catching up after a start. |
| `PLANT SLOWED to N%: R5 at its max burn …; other reactors matched` | A reactor's maximum burn is holding the whole plant 25%+ below the asked pace. |
| `PLANT SLOWED to N%: … Blocked: craft magentite_fluid: no AE2 pattern` | A missing AE2 pattern is the cause of a slowdown. |
| `PLANT SLOWED to N%: … Blocked: reprocessor at capacity` | Wastes pile up because a saturated machine can't process them fast enough. Raised immediately, since the cause is known. |
| `R7 burning N% below its target … - out of fuel (check its ME importer)` | A reactor has been more than `deviationAlertPct` (15%) off its own burn target for `deviationAlertSeconds` (2 min). The reason is given where known: out of fuel, rods fully out, rods fully in. |
| `REPROCESSOR stalled on …` / `port missing` / `unknown contents` | A batch machine can't run. |
| `ME BRIDGE … NOT FOUND` | The factory is paused. |
| `REPROCESSOR AT CAPACITY: busy 92% of the last 5 min with work waiting (ludicrite, inanite). It's limiting throughput; another reprocessor would raise it.` (same for the fluidizer) | Over the last `machineAlertSeconds` (5 min) the machine was **actually working** at least `machineAlertPct` (75%) of the time, and ready work (a product below target with every ingredient in ME) waited for it in at least `machineBacklogPct` (50%) of the cycles. Working time is real work: each batch counts its operations × the time per operation (2 s for the reprocessor, from the mod; for the fluidizer, learned from how long its batches take), never past the moment it was seen finished. So a reprocessor doing one 2-second blutonium job per 5-second cycle reads about 40% and doesn't alert: it's starved, not saturated. Raised as **advisory** in SCADA, since it's a limit, not a fault. The machine's row on the status screen shows `busy N%` (with `(warming up)` until 5 min of history exist). It can show right after a start or a shortage, while the plant catches up at full pace. The machines stop button resets the measurement. |
| `KIT FULL, but AE2 can't craft Insanite Blks: no AE2 pattern …` | The kit is at target and the Insanite Block autocraft is on, but AE2 has no Insanite Block pattern. The plant holds at `kit full` until it has one. |
| `AE2 REFUSED the Insanite Blk craft 3 times in a row: MISSING_ITEMS. Check its patterns (Insanite Block, Inanite Block, Netherite Block) and that AE2 can make every ingredient.` (same for any other craft) | AE2 rejected the same request `craftFailAlertCount` (3) times in a row: a pattern somewhere in the tree is missing, or AE2 can't make an ingredient (e.g. it's out of netherite ingots). The first refusal is logged in the events; the alert clears once AE2 accepts again. |

An alert clears once its cause has been gone for `alertClearSeconds` (30 s). A slowdown alert stays
up until the plant is back within 15% of the asked pace, so it doesn't flicker around the threshold.

In simulation, a healthy plant never dips more than about 22% below the asked pace (normal buffer
swings). That's why the slowdown alert starts at 25%: it doesn't trip in normal running, and a real
blockage trips it straight away.

**Deviation column.** Each reactor's `dev` is its pool's burn pace compared with the reference
reactor's pool (`referenceReactor`, R5 in the repo's config, so the R5 + R7 pool), in recipe ratio:
`dev = (pool burn ÷ fuel per block) ÷ (R5+R7's) − 1`.
0% means exactly in ratio. Trim moves this on purpose, so the line under the table lists what trim
alone accounts for (e.g. `R6+R8 -40%`). A `!` and orange text mark a reactor that is off by more than
trim explains. If R5's pool isn't burning, the first burning pool becomes the reference.

## In-world setup checklist

1. **Reactor fuel comes from your own ME importer** (not the plugin): blutonium ingots into
   reactors 6 and 8, liquid verderium into 5 and 7.
2. **Waste outlets** (a reactor holds one fuel type at a time):
   - Reactors 6 and 8 (blutonium): Solid Access Port **outlet** → magentite ingots.
   - Reactors 5 and 7 (verderium): Fuel Injection Port **outlet** → rossinite fluid.
3. **Outputs back to ME.** Reactor outlets, the Reprocessor Output Port and the Fluidizer Output
   Port must end up in ME. Either pipe or import-bus them, or put them on the wired network and set
   `outlet` / `machines.<name>.output` so the plugin empties them.
4. **AE2 patterns** for the crafts you enable: cyanite ingot → liquid cyanite, magentite
   ingot → liquid magentite, and for the block: Netherite Block (from netherite ingots), Inanite
   Block (8 inanite + 1 netherite block) and Insanite Block (8 insanite + 1 Inanite Block), with
   molecular assemblers for them.
5. **The blutonium reprocessor** (`autocraft.blutonium = true`): a second Reprocessor that only
   ever makes blutonium, kept off the plugin's wired network (the plugin never loads it):
   - **Water on its own, always on:** pipe water into its Fluid Injector permanently (an infinite
     water source, or an export bus with water). It only ever makes blutonium, so its tank can
     simply stay full of water.
   - A **processing pattern** with only the items: 2 cyanite ingots → 1 blutonium ingot. AE2
     pushes all of a pattern's inputs into one block, so leaving the water out of the pattern
     lets the provider face the Waste Injector directly. (The plugin still counts 1 B of water
     per blutonium when planning, so its numbers stay right either way.)
   - A **pattern provider** facing the Waste Injector. Leave blocking mode off: one recipe can't mix.
   - The Reprocessor **Output Port** back into ME (import bus, or an interface it pushes into).
   - Nothing else feeding it.
6. **Nothing else may feed** the shared reprocessor or fluidizer injectors. The reprocessor's single
   fluid injector is shared by water, liquid cyanite, liquid magentite and rossinite, so water must
   come from ME too.
7. **ME stock**: uranium ingots (for the fluidizer), water, benitoite crystals (mined) and
   cyanite (MA crops: no reactor makes it); for the netherite blocks, a pattern AE2 can use plus
   what it needs (netherite ingots).
8. **Power.** The four reactors no longer follow energy demand. They stop when the kit is full.
   If your base depends on one of them for power, set that reactor's `rodControl = "power"` (it
   then leaves the locked ratio).

## Configuration

Configuration is split in two, and no peripheral name appears in any Lua file:

| File | Holds |
| --- | --- |
| **`/insanite.conf`** (on the computer; template `insanite.conf` in the repo) | **Every device, explicitly**: ME Bridge, status monitor, each machine's ports and output, and each reactor with its fuel, waste, rod mode and outlet. Plus which of the three AE2 crafts are allowed. Optionally, any tuning override. |
| `src/plugins/insanite/config.lua` | Game data and tuning only: item/fluid ids, recipes, machine capacities, peripheral kinds, thresholds. |

### Device definitions (`/insanite.conf`)

The repo's `insanite.conf` is your current in-game setup:

| Key | Value | Meaning |
| --- | --- | --- |
| `bridge` | `"me_bridge_2"` | ME Bridge, by its **network** name (`bottom` is refused, with an explanation) |
| `monitor` | `"monitor_3"` | Status monitor (`false` = none) |
| `referenceReactor` | `"BigReactors-Reactor_5"` | A `ratio` reactor the `dev` column compares against (optional) |
| `machines.reprocessor.ports` | `solid` = `…reprocessorwasteinjector_0`, `fluid` = `…reprocessorfluidinjector_0` | The two injectors |
| `machines.fluidizer.ports` | `a` = `…fluidizersolidinjector_0`, `b` = `…_1` | `a` gets uranium, `b` blutonium |
| `machines.<name>.output` | `false` | Output port for the plugin to empty into ME (`false` = piped/bused) |
| `reactors[id]` | 6 and 8 blutonium→magentite, 5 and 7 verderium→rossinite (liquid in and out); all `ratio`, all `outlet = false` | Every factory reactor (no `inlet`: your ME importer feeds them) |
| `stockFuelFloor` | not set (commented example) | Required once a pool is `stock`: it stops while ME holds less of its fuel than this, e.g. `cyanite = 200000` uranium ingots |
| `stockMaxBurn` | not set | Optional burn ceiling per stock pool, mB/t for all its reactors |
| `autocraft` | `blutonium`, `cyanite_fluid`, `magentite_fluid`, `insanite_block` all `true` | Which of the four AE2 crafts may be requested; `blutonium = false` puts blutonium back on the shared reprocessor |

**Nothing may be left out.** `false` means "none" and has to be written explicitly. At boot the
plugin checks the file against the devices actually on the network. If anything is wrong, it does
**not start**. Reactors stay on the core's energy control, and it says exactly what to fix on:

- the computer screen
- the status monitor (if `monitor` is usable)
- the SCADA alarm list
- `/insanite/config-problems.txt`

It re-checks every 30 s and starts by itself once the file is fixed. The installer runs the same
check.

It catches, among others:

| Mistake | Message (abridged) |
| --- | --- |
| Missing device | `machines.reprocessor.ports.fluid is missing: the Reprocessor Fluid Injector that receives Rossinite (l) / Magentite (l) / Cyanite (l) / Water. Add inside machines.reprocessor.ports: fluid = "bigreactors:reprocessorfluidinjector_0",` (the name found on your network) |
| Swapped ports | `machines.reprocessor.ports.fluid = "…wasteinjector_0" is a bigreactors:reprocessorwasteinjector, but it must be a Reprocessor Fluid Injector … did you swap fluid and solid?` |
| Typo'd key | `reactors["BigReactors-Reactor_5"].outlett is not a reactor setting (expected: fuel, waste, rodControl, outlet). Did you mean outlet?` |
| Fuel/waste mismatch | `….waste = "cyanite" doesn't match fuel = "blutonium". blutonium burns into "magentite" (ingots, from a Solid Access Port in outlet mode) or "magentite_fluid" (fluid, …).` |
| Same peripheral twice | `"…fluidizersolidinjector_0" is used for both machines.fluidizer.ports.a and reactors["…_6"].outlet.` |
| A craft that isn't allowed (including a leftover `yellorium = …` line) | `autocraft.yellorium: the plugin may only ask AE2 to craft cyanite_fluid, magentite_fluid. Remove that line; …` |
| A liquid from two sources | `"cyanite_fluid" would come from both reactors["…_8"] (waste = "cyanite_fluid") and autocraft.cyanite_fluid. Pick one: …` |
| Leftover `inlet` line | Warning only: `….inlet is no longer used (fuel is fed by your own ME importer, not the plugin). You can delete that line.` |
| Leftover `stockCaps` block | Warning only: `stockCaps is no longer used: "stock" reactors never stop because their waste piles up in ME, …` |
| Stock pool without a fuel floor | `stockFuelFloor is missing: … stockFuelFloor = { cyanite = 200000,   -- R6+R8 stop while ME holds less uranium than this (ingots) },` |
| Half a pool in stock mode | `Reactors making "cyanite" disagree: R6 is "stock" but R8 is "ratio". … give them all the same rodControl.` |
| Side instead of network name | `bridge = "bottom" is a side of the computer, not a network name … use … bridge = "me_bridge_2",` |
| Syntax error | `/insanite.conf has a syntax error: /insanite.conf:16: '}' expected … Usually a missing comma after an entry …` |
| Whole section missing | A ready-to-paste `machines = { … }` / `reactors = { … }` block filled with the names on your network |

Warnings don't stop the plugin and show in yellow on the status screen. Examples: a defined device
that's offline (the message lists what *is* on the network), nothing producing something a recipe
needs (`Nothing here produces "magentite_fluid" … set autocraft.magentite_fluid = true, or …`), a
tuning key that isn't a setting (`Did you mean stockBlocks?`).

### Tuning (defaults in `config.lua`, override in `/insanite.conf`)

| Key | Default | Meaning |
| --- | --- | --- |
| `kit` | 8 insanite, 8 inanite, 1 netherite | What one Insanite Block is crafted from |
| `stockBlocks` | 2 | Reserve target for every material, in Insanite Blocks' worth |
| `cycleSeconds` | 5 | Planning interval |
| `maxBatchOps` | 16 | Max operations loaded into a batch machine at once |
| `stallSeconds` | 60 | Unchanged machine contents for this long → repair attempt |
| `plantBlocksPerHour` | 0 | Max pace override (0 = from the reprocessor × `plantUtilization`) |
| `plantUtilization` | 0.9 | Derating of the derived max pace |
| `demandGain` | 1 | Pace per block of kit shortage (1 = full speed at 1 block short) |
| `maxTrim` / `trimGain` | 0.25 / 0.25 | Per-reactor ratio correction (0 = strictly locked) |
| `overflowBlocks` | 4 | Waste this far above target stops the plant |
| `rodTau` | 5 | Seconds for the rods to settle on a new target |
| `rodKi` / `rodDeadband` | 5 / 0.02 | Start-up step (%/s) before burn-per-% is known; ignored error |
| `deviationAlertPct` / `deviationAlertSeconds` | 15 / 120 | Reactor off its own target by this much, this long → alert |
| `slowAlertPct` | 25 | Plant this much slower than the reserve asks → alert |
| `slowAlertSeconds` | 600 | …but only after this long when no cause is found |
| `alertClearSeconds` | 30 | Alert clears once its cause has been gone this long |
| `scadaAlarms` | true | Also raise alerts in the core's alarm list (SCADA screen) |
| `autocraftedInputs` | `netherite_block` | Prerequisites AE2 crafts inside the craft that needs them: never waited on, not shown |
| `rawResources` | `cyanite` | Made here too but supplied as stock: treated as raw (waited on, shown as `raw`, named in slowdowns) |
| `craftFailAlertCount` | 3 | Alert after AE2 refuses the same craft this many times in a row |
| `machineAlertPct` / `machineBacklogPct` / `machineAlertSeconds` | 75 / 50 / 300 | A machine is "at capacity" when it's actually working this % of the window and ready work waited for it in this % of the cycles |
| `capacitySeconds` | 30 | Rods fully out this long and still short → reactor at its max |
| `rodStaleSeconds` | 60 | Revert to the core energy law if targets stop arriving |
| `crafts.<name>` | see file | What one AE2 craft consumes (`inputs`) and makes (`outQty`); match your pattern |
| `maxCraftItems` / `maxCraftFluid` | 64 / 16000 | Most ingots / mB per AE2 request |
| `stockFuelResumePct` | 5 | After stopping at `stockFuelFloor`, a stock pool resumes once its fuel is this % above the floor |
| `ejectWasteAbovePct` | 0 | >0 calls `doEjectWaste()` above this waste % |
| `pauseFile` | `/insanite/paused` | Which stop buttons are on (exists while any is) |
| `machines[name]` | see file | Capacities: `limits`, `opsPerTick` (ports come from `/insanite.conf`) |

## Status screen

A 4×4 Advanced Monitor fits it (about 45 lines, 79 characters wide). It shows:

- **Stop buttons:** the top row (see "Stop buttons").
- **Alert window** (only when there are alerts): over the bottom-right corner (see "Alerts").
- **Header:** kit coverage, how many blocks you could craft right now, and the plant rate vs max
  pace with what's limiting it (`kit reserve`, `kit full`, `R5+R7 max burn`, `overflow rossinite`…).
- **Resources:** ME stock, per-block need and coverage. Green = at target, orange = short, red =
  a raw input (benitoite, cyanite, uranium, water) under one block's worth. Netherite blocks
  aren't listed: AE2 crafts them.
- **Machines:** batch machine state with its `busy N%` (real work over the last 5 min; orange
  when it's at capacity), what each recipe is doing (`start x5`,
  `needs water`, `waiting`, `at target`), and the `craft block` line (Insanite Block autocraft,
  blocks in ME).
- **Reactors:** mode, trim, fuel %, rods %, burn vs target (mB/t), deviation from the reference
  reactor, and `max` when its capacity is the limit.
- **Events:** the last 8 actions.

It's also written to `/insanite/status.txt` every cycle.

## Install / update

```text
wget run https://raw.githubusercontent.com/milesduncan23/cc-reactor-controller/main/install-insanite.lua
reboot
```

The installer handles `/insanite.conf` like this:

- **No file yet:** it creates one from the repo's `insanite.conf`.
- **An old-style file** (only tuning overrides, no devices): it moves it to `/insanite.conf.old`,
  installs the repo's file, and prints which settings the old file had so you can copy them over.
- **A file from before AE2 autocraft** (it has reactor `inlet` lines and no `autocraft` section):
  it asks whether to replace it with the repo copy, keeping the old one as `/insanite.conf.old`.
- **A current file that defines devices:** it keeps it.

It then checks the config against the network and prints any problems.

The core `install.lua` updates only its own files, so the plugin survives core updates.

## Limits worth knowing

- **Rod loop tuning is untested in-game.** If a reactor's burn hunts, raise `rodTau` (slower,
  smoother). If it's sluggish, lower it.
- **Fuel load affects max burn.** In Extreme Reactors, a reactor with little fuel can't reach high
  burn rates. If a reactor is constantly the limit, have your ME importer keep its tank fuller.
- **Mixed outlets.** Give each reactor one outlet type. A reactor with both solid and fluid
  outlets splits its waste unpredictably between them.

## Tests

```text
lua test/insanite_sim.lua
```

The test checks:

Most sections run on `test/stock-plant.conf`, the earlier layout with R6 + R8 as a uranium
`stock` pool, so stock mode and a two-reactor pool stay covered. The repo's own `insanite.conf`
has a section of its own (below) and must pass the config check with no problems.

- per-block amounts
- the hook into the core `main()`
- locked rate targets: ratio, full/empty kit, slowest-reactor cap in both directions, trim,
  strict lock, overflow
- the rod loop: settling, following, max-burn learning and probing, stale and error fallback,
  energy share
- a 9-hour plant with a simulated player crafting blocks by hand. It asserts no AE2 calls, no
  recipe mixing or stuck batches, bounded reserves and fuel burned in recipe ratio, and that the
  kit refills and every reactor stops when crafting stops.
- a weak blutonium reactor slowing R7 to match while the stock pool keeps making cyanite
- stall repair after a reboot
- nothing being fueled when the kit is already full
- ratio deviation maths and reference fallback
- no benitoite: the plant slows, the alert names "insanite needs benitoite", it reaches the core
  alarm list, and it all clears once benitoite arrives
- the max-burn alert for a weak reactor
- a starved reactor (fluidizer port missing) giving "out of fuel" and machine alerts, and not
  being mistaken for a max-burn limit
- a healthy plant raising no alerts at all
- an ME importer refuelling the reactors (the plugin never feeds fuel)
- the stock pool: still burning flat out with 4M cyanite in ME, surplus piling up past the old
  4096 cap, still burning with the kit full, stopping under the 200k uranium floor and resuming
  at 210k, `stockMaxBurn`, not tripping the overflow guard, being left out of `dev`, burning more
  than the lock would allow, running regardless of a weak R5, and R5:R7 staying at 16:24
- ratio mode for R6 + R8 (still supported): the 216:16:24 lock end to end, an even split, and a
  weak R8 covered by R6 without slowing anything
- the repo's plant: R6 + R8 form the magentite (blutonium) ratio pool and R5 + R7 the rossinite
  (verderium) one (no cyanite pool, 24 uranium per block), each reactor gets half its pool's
  share, and 4 hours end to end on the shipped file: an even split inside both pools, blutonium
  pool : verderium pool at 16 : 24, AE2 crafting Insanite Blocks, no fault alerts; the config
  check refuses R7 on `stock` beside a ratio R5, allows it on `power`, and only warns that
  nothing makes cyanite when it isn't declared as supplied stock
- batch loads: an input taken between reading ME and loading leaves the machine empty (no lone
  uranium in the fluidizer), and the scarcest input is loaded first
- blutonium first for cyanite: one or two cyanite ingots are held from the liquid-cyanite craft
  while blutonium is the reprocessor's pick or running; the craft gets only what's beyond a full
  load, or everything once blutonium is at target or the reprocessor is on another recipe; a
  further-behind recipe gets the reprocessor before blutonium
- in-game regression: from the ME contents of the stuck plant, with cyanite always available,
  the reprocessor runs insanite, inanite and ludicrite first and all five recipes within 20 min
- stop buttons: two separate blocks on the top row (taps on the gap, other rows or other
  monitors do nothing, a double-fired tap is ignored). The reactor button alone: R5 + R7 at
  exactly 100% rods burning nothing, R6 + R8 still burning, machines still loaded, no alerts. The
  machine button: nothing loaded and no AE2 crafts, recipes say why. Both survive a
  reboot; R5 + R7 stay in with the ME Bridge gone and targets stale for 3 min; each undoes on its
  own; the real wait loop reacts to a tap at once; a reconnected reactor gets the hold on the
  same event
- Insanite Block autocraft: nothing while the kit is short; at target both blocks are requested
  at once, whatever netherite ME holds (AE2 crafts the missing netherite blocks); none and an alert
  without the Insanite Block pattern; none while AE2 is crafting it or the machines button is on,
  never when off; when AE2 refuses (no netherite to be had), the refusal is logged once, alerted
  after 3 in a row, and cleared once AE2 accepts; from a full kit the plant refills and AE2 crafts
  again repeatedly, each time with the full kit
- inputs: cyanite, benitoite, uranium and water are raw stock that AE2 crafts wait for (no
  cyanite: no blutonium or liquid-cyanite request; no water: no blutonium request); netherite blocks
  never hold back the block craft; the status screen lists the four as raw (cyanite red when short)
  and doesn't list netherite blocks
- full batches first: a recipe with only part of a batch waits while a full batch runs, keeps
  holding its cyanite, and loads what it has when nothing else is ready
- in-game situation (cyanite trickling in, R7's tank soaking up verderium, your reactor speeds):
  insanite and inanite get turns and the kit grows; the reprocessor reads well under the
  threshold and raises no at-capacity alert
- AE2 blutonium reprocessor: the repo's config turns it on; AE2 takes over the blutonium recipe
  and the shared reprocessor keeps the other four; ratios unchanged; one cyanite is held for the
  blutonium craft, not turned into liquid; in a full run blutonium comes from AE2 and the shared
  reprocessor never loads cyanite; a missing pattern is shown and not silently replaced; the config
  check passes with it on or off, and off puts the recipe back on the shared reprocessor
- machine at capacity: busy is real work (operations × time per operation); ready recipes waiting
  for a running, taken or full machine are counted (not for a stalled machine or with the machines
  button on); with R5 as the limit the reprocessor never reaches the threshold after the first hour; a slow fluidizer raises `FLUIDIZER AT
  CAPACITY` (advisory in SCADA) and shows its queue; the machines button clears it and restarts
  the measurement; reactors pushed past one reprocessor give an overflow slowdown naming
  `reprocessor at capacity`; the full-plant run (reprocessor-limited by design) names the
  reprocessor and raises nothing else
- alert window: no banner in the screen text; with an alert, a window over the bottom-right
  corner (half the width, yellow title, the alert text inside, nothing outside it turned red), the
  stop buttons and header untouched; gone once the alert clears; on a small monitor it stops below
  the buttons and ends with `... N more lines`; the status file still starts with the alerts
- AE2 crafts: only the allowed ones are ever requested, with typed item/fluid filters, sized to
  the shortfall, never repeated while running, never when `autocraft` is false, and a missing
  pattern is shown and named as the blocker
- the config checker against the in-game peripheral list: the repo `insanite.conf` passes clean,
  and each common mistake gives its precise message (missing device or section, swapped ports,
  typos, fuel/waste mismatch, duplicate peripherals, side names, wrong value types, offline
  devices, missing file, syntax error with line number); the plugin refuses to start and writes
  `/insanite/config-problems.txt`
