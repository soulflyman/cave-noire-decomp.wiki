# Dungeon Mechanics

## The tile-class dispatcher

**Not a per-move handler - this is the A-button "interact with the tile I'm standing on"
dispatcher.** Previously framed as running "after every move"; corrected after live-hooking
both candidate functions in PyBoy (idle state, `terrain_id_12_0002.state`): pressing a
direction fires `$357d`/`Call_000_3610_ResolveDirectionalMove` only, while pressing A fires `$3696` only (confirmed
`$c126` ends up `4` - "anything else" - on plain floor; the `$33d9` table's own entry 4
(`$34d4`: `ld a,$02; ld [$c125],a`) then turns that into `$c125=2`, the already-documented
item-use popup - i.e. "A with nothing special underfoot opens the item menu"). Both paths are
reached from the same per-frame input table (bank 0 `$33f9`, read via `Call_000_33f5_HandleStartSelectInput` -
entries 1-4 point to `$357d` for Right/Left/Up/Down, entry 5 to `$3696` for A, entry 6 to
`$372e` for B; `$c512` itself has only one literal-address writer found in any of the 8 banks,
`Call_000_3392_GetLowestNewPressedBitIndex`, setting it to `1 + index of the lowest newly-pressed bit in $c00f & $3f`), but
`$3696` resolves the class of the player's *current* cell (`$c503`/`$c504`), not the
staged-ahead one (`$c50b`/`$c50c`) `$357d`'s path uses. Live-confirmed for stairs too
(`save_002.state`: walking two steps right onto the raw `$10` stairs tile fired only `$3610`
with no floor change; pressing A on it then fired only `$3696`, and `$c104` incremented
`1`→`2`, `$c100` changed to `4` - a real floor transition). Warp is code-confirmed A-only: the
`cp $0b` branch's only target, `jr_000_36c5`, is the only call site found for
`Call_001_408a_WarpToOtherRoom` in any bank. Item pickup already requires a separate A press
per the chest-flow section below -
so "press A on stairs/an item/a warp tile" is live-confirmed or code-certain for three of the
four; the exit door (class `$08`, raw `$11`) is inferred by analogy (same dispatcher, same
per-current-cell resolution) but not separately tested. `Call_000_2ef1_ReadRoomTileAndOverlay` (bank 0) is the shared
tile-class resolver both paths call; `$3696` just happens to be the one that holds the richer
`$07`/`$08`/`$0a`/`$0b` branch table below. See "The real per-move resolver" further down for
what `$357d`/`Call_000_3610_ResolveDirectionalMove` actually do instead.

| Tile class | Result | Mechanic | Confidence |
|---|---|---|---|
| `$08` | Calls `$5d40` (quest-type table), then transitions state | **Dungeon exit (Door)** - the raw tile that maps to this class is `$11`, not the visually-named "stairs down" tile `$10` - see "Where the raw tile → class mapping actually lives" below | Confirmed (reuses the already-verified floor-depth routine) |
| `$0a` | Jumps into the item-pickup code | **Item/chest pickup** | Confirmed (see [Item System](Item-System) and chest flow below) - also A-only, per the chest flow's own "press A to collect" step |
| `$0b` | Calls `$408a` | **Warp** | Code-confirmed as A-only: the only call site for `Call_001_408a_WarpToOtherRoom` found in any bank is this `cp $0b` branch; not separately live-tested (stairs was, see the `$07` row) |
| `$07` | Sets state `3` | **Stairs down** (raw tile `$10`) - the handler itself just resets `$c125` to idle and sets `$c10a=1`; **live-confirmed end-to-end** on `save_002.state`: A on the raw `$10` tile set `$c126=3`, which then set `$c104` (floor depth) from `1`→`2` and `$c100` to `4` - a real floor descent | Confirmed effect; the code that reads `$c10a=1` and performs the descent is located (bank 0 `$0b50`, its own `RST_00` jump table - also fed by `$c10a=2`, written at `$348c`/the `$3e89` secret-passage fallback, so it's multi-valued, not a boolean) but not traced |
| anything else | Sets state `4` | No special action here. Not a walkability claim - walls (`$80` masks to `$00`), lava (`$02`), and the confirmed-solid pillar body (`$05`) all land in this same row too (see below) | — |

### Where the raw tile → class mapping actually lives

`Call_000_2ef1_ReadRoomTileAndOverlay` computes a "tile class" with a flat lookup, not a chain of comparisons: for
a raw tile byte with bit 7 clear (plain terrain, not an item/chest overlay), `class =
ROM[$2d8b + raw]` (bank 0, fixed at file offset `$0000`-`$3fff`, so readable directly out of
`src/game.gb` with no bank-switch math needed).

In *this specific dispatcher* (bank 0 `$3696` - confirmed by reading the raw ROM bytes
directly, since mgbdis misdecodes the few bytes right before it, and by the table bytes at
`$33f9`-`$3406` pinning it to input table entry 5, i.e. A), the class value only
changes anything for the four specific numbers (`$07`/`$08`/`$0a`/`$0b`) it branches on -
everything else falls through to the same "anything else" row regardless of its exact
number, so two tiles sharing a class aren't necessarily identical *with respect to this
dispatcher* specifically (other `$c241` readers elsewhere, e.g. `Call_000_3610_ResolveDirectionalMove`'s own tail
which tests bit 7 of the unmasked class `$c241` instead, or
`Call_000_35ef_CheckClosedChestAhead`'s `cp $89`, make
further distinctions outside this table's scope). Concretely: raw `$20` (**Warp**) → class
`$0b`; raw `$11` (**Dungeon exit/Door**) →
class `$08`; raw `$10` (**Stairs down**) → class `$07` - the same "sets state `3`" row this
dispatcher table lists, which turns out to just reset `$c125` to idle and set `$c10a=1` (see
[Open Questions](Open-Questions) for what `$c10a` might gate elsewhere); raw `$0e` (**Hole**,
walkable with fall damage) and raw `$1e` (confirmed-solid pillar body) both → class `$05`
despite one being walkable and the other not; raw `$19`/`$1b` (confirmed lethal) and `$1a`
(same texture cluster, untested) all → class `$02`, also outside the four dispatched
classes. The `$05`/`$02` cases
are a concrete reminder that a shared class number alone doesn't settle walkability in this
dispatcher - that's gated by a separate check this page hasn't fully located (see "Movement
collision, partially traced" below).

Still a cheap way to rule out the four *specific* mechanics this dispatcher special-cases
(floor-depth transition, item pickup, warp, and the idle-reset-plus-`$c10a=1` state `3`) for
an untested tile, just not a walkability oracle on its own.

### The real per-move resolver

Live-confirmed to be `$357d` → `Call_000_3610_ResolveDirectionalMove`, not `$3696` (see above). `$357d` (input table
entry 1-4) reads a per-direction `(dx,dy)` pair from a table at `$368e` (indexed by
`$c512 - 1`), applies it to the current position (`$c501`/`$c502`) to stage the ahead position
(`$c509`/`$c50a`), then calls `Call_000_2ddc_DecodeHLAndLoadTableByte` - now traced (while tracing item `$0c`'s
teleport effect below): it's the inverse of `Call_000_2db5_RoomLocalToFloorGlobalPos` (see "The room header's `+$0e`
byte" below), converting the floor-global `$c509`/`$c50a` back into an in-room `$c50b`/`$c50c`
pair plus a new room index `$c508` (via a lookup table at `$c4c0`, indexed by the floor-grid
row/col the global position decodes to - not traced further), `Call_000_35ab_MonsterAheadCheck` (monster-ahead
check) and `Call_000_35ce_ClosedChestAheadCheck` (closed-chest-ahead check) - each
able to `ret nc` and skip the rest - before falling into `Call_000_3610_ResolveDirectionalMove`. `Call_000_3610_ResolveDirectionalMove`
reads the staged ahead position (`$c50b`/`$c50c`) and room (`$c508`), calls `Call_000_2ef1_ReadRoomTileAndOverlay` to
resolve its class into `$c241`, then `Call_000_364a_BuildDirectionalBitmask` (the secret-passage carve-cursor
comparison - see "The secret-passage mechanic" below; a match here `ret`s early, skipping the
rest of `Call_000_3610_ResolveDirectionalMove`), and finally tests bit 7 of `$c241` (wall class): wall → `$c126=7`;
otherwise calls `$00d9` with `$40` when the *unmasked* class is exactly `$01` (not
independently confirmed as sound, same caveat as elsewhere on this page) and sets `$c126=1`,
bumped to `2` if the move crossed into a different room (`$c508` vs `$c500`). No
`$07`/`$08`/`$0a`/`$0b` branch here at all - those are specific to `$3696`'s A-button path.

## Chest/item pickup flow

Live play (Beaten Dying Moon emulator) described a three-step interaction for chests (walk
adjacent, press direction again to select - shown as blinking corner markers -, A to open,
then walk onto the dropped item and press A again to collect it), structurally similar to
the attack-targeting flow in [Combat System](Combat-System). Tracing one specific instance
in the disassembly, confirmed dynamically (see [Building the ROM](Building-the-ROM) for the
method, [Open Questions](Open-Questions) for what's still unresolved), told a more nuanced
story:

The `$d500` array doubles as both "chest/item overlay" and the bit that actually
distinguishes an unopened chest from an exposed item - and that bit's meaning was initially
misread backwards before a real closed-chest savestate (two Orb tiles, not gold/traps,
provided by the user) made it possible to confirm it properly:

- **Bit 7 set** on a `$d500` cell = a **still-closed chest** at that position. Walking
  adjacent to it and then pressing the direction again (same blinking-corner target
  selection as picking a monster in combat, `$c125` state `6`,
  `Call_000_3c4f_TrySelectDirection` / `Call_000_35ef_CheckClosedChestAhead`) selects it as
  the target. Pressing **A** then runs `Jump_001_4f3d_OpenChestRevealItem`, which clears
  bit 7 on the cell (e.g. `$87` → `$07`) and redraws the tile graphic - **this does not add
  anything to the inventory**, it only reveals the item lying on the tile.
- **Bit 7 clear** = an item now lying exposed and walkable (tile class `$0a`). This tile
  does *not* block movement - you can walk right onto it. Pressing **A** while standing on
  it calls `jr_000_36e0`, which for "normal" item type IDs adds the item straight to the
  inventory (compacts the inventory, finds a free slot, copies the item byte, clears the
  cell). For item type IDs `$10`/`$11` specifically, it instead branches to `jr_000_371a` →
  `Call_001_50df_RollGoldAmount` (rolls an amount into `$c515`, scaled by current floor for
  `$10`, by Lucky otherwise) → `Jump_000_351a_EnterGoldPickupPopup` →
  `Jump_001_5003_ShowGoldPickup`, which opens a popup window and adds that amount straight
  to `$c128` (`wGoldCollected`) instead of the inventory - i.e. **`$10`/`$11` are loose gold
  piles that skip the "closed chest" state entirely** and are found already exposed.

Confirmed dynamically end-to-end on a real chest: before interacting, `$d500` cell = `$87`
(item type `7` = Orb, bit 7 set). After selecting + opening (one A press), cell = `$07`,
inventory unchanged. After walking onto the tile and pressing A again, the item lands in a
free inventory slot and the cell clears to `0`. This exactly matches the two-phase
open-then-collect flow described from live play - the earlier conclusion on this page (that
`$d500`/`jr_000_36e0` was a single-A-press mechanism with no two-phase chest) only held for
the gold-pile item types, which really do skip the closed-chest step.

### No real "dungeon seed" exists, but the RNG state is directly reproducible

While investigating this, it turned out the game has no dedicated "dungeon generation seed"
value a player could note down. All randomness flows through one 16-bit LCG state
(`$c011`/`$c012`, see [Combat System](Combat-System) for the formula) that is **never**
explicitly seeded with real entropy anywhere in the ROM (no boot-time write found in any
bank) - its drift comes entirely from how many times it's been called by the time you enter
a dungeon, which in practice means "how the player navigated the menus."

The useful consequence: since it's just two bytes, poking `$c011`/`$c012` directly in a
scripted session before entering a dungeon reproduces a run deterministically, without needing a real
player-captured savestate. Tested by forcing a Gold quest (`$c101=2`) on top of an existing
item-loadout savestate and sweeping many seed values: every seed produced an item at the
same `$d500` offset, with only the spawn position varying - suggesting level 1 has a single
fixed room template for this quest type (item placement fixed, only spawn point randomized),
though this hasn't been checked across other quest/level combinations.

## Warp

Tile class `$0b` leads into `Call_001_408a_WarpToOtherRoom`, which reads an address pair,
`$c427`/`$c428` — the two *room-index* endpoints of a warp pair (`$c500` is the current room
index within the floor, a separate concept from `$c503`/`$c504`, the in-room tile
row/column). It compares the current room index against `$c427`, and picks `$c428` as the
destination if they match, `$c427` otherwise ("teleport to whichever end isn't the current
one") - resolving that destination room via a word-table lookup at `$206b` and staging new
in-room coordinates into `$c50b`/`$c50c`. `Jump_001_40de_FinalizeWarp` then actually commits
the staged room index + coordinates into `$c500`-`$c504` and redraws the view.

**Confirmed live** on a real warp tile (stand on it, press A - exactly as described from
play): `$c427`/`$c428` were `(1, 2)`; starting in room `1`, the code picked room `2`, and
the player's position jumped instantly from `(5,7)` to `(1,2)`, landing in a visually
distinct, separately-dark room with its own warp tile - while the floor number (`$c104`)
stayed the same throughout. Matches the description exactly: warps always stay on the same
floor but move between rooms.

**Warp landing tiles are themselves warp tiles.** Incidental finding (gearboy-mcp session):
after warping room 1→2, the player lands standing exactly on a raw `$20` cell in room 2
(not next to one) - pressing A again immediately warped straight back to room 1, same
coordinates as the original departure point. Consistent with the mechanism always just
flipping between `$c427`/`$c428` regardless of which cell within the linked pair you're
standing on, but worth flagging explicitly: every warp arrival point doubles as a return
trip one A press away - easy to trigger by accident while probing the arrival room.

**The raw terrain byte for a warp tile is `$20`** - independently reproduced in a live
gearboy-mcp session (quest 1/level 1, floor B2F): the room's only "exit" was a raw `$20`
cell sitting at the position a stairs tile (`$10`) would normally occupy in the same room
template seen on floor B1F. Standing on it and pressing A triggered exactly this warp path
(`$c500` 1→2, position (5,7)→(6,8), `$c104` unchanged at 2) - resolving the long-open
"what is raw tile `$20`" question from [Open Questions](Open-Questions) and also the
"quest 1/level 1 room has no stairs" mystery: this room's floor-transition point is a warp,
not a staircase.

### The room header's `+$0e` byte: a room's position on the floor's room grid

Found while tracing item `$0c`'s teleport effect (see [Item System](Item-System)), which
reuses this same conversion. `Call_000_2db5_RoomLocalToFloorGlobalPos` reads a byte at offset `$0e` of the room header
the `$206b` word table points to, and decodes it as two 3-bit fields: bits 0-2 are the room's
*column* on the floor's room grid, bits 3-5 its *row* (bits 6-7 unused/other-purpose, not
decoded here). Combined with an in-room `(row, col)` pair the caller supplies (`e`/`d`), it
computes `$c50a = (byte & 7) * $0a + col` and `$c509 = ((byte >> 3) & 7) * 8 + row` - i.e. it
converts an in-room tile coordinate into a floor-global one (`$0a`/`8` matching the room's own
10x8 tile extent, see "Decoding the room layout" below). Confirmed on `save_002.state`: room
`2`'s header `+$0e` byte is `$f9` (low 6 bits decode to row `7`, col `1`), and combined with
the player's actual in-room position reproduces their real global position (`$c501`/`$c502` =
59/13) exactly. This is the *same* function `Jump_001_40de_FinalizeWarp` (above) calls to
stage a warp's destination coordinates - so warp and item `$0c`'s teleport share this
room-to-floor-global conversion, not a per-room "destination slot" as earlier read. Its
inverse, `Call_000_2ddc_DecodeHLAndLoadTableByte` (floor-global → room index + in-room coordinate, via a `$c4c0`
lookup table), is what every ordinary movement step uses too - see "The real per-move
resolver" above.

## Floor warning icons

The StrategyWiki describes three floor-hazard indicators that appear above the player:

> "!!" above the character — the ground is cracking and will break next turn
> "?" above the character next to a wall — that wall (or a nearby one) can be broken
> a jumping-person icon facing a hole — you can jump across without falling

Three structurally similar routines were found that match this description closely:

| Routine | Trigger | Icon tile | Hypothesis |
|---|---|---|---|
| `Call_000_2f3f_SetRoomTileMatch1dOr23` → `Jump_000_3323_WriteTwoSpriteEntries5a` | Random check (`Call_000_3e08_RoomBoundsCheck`) + tile ID match (`$1d`/`$23`) | `$5a` | "!!" floor crack warning |
| `Call_000_2f48_SetRoomTileMatch09Or7F` → `Jump_000_3327_WriteTwoSpriteEntries42` | Random check + tile ID match (`$09`), scanned across all 4 directions | `$42` | Hypothesized as the "?" secret wall warning - **not confirmed; the real reveal mechanism is a completely different routine, see below** |
| `Call_000_3772_CheckRoomTileFor0F` → `Jump_000_332b_WriteTwoSpriteEntries` | Deterministic tile check (`== $0f`), no randomness | `$56` | Hypothesized as a hole-jump icon - **not confirmed, likely wrong** (see below) |

All three converge on shared drawing code (`jr_000_332d`) that writes a small 2-tile sprite
to the OAM shadow buffer above the player.

**The hole/crack-jump mechanic, confirmed live** (a savestate standing right next to a
crack tile, described from play as "a hole you can jump across by double-tapping the
direction you're facing"): the `Call_000_3772_CheckRoomTileFor0F`/`$0f` hypothesis turned out to be a dead end
- an exhaustive scan of the entire reachable room (decoded properly, see the room-layout
address formula below) found zero cells with raw value `$0f`. The tile the player was
standing next to instead had raw value `$1d` (29) - the **same raw tile ID that
`Call_000_2f3f_SetRoomTileMatch1dOr23`/`Jump_000_3323_WriteTwoSpriteEntries5a` checks for** (the "!!" floor crack warning). Standing on it
normally is completely harmless (confirmed over 100+ idle frames, no HP loss, no delayed
effect) - the hazard described by the community as "a hole" and the game's "!!" crack
warning are the same tile.

The jump itself: a *slow* single press onto this tile just walks onto it normally (one tile
of movement). A *fast* double-press of the same direction (press, ~4 frames, release, ~2
frames, press again, ~4 frames, release) instead moves the player **two tiles in one go**,
completely skipping the crack tile and landing safely beyond it - exactly as described.
HP unaffected either way in testing. The exact code path that detects the fast repeat-press
and triggers the 2-tile jump (as opposed to the normal 1-tile movement commit) wasn't
isolated in this session - a RAM diff between the slow and fast sequences didn't surface an
obviously distinct "double-tap counter" address.

### Decoding the room layout (useful for any future tile-geometry work)

Room data lives in a WRAM buffer, resolved via a word-table lookup at ROM address `$2047`
(mirroring `Call_000_2dfe_ReadRoomTerrainTile`/`jr_000_2e0a`, called from `Call_000_2ef1_ReadRoomTileAndOverlay`):

```
RoomBase = word[$2047 + 2 * $c500]     ; $c500 = current room index
addr     = RoomBase + 2*swap_nibble(row) + col
```

where `row`/`col` are `$c503`/`$c504`. Verified against a live sample: for `$c500=2`
(`RoomBase=$c80a`), player at (row 4, col 1) resolved to exactly `$c88b`, matching the
address independently observed via a `Call_000_3772_CheckRoomTileFor0F` register hook. This lets the entire
current room be reconstructed as a clean grid directly from a savestate.

Two more structurally identical "scan all 4 directions for a matching tile ID" routines
exist in the item-effect code (`Call_000_2f48_SetRoomTileMatch09Or7F` used from `$53a2`, `Call_000_2f4c_CheckRoomTileMatches22Or7F` used from
`$572c`) — plausibly the "Ganseki" (fill hole/rock barrier) and "Oriru" (place stairs on
adjacent tile) item effects, which both need to find a qualifying adjacent tile. Not
individually confirmed from code, but the official English instruction booklet
(`temp/cave-noire-instruction-booklet/CaveNoire_InstructionBooklet_djvu.txt`) independently
describes exactly these two effects: "When placed on top of a hole or lava, it creates a
tile. When placed on a tile, it creates an obstacle." (Ganseki) and "If there are no
obstacles, creates stairs leading to the next level." (Oriru) — text confirmation, not a
code-level one, but it matches the "find a qualifying adjacent tile" shape closely enough
to raise confidence on both.

A separate booklet hint worth tracking: "What at first sight looks like a hole, may
actually be an 'invisible tile' that can be walked upon. If a Centipede or Tarantula walks
above the hole, it could be an invisible tile." This implies a disguised-floor tile class
visually identical to a real hole but walkable - distinct from both the confirmed `$1d`
crack tile and genuine holes, and not yet identified in the tile-class table below.

Bit 7 of the raw tile byte means "this is an item/chest, not terrain" - see
`tools/tile_grid.py` (the live grid-overlay tool) for the full `$d500` overlay
indirection this implies, confirmed by cross-checking its output live against real
play across several savestates.

#### Known raw terrain tile IDs (bit 7 clear)

Built up from room dumps across many savestates/sessions, cross-checked against the
auto-generated [Sprite Glossary](Sprite-Glossary) (one cropped image per raw ID - handy for
spotting these by eye). The wall/corner set (`$01`-`$0d`) was identified in one batch by the
user from the glossary images directly - orientation naming convention: for a corner tile,
the direction is which way the corner's point/convex edge faces (e.g. "outer corner NW"
points away from the room, towards the top-left).

| Raw value | Meaning | Confidence |
|---|---|---|
| `$00` | Open floor | Confirmed (ubiquitous, matches walkable areas) |
| `$01` | Stone wall, outer corner NW | Confirmed (user-reported) |
| `$02` | Stone wall, outer corner NE | Confirmed (user-reported) |
| `$03` | Stone wall, outer corner SW | Confirmed (user-reported) |
| `$04` | Stone wall, outer corner SE | Confirmed (user-reported) |
| `$05` | Stone wall, north-facing | Confirmed (user-reported) |
| `$06` | Stone wall, west-facing | Confirmed (user-reported) |
| `$07` | Stone wall, south-facing | Confirmed (user-reported) |
| `$08` | Stone wall, east-facing - **plain**, not a stairs-trigger tile (see the note right after this table - don't confuse with the *resolved tile class* `$08` the movement dispatcher above uses, that's a different number space) | Confirmed (user-reported) |
| `$09` | Wall (border) - but see the collision caveat below | Confirmed as common, exact collision rule open |
| `$0a` | Stone wall, inner corner SE | Confirmed (user-reported) |
| `$0b` | Stone wall, inner corner NE | Confirmed (user-reported) |
| `$0c` | Stone wall, inner corner SW | Confirmed (user-reported) |
| `$0d` | Stone wall, inner corner NW | Confirmed (user-reported) |
| `$0e` | **Hole** - falling in drops the player to the next floor down with real fall damage (gearboy-mcp session: stepping onto one on B1F landed on B2F at `4` HP down, `10→6`, in an entirely new room layout - not harmless, and not an instant-kill like lava either). The variant used when the tile directly above it is a different floor tile - renders with foliage/vegetation visually hanging down into the hole from above | Confirmed live |
| `$10` | Stairs down | Confirmed live (`save_002.state`, user-identified in the grid tool at F3) |
| `$1d` | Floor crack ("!!" warning) - see the hole-jump section above | Confirmed |
| `$1b` | **Bridge pillar/pier** - the support structure poking up out of the lava that a walkable bridge deck tile sits on top of; always directly below a deck tile, never itself walkable | Confirmed live (user-clarified the role; the movement test's instant-HP-wipe is consistent: stepping where the pillar is means missing the deck and falling in) |
| `$11` | **Dungeon exit (Door)** - see "Dungeon exit" below | Confirmed (user-reported, independently corroborated) |
| `$24` | **Secret-passage carved cell, north/south corridor** (walled east and west) - the tile revealed once a hidden wall has been bumped and the carve finishes; user-reported, and now also code-traced to bank 1 `$402d`'s write table (see "The secret-passage mechanic" below) | Confirmed (user-reported; write table independently code-traced) |
| `$25` | **Secret-passage carved cell, east/west corridor** (walled north and south) - the perpendicular-axis counterpart of `$24`, written by bank 1 `$4086`'s table (read directly from ROM; mgbdis misdecodes it as code) and confirmed geometrically against two independent savestates - see "The secret-passage mechanic" below for the full trace | Confirmed (static trace + cross-savestate geometric confirmation) |
| `$26` | **Secret-passage carved cell, north/south corridor, walled east only** (west open) - the `$402d` table's index-1 output; the one live sighting found matches exactly, including the surrounding corridor shape | Confirmed (single matching live sighting with consistent surrounding structure) |
| `$27` | **Secret-passage carved cell, north/south corridor, walled west only** (east open) - the `$402d` table's index-2 output; one sighting matches exactly and sits directly south of a confirmed `$24` (inside an actual carved run), but a second, unrelated sighting doesn't match - also reused as static decoration | Confirmed for the carve case; also seen as unrelated static decoration |
| `$28` | Carve write-table output (`$4086` table, index 1) - predicted "walled north only", but the only live sighting found (not two - the apparent second one is the same WRAM cell read through an aliased room index) shows both neighbors solid; likely also reused as static decoration | Open (write table confirmed, geometric meaning unconfirmed) |
| `$29` | Carve write-table output (`$4086` table, index 2) - predicted "walled south only", but the only live sighting found (same aliasing caveat as `$28`) shows both neighbors solid; likely also reused as static decoration | Open (write table confirmed, geometric meaning unconfirmed) |
| `$1a` | Same dense wavy texture field as the confirmed Lava/pillar room (`$1b`/`$15`/`$16`/`$19`) - another tile in that same cluster | Plausible, same room family as the confirmed Lava, untested individually |
| `$15`, `$16`, `$17` | **Bridge deck** - the walkable crossing surface of the lava bridge, which `$1b` (the pillar/pier) sits below | Confirmed live - stepped onto each individually, no HP loss |
| `$19` | **Lava field** (same texture as `$1b`) - lethal; once stepped on, movement input stops registering and HP drains to `0` (not escapable) | Confirmed live (twice) - stood on it by accident both times, HP drained `10`→`0`, game over |
| `$18`, `$1e` | A paired column/pillar decoration (`$18` cap, `$1e` body) seen forming two vertical architectural strips in an `autowalker.py`-found room | Confirmed live - solid, blocks movement with no HP loss, just can't step on it |
| `$20` | **Warp tile** - see "Warp" below for the live confirmation (raw byte, not just the resolved tile-class `$0b`) | Confirmed live |
| `$23` | Sits inside a small alcove, approached by walking across several `$09`-valued cells before bumping into a wall (`$c125=7`) one cell short of it | Bumping at that cell matched no carve cursor (`$c20f=0`) - see the collision caveat right below the table for why this block is actually more interesting than `$23` itself |

**A naming-space note on `$08`:** don't confuse this raw terrain byte (plain east wall, per
the table above) with the *resolved tile class* `$08` referenced in the tile-class
dispatcher table near the top of this page (which triggers the stairs-type lookup) - those
are two different, unrelated number spaces (raw room byte vs. the class `Call_000_2ef1_ReadRoomTileAndOverlay`
resolves it to), exactly the translation gap the Sprite Glossary's intro callout warns
about. The coincidence that both happen to be `$08` is just that - a coincidence.

**Reconciled (user-clarified):** the user identified `$15`/`$16`/`$1b` together as part of a
bridge crossing the lava, based on the Sprite Glossary images - which initially sat
awkwardly next to the hard movement-test result above (stepping onto `$1b` zeroed HP
instantly, reproduced twice). Resolved: **`$1b` is the bridge *pillar/pier* graphic** - the
part of the support structure poking up out of the lava that the actual walkable bridge
deck sits on top of - so it's always directly below a walkable bridge tile, not something
the bridge deck itself occupies. Stepping where a pillar is (rather than the deck resting on
it) means missing the bridge and falling into the lava, which is exactly consistent with the
confirmed-lethal movement test - both reports were correct, just describing different parts
of the same structure. **Resolved live (Gearboy session):** `$15`, `$16`, and `$17` are all
confirmed walkable bridge-deck tiles - each was stepped onto individually with no HP loss.
They're most likely different deck-segment graphics (straight run vs. the piece directly
over a pillar vs. an end/corner piece) rather than one being deck and the others decoration,
but which is which visually hasn't been pinned down further than that.

#### A collision caveat: `$09` is not reliably "wall" on its own

While testing `$23` above, the player walked freely across four consecutive `$09`-valued
cells `(2,1)` through `(2,4)` (same room as the `$23` test, raw bytes read directly from
WRAM: `$c841`-`$c844`, all `$09`), then bumped (`$c125=7`, the permanent "wall" state) trying
to step from `(2,4)` onto `(2,5)` - **also raw value `$09`, byte-for-byte identical** to the
four cells just walked across (confirmed by reading the raw addresses directly, not just the
grid tool's labels, to rule out a decode bug). So collision can't simply be "is this raw tile
value in the wall set `{$06,$07,$08,$09}`" the way the terrain-ID table above assumes - two
cells with the exact same byte, one walkable and one not, a few tiles apart in the same row.

This means **the terrain-ID tables on this page describe what's visually/byte-wise present,
not necessarily what's mechanically "wall" vs "floor"** - worth keeping in mind for any
future tile-identification work.

Corroborating evidence that `$09` is deliberately dual-purpose rather than simply
inconsistent: item `$04` (confirmed Oriru - see [Item System](Item-System)) specifically
*scans for* raw tile `$09` as its stairs-placement precondition, and its effect only
succeeds when it finds one. A "place stairs here" effect needs a cell that's really
floor-functioning underneath, so the designers evidently used `$09` on purpose as a
wall-textured-but-floor-functioning tile in some rooms - this doesn't explain the *per-cell*
variation found above, but it does rule out "`$09` is just always collision-solid and the
inconsistency is a bug/misread" as an explanation.

#### Movement collision, partially traced

Followed the actual move-commit code (bank 0, the unlabeled function starting around
`$3406` that stages a move, then - *before* checking anything - copies the staged position
straight into `$c500`-`$c504`) to find what decides whether a step actually succeeds or
produces the permanent "bump" state (`$c125=7`, see the secret-passage section below for
where that state was first observed):

```
... (position already committed to $c500-$c504 at this point)
call Call_000_3d8f_MonsterOrObjectOccupancyCheck    ; the real gate - see below
ret nc                ; success: move stays committed
ld a, $07
ld [$c125], a         ; failure: enter the permanent bump state
```

`Call_000_3d8f_MonsterOrObjectOccupancyCheck` (bank 0, `$3d8f`) turned out to be a **monster/object-occupancy check, not
a generic terrain-wall check**: it tries up to three of the four cardinal neighbor cells (in
a priority order selected by the player's current facing direction, `$c510`), each via:

1. `Call_000_3e08_RoomBoundsCheck` (bank 0) - a hardcoded room-bounds check: fails (treated as blocked) if
   the candidate row is `>=8` or column is `>=10` - **this is the real origin of the 8x10
   viewport dimensions** `tools/tile_grid.py` already uses for rendering (previously
   inferred from screen/OAM geometry, now confirmed from the actual bounds-check code: the
   addressable room data is 16x16, but only an 8-row x 10-column window is ever reachable by
   movement).
2. `$57bb`/`Call_001_57db_FindMonsterAtPosition` (bank 1) - scans the `$c5c0` monster array for an occupant at that
   candidate cell. Empty = pass. Occupied = blocked, **except** two specific classes are
   special-cased as non-blocking (see [Monster System](Monster-System) "Non-monster
   entries" for what this implies about classes `18`/`19`).

**This fully explains the bounds-check origin, but not the actual `$23`-approach wall-bump**
from the collision caveat above - that block happened at a cell well inside the 8x10 bounds
with no monster-array occupant nearby in that savestate, so some other, still-unlocated
check must also be feeding into this same `$c125=7` bump path (or a different one was taken
through the move-commit function that wasn't traced here). The generic "is this raw terrain
tile solid" check - if one exists as a single, dedicated piece of code at all - is still not
found; it may be folded into the tile-class dispatcher already documented at the top of this
page rather than being a separate gate.

### The secret-passage ("?") mechanic, confirmed live

Tested on a savestate standing one tile north of a hidden south-side passage, with a "?"
speech bubble shown above the player's head (and, per the description, also shown one tile
further left/right along the same wall segment - the warning is three tiles wide, the real
passage is the middle one).

The original `Call_000_2f48_SetRoomTileMatch09Or7F`/`$09` hypothesis above turned out to be another dead end here,
same lesson as the hole-jump investigation: that routine was never called during the entire
test (hooked, zero hits), even though the "?" bubble was visibly on-screen and the passage
genuinely opened.

**What actually happens**, found via direct behavioral A/B testing plus a full trace of the
real code path: walking into a genuine solid wall (tested: north) blocks the player forever
(`$c125` state `7`, "bump" state, never resolves no matter how long you hold the direction).
**Correction/addition (live gearboy-mcp session):** "never resolves" only applies to
further *directional* input - the state does clear, instantly, on the next **A or B**
press (confirmed live: `$c125` dropped from `7` back to `1` the moment B was pressed, with
no movement having occurred). So the bump state isn't a true softlock, it just stops
listening to the d-pad until a button-type press clears it - worth knowing before assuming a
stuck session needs a reset.

**Two more live reproductions of the unexplained generic block** (see "Movement collision,
partially traced" below for why this is still an open mystery, not just monster-occupancy):
both in quest 1/level 1 rooms with the pillar-cage layout (rows 1-2/5-6 open chambers, rows
3-4 a dividing wall with a 2-cell gap), a step from one specific interior cell to the
cardinal-adjacent one produced the `$c125=7` bump even though both cells read raw `$09` and
neither was monster-occupied at the blocked destination (checked against the live `$c5c0`
array both times). Walking into the gap itself (one cell further/around) worked fine. Same
shape as the original `$23` case: a real, reproducible block with no terrain-byte or
monster-occupancy explanation yet.

Walking into the described secret passage (south) instead puts the player into `$c125` state
`23` for a fixed ~64-tick delay, after which the wall is simply gone and the player walks
straight through - this is the "open it by just walking into it" behavior described from
play.

State 23's handler (`$3e89`, the `$c125` jump table's 24th entry, renamed
`Jump_000_3e89_SecretPassageDispatch`) is the real reveal routine:

- `$c263` is reloaded with `$10` and counted down each pass - this is the short pause the
  player feels before the wall actually opens.
- `$c20f` is a **bitmask, one bit per cardinal direction**, marking which wall face(s) have
  an undiscovered secret passage *at the position just bumped* (see below - it turns out to
  be recomputed fresh each time, not a persistent per-room flag set once at init). Confirmed
  live: bumping the south wall set bit 2 (`$c20f = 0b0100`).
- Depending on which bit is set, the dispatcher jumps to one of four per-direction handlers
  (renamed `Jump_000_3eae_SecretPassageDir0` .. `Jump_000_3f2d_SecretPassageDir3`, for bits
  0-3). Confirmed live: bit 2 → `Jump_000_3ed9_SecretPassageDir2`.
- Each handler's finalize helper (`Call_000_3f56_FinalizeSecretPassageDir0` / `..Dir1`
  (`Call_000_3fa3`) / `..Dir2` (`Call_000_3f7c`) / `..Dir3` (`Call_000_3fc9`)) advances a
  per-direction **carve cursor** by one cell every 16-tick delay cycle, writing new terrain
  into the room grid at each step (see "The secret-passage mechanic" trace below for the
  write table). Only once that cursor runs off the room's edge does the handler clear its bit
  in `$c20f`, write a `($80,$80)` "done" sentinel into its own cursor slot, and switch to
  carving the *opposite* direction in the linked neighbor room (via the same `$206b`
  room-link word table the warp mechanic uses) until that side finishes too - so the passage
  ends up open from both sides and never needs re-discovering. The long-term "already carved"
  state lives in these cursor slots in the room header `$206b` points to, not in `$c20f`
  itself, which only reflects the *current* bump's match (see below).
- If no bit is set (nothing left to discover that way), it falls back to the normal
  state 0/1 idle handling.
- The opening left behind once the wall is gone: user-reported as raw terrain `$24` (see
  the terrain-ID table above) - now also independently code-traced to the carve mechanism's
  north/south write table (bank 1 `$402d`, index 3), see below.

Live value trace for the south test: `$c20f` `0b0100` → (after the ~64-tick delay) `0`,
scratch room-index register `$c262` → `2` (the destination room), then `$c125` returns to
`0`/`1` and `$c500` (current room) flips from `1` to `2` as the player walks through. Matches
the description exactly: appears as a solid wall with a warning icon, then simply opens after
walking into it.

**How `$c20f`'s bits actually get set (found, partially):** not room-init data as originally
guessed - traced one concrete path that recomputes it. On directional input (`$c512` = `$1`-
`$4`, one of the four move-attempt entries in `Call_000_33f5_HandleStartSelectInput`'s own small table at `$33f9` -
entry `$0` → `$3577`, clears `$c126` for idle, and entry `$5` → the `$3696` current-tile
dispatcher above, now fully traced in "The tile-class dispatcher"/"The real per-move
resolver") the engine stages a candidate
move, then tries, in order: a monster-ahead check (`Call_000_35ab_MonsterAheadCheck`) and a closed-chest-ahead
check (`Call_000_35ce_ClosedChestAheadCheck`) - each one fully handles the move itself
(attack-target select / chest select) and stops here if it applies. Only if *neither*
applies does `Call_000_3610_ResolveDirectionalMove` run, which first resolves the staged cell's tile class, then
calls `Call_000_364a_BuildDirectionalBitmask` (bank 0 `$364a`). `Call_000_364a_BuildDirectionalBitmask` loads the current room's 4-direction
carve cursor pairs, in the room header the `$206b` ROM pointer table points to (the same
table the warp/passage-open mechanic reads from) and, via `Call_000_3688_CompareNextWordToDE`, compares the
staged target position (`$c50b`/`$c50c` -
confirmed to be the staged move target: the `$c126=2` handler copies these same registers
wholesale into the live `$c500`-`$c504` position at `$34a4`-`$34bf`) against each of the 4
stored coordinate pairs, setting the matching bit in `$c20f` whenever one matches. If at
least one bit matched, `$c126` is set to `$0d` - confirmed via the bank-0 `$33d9`
computed-jump table (entry 13 → `$3562`; this table's decode is corroborated independently
by entry 8 → `$351a`, exactly matching the pre-existing `Jump_000_351a_EnterGoldPickupPopup`
label from the `$c126==8` gold-pickup comment elsewhere on this page) - which calls
`Call_000_00d9` with `$4b` (the same helper used for other `$c125` transitions above, not
independently confirmed as specifically a sound effect), sets `$c125=$17` (state 23), and
reloads the `$c263` delay; `Call_000_3610_ResolveDirectionalMove` then returns immediately, skipping its own normal
tile-class-based move routing for that step. Grepping banks 0-1 for other code that writes
`$c126=$0d` or `$c125=$17` found none - this looks like the only entry path into state 23 in
those two banks, not exhaustively checked against the remaining six.

**The carve mechanism and `$25`:** found the original state-23/`$25` sighting's actual
savestate (`scratch/states/autowalker/terrain_id_25_0005.state`: `$c125=0x17`/`$c126=0x0d`
active, player at `(5,8)` in room `$01`, staged move east to `(5,9)`, `$c263=9`). `662141e`
(wiki repo) had retracted a candidate identification for `$25` after watching this exact
savestate's countdown run to completion with input withheld and seeing the cell stay `$25`
with `$c20f=0` throughout - a real observation, but of **post-carve state**, not evidence
against the connection: by the time of capture, the east-direction carve cursor (the
`(row,col)` pair at room `$01` header `+$1a`, read live from RAM as `$c31a`/`$c31b`) had
already run off the room edge and been overwritten with `($80,$80)` (the "done" sentinel the
finalize handler writes on overrun - not a per-room constant), so `$c20f` reads `0` simply
because that side's carve had already finished.
The carve cursor pairs (`+$18`/`+$1a`/`+$1c`/`+$1e` from the room header `$206b` points to,
the same ones `Call_000_364a_BuildDirectionalBitmask` compares) advance one cell per 16-tick delay cycle via each
finalize helper (`Call_000_3f56`/`Call_000_3fa3`/`Call_000_3f7c`/`Call_000_3fc9`). Each helper
writes new terrain at the carved cell via a shared routine, one per axis: the east/west
helpers (`Call_000_3fa3`/`Call_000_3fc9`) call bank 1 `$4031`, which checks whether the
carved cell's **north** and **south** neighbors are both "wall-class" (raw byte not an item
and `$2d8b`-table class has bit 7 set - the same bit `Call_000_3610_ResolveDirectionalMove` uses for the
`$c126=7` wall-bump branch; verified directly: bit 7 is set for every raw value checked
except `$09`) and indexes a table at bank 1 `$4086` (read directly from ROM, since mgbdis
misdecodes it as code): `[$09, $28, $29, $25]` - index `3` (both neighbors solid) writes
`$25`. The north/south helpers (`Call_000_3f56`/`Call_000_3f7c`, via `Call_000_3fee_CheckEastWestNeighborWalls`) mirror
this on the perpendicular axis - checking **west**/**east** neighbors instead - against a
second table at bank 1 `$402d`: `[$09, $26, $27, $24]`, where index `3` writes `$24`, the
already-user-reported secret-passage opening tile. So `$25` is a horizontal (east/west)
corridor cell boxed in by solid walls above and below, and `$24` is its vertical counterpart
boxed in by solid walls to the east and west. For the other two indices: in `$4031`'s check,
bit 0 is the north neighbor and bit 1 the south, so `$28` means "north wall only" and `$29`
"south wall only"; in `$3fee`'s check, bit 0 is the east neighbor and bit 1 the west, so `$26`
means "east wall only" and `$27` "west wall only". Checked against every existing savestate
under `scratch/states/`, deduping aliased room/coordinate pairs down to their real WRAM byte
(room bases can be as little as `$0a` apart, so neighboring rooms' col ranges overlap - the
same trap the `(5,10)` case above hit): `$26` has exactly one live sighting
(`terrain_id_26_0017.state` room `$01` `(1,2)`) and it matches the predicted pattern exactly -
non-solid (`$09`) west neighbor, solid (`$05`) east neighbor, and the wider shape (open floor
to the south, wall to the north) is self-consistent with a real north/south corridor segment.
`$27` has two sightings: `terrain_id_27_0020.state`'s (room `$02` `(1,3)`, the same byte as the
out-of-range room `$01` `(1,13)` cited in the glossary - room `$01`'s real extent is 8 rows x
10 cols, so column 13 there is actually column 3 of room `$02`) matches the mirror pattern -
solid west, non-solid east - and sits directly south of a confirmed `$24` cell, i.e. inside an
actual carved run, which is strong corroboration; but `item_type_00_0012.state` room `$04`
`(3,9)` (likewise the real coordinate behind the out-of-range room `$01` `(11,9)`) does not
match (both neighbors open), so `$27` is evidently also reused as ordinary static corridor
decoration elsewhere, independent of the carve. `$28`/`$29` do **not** hold up at all: the only
live sighting of each (room `$04` `(3,7)`/`(3,6)` in `item_type_00_0012.state` - the apparent
second sighting at room `$01` `(11,7)`/`(11,6)` is the same WRAM byte, just read through an
out-of-range room index, not a second instance) has both north and south neighbors solid,
contradicting the "one side open"
prediction for both IDs. These sightings predate this investigation and aren't known to come
from a fresh carve, so the likely explanation is that `$28`/`$29` (and, outside the carved-run
case, `$27`) are also reused as ordinary hand-placed corridor-wall decoration in static room
data, independent of whatever the runtime carve would have written for that exact neighbor
configuration - the write table itself is still solidly code-traced,
just not its geometric meaning in general room data.
Confirmed geometrically against two independent, unrelated savestates: in `0005`, room `$01`'s
east cursor pair and the linked neighbor room `$02`'s west cursor pair are both `($80,$80)`
(both sides finished), and room `$02` has a `$25` cell at `(5,0)` - the mirror of room `$01`'s
`(5,9)`, both with solid (`$06`/`$08`/`$04`-class) neighbors above and below, matching the
index-3 rule exactly. `c125_state_10_0001.state` (room `$02`↔room `$01`, cell `(4,9)`/
`(4,0)`-`(4,2)`) fits independently too: both sides' matching cursor pairs read `($80,$80)`
(room `$02`'s east pair at `$c33a`/`$c33b`, room `$01`'s west pair at `$c31e`/`$c31f`), and
walking through that already-finished passage just runs the ordinary room-change path, `$25`
unchanged. `(5,10)` in `0005` (one cell further east than the bumped wall) isn't a second carved cell:
room `$02`'s base pointer (`word[$2047+2*2]=$c80a`) is exactly `$0a` past room `$01`'s
(`word[$2047+2]=$c800`), so room `$01` col `10` and room `$02` col `0` are the literal same
WRAM byte - `(5,10)` is just `(5,0)` read through the other room's address.

Not tracked down: the exact render routine for the three-tile-wide "?" warning bubble itself.

## Darkness / torch visibility

The StrategyWiki describes rooms where darkness covers the floor beyond 1-2 tiles of the
player, monsters show only as a pair of eyes until approached, and the `Akari` item (or
defeating a Flame Eye) removes it.

**The Flame-Eye part is now confirmed from live play too**, not just the StrategyWiki
claim: in a dark room with a hidden monster shown only as the eye-pair sprite (OAM tile
`140`), defeating it made the whole room light up immediately, the same effect as using
Akari. Matches the community description exactly.

**Confirmed**, using a real savestate from floor B4F (deep enough to have darkness active,
provided by the user):

- A full-screen render shows the scene correctly (a single-tile render returned solid
  black instead - a rendering-API quirk noted earlier in this project, not a game
  behavior). The screenshot matches the StrategyWiki description and the earlier reference screenshot
  exactly: a dense dither pattern covers almost the entire visible area, with only a small
  patch of real room art around the player, and the monster rendered as a plain white
  eye-pair sprite (OAM tile `140`, two sprites placed side by side).
- The dark placeholder tile's raw VRAM value is `$5f` (95) - read directly from the
  `$9800`-based background tilemap (LCDC bit 4 set, so `$8000` addressing applies directly).
- **It's a real, dynamic fog-of-war, not static room art.** Before moving one step, two
  tilemap rows at the edge of the revealed patch were solid `$5f`. After a single `down`
  press (one tile of movement), those exact two rows were overwritten with real floor/wall
  tile IDs, while the previously-revealed area stayed visible and unchanged - i.e. revealed
  tiles are remembered, not just shown within a fixed radius of the player's current
  position.

The official instruction booklet adds one behavioral detail not yet verified live: "Check a
monster's HP using the Select Button. If a monster is in fog, however, their HP cannot be
checked" - i.e. the Select-button HP display and the eye-pair fog-of-war rendering are meant
to be linked (can't inspect what you can't see clearly), not independent systems. Not
confirmed against code or a savestate yet.

**Still open:** the exact routine that performs this per-move "reveal nearby tiles" redraw
hasn't been located yet - a search for `$5f` used as an immediate comparison constant in
banks 0/1 came up empty, suggesting the redraw doesn't check "is this tile still dark" but
unconditionally redraws a small area around the new position every move (in both dark and
normal rooms alike), with the darkness-specific part only being that affected rooms
pre-fill their unexplored tiles with `$5f` at load time rather than the real tile.

**The `Akari` item, live-tested** (item type `$0d`, item-screen name アカリ confirmed) despite
the savestate's critically low HP (3/10) - risk accepted and nothing went wrong: using it
from the item screen clears its inventory slot (consumed, one-shot) and immediately reveals
a large chunk of the dark tilemap in one go (dark `$5f` tile count dropped from 204 to 136
in a single use) - a "light up more of this room now" burst, not a lasting radius buff.
Screenshots before/after confirm a visibly much larger room revealed. Interestingly, the
monster that was in the newly-lit area was **still** rendered only as the eye-pair sprite
afterwards - so the "reveal nearby tiles" system (room geometry) and the "reveal a monster's
real sprite" system are independent; Akari only affects the former.

## Fairy Cage, confirmed live end to end

Raw terrain tile `$22`, already statically linked to Kagi's "scan 4 adjacent tiles for
class `$22`" item effect (see [Item System](Item-System) `$14`). Fully confirmed live in a
gearboy-mcp session (quest 4/Fairy, level 1), walking through the sequence described by a
user familiar with the game: stand on a tile adjacent to the cage, open the item menu,
select Kagi, confirm. This enters `$c125=21` - the same generic "targeted effect" state
Fire (`$03`) uses - and the fairy sprite visibly flies out and off-screen before control
returns to the player, taking a genuine several-second real-time animation (not instant;
repeated inputs during it were simply ignored until it finished). Kagi is consumed on use -
one key opens exactly one cage, confirmed by its inventory slot being empty afterward; a
fresh key is needed for any further cage. The moment the animation ends, the quest progress
counter for Fairy (`$c16f`) increments and the dungeon exit door (`$11`) appears
simultaneously - same door-spawn mechanic as [Dungeon exit](#dungeon-exit-door) below,
confirming it's generic to "quest objective met," not specific to the Monster quest type.

## Dungeon exit ("Door")

Confirmed live on a savestate standing next to the exit tile (visually a distinct icon,
quest already at 3/3 monsters killed): walking adjacent to it and pressing **A** sets the
main game-state dispatcher (`$c100`) to `12`, entered via the handler at bank 0 `$0bd4`
(not yet named - reached through the top-level `$c100` state machine, a separate, larger
dispatch table from the `$c125`/`$c126` ones already mapped for movement/combat/chests).
This plays a palette-fade transition, then a scrolling "running down a corridor" animation,
and finally a results screen:

> コナミ タロウ は、3 ひきモンスターをたおしました。おめでとう!!
> ("Konami Tarou defeated 3 monsters. Congratulations!!")

**The summary text is quest-type-specific**, confirmed with a Fairy-quest completion in a
different session: コナミ タロウ は、フェアリーを 1ぴきたすけました。おめでとう!!
("Konami Tarou rescued 1 fairy. Congratulations!!") - same template, different
objective/count substituted in, and (since there's nothing to list) it skips straight to
the Level-cleared screen below instead of looping a kill list.

For the Monster quest specifically, this is followed by a looping list of the individual kills, each showing a monster icon, a running
kill index, its name, and a weight/height stat line, e.g. `1 ミノタウルス 180kg 2.7m`
(Minotaurus) and `2 タランチュラ 94kg 2.4m` (Tarantula) - the same named monster can show
slightly different weight/height between individual kills (`180kg/2.7m` vs `184kg/2.9m` for
two different Minotaurus kills), suggesting each monster instance gets small randomized
"flavor" stats independent of its combat stats. This is a promising lead for identifying
monster type IDs by name in the future, but wasn't cross-referenced against the struct data
in this session.

~~The screen loops this list indefinitely~~ - **resolved** (gearboy-mcp session, Fairy
quest this time, so no per-kill list to loop through, just the summary line): a single
**A** press does dismiss it after all - it advances to a second screen, "コナミ タロウ
は、レベル1 をクリアしました。" ("Konami Tarou cleared Level 1"), with a **つづける**
(Continue) / **おわる** (End) choice. Pressing A again (on the default-highlighted つづける)
returns straight to the Guild menu. Earlier attempts in a different session apparently
pressed A too early/inconsistently to catch this transition, or got stuck re-triggering the
first screen's own fade-in; not re-tested here whether おわる behaves differently.

The exact tile class/trigger condition for *approaching* the exit (as opposed to the `$c100`
state transition once A is pressed) wasn't isolated in **this** test - the resolved tile
class read as a plain `$80`-with-bit-7-set value indistinguishable from an ordinary wall,
suggesting the exit may be a hardcoded coordinate check rather than a tile-class entry like
stairs/chests/warps.

~~**Raw tile `$11` identified as the door, from a different angle**~~ — the bit-7 vs. plain
ambiguity is now resolved. User-reported, and independently corroborated against an
`autowalker.py`-found savestate (`terrain_id_11_0036.state`) that happened to contain a
plain (bit-7-clear) `$11` cell - checking that savestate's quest progress found
`$c16a=3`/`$c16b=3` (Monster quest, 3/3 already killed), exactly the condition the manual
says makes the door appear. This conflicted with the bit-7-set reading from the test above,
suspected to be an off-by-one-tile sampling mistake.

**Confirmed definitively in a later gearboy-mcp session**: watched a fresh `$11` cell
appear live, at the exact moment `$c16a` ticked from `2` to `3` (killing the quest's third
monster) - it rendered right next to the floor's stairs tile, in a cell that read `$00`
(plain open floor) the entire time beforehand. Read directly via `tools/gearboy_live.py`
(which decodes the raw room-grid byte the same way the game does, bit 7 and all): the new
cell was a **plain, bit-7-clear `$11`** - not an item/chest overlay. So the door is a
straightforward terrain-ID swap written into the room's tile grid the instant the quest
objective is met, not a hardcoded coordinate check after all - the earlier "$80-with-bit-7"
reading really was a one-tile sampling error, exactly as suspected.

## A per-floor guaranteed-item "bonus slot" roll (confirmed live end-to-end)

Besides the already-documented 9-slot `$c300` object-placement table (monsters/items),
there's a *second*, independent floor-setup step (`Call_001_7446_ProcessNineEntries`/`Call_001_747b_PlaceGuaranteedItem`, bank 1
`$7446`) that decides, for each new floor, whether one specific **guaranteed item** gets
placed, and if so at which point during the floor's normal item-placement pass. It writes
into a 10-byte array, `$c272`-`$c27b` (reset to `$ff` = "none"):

1. For each of the 9 `$c300` room/object slots, `Call_000_12eb_SwitchRomBankFromOffset4` (bank 0 `$12eb`) switches to
   bank 3 and reads one byte from a per-quest/floor template at bank 3 `$5655` - indexed by
   `$c202` using the exact same 4-byte-header-then-index scheme already confirmed for the
   monster type→class encounter data at bank 3 `$6a75` (see [Monster System](Monster-System)
   "Type -> class resolution"). A slot whose byte reads `$ff` is excluded ("not eligible for
   item placement at all" - the same eligibility test the floor's normal item-roll pass,
   below, also uses).
2. `$c271` ends up holding a **count of how many of the 9 slots were eligible**.
3. If at least one slot was eligible, `Call_001_747b_PlaceGuaranteedItem` rolls one random byte in `[0, $c271)`
   (`Call_000_0456_CalculateRecordAddress`, a straightforward "random mod n" helper) - this is a **placement
   ordinal**, i.e. "the Nth eligible slot encountered during the floor's item-placement
   pass, 0-based" - then calls `Call_000_1267_LookupQuestLevelNibbleStat` (bank 0 `$1267`) -
   a quest+level lookup against a *third* table, bank 2 `$6da6` (right after the item-pool
   weight templates), which packs two 4-bit values per byte and returns one nibble (0-15).
   The current floor's depth (`$c104`, converted from packed-BCD to binary by
   `Call_000_03a4_BcdByteToBinary`) also feeds into this lookup's own internal addressing (via register `b`,
   threaded through unchanged into `Call_000_1267`'s "which nibble half" bit-0 test) - it
   does **not** scale the random ordinal from the previous step, which is stored unmodified.
4. If that nibble is nonzero, it's used (1-based) as an index into a word table at bank 1
   `$74a5` - 10 valid entries (indices 1-10), each simply the literal address of one of the
   10 `$c272`-`$c27b` bytes in order; indices 11-15 would read real code bytes as a bogus
   address, so in practice the quest+level template must only ever produce 0-10 here (not
   independently verified by dumping bank 2 `$6da6`, but every live state sampled stayed
   in range). The slot at that address is written with the ordinal from step 3.

**What each of the 10 slots means, and how it's read back:** slot *position* (1-10, i.e.
which of `$c272`-`$c27b` got written, **not** the ordinal value stored in it) selects a
**fixed, guaranteed item type** from a second small table at bank 1 `$7591`
(`$07 $18 $19 $1a $1b $1c $1d $1e $1f $14`, indexed 1-10):

| Slot (addr)      | 1 (`$c272`) | 2 (`$c273`) | 3 (`$c274`) | 4 (`$c275`) | 5 (`$c276`) | 6 (`$c277`) | 7 (`$c278`) | 8 (`$c279`) | 9 (`$c27a`) | 10 (`$c27b`) |
|---|---|---|---|---|---|---|---|---|---|---|
| Item | Orb `$07` | Sword+1 `$18` | Sword+2 `$19` | Sword+3 `$1a` | Sword+5 `$1b` | Shield+1 `$1c` | Shield+2 `$1d` | Shield+3 `$1e` | Shield+5 `$1f` | Kagi `$14` |

During the floor's normal per-room item-placement pass (the four quest-type handlers at
bank 1 `$74fa`/`$7524`/`$7549`/`$7574`, dispatched by `$c101`, Monster/Gold/Orb/Fairy
respectively), a running counter `$c270` increments once per eligible slot (same
eligibility test as step 1) as it's processed. `Call_001_759c_CheckAIn10ByteRange` (bank 1 `$759c`) compares
that counter's *pre*-increment value against the 10 bytes `$c27b` down to `$c272` (a linear
scan, `dec hl` each step) and reports which position matched, if any:

- **No match** (the common case - only one slot, if any, is ever stamped per floor): the
  slot gets a normal weighted-random item roll via `Call_001_75a8_RollWeightedItemType` on
  odd ordinals, or nothing on even ordinals - except the **Gold** quest, which places a
  bare (no-chest) `$10` item instead of nothing on even ordinals (the only state sampled
  with item `$10` was a Gold-quest floor - a strong candidate for "gold pile", not yet
  independently confirmed by a live pickup), and the **Orb** quest, which additionally force-
  rolls the slot-1 item (Orb `$07`) whenever the match happens to land exactly on slot
  position 1 *and* `$c103 < 2` (see below).
- **Match**: the slot's fixed item (from the `$7591` table above) is placed instead of a
  random roll, via `Jump_001_4f1c_SetC18fBit7` - which sets **bit 7** of the item type before handing it
  to the placement routine. Bit 7 here is the already-documented closed-chest flag (see
  "Chest/item pickup flow" above - a `$d500` cell with bit 7 set is a still-closed chest
  containing that item) - exactly the same flag an ordinary random roll also sets, so
  a guaranteed item still shows up as a normal chest, not as a special always-visible pickup.
  The only placements that skip the chest wrap and go straight to `Jump_001_4f24_CheckRoomTileOverlayForZero`/`$4f27`
  (bare floor item) are the Gold-quest `$10` default above and the Kagi placement below.

**Slot 10 (`$c27b`, Kagi) never actually reaches this generic per-room pass** - the call
order at bank 0 `$22bc`-`$22c2` is `$743f` (the roll above) → `Call_000_2981_PlaceFloorSpecialFeatures` → `$74bb` (the
generic pass that calls `Call_001_759c_CheckAIn10ByteRange`), and `Call_000_2981_PlaceFloorSpecialFeatures` unconditionally resets
`$c27b` back to `$ff` before `$74bb` ever runs. Instead, `Call_000_2981_PlaceFloorSpecialFeatures` consumes `$c27b`
itself, via three Fairy-quest-gated (`$c101==4`) sub-calls that only fire while `$c103 < 2`
(see "`$c103`" below) and `$c27b != $ff`:

- `Call_000_29ca_PlaceFairyCage` (bank 0 `$29ca`) writes terrain `$22` (Fairy Cage, confirmed in
  `tools/sprite_index.yaml`) into the room at `$c426`, via the same room-tile writer
  (`Call_000_12d9_ReadC202RecordByte1`) that `Call_000_299e_PlaceFloorStairs` (just above it in the same `Call_000_2981_PlaceFloorSpecialFeatures` call
  chain) uses to place the floor's stairs (`$10`) into the room at `$c423`. If `$c423 ==
  $c426` (stairs and cage land in the same room), the cage write runs *after* the stairs
  write and overwrites it - which is exactly why the existing [Item System](Item-System)
  `$14`/Kagi entry found `$c266` (the terrain byte the cage cell reverts to once unlocked)
  staged as `$10` in that case, and `$09` otherwise (the room's own un-overwritten terrain in
  the non-overlap case - not independently re-derived here, see that entry for the live
  confirmation).
- `Call_000_2a10_PlaceKagiItem` (bank 0 `$2a10`) places the pickup-able Kagi item (`$c18f=$14`) at
  `$c425`, via `Jump_001_4f27` - the same bare-floor path the Gold quest's `$10` default
  uses, confirming Kagi is handed to the player directly rather than via a chest.
- `$c103` itself turns out to be unrelated to this array except as a shared gate: it is a
  general **quest-objective-met** flag (0 = not yet, 1 = momentarily, 2 = met), driven every
  frame by `$5d30` (bank 1, called from the main dungeon loop at bank 0 `$0b28`) comparing
  quest progress against the quest+level target (`Call_001_5d40_CompareIndexedBytes`), and reaching 2 fires
  `Jump_000_0c39_ExitDoorAppears` (`$c100=7`, sound `$2d`) - almost certainly the same "exit door appears"
  event already confirmed live in the tile-class dispatcher section above (`$c16a`/`$c16b`
  hitting the kill target). The `$c103 < 2` gates on both the Orb-quest slot-1 force-roll and
  the Fairy-cage placement above both read simply as "don't keep generating the quest's
  signature guaranteed item once its objective has already been met."

Live-checked across ~90 existing savestates (no floor-generation-time capture needed, since
the array persists unchanged for the whole floor): `$c270` equals `$c271` in every
in-dungeon state sampled (confirming the running-counter/eligibility-count relationship);
every stamped slot's value was less than `$c271` (confirming the ordinal range); and
dumping `$d500` for 8 separate Monster-quest floors with slot 1 stamped found a closed
chest byte `$87` (bit 7 set + item `$07`/Orb) in every one, while a slot-6 floor showed
`$9c` (Shield+1) and two slot-2 floors showed `$98` (Sword+1) - one additional slot-2 floor
(`save_004.state`) showed neither, most likely because that chest had already been found
and picked up by the time of the save rather than a contradiction.

## A few more `$c125` movement-substates identified

`autowalker.py`'s random exploration surfaced several `$c125` values outside the
previously-documented set, three of which were identifiable immediately from their
screenshot:

| `$c125` | Screen shown | Meaning |
|---|---|---|
| `2` | Item-screen popup (`つかう`/`すてる`/`やめる` - use/toss/cancel) | Item-use menu open |
| `5` | "どくけし をひろった。" ("Picked up Dokukeshi.") | Item-pickup confirmation popup |
| `14` | Character sheet (name, HP, こうげき/ラッキー/ぼうぎょ/たいちょう - attack/lucky/defense/condition) | Camp stats screen (Start button, see the official manual's "Getting Started") |
| `8` | Dungeon view with a free-moving corner-bracket cursor overlay | **Fire's targeting cursor** (gearboy-mcp session) - see [Item System](Item-System) `$03` and [Open Questions](Open-Questions) for the full confirmation |

**Another `$c125=14` entry path, and a real stuck state (live gearboy-mcp session):**
pressing A right after Select (while the monster-HP popup from Select is still showing)
also lands on `$c125=14`, but unlike the Camp-menu path this one does **not** respond to
A, B, Start, or any d-pad direction - the screen stays frozen on the dungeon view (not even
the Camp menu renders) with the CPU still running normally (PC advancing). The only thing
that clears it is pressing **Select again**, which pops it straight back to idle (`1`).
Worth checking first if a session ever looks hung in this exact way before assuming a reset
is needed.

**A third "looks frozen, isn't" value: `$c125=0`.** Seen after backing out of the in-dungeon
Start/Camp menu (see [Controls and Menus](Controls-and-Menus)) with B - the dungeon view
looked completely normal and the CPU was running, but no d-pad or A press did anything
(position, HP, and the monster array all stayed frozen) until a **B** press specifically
dropped it back to idle (`1`). Same family as the `7`/`14` cases above: the dispatcher isn't
actually stuck, it's just sitting in a state that only listens for one specific button.

States `13`, `18`, `22`, `10`, `24` were also flagged but their screenshots just showed ordinary
mid-movement dungeon frames with no obvious distinguishing UI - likely fine-grained
animation sub-steps of the walk/monster-turn cycle rather than separate mechanics, but not
individually confirmed. State `22` specifically showed up repeatedly alongside a visible,
adjacent monster sprite during the tile movement tests below, including one case where it
corrupted the player-position read entirely (the viewport-grid code reads `$c503`/`$c504`
assuming those are always the player's own row/col, but while this state is active the
values read back implied a multi-room "teleport" that never actually happened on screen) -
tentatively, an attack-targeting/monster-turn exchange state that temporarily repurposes
the position variables for the monster's cell, not a distinct player-movement mechanic.

## Holes (`$0e`) - confirmed live: falling through drops you a floor, with fall damage

Previously documented only as "a hole" with no confirmed consequence of stepping in one.
Confirmed live in a gearboy-mcp session (quest 4/Fairy, level 1): walking onto a raw `$0e`
cell on B1F immediately dropped the player to B2F - a brand new room, not the same one
redrawn - taking real fall damage in the process (`wPlayerHP` `10→6`, i.e. `4` HP). The
transition went through the same main-dispatcher state cluster as the stairs/corridor-run
sequence (`$c100=10` briefly, then `$c100=4` through a longer blank-screen animation before
settling back to `1`/idle on the new floor) - mechanically "falling down a hole" looks like
a variant of the normal floor-descent transition rather than a wholly separate code path.
Distinct from Lava (`$1b`, below): a hole costs HP but isn't instant death, and it *skips*
straight to the next floor like stairs would, rather than failing the quest. Only one data
point on the damage amount so far - not yet confirmed whether `4` is fixed or
variable/scaled by anything (depth, Lucky, etc).

## Lava - confirmed live: raw tile `$1b` is a bridge pillar standing in it

The official English instruction booklet is explicit and slightly more specific than the
StrategyWiki summary: "If you fall into it, your HP will be reduced to zero, and you will
fail your quest." This is a hard instant-death trap, distinct from a **Hole** (same booklet:
"If you fall down a hole, you will take damage, reducing your HP, and sending you to
below" - damage + floor drop, survivable).

**Confirmed live** via a movement test against an `autowalker.py`-found savestate (floor 2,
a room with a dense wavy-texture tile field the bot had flagged as unidentified): stepping
the player one tile onto raw value `$1b` zeroed `wPlayerHP` (`$c120`) instantly in the same
input step (`6` → `0`, then separately `16` → ... → `0` on a second, independent run from a
fresh reload of the same savestate) and immediately transitioned the main dispatcher
(`$c100`) to `9` - part of the same floor-transition/death cluster already documented for
Game Over trigger #3 (`$c100=11`, see [Player Death and Game Over](Player-Death-and-Game-Over)).
Reproduced twice independently. This is a full HP wipe in a single step, not a gradual
poison/combat tick (which deals 1-4 points per turn in every confirmed combat log so far) -
matching the booklet's "reduced to zero" wording exactly rather than ordinary damage.

**User-clarified what `$1b` actually depicts:** it's the bridge pillar/pier graphic - the
support poking up out of the lava that a walkable bridge deck tile sits on top of, always
directly below a deck tile rather than being part of the deck itself. Stepping where the
pillar is (missing the deck) falls into the lava, which is exactly what the movement test
above shows - both the "part of a bridge" and "confirmed lethal" readings are correct at
once, describing different parts of the same structure.

The same room has two other raw values (`$15`, `$19`) sharing the identical wavy texture;
`$19` is still presumed to be the open lava surface itself, while `$15` is also
user-reported as part of the bridge (role not yet pinned down individually). A short,
visually distinct double-tile strip (`$16`/`$17`) looks like the actual safe walkable deck -
see the terrain-ID table above for what's still open about those.

## Not located at all

- **Fairy Cage** — unlockable with a key item (booklet: "A box in which fairies have been
  locked. Use a key to open it" - matches the already-confirmed Kagi/`$14` item code, see
  [Item System](Item-System)), not investigated live.

See [Open Questions](Open-Questions) for the full savestate wishlist.
