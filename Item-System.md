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
one byte from the game's RNG (`Call_000_0456_CalculateRecordAddress`), and walks the table subtracting each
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
it in `$c514`, and jumps through an inline 31-entry table (one per item type `$01`-`$1f`,
`rst RST_00` indexed by type-1) to the real effect code - item type `$20` is one index past
the end and isn't a real entry (see its own row below). See that routine's comment in
`src/bank_001.asm` for the full decoded address table. This is also what finally explains
an old open question from earlier in this project's history: the `$c125` state 7/8/9
"scan 4 directions for raw tile `$09`" chain, which repeated live-play tests could never
trigger through movement alone, turned out to be **item `$04`'s effect**, not a passive
mechanic - it's deliberately triggered by using that item, not by bumping a wall.

## Confirmed item type IDs

| ID | Effect | StrategyWiki match |
|---|---|---|
| `$01` | Heal (item-screen name read live this session as hiragana かいふく, not the katakana カイフク this page previously recorded - same word, the katakana was just this page's own transliteration convention, not a second real form seen on screen). **Newly traced this session: heals HP by the character's current Lucky stat, BCD-clamped to MaxHP, not a flat restore** - shares its entire mechanism (`jr_001_51ec`, selector 0 of the `$5de8`/`$5df6` commit-state tables) *and* its exact item-screen name with item `$0b`, see that entry below | "Kaifuku" |
| `$02` | Cure poison (item-screen name confirmed: ドクケシ/Dokukeshi). Confirmed live: used while poisoned (character sheet showed たいちょう「どく」/condition "Poison" instead of the normal OK), consumed the item and the condition line changed to たいちょうOK on the very next check - the poison-status byte itself wasn't isolated, but the cure's effect was. | "Dokukeshi" |
| `$03` | Single-target damage spell, aimed with its own free-moving cursor (`$c125=8`) distinct from combat's adjacent-only select - confirmed live for **12 damage** in one hit (one-shot killing a 6 HP Tarantula), well above melee's observed 1-4 range (item-screen name confirmed: ファイヤー/Faiyaa) | "Fire" |
| `$04` | **Item-screen name live-confirmed this session as おりる/Oriru**, read straight off the item-use menu after poking `$04` into an inventory slot - settling what was previously only a strong structural match. Scans the 4 adjacent tiles for raw terrain `$09` - this is the `$c125` state 7/8/9 chain mentioned above, and enters state `9` (its own, distinct from `$05`/`$0c`'s shared state `8`). Its continuation checks `$c104 < $c114` (current floor below some max-floor-like limit - matches the booklet's "leading to the next level" implying there must be a next level), then calls the *same* `Call_001_4fe7_ClearHoleOverlay` used by `$05`/Ganseki to clear any hole/lava overlay at that cell, and finally **writes raw terrain `$10` (confirmed Stairs) into the room's tile grid** through `bc`, which `Call_000_2ef1_ReadRoomTileAndOverlay`/`Call_000_2dfe_ReadRoomTerrainTile` carry unchanged from the caller's `hl` - the *exact same* register value that `$05`/Ganseki stores into `$c243`/`$c244` and reloads via `rst RST_08` (traced instruction-by-instruction: no write to `b`/`c` happens anywhere between `Call_000_2dfe_ReadRoomTerrainTile`'s entry and either write site), so this has the same evidentiary strength as `$05`'s write, just without the extra memory round-trip. Corroborated by the very next call (`Call_000_2ca5_RedrawRoomTile` -> `Call_000_295d_PixelToTilePos`, passed `a=$10`): that function divides `hl` by 8 (a pixel-to-tile-coordinate conversion) and uses the passed tile ID, consistent with redrawing the newly-placed stairs tile on screen immediately after the logical grid write - and explains why `$09` ("visually a wall but walkable", per `sprite_index.yaml`) is the scan target: Oriru needs a wall-textured-but-floor-functioning cell to place a staircase into without it looking like it's floating in open space | **"Oriru"** - name read directly from the item-use menu |
| `$05` | **Item-screen name live-confirmed this session as がんせき/Ganseki**, read straight off the item-use menu. Stashes own position, enters `$c125`=8, then (`Call_001_4fe7_ClearHoleOverlay`, bank 1 `$4fe7`) re-reads the facing cell's raw tile byte - only proceeds if its bit 7 is set (an overlay object, e.g. a hole/lava marker, is present there) and that overlay's *own* `$d500`-table entry's bit 7 is clear. If both hold: **clears the `$d500` overlay flag for that cell to `$00`, reads a replacement tile ID from the parallel `$d600` table at the same index, and writes it into the room's own tile grid** (`$c243`-based, via `rst RST_08`) - i.e. it literally fills the hole/lava with a new walkable tile. Matches the booklet's "When placed on top of a hole or lava, it creates a tile" exactly | **"Ganseki"** - name read directly from the item-use menu |
| `$08` | **Item-screen name live-confirmed this session as こうげき/Kougeki**, read straight off the item-use menu (poked into slot 0 of `save_004.state`): effective attack `$c129` rose `5`→`9` immediately on use, with `$c12e` (temp attack bonus) landing at `4` and `$c14c` (duration counter) at `5` - exactly matching the already-traced mechanism (zeroes both temp-buff bytes via `Call_001_5102_ClearTempStatBonuses`, then sets `$c12e` from the dungeon-level-indexed table at `$512f`, duration from `$5125`, recomputes `$c129` via the shared BCD-clamp helper). Note `$c14c`'s unit wasn't independently verified - "duration (frames)" in the existing trace is unconfirmed, it's just a counter that ticks down somewhere. The real instruction booklet's own item list (`temp/cave-noire-instruction-booklet/`) independently corroborates this exactly: "Increases Attack skill for a number of turns as determined by the level" - matching the level-indexed magnitude/duration tables byte-for-byte. Item `$06` is dispatched completely separately (via `$50ac`, not this table) and is confirmed live as a permanent `+1` Lucky, not an attack buff at all (see `$06`'s entry below) - `$08` is the only temporary attack buff, now confirmed as Kougeki by name too | **"Kougeki"** - name read directly from the item-use menu |
| `$09` | **Item-screen name live-confirmed this session as まもり/Mamori**, read straight off the item-use menu (poked into slot 0 of `save_004.state`): effective defense `$c12a` rose `4`→`8` immediately on use, `$c130`=`4`, `$c14c`=`5` - the mirror of `$08` for defense (magnitude table `$5157`, duration table `$514d`, same level-indexing, same BCD-clamp recompute). The real instruction booklet matches this one too: "Increases Defense skill for a number of turns as determined by level", immediately followed in the booklet by a footnote that Attack/Defense/Cloak (Toumei, `$0a`) "cannot be used in conjunction" - worth testing independently | **"Mamori"** - name read directly from the item-use menu; distinguished from `$08` (attack)/`$0b` (Lucky-scaled heal) |
| `$0b` | **Live-confirmed, and the previous "Lucky +1" hypothesis is wrong.** Poked into slot 0 across three separate runs (all values BCD, as the stat bytes are): HP `01`/Lucky `07` → HP `08`; HP `14`/Lucky `04`/MaxHP `16` → `14`+`4`=`18`, clamped to MaxHP `16`; HP `10`/Lucky `04`/MaxHP `16` → `10`+`4`=`14`, no clamp needed. Lucky (`$c123`) itself never changed in any run. The commit site the earlier trace couldn't find: the `$c125=14` "camp stats" state (bank 1 `$5d96`) ticks `*table[$c51b]` one BCD step toward the staged `$c51a` value every 16 frames (matching the 47/63/79/95-tick cadence observed live), where `table` is a 7-entry selector at bank 1 `$5de8` (`0`=`$c120` HP, `1`=`$c124` MaxHP, `2`=`$c129` atk, `3`=`$c12a` def, `4`=`$c123` Lucky, `5`=`$c12b` (Dokukeshi also zeroes `$c131` directly elsewhere - all that's confirmed here is that selector `5` clears `$c12b`, not that `$c12b` is specifically "the poison flag"), `6`=`$c120` HP again) - `$0b` sets `$c51b=6`, landing on HP. So this is a **Lucky-scaled heal**, not a permanent Lucky increase. Selector `4` (the real `$c123`/Lucky write) exists - of the 11 places in bank 1 that write `$c51b`, exactly one uses it (bank 1 `$52e7`: `c=[$c123]; c=BCD-clamp(c+1); $c51a=c; $c51b=4`) - but tracing that site led to item `$06` instead, confirmed live as its own, separately-dispatched permanent `+1` Lucky (see `$06`'s entry below). `$0b` isn't just the same *kind* of effect as `$01`/Kaifuku, it's the *same* effect under a second ID: `$01`'s own dispatch entry (`$51db`) runs the identical shared tail (`jr_001_51ec`: target = min(HP + Lucky, MaxHP)) that `$0b`'s does, and selectors 0 (Kaifuku) and 6 (`$0b`) both resolve to the same `$c120` target and the same completion sound (`$63`) in the `$5de8`/`$5df6` tables - so **Kaifuku itself heals by Lucky, not a flat amount**, a fact not previously documented. **Settled this session: the item-screen name is identical too** - poking `$0b` into a slot and reading its name off the item-use menu shows かいふく, the exact same hiragana text `$01` itself shows. The one traced difference between the two items: `Call_000_1066_CampStatsCommitRedraw` (bank 0 `$1066`, the commit state's per-frame redraw) special-cases selector `6` specifically, picking its icon-flicker state from a different frame-counter bit than every other selector (including Kaifuku's `0`) uses - so `$0b`'s on-screen icon blinks at a different rate during the heal, even though the stat change and the displayed name are both identical. Whether `$0b` has nonzero weight in any per-quest/level item pool (i.e. whether a player can actually find a second Kaifuku-equivalent) hasn't been checked | Same name and same mechanics as Kaifuku; only the commit-animation flicker differs - a duplicate/leftover inventory ID, not a distinct booklet item |
| `$0c` | **Item-screen name live-confirmed this session as とぶ/Tobu**, read straight off the item-use menu - settling what was previously only a strong structural match. Full chain traced (bank 1 `$5327`-`$5399`): stores the player's *own* current position into `$c521`/`$c522`, then enters `$c125=8` - the exact same free-moving cursor Fire (`$03`) uses (confirmed by reading Fire's own entry at `$542e`: identical `$c521`/`$c522` ← `$c503`/`$c504`, `$c125=8` pattern). The cursor is moved by the state-8 dispatcher (bank 0 `$3c8b`, its own input table at `$3c99`: directions move the cursor via the shared `$368e` offset table with a bounds/wall check, A jumps to `$3cd5`, which for `$c514=$0c` reaches `$5343`). On confirm: aborts unless the cursor cell has no overlay object *and* reads `<2` on the same per-room occupancy layer item `$0e`/Faigaa reads (bank 0 `$2059` - `0`=empty, `1`=player; confirmed to be a monster-occupancy grid, not a terrain-class one as previously described); if clear, calls `Call_000_2db5_RoomLocalToFloorGlobalPos` (bank 0) to convert the cursor's in-room row/col into a floor-global tile position (the *same* conversion the warp mechanic's `Jump_001_40de_FinalizeWarp` uses - see [Dungeon Mechanics](Dungeon-Mechanics) for the header-byte format `Call_000_2db5_RoomLocalToFloorGlobalPos` reads), writes it into `$c501`-`$c504`, redraws the view, plays sound `$4f`, and consumes the item. No tile-grid write (confirmed - this was never Ganseki/Oriru, which do write the grid) | **"Tobu"** - name read directly from the item-use menu; a player-aimed in-room teleport, matching the booklet's Tobu ("Fly ... instantly warp to another part of the room") exactly |
| `$0e` | **Confirmed by name as Faigaa (ファイガー)**, per StrategyWiki's gameplay page (`temp/cave_noir_gameplay_strategywiki.md`) - the real instruction booklet's own item list doesn't separately describe a 2x2-area spell in its (OCR'd, partly garbled) text, only Fire's single-square version ("Deals damage to a single enemy in the room"); StrategyWiki lists Fire as "deals damage to one square" right next to Faigaa as "deals damage to each square in 2×2 square" - which is exactly the mechanism traced and live-confirmed this session: it opens a free-moving aim cursor (`$c125=11`, its own entry, starting at the player's position, same `$368c` offset-table family as Fire's and `$0c`'s cursors) and on A checks a 2x2 area anchored at the cursor's *current* position against a per-room monster-occupancy grid (bank 0 `$2059` - a separate table from the terrain grid at `$2047`, confirmed by comparing the two tables' room-base addresses, which never match: `0`=empty, `1`=player, `2`+=some other occupant). If an occupant is found anywhere in the 2x2 block, it selects effect sub-type `5` in `$c540` and enters the shared Fire/Kagi "targeted effect" state (`$c125=21`). Live-tested (`combat2.state`, poking `$0e` into slot 0): moved the cursor onto an adjacent Crab, pressed A, and the Crab's HP dropped straight to `0` (one-shot kill) and its whole slot zeroed - consistent with Faigaa's AoE damage, though the exact damage amount dealt per hit wasn't isolated (the one monster present had only 5 HP, well within what a single Fire-strength hit already does). Whether it actually damages *every* monster in the 2x2 block simultaneously (not just the one aimed at) is untested, since only one monster was present | **"Faigaa"** (ファイガー) |
| `$06` | **Overturned and live-confirmed end-to-end this session.** Previously documented as a Lucky-scaled temporary attack buff - actually a permanent **+1 Lucky**, applied automatically on pickup rather than through the normal item-use menu. `$06`/`$12`/sword/shield never occupy a slot for more than an instant: they're caught by the separate `$c516`-keyed dispatcher at bank 1 `$50ac` (not `Call_001_5190_ItemUseEffectDispatch` above), which fires when the player dismisses the "you picked up X" popup (`$c125=5`) with A. Live-tested with a real floor pickup (poked item `$06` onto an exposed floor tile in `save_006.state`, walked onto it, pressed A to collect - landed in a normal inventory slot and entered `$c125=5` - then pressed A again to dismiss the popup): the item was immediately pulled back out of its slot by `Call_001_4ebc_ConsumeInventoryItem`, `$c51a`/`$c51b` were staged to `5`/`4`, `$c125` entered `14`, and over the next ~2 seconds `$c123` (Lucky) climbed from `4` to `5` and held - the same animated-commit mechanism `$0b`/`$12` use, selector `4` (the real permanent `$c123` write). An inventory-poke-and-use-via-menu test (tried earlier) does nothing, since this item never goes through that menu at all - that's what caused the original miscategorization. The real instruction booklet (`temp/cave-noire-instruction-booklet/`) independently confirms both the name and the no-slot mechanic in one line: "**Luck: Increases luck by 1. (Item is not added to inventory)**" | **"Lucky" (+1 Lucky)** - confirmed directly from the real booklet, moved over from `$0b`'s old candidate slot now that `$0b` is a heal instead; "Kougeki" (temporary attack increase) now belongs to `$08` |
| `$07` | Orb — counted toward Orb quest progress (`$c16c`); item-screen name confirmed オーブ/Oobu | "Orb" |
| `$0a` | Invisibility (item-screen name confirmed: トウメイ/Toumei). Official booklet adds: cannot attack or open chests while cloaked, and Attack/Defense/Cloak buffs cannot be stacked with each other | "Toumei" |
| `$0d` | Light up the current room (item-screen name confirmed: アカリ/Akari). Confirmed live: using it clears the inventory slot and immediately redraws a larger chunk of the dark tilemap (dark `$5f` tile count dropped from 204 to 136 in one use on a real dark-floor savestate) - a one-shot "reveal more of this room" effect, not a lasting light radius. Monsters within the newly-lit area are **still** shown only as the eye-pair sprite until actually approached - the Akari reveal and the "monster visible" reveal are separate systems. | "Akari" |
| `$12` | `wPlayerMaxHP += 1`, doesn't occupy a slot | "HP no Moto" (+1 max HP, doesn't occupy a slot) |
| `$14` | Scans the 4 adjacent tiles for raw terrain class `$22` (same "scan 4 directions" family as `$04` below) - strongly implies raw tile `$22` is the Fairy Cage itself. **Now confirmed live, full chain traced:** if a cage is found, it stores the direction and enters `$c125=$0a` (bank 1 `$5726`), a wait state that ignores directional input and only polls `$c00f` bits `$10`/`$20` (A/B, via bank 0 `$3d33` - confirmed as state 10's handler from the dispatch table at bank 0 `$3360`, entry 10 at `$3374` reading `$3d33`) - confirmed live with `scratch/states/autowalker/c125_state_10_0001.state` (target cell held `$22`, inventory slot 0 held `$14`). B cancels straight to idle (`$c125=1`, bank 0 `$3ce8`); A (bank 1 `$5758`) writes the value staged in `$c266` into the target cell - `$09` (plain floor) normally, or `$10` (stairs down) if `$c423 == $c426` (confirmed live: in this savestate `$c266` was already `$10`, and after A the cage cell became `$10`). Now traced to its source at floor generation (see [Dungeon Mechanics](Dungeon-Mechanics) "A per-floor guaranteed-item 'bonus slot' roll"): `Call_000_299e_PlaceFloorStairs` writes the floor's stairs into room `$c423` first, then `Call_000_29ca_PlaceFairyCage` unconditionally writes the cage into room `$c426` - if they're the same room, the cage write overwrites the stairs, which is exactly why `$c266` needs to remember `$10` to restore it. Calls `$00d9` with `$6d` (not independently confirmed as specifically a sound effect, same caveat as elsewhere on this wiki), sets `$c540=4`/`$c541=0`, and transitions to `$c125=$15`, the same shared "targeted effect" state item `$0e`/Faigaa also uses. Also the item hardcoded into starting-inventory slot 2 on early quest-4 (Fairy) floors (see "Starting inventory" above), which only makes sense for a guaranteed early-game key | "Kagi" (fairy cage key) |
| `$13` | **Confirmed live and by name.** The real instruction booklet (`temp/cave-noire-instruction-booklet/CaveNoire_InstructionBooklet_djvu.txt`, OCR'd image caption) describes it as "**Transforms a monster in the room**" - singular "a monster", no "weaker" qualifier (StrategyWiki's gameplay page separately paraphrases it as "チェンジ (Change): Changes monsters in room to weaker monsters", which turns out close but not exact - see below for why "weaker" doesn't fully hold up). No aim cursor - using it jumps straight to the shared "targeted effect" state (`$c125=21`, `$c540=3`) and `Call_001_56d2_ChangeTransformMonstersInRoom` (bank 1 `$56d2`) walks the real 36-slot monster array (`$c5c0`-`$c7ff`, **slot stride `$10`**, not `$40` - the earlier trace had the wrong stride and was accidentally reading terrain-grid bytes as monster slots 4 bytes out of every 5 times) for every occupied slot whose "type" (offset `$01`) matches `$c420`. Both `$c420` and offset `$01` turn out to be something other than what they look like - full writeup in [Monster System](Monster-System), but in short: **`$c420` is just the current room number** (`$c500`, copied there by ordinary room-transition code - no per-turn AI loop writer of it was ever found, correcting this page's own earlier speculation), and offset `$01` is a **room-of-origin tag**, not a species ID (confirmed directly in `Call_001_4b08_RemoveMonsterSlot`'s own code, which uses it to index the per-room header table at `$206b` and decrement that room's own monster-budget counter). So the monster array genuinely holds monsters from the **whole floor** at once, and `$13`'s "in room" scoping is a side effect of matching each monster's room-of-origin tag against whichever room the player is standing in, not an explicit room-bounded loop - confirmed with a live multi-monster, multi-room test (`save_004.state`, room `3`, 5 monsters with room-tags `1,2,2,3,3`): only the two room-`3` monsters were affected, the other three (rooms `1`/`2`) were untouched. For each match, `Call_001_4b08_RemoveMonsterSlot` zeroes the slot's class/occupied byte and does the room-budget decrement described above; the actual **replacement class comes from `Call_001_56fa_ChangeRespawnMonster`'s own tail**, not from `Call_001_4b08_RemoveMonsterSlot`/`Call_000_2eb6_DispatchByOccupantSizeTier` as first thought (that pair is a same-removal-step footprint/occupancy-grid cleanup for multi-tile monsters, unrelated to species selection): it calls `Call_000_10c3_RollReplacementMonsterClass`, which rolls against a per-old-class probability table (bank 0 `$5f7c`) and picks between two candidate classes staged in `$c264`/`$c265` - themselves re-derived from the **current dungeon floor** (`Call_001_4d72_LookupFloorReplacementClasses`, bank 1 `$4d72`: `$c105` clamped to `7`, indexing an 8-entry, 2-class-each table at bank 1 `$794d`; dumped the full table - one slot of the pair is class `22`, the fog-of-war placeholder non-monster class, in 6 of its 8 floor-tiers, suggesting the roll can "fizzle" a monster into an effectively-invisible non-entity about as often as it picks a real replacement species). Live-tested against the one real monster in `combat2.state` (a Crab: class `6`, HP `5`, room-tag `1`): the slot came out as class `3` (confirmed read from `$c264` at floor `0`) with every per-class stat field matching class `3`'s own line (HP recalculated to `6`). Class `3` is the already-confirmed Tarantula class (see [Monster System](Monster-System)), so at the memory level this is **Crab → Tarantula** (a before/after screenshot of this exact test didn't clearly show the monster's own sprite on screen, so this is a memory-level confirmation, not something independently seen rendered) - and the `save_004.state` test separately produced a **Minotaur → Tarantula** change via the same `$c264=3` pick. Whether these counts as "weaker" is genuinely unclear by any stat metric found so far (Tarantula's raw HP is higher than Crab's, and it also inflicts Poison) - the real booklet's own wording ("transforms... a monster", no "weaker") fits the evidence better than StrategyWiki's paraphrase does | **"Change"** (based on the real booklet description; the katakana name チェンジ itself is StrategyWiki's, not independently seen in the booklet text) |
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
itself so far; the other "scan tile"/"Lucky-scaled buff" items (`$04`, `$08`, `$09`,
`$0b`, `$0c`, `$0e` - all now confirmed by item-screen name, see "Confirmed item type IDs"
above) are structurally similar scroll-style consumables and plausible candidates for
sharing this same generic icon, but not individually confirmed - would need a savestate
showing each one lying on the ground to check.

## Not a real item ID

| ID | What the code does | Note |
|---|---|---|
| `$20` | **Not a real item - this is a dispatch-table overrun, corrected from an earlier "self-upgrading item" mischaracterization.** The dispatch table (bank 1, base `$519d`) only has 31 entries, one per item type `$01`-`$1f` (index = type-1, so the last real entry, `$1f`, is index 30 at `$51d9`/`$51da` -> `$525c`, the shared no-op). The very next byte, `$51db`, is already the *first opcode byte* of `$01`/Kaifuku's own handler (`call Call_001_525a_ClearSlotAndStaging` = `$cd $5a $52`). Item type `$20` is index 31 - one past the end - so the dispatch blindly reads the "word" at `$51db`/`$51dc` anyway: that's `$cd $5a`, Kaifuku's own `call` opcode and its low address byte, reinterpreted as the target address `$5acd`. `$5acd` itself turns out to be part of a real, separate `rst RST_00` table - but one belonging to a completely unrelated routine, `Call_001_5a91_MonsterDeathDropRoll` (a monster-death/drop-roll helper), which uses it for its own purposes (base `$5ac5`, entry 0 -> `$5acb` = `jp $348c`). `$5acd` is just the high address byte of that `jp $348c` instruction (`$c3 $8c $34`); read as a fresh opcode on its own, `$34` is `inc [hl]` - and `hl` at that point still holds the address of **the item's own inventory slot** (set earlier in `Call_001_5190_ItemUseEffectDispatch`, never touched since). So using item `$20` *does* visibly increment its own slot value in place, turning it into `$21` - that observation was real - but it's an accident of one dispatch table overrunning into the middle of a different, legitimate table elsewhere in ROM, not a designed "upgrade" mechanic. **Live-confirmed** (poked into slot 0 of `save_004.state`, used through the normal menu): inventory slot 0 became `$21` instantly, and `$c125` read idle (`1`) on each check afterward, even though `Call_001_5a91_MonsterDeathDropRoll`'s own code (entered via fall-through from `inc [hl]` into its entry 1) unconditionally writes `$c125=$13` before returning - why the read-back showed `1` instead isn't traced (the caller presumably overwrites it before the next check). `$21` has no table entry of its own either (index 32, `$51dd`/`$51de` = `$52 $af` -> `$af52`, inside the MBC2 cart-RAM echo region rather than ROM code, so not tested live), and `$20` has zero weight in every per-quest/level item-weight pool template checked (a 32-slot table) - chest contents, the drop picker, and starting inventory weren't separately audited, so "unreachable through normal play" isn't exhaustively proven, just unsupported by everything checked so far | Not a real item - no booklet name applies; this ID isn't a designed effect |

## Resolved: the remaining dispatch entries are no-ops

`Call_001_5190_ItemUseEffectDispatch`'s table has 31 entries (`$01`-`$1f`); `$20` is one
index past the end and reads into neighboring code rather than a real 32nd entry (see its
own row above). The "Confirmed item type IDs" table above now accounts for every one of the
31 real entries except four: `$0f`, `$15`, `$16`, `$17` (plus `$10`/`$11`, gold, handled
separately below). Those four's table entries (same as `$12`'s) all resolve to the very same
address, `$525c`, the confirmed shared no-op handler (see `src/bank_001.asm` comment above
`Call_001_5190_ItemUseEffectDispatch` for the full decoded table). **Using any of these four
IDs does nothing in the dispatch table** - this refutes the earlier "Fly"/"Transform
monster" hypothesis for them, since a real effect would need its own dispatch entry rather
than the common do-nothing stub. The item-screen name test (poke into a slot, open the use
menu) backs this up at the display layer too: all four show the same generic placeholder
icon (a scroll sprite) with no readable name text, unlike every real item tested, which is
consistent with these being unused/cut IDs rather than disguised real effects. **Traced to
source**: the item-use popup's icon draws from a 32-byte icon-group table in bank 0 at
`$2d6b` (index = item type ID, read by `Call_000_3a8f_DrawItemUsePopupIcon`, called from the `$c125=2` popup's
own redraw path - see the decoded table in `src/bank_000.asm`'s comment above it). Each
byte maps (via a nibble-swap-and-mask) to one of several shared tile groups rather than a
unique icon per item; `$0f`/`$15`/`$16`/`$17` all land in the exact same group as `$04`
(Oriru), `$05` (Ganseki), and `$0b` (the Kaifuku duplicate) - the already-documented
"generic scroll" icon (see the "unidentified scroll" section above) - rather than any
icon tied to gold or a dedicated graphic of their own. `$10`/`$11` are explained
separately (loose gold piles, see [Dungeon Mechanics](Dungeon-Mechanics) - they skip the
item-use dispatch entirely since they're never actually picked up into inventory as a plain
item).

"Transform a monster" (Change) is resolved - that's `$13`, confirmed live above. `$04`/`$05`/
`$08`/`$09`/`$0c` (Oriru/Ganseki/Kougeki/Mamori/Tobu) and `$0b` (a duplicate Kaifuku ID) all
now have both their mechanism *and* their exact item-screen name live-confirmed this
session, settling every ID this page previously listed only as a "candidate" or "strong
structural match". `$06` and `$0e` were resolved in an earlier session (permanent `+1`
Lucky on pickup, and Faigaa, Fire's AoE sibling, respectively). `$20` is not a real item at
all (see "Not a real item ID" above).

Still fully unidentified: Gold (no slot - but see `$10`/`$11` in
[Dungeon Mechanics](Dungeon-Mechanics) for the actual loose-gold-pile item types, which may
or may not be what the wiki calls "Gold"). See [Open Questions](Open-Questions) for what's
still open.
