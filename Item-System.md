# Item System

## Inventory

`wInventory` (`$c140`-`$c147`): 8 bytes, one per slot, value = item type ID, `$00` = empty
slot. Matches the StrategyWiki's "maximum eight items held" exactly.

Helper routines found in bank 1 (renamed with a descriptive suffix, comments only — no byte
changes):

- `Call_001_4e5a_CountInventoryItems` — counts occupied slots
- `Call_001_4e6a_CountInventoryItemsOfType` — counts slots holding a given item type (used
  e.g. with type `$07` to derive the Orb quest progress counter)
- `Call_001_4e7a_CompactInventory` — shifts occupied slots to the front, fills the rest with
  `$00`
- `Call_001_4e93_FindInventoryItemOfType` — linear search for a given item type
- `Call_001_4ea0_FindAnySword` — searches item types `$18`-`$1b`
- `Call_001_4eae_FindAnyShield` — searches item types `$1c`-`$1f`
- `Call_001_4ebc_ConsumeInventoryItem` — removes one item of a given type from inventory

## Starting inventory ("pray before the tree") and the shared floor item pool

Confirmed live (`save_010.state`): right before entering a dungeon, a screen shows a tree,
the player, and four boxes that reveal items one at a time. An external description of
the same screen calls it praying before the tree/forest god, which grants four starting
items alongside the sword - matches the save exactly (inventory already held `$01`/`$0a`/
`$03`/`$02` - heal potion, Toumei invisibility, Fire, Dokukeshi).

Traced to `Call_001_5f2c_RollStartingInventory` (bank 1, `$5f2c`), which fills
`wInventory` slots 1-4 (`$c140`-`$c143`):

- Slot 1 (`$c140`) is **always item `$01`** (heal potion) - not random.
- Slots 3/4 (`$c142`/`$c143`) are rolled via `Call_001_75a8_RollWeightedItemType`.
- Slot 2 (`$c141`) is rolled the same way, **except** on quest type `4` (Fairy), dungeon
  level `1`-`2` (`$c102` < 3), where it's hardcoded to item `$14` instead - a guaranteed
  item for early Fairy-quest floors.

`Call_001_75a8_RollWeightedItemType` draws from a **32-entry weighted item pool at
`$c190`-`$c1af`**, one byte per item type ID = that type's remaining weight/count for the
current floor. The pick (`Call_001_741f_PickFromWeightTable`) sums the whole table, rolls
one byte from the game's RNG (`Call_000_0456`), and walks the table subtracting each
entry's weight until it goes negative - the stopping index *is* the item type ID, classic
weighted-random-by-cumulative-weight. The chosen entry's weight is then decremented, so a
floor doesn't hand out unlimited duplicates of the same item; if the table sums to zero
(exhausted) or overflows a byte, the RNG is advanced and the whole roll retries.

**This is the same pool dungeon chests/floor item piles draw from** - `Call_001_75a8_
RollWeightedItemType` has four more call sites elsewhere in bank 1 besides the starting-
inventory one, all feeding picked items into chest/floor-drop code. So the four items you
start with and everything you find in that floor's chests all come out of one shared,
depleting 32-slot pool - not independent rolls.

### Where the pool gets (re)filled

Found: two loader routines in bank 0, both copying a 32-byte template from bank 2 into
the live pool at `$c190`-`$c1af`:

- `Call_000_1240_LoadDefaultItemPool` loads one **fixed, quest-independent** template
  (bank 2, `$6750`: only items `$02`/`$03`/`$0a`/`$0d` - Dokukeshi/Fire/Toumei/Akari -
  weight 1 each, everything else zero). This is called immediately before
  `Call_001_5f2c_RollStartingInventory` - so **the starting "tree blessing" items always
  come from this one restricted pool, regardless of quest type or dungeon level.**
- `Call_000_1248_LoadQuestLevelItemPool` loads the **real per-quest/per-level** template
  instead. It's only called from inside `Call_001_75a8_RollWeightedItemType`'s own retry
  path, once the shared pool has been drawn down to nothing - so it's the pool that
  governs chest/floor-item rolls for the rest of the run, just not the very first roll.

The per-quest/level template is selected through a small nested table in bank 2:

```
$6d4e: 5 words - index 0 unused ($AAAA sentinel), indices 1-4 = quest types 1-4,
       each pointing to that quest's own per-level pointer list
  quest 1 -> $6d58 (10 levels)
  quest 2 -> $6d6c (10 levels)
  quest 3 -> $6d80 (10 levels)
  quest 4 -> $6d94 (9 levels - Fairy quest has one fewer dungeon level than the rest)
```

Each per-level pointer list holds one word per dungeon level, pointing to that level's
32-byte weight template; the templates themselves are packed back-to-back right after the
pointer tables (quest 1's at `$6770`, quest 2's at `$6870`, etc. - each exactly `$100`/256
bytes apart, i.e. 8 templates × 32 bytes). Across every quest, the **deepest 2-3 levels
all reuse the same final template** rather than getting a unique one each.

Sample weight entries actually present (index = item type ID, decoded live from the ROM):

```
default pool ($6750):        $02×1 $03×1 $0a×1 $0d×1
quest 1, level 1 ($6770):     $01×2 $02×2 $03×1 $06×1 $08×1 $10×1 $12×1
quest 1, level 4 ($67d0):     $01×2 $02×2 $03×2 $05×1 $06×1 $08×2 $09×2 $0a×1 $0c×1 $0d×2 $10×1 $12×1
quest 1, deepest ($6850):     $01×2 $02×2 $03×1 $04×2 $05×2 $06×1 $08×1 $09×2 $0a×2 $0c×2 $0d×2 $0e×1 $10×3 $11×1 $13×1
```

`$10`/`$11` (the confirmed gold-pile items) show up with increasing weight at deeper
levels, as expected. `$12` ("HP no Moto", +1 max HP - see "Confirmed item type IDs"
below) turns up with weight 1 in almost every quest/level template, so it should be a
common find at any depth.

A fourth routine, `Call_000_1267_LookupQuestLevelNibbleStat`, does the exact same
quest+level lookup but against a different table (bank 2, `$6da6`, right after the item
templates) and returns one packed nibble instead of copying 32 bytes - purpose not
identified yet.

## Equipment bonus tables

Found and documented as explicit data (bank 1, `$510a`/`$510e` — safe to convert since no
real jump targets land inside that byte range):

```
SwordAttackBonusByItemID   ($510a): 01 02 03 05   → item $18/$19/$1a/$1b: +1/+2/+3/+5 attack
ShieldDefenseBonusByItemID ($510e): 01 02 03 05   → item $1c/$1d/$1e/$1f: +1/+2/+3/+5 defense
```

This matches the StrategyWiki's sword/shield list exactly (Mahou/Honoo/Inazuma/Densetsu no
Ken = +1/+2/+3/+5 attack; Ki/Tetsu/Hagane/Densetsu no Tate = +1/+2/+3/+5 defense). Matches
the wiki's note that sword/shield bonuses don't stack — there's exactly one bonus slot per
category (`$c12d`/`$c12e` for attack, `$c12f`/`$c130` for defense).

## Item-use flow

Opening the item screen and selecting a slot (`bank_000.asm`, around `$36e0`) does, in
order:

1. Compact the inventory
2. Count items to resolve the selected cursor position to a slot index
3. Read that slot's item type ID
4. Write it to `$c516` (the staging variable the effect dispatcher reads)
5. **Clear the slot immediately** — the item is consumed on selection, not after the effect
   resolves

The generic effect dispatcher (bank 1, roughly `$50ac`-`$5326`, branching on `$c516`) then
runs the concrete effect - except it turns out this one only special-cases sword/shield
(`$18`-`$1f`), `$06`, and `$12`; everything else falls through to a shared "recount Orbs,
close the popup" cleanup and does nothing else *here*.

**The real per-item effect code lives elsewhere**: `Call_001_5190_ItemUseEffectDispatch`
(bank 1, `$5190`) reads the selected item type directly from the inventory slot, stashes
it in `$c514`, and jumps through an inline 32-entry table (one per item type `$01`-`$20`,
`rst RST_00` indexed by type-1) to the real effect code. See that routine's comment in
`src/bank_001.asm` for the full decoded address table. This is also what finally explains
an old open question from earlier in this project's history: the `$c125` state 7/8/9
"scan 4 directions for raw tile `$09`" chain, which repeated live-play tests could never
trigger through movement alone, turned out to be **item `$04`'s effect**, not a passive
mechanic - it's deliberately triggered by using that item, not by bumping a wall.

## Confirmed item type IDs

| ID | Effect | StrategyWiki match |
|---|---|---|
| `$01` | Heal (item-screen name confirmed: カイフク/Kaifuku) | "Kaifuku" |
| `$02` | Cure poison (item-screen name confirmed: ドクケシ/Dokukeshi). Confirmed live: used while poisoned (character sheet showed たいちょう「どく」/condition "Poison" instead of the normal OK), consumed the item and the condition line changed to たいちょうOK on the very next check - the poison-status byte itself wasn't isolated, but the cure's effect was. | "Dokukeshi" |
| `$03` | Single-target damage spell, aimed with its own free-moving cursor (`$c125=8`) distinct from combat's adjacent-only select - confirmed live for **12 damage** in one hit (one-shot killing a 6 HP Tarantula), well above melee's observed 1-4 range (item-screen name confirmed: ファイヤー/Faiyaa) | "Fire" |
| `$06` | **Overturned and live-confirmed end-to-end this session.** Previously documented as a Lucky-scaled temporary attack buff - actually a permanent **+1 Lucky**, applied automatically on pickup rather than through the normal item-use menu. `$06`/`$12`/sword/shield never occupy a slot for more than an instant: they're caught by the separate `$c516`-keyed dispatcher at bank 1 `$50ac` (not `Call_001_5190_ItemUseEffectDispatch` above), which fires when the player dismisses the "you picked up X" popup (`$c125=5`) with A. Live-tested with a real floor pickup (poked item `$06` onto an exposed floor tile in `save_006.state`, walked onto it, pressed A to collect - landed in a normal inventory slot and entered `$c125=5` - then pressed A again to dismiss the popup): the item was immediately pulled back out of its slot by `Call_001_4ebc_ConsumeInventoryItem`, `$c51a`/`$c51b` were staged to `5`/`4`, `$c125` entered `14`, and over the next ~2 seconds `$c123` (Lucky) climbed from `4` to `5` and held - the same animated-commit mechanism `$0b`/`$12` use, selector `4` (the real permanent `$c123` write). An inventory-poke-and-use-via-menu test (tried earlier) does nothing, since this item never goes through that menu at all - that's what caused the original miscategorization | **Likely "Lucky" (+1 Lucky)** - moved over from `$0b`'s old candidate slot now that `$0b` is a heal instead; "Kougeki" (temporary attack increase) now belongs to `$08` |
| `$07` | Orb — counted toward Orb quest progress (`$c16c`); item-screen name confirmed オーブ/Oobu | "Orb" |
| `$0a` | Invisibility (item-screen name confirmed: トウメイ/Toumei). Official booklet adds: cannot attack or open chests while cloaked, and Attack/Defense/Cloak buffs cannot be stacked with each other | "Toumei" |
| `$0d` | Light up the current room (item-screen name confirmed: アカリ/Akari). Confirmed live: using it clears the inventory slot and immediately redraws a larger chunk of the dark tilemap (dark `$5f` tile count dropped from 204 to 136 in one use on a real dark-floor savestate) - a one-shot "reveal more of this room" effect, not a lasting light radius. Monsters within the newly-lit area are **still** shown only as the eye-pair sprite until actually approached - the Akari reveal and the "monster visible" reveal are separate systems. | "Akari" |
| `$12` | `wPlayerMaxHP += 1`, doesn't occupy a slot | "HP no Moto" (+1 max HP, doesn't occupy a slot) |
| `$14` | Scans the 4 adjacent tiles for raw terrain class `$22` (same "scan 4 directions" family as `$04` below) - strongly implies raw tile `$22` is the Fairy Cage itself. **Now confirmed live, full chain traced:** if a cage is found, it stores the direction and enters `$c125=$0a` (bank 1 `$5726`), a wait state that ignores directional input and only polls `$c00f` bits `$10`/`$20` (A/B, via bank 0 `$3d33` - confirmed as state 10's handler from the dispatch table at bank 0 `$3360`, entry 10 at `$3374` reading `$3d33`) - confirmed live with `scratch/states/autowalker/c125_state_10_0001.state` (target cell held `$22`, inventory slot 0 held `$14`). B cancels straight to idle (`$c125=1`, bank 0 `$3ce8`); A (bank 1 `$5758`) writes the value staged in `$c266` into the target cell - `$09` (plain floor) normally, or `$10` (stairs down) if `$c423 == $c426` (confirmed live: in this savestate `$c266` was already `$10`, and after A the cage cell became `$10`). Now traced to its source at floor generation (see [Dungeon Mechanics](Dungeon-Mechanics) "A per-floor guaranteed-item 'bonus slot' roll"): `Call_000_299e` writes the floor's stairs into room `$c423` first, then `Call_000_29ca` unconditionally writes the cage into room `$c426` - if they're the same room, the cage write overwrites the stairs, which is exactly why `$c266` needs to remember `$10` to restore it. Calls `$00d9` with `$6d` (not independently confirmed as specifically a sound effect, same caveat as elsewhere on this wiki), sets `$c540=4`/`$c541=0`, and transitions to `$c125=$15`, the same shared "targeted effect" state item `$0e` below also uses. Also the item hardcoded into starting-inventory slot 2 on early quest-4 (Fairy) floors (see "Starting inventory" above), which only makes sense for a guaranteed early-game key | "Kagi" (fairy cage key) |
| `$13` | **Confirmed live as "Transform a monster" (Change).** No aim cursor - using it jumps straight to the shared "targeted effect" state (`$c125=21`, `$c540=3`) and `Call_001_56d2` (bank 1 `$56d2`) walks the real 36-slot monster array (`$c5c0`-`$c7ff`, **slot stride `$10`**, not `$40` - the earlier trace had the wrong stride and was accidentally reading terrain-grid bytes as monster slots 4 bytes out of every 5 times) for every occupied slot whose type (offset `$01`) matches `$c420`. `$c420` isn't set by this item itself - [Monster System](Monster-System) independently documents it as "the type currently being processed by the per-turn [monster AI] dispatch loop", a general scratch variable reused across several unrelated systems (one of its other write sites just stores the current room number there, for something else entirely). So which monster(s) actually transform depends on which monster the game's own per-turn loop happens to be processing at the moment the item is used, not on anything the player aims - in the one-monster test below it trivially matched the only monster present; with several monsters on the floor this needs separate testing to see whether it's "the monster about to take its turn" or something else. For each match, `Call_001_56fa`→`Call_001_4b08` **zeroes the slot's class/occupied byte** (the standard "monster removed" pattern - see [Monster System](Monster-System)), subtracts a per-class size/weight-tier constant (table `$7915`) from a per-room counter, and stages the old type/position before calling `Call_000_2eb6` (bank 0, itself a weight-tier-indexed dispatch via table `$7931` - not traced further). Live-tested against the one real monster in `combat2.state` (a Crab: type `$01`, class `6`, HP `5`): after the effect ran, the *same slot* held class `3` with every per-class stat field now matching class `3`'s own stat-table line (HP recalculated to `6`) and the same type `$01` - i.e. the slot was cleared and immediately repopulated as a different class, not edited in place. Class `3` is the already-confirmed Tarantula class (see [Monster System](Monster-System)), so at the memory level this is **Crab → Tarantula** - a real species transform, not damage or a repel effect (a before/after screenshot of this exact test didn't clearly show the monster's own sprite on screen, so this is a memory-level confirmation, not something independently seen rendered). Exactly how the replacement class is chosen (random vs. tied to the weight-tier dispatch) isn't traced, so it won't always produce a Tarantula specifically | **"Change"** (Transform a monster) |
| `$18`-`$1b` | Sword, +1/+2/+3/+5 attack; item-screen name confirmed for `$18`: マホウノケン/Mahou no Ken | Mahou/Honoo/Inazuma/Densetsu no Ken |
| `$1c`-`$1f` | Shield, +1/+2/+3/+5 defense | Ki/Tetsu/Hagane/Densetsu no Tate |

## A generic "unidentified scroll" ground icon (user-reported)

Item `$05`'s floor/chest icon (see the [Sprite Glossary](Sprite-Glossary)) is a plain
scroll graphic - and per the user, this is a generic "not yet identified" ground sprite:
several different scroll-type items share this same look while lying in the dungeon, and
which specific effect it actually is only becomes known once picked up and used. Mechanically
distinct from the closed-chest overlay bit (see [Dungeon Mechanics](Dungeon-Mechanics)) -
this is a shared *item-icon* convention, not a chest state - but conceptually the same idea:
the ground graphic alone doesn't reveal the real item type. Only confirmed for `$05`
itself so far; the other "scan tile"/"Lucky-scaled buff" items below (`$04`, `$08`, `$09`,
`$0b`, `$0c`, `$0e`) are structurally similar scroll-style consumables and plausible
candidates for sharing this same generic icon, but not individually confirmed - would need
a savestate showing each one lying on the ground to check.

## Partially understood - behavior known, exact name not pinned down

Traced via `Call_001_5190_ItemUseEffectDispatch` (see "Item-use flow" above), but not yet
matched to a specific StrategyWiki name/live-confirmed:

| ID | What the code does | Candidate(s) |
|---|---|---|
| `$04` | **Confirmed Oriru statically.** Scans the 4 adjacent tiles for raw terrain `$09` - this is the `$c125` state 7/8/9 chain mentioned above, and enters state `9` (its own, distinct from `$05`/`$0c`'s shared state `8`). Its continuation checks `$c104 < $c114` (current floor below some max-floor-like limit - matches the booklet's "leading to the next level" implying there must be a next level), then calls the *same* `Call_001_4fe7` used by `$05`/Ganseki to clear any hole/lava overlay at that cell, and finally **writes raw terrain `$10` (confirmed Stairs) into the room's tile grid** through `bc`, which `Call_000_2ef1`/`Call_000_2dfe` carry unchanged from the caller's `hl` - the *exact same* register value that `$05`/Ganseki stores into `$c243`/`$c244` and reloads via `rst RST_08` (traced instruction-by-instruction: no write to `b`/`c` happens anywhere between `Call_000_2dfe`'s entry and either write site), so this has the same evidentiary strength as `$05`'s write, just without the extra memory round-trip. Corroborated by the very next call (`Call_000_2ca5` -> `Call_000_295d`, passed `a=$10`): that function divides `hl` by 8 (a pixel-to-tile-coordinate conversion) and uses the passed tile ID, consistent with redrawing the newly-placed stairs tile on screen immediately after the logical grid write. Matches "creates stairs" at least as precisely as `$05` matched Ganseki - and explains why `$09` ("visually a wall but walkable", per `sprite_index.yaml`) is the scan target: Oriru needs a wall-textured-but-floor-functioning cell to place a staircase into without it looking like it's floating in open space | **Oriru** (high confidence - same strength of evidence as `$05`/Ganseki) |
| `$05` | **Confirmed Ganseki statically.** Stashes own position, enters `$c125`=8, then (`Call_001_4fe7`, bank 1 `$4fe7`) re-reads the facing cell's raw tile byte - only proceeds if its bit 7 is set (an overlay object, e.g. a hole/lava marker, is present there) and that overlay's *own* `$d500`-table entry's bit 7 is clear. If both hold: **clears the `$d500` overlay flag for that cell to `$00`, reads a replacement tile ID from the parallel `$d600` table at the same index, and writes it into the room's own tile grid** (`$c243`-based, via `rst RST_08`) - i.e. it literally fills the hole/lava with a new walkable tile. Matches the booklet's "When placed on top of a hole or lava, it creates a tile" exactly | **Ganseki** (high confidence - booklet text, mechanism, and gating all line up) |
| `$0c` | **Full chain now traced (bank 1 `$5327`-`$5399`).** Stores the player's *own* current position into `$c521`/`$c522`, then enters `$c125=8` - the exact same free-moving cursor Fire (`$03`) uses (confirmed by reading Fire's own entry at `$542e`: identical `$c521`/`$c522` ← `$c503`/`$c504`, `$c125=8` pattern). The cursor is moved by the state-8 dispatcher (bank 0 `$3c8b`, its own input table at `$3c99`: directions move the cursor via the shared `$368e` offset table with a bounds/wall check, A jumps to `$3cd5`, which for `$c514=$0c` reaches `$5343`). On confirm: aborts unless the cursor cell has no overlay object *and* reads `<2` on the same per-room occupancy layer item `$0e` below reads (bank 0 `$2059` - `0`=empty, `1`=player; confirmed this session to be a monster-occupancy grid, not a terrain-class one as previously described - so this is really "no monster standing there", not "bare floor" specifically); if clear, calls `Call_000_2db5` (bank 0) to convert the cursor's in-room row/col into a floor-global tile position (the *same* conversion the warp mechanic's `Jump_001_40de_FinalizeWarp` uses - see [Dungeon Mechanics](Dungeon-Mechanics) for the header-byte format `Call_000_2db5` reads), writes it into `$c501`-`$c504`, redraws the view, plays sound `$4f`, and consumes the item. No tile-grid write (confirmed - this was never Ganseki/Oriru, which do write the grid) | **Player-aimed in-room teleport** - structurally matches the booklet's Tobu ("Fly ... instantly warp to another part of the room") better than the earlier "fixed per-room slot" reading did (that reading was a misidentification of what the room header byte actually encodes - it's the room's own position on the floor's room grid, not a per-room destination); item-screen name not independently confirmed |
| `$0e` | **Mechanism corrected live this session.** Not a static "scan all 4 neighbors" effect - it stashes the player's own position into `$c521`/`$c522` and enters `$c125=$0b` (newly identified, decimal 11), a free-moving **aim cursor** state starting at the player's own cell: its own input table (bank 0 `$3d56`, reached from the `$c125` dispatcher's entry 11 at `$3d49`) moves the cursor on direction presses via the shared `$368c` offset table (same family `$0c`/`$03`'s cursors use), and A (bank 1 `$5497`) checks a 2x2 area anchored at the cursor's *current* position - not the player's fixed neighbors - via the same `Call_000_2f28`/`Call_000_2e05` lookup `$05`/`$0c` use. That lookup turns out **not** to read the terrain grid at all - it indexes a second, separate 9-entry per-room table at bank 0 `$2059` (right after the terrain-grid base table at `$2047`, before the room-header table at `$206b`; confirmed by comparing the two tables' room-base words, which are all different addresses) - live-dumped in `combat2.state`: this grid read `01` at the player's own cell and `02` at the cell one row up, exactly where `tools/tile_grid.read_sprite_cells` independently found the only sprite in the room (the Crab). So `$2059` is a **monster-occupancy layer** (`0`=empty, `1`=player, `2`+=some other occupant), not a terrain-class grid - `$0e`'s check is really "is there a monster in this 2x2 block", and the existing `$0c` row's "raw terrain class `<2` (bare floor)" should likewise be read as "no occupant other than the player" via the same layer. If any of the 4 cells qualifies, it selects effect sub-type `5` in `$c540` and enters the shared Fire/Kagi "targeted effect" state (`$c125=21`/`$15`) - decoded that sub-dispatch table at bank 1 `$4129` fully while tracing this (`$c540`: `0`=clear/no-op, `1`=item `$05`/Ganseki's post-placement animation counter (bank 1 `$559c`), `2`=Fire, `3`=item `$13`, `4`=item `$14` (Kagi), `5`=this item). **Live-confirmed end-to-end** (`combat2.state`, poking `$0e` into slot 0): moved the cursor onto an adjacent Crab (type `$01`, class `6`, HP `5`), pressed A, entered `$c125=21`, and ~2.5s later the Crab's HP dropped straight to `0` and its whole slot zeroed (confirmed monster-death behavior) - the item was consumed, player returned to idle. So this is a genuine single-target attack spell with its own aim cursor, same family as Fire (`$03`) but gated on the cursor's 2x2 block actually containing a monster, rather than letting the player aim at empty floor too. Whether a hit in a 2x2 block (vs. a single cell) means it can actually hit more than one monster at once isn't tested | Unclear which booklet name - doesn't cleanly match "transforms a monster" (which is `$13`, confirmed above) or Oriru (no tile-grid write); a Fire-like attack spell that requires a monster already near the aim point |
| `$08` | **Live-confirmed** (poked into slot 0 of `save_004.state`): effective attack `$c129` rose `5`→`9` immediately on use, with `$c12e` (temp attack bonus) landing at `4` and `$c14c` (duration counter) at `5` - exactly matching the already-traced mechanism (zeroes both temp-buff bytes via `Call_001_5102`, then sets `$c12e` from the dungeon-level-indexed table at `$512f`, duration from `$5125`, recomputes `$c129` via the shared BCD-clamp helper). Note `$c14c`'s unit wasn't independently verified - "duration (frames)" in the existing trace is unconfirmed, it's just a counter that ticks down somewhere. Item `$06` is dispatched completely separately (via `$50ac`, not this table) and is now confirmed live as a permanent `+1` Lucky, not an attack buff at all (see `$06`'s entry above) - making `$08` the only temporary attack buff left, and the better fit for "Kougeki" | A temporary, level-scaled **attack** buff - likely **"Kougeki"** now that `$06` is confirmed to be something else entirely |
| `$09` | **Live-confirmed** (poked into slot 0 of `save_004.state`): effective defense `$c12a` rose `4`→`8` immediately on use, `$c130`=`4`, `$c14c`=`5` - the mirror of `$08` for defense (magnitude table `$5157`, duration table `$514d`, same level-indexing, same BCD-clamp recompute) | **Likely Mamori** (temp. Defense buff) - matches the booklet's timed-Defense item exactly, and is now clearly distinguished from `$08`'s attack effect, live-confirmed |
| `$0b` | **Live-confirmed, and the previous "Lucky +1" hypothesis is wrong.** Poked into slot 0 across three separate runs (all values BCD, as the stat bytes are): HP `01`/Lucky `07` → HP `08`; HP `14`/Lucky `04`/MaxHP `16` → `14`+`4`=`18`, clamped to MaxHP `16`; HP `10`/Lucky `04`/MaxHP `16` → `10`+`4`=`14`, no clamp needed. Lucky (`$c123`) itself never changed in any run. The commit site the earlier trace couldn't find: the `$c125=14` "camp stats" state (bank 1 `$5d96`) ticks `*table[$c51b]` one BCD step toward the staged `$c51a` value every 16 frames (matching the 47/63/79/95-tick cadence observed live), where `table` is a 7-entry selector at bank 1 `$5de8` (`0`=`$c120` HP, `1`=`$c124` MaxHP, `2`=`$c129` atk, `3`=`$c12a` def, `4`=`$c123` Lucky, `5`=`$c12b` (Dokukeshi also zeroes `$c131` directly elsewhere - all that's confirmed here is that selector `5` clears `$c12b`, not that `$c12b` is specifically "the poison flag"), `6`=`$c120` HP again) - `$0b` sets `$c51b=6`, landing on HP. So this is a **Lucky-scaled heal**, not a permanent Lucky increase. Selector `4` (the real `$c123`/Lucky write) exists - of the 11 places in bank 1 that write `$c51b`, exactly one uses it (bank 1 `$52e7`: `c=[$c123]; c=BCD-clamp(c+1); $c51a=c; $c51b=4`) - but tracing that site led to item `$06` instead, confirmed live as its own, separately-dispatched permanent `+1` Lucky (see `$06`'s entry above) | Unclear which booklet name - a Lucky-scaled heal rather than any of the stat-increase candidates considered so far |
| `$20` | The dispatch table entry (bank 1, index 31) points at `$5acd`, which turns out to be the tail byte of an unrelated, overlapping `jp` instruction from a *different*, smaller `rst RST_00` table a few bytes earlier (`$5ac5`) - the two tables' byte ranges legitimately overlap, same as any densely packed ROM; both decode correctly from their own respective entry points. Executed from `$5acd`, the single byte there is `inc [hl]` - and `hl` at that point still holds the address of **the item's own inventory slot** (set earlier in `Call_001_5190_ItemUseEffectDispatch` and never touched since, including by the `rst RST_00` trampoline, which explicitly restores the caller's original `hl` before jumping). So **using item `$20` increments its own slot value in place, turning it into item `$21`** - rather than being consumed outright. **Live-confirmed** (poked into slot 0 of `save_004.state`, used through the normal menu): inventory slot 0 became `$21` instantly, and `$c125` read idle (`1`) on each check afterward - no animated effect state was observed, unlike every other item tested this session; the "scans the room for something, plays sound `$55`, enters `$c125=19`" continuation traced earlier presumably only fires when a match is actually found in the room, which this test's room didn't have. `$21` never otherwise appears as a valid item type anywhere else that's been traced, and `$20` itself never appears in any of the per-quest/level item-weight pool templates documented above - both consistent with this being a rare, specially-placed item rather than a normal floor/chest drop | Candidate: unclear - the self-upgrade mechanic doesn't obviously match Faigaa/Gold |

## Resolved: the remaining dispatch entries are no-ops

`Call_001_5190_ItemUseEffectDispatch`'s table has 32 entries (`$01`-`$20`); the "Confirmed"
and "Partially understood" tables above account for 26 of them. The last six - `$0f`,
`$10`, `$11`, `$15`, `$16`, `$17` - are now all accounted for too: the table entries for
`$0f`, `$15`, `$16`, `$17` (same as `$10`/`$11`/gold and `$12`) all resolve to the very same
address, `$525c`, the confirmed shared no-op handler (see `src/bank_001.asm` comment above
`Call_001_5190_ItemUseEffectDispatch` for the full decoded table). **Using any of these four
IDs does nothing in the dispatch table** - this refutes the earlier "Fly"/"Transform
monster" hypothesis for them, since a real effect would need its own dispatch entry rather
than the common do-nothing stub. `$10`/`$11` are explained separately (loose gold piles, see
[Dungeon Mechanics](Dungeon-Mechanics) - they skip the item-use dispatch entirely since
they're never actually picked up into inventory as a plain item).

"Transform a monster" (Change) is now resolved - that's `$13`, confirmed live above (see the
"Confirmed item type IDs" table). `$0c` remains a strong structural match for Tobu ("Fly"),
just not independently confirmed from the item-screen name.

Still fully unidentified: Gold (no slot - but see `$10`/`$11` in
[Dungeon Mechanics](Dungeon-Mechanics) for the actual loose-gold-pile item types, which may
or may not be what the wiki calls "Gold").

`$04`/`$05`/`$08`/`$09`/`$0b`/`$0c`/`$0e`/`$20` all now have their mechanism live- or
statically-confirmed (see the tables above) but aren't independently tied to an exact
booklet name yet. `$06`, found while tracing `$0b`'s commit site, is now fully resolved too
(see its entry in "Confirmed item type IDs" above) - a permanent `+1` Lucky applied on
pickup, not the attack buff it was previously documented as. See
[Open Questions](Open-Questions) for what's still open.
