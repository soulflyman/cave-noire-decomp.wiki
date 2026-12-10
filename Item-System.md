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
| `$06` | Temporary attack buff, magnitude/duration scaled by Lucky | Likely "Kougeki" (temporary attack increase) |
| `$07` | Orb — counted toward Orb quest progress (`$c16c`); item-screen name confirmed オーブ/Oobu | "Orb" |
| `$0a` | Invisibility (item-screen name confirmed: トウメイ/Toumei). Official booklet adds: cannot attack or open chests while cloaked, and Attack/Defense/Cloak buffs cannot be stacked with each other | "Toumei" |
| `$0d` | Light up the current room (item-screen name confirmed: アカリ/Akari). Confirmed live: using it clears the inventory slot and immediately redraws a larger chunk of the dark tilemap (dark `$5f` tile count dropped from 204 to 136 in one use on a real dark-floor savestate) - a one-shot "reveal more of this room" effect, not a lasting light radius. Monsters within the newly-lit area are **still** shown only as the eye-pair sprite until actually approached - the Akari reveal and the "monster visible" reveal are separate systems. | "Akari" |
| `$12` | `wPlayerMaxHP += 1`, doesn't occupy a slot | "HP no Moto" (+1 max HP, doesn't occupy a slot) |
| `$14` | Scans the 4 adjacent tiles for raw terrain class `$22` (same "scan 4 directions" family as `$04` below) - strongly implies raw tile `$22` is the Fairy Cage itself. **Now confirmed live, full chain traced:** if a cage is found, it stores the direction and enters `$c125=$0a` (bank 1 `$5726`), a wait state that ignores directional input and only polls `$c00f` bits `$10`/`$20` (A/B, via bank 0 `$3d33` - confirmed as state 10's handler from the dispatch table at bank 0 `$3360`, entry 10 at `$3374` reading `$3d33`) - confirmed live with `scratch/states/autowalker/c125_state_10_0001.state` (target cell held `$22`, inventory slot 0 held `$14`). B cancels straight to idle (`$c125=1`, bank 0 `$3ce8`); A (bank 1 `$5758`) writes the value staged in `$c266` into the target cell - `$09` (plain floor) normally, or `$10` (stairs down) if `$c423 == $c426` (confirmed live: in this savestate `$c266` was already `$10`, and after A the cage cell became `$10`). Now traced to its source at floor generation (see [Dungeon Mechanics](Dungeon-Mechanics) "A per-floor guaranteed-item 'bonus slot' roll"): `Call_000_299e` writes the floor's stairs into room `$c423` first, then `Call_000_29ca` unconditionally writes the cage into room `$c426` - if they're the same room, the cage write overwrites the stairs, which is exactly why `$c266` needs to remember `$10` to restore it. Calls `$00d9` with `$6d` (not independently confirmed as specifically a sound effect, same caveat as elsewhere on this wiki), sets `$c540=4`/`$c541=0`, and transitions to `$c125=$15`, the same shared "targeted effect" state item `$0e` below also uses. Also the item hardcoded into starting-inventory slot 2 on early quest-4 (Fairy) floors (see "Starting inventory" above), which only makes sense for a guaranteed early-game key | "Kagi" (fairy cage key) |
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
| `$0c` | **Full chain now traced (bank 1 `$5327`-`$5399`).** Stores the player's *own* current position into `$c521`/`$c522`, then enters `$c125=8` - the exact same free-moving cursor Fire (`$03`) uses (confirmed by reading Fire's own entry at `$542e`: identical `$c521`/`$c522` ← `$c503`/`$c504`, `$c125=8` pattern). The cursor is moved by the state-8 dispatcher (bank 0 `$3c8b`, its own input table at `$3c99`: directions move the cursor via the shared `$368e` offset table with a bounds/wall check, A jumps to `$3cd5`, which for `$c514=$0c` reaches `$5343`). On confirm: aborts unless the cursor cell has no overlay object *and* raw terrain class `<2` (bare floor); if clear, calls `Call_000_2db5` (bank 0) to convert the cursor's in-room row/col into a floor-global tile position (the *same* conversion the warp mechanic's `Jump_001_40de_FinalizeWarp` uses - see [Dungeon Mechanics](Dungeon-Mechanics) for the header-byte format `Call_000_2db5` reads), writes it into `$c501`-`$c504`, redraws the view, plays sound `$4f`, and consumes the item. No tile-grid write (confirmed - this was never Ganseki/Oriru, which do write the grid) | **Player-aimed in-room teleport** - structurally matches the booklet's Tobu ("Fly ... instantly warp to another part of the room") better than the earlier "fixed per-room slot" reading did (that reading was a misidentification of what the room header byte actually encodes - it's the room's own position on the floor's room grid, not a per-room destination); item-screen name not independently confirmed |
| `$0e` | Stashes the player's own position, then examines *all 4* neighboring tiles at once (storing each one's raw terrain **class**, via the same `Call_000_2f28`/`Call_000_2e05` classifier `$05`/`$0c` use). If any of the four has class `>1` (plain floor/wall are presumably `0`/`1`), it selects effect sub-type `5` in `$c540` and enters the shared Fire/Kagi "targeted effect" state (`$c125=21`/`$15`) - decoded that sub-dispatch table at bank 1 `$4129` fully while tracing this (`$c540`: `0`=clear/no-op, `1`=item `$05`/Ganseki's post-placement animation counter (bank 1 `$559c`, confirmed while tracing `$0c` above - a second, possibly-misdecoded writer at `$4508` is unresolved), `2`=Fire, `3`=item `$13`, `4`=item `$14` (Kagi, confirmed live - see its row above), `5`=this item). Sub-type `5`'s handler (`$43af`) runs a short per-frame animation sequence (counting `$c541`/`$c542`), then falls into the **same generic "check up to 4 adjacent monster slots for a hit" logic** (`jr_001_43fb_CheckMonsterSlot1`) that ordinary combat resolution uses - i.e. this ends up as a monster-targeted attack-like effect, not an obvious terrain-placement effect like `$05`/`$0c` | Unclear - doesn't cleanly match the booklet's "transforms a monster" (that would need to *change* a monster, not funnel into the ordinary hit-check path) or Oriru (no tile-grid write, unlike `$05`); possibly a Fire-like attack spell that auto-targets whichever neighbor has interesting terrain instead of using a manual cursor |
| `$08` | Zeroes **both** temp-buff bonus bytes (`$c12e` attack, `$c130` defense - `Call_001_5102`), then sets a new temporary **attack** bonus into `$c12e`, magnitude read from a table at `$512f` indexed by current dungeon level (`$c102`, via `Call_001_518a` - **not** Lucky), with a matching duration (frames, from a parallel table at `$5125`) written to `$c14c`. Recomputes effective attack `$c129` = BCD-sum-clamped(`$c12d` sword bonus + the new `$c12e`) via the shared `Call_000_0374` "add two BCD bytes, clamp to 99" helper. Enters the generic effect state `$c125=$0e` (distinct from Fire's `8`/Kagi's `21`) | A temporary, level-scaled **attack** buff - name not yet pinned down, but structurally the attack-side mirror of `$09` below |
| `$09` | The mirror of `$08` for **defense**: same `Call_001_5102` reset, then a new temp defense bonus into `$c130` (magnitude table at `$5157`, duration table at `$514d` into `$c14c`, both level-indexed the same way), recomputes effective defense `$c12a` = BCD-sum-clamped(`$c12f` shield bonus + `$c130`). Same `$c125=$0e` effect state | **Likely Mamori** (temp. Defense buff) - matches the booklet's timed-Defense item exactly, and is now clearly distinguished from `$08`'s attack effect |
| `$0b` | Does **not** touch the level-indexed tables or `$c12e`/`$c130` at all - genuinely the only one of the three that uses Lucky: computes BCD-sum-clamped(`$c120` + `$c123`), caps the result at `$c124`, and writes *only* a display value to `$c51a` for the effect animation. Enters the same `$c125=$0e` state as `$08`/`$09`, but **no write back into `$c120`/any Lucky stat was found** in this function or its shared animation-setup tail (`Call_001_5d75`) - if this is a permanent Lucky increase, the actual commit must happen later, gated by `$c51b=6` (this item's selector value) once the effect animation completes, not yet traced | Candidate: Lucky (+1 Lucky) - plausible given the direct `$c120`/Lucky-adjacent register use, but the commit site for the stat change is still unlocated |

`$04`/`$05`/`$0c`/`$0e`'s "Transforms a monster in the room" candidate (see the booklet quote
in the untraced-entries section below) doesn't fit any of `$08`/`$09`/`$0b` either now that
they're split apart above - all three turned out to be combat-stat buffs (attack, defense,
Lucky), not a transform effect, so "Change" likely still belongs among the scan-adjacent-tile
items (`$04`/`$05`/`$0c`/`$0e`) or isn't traced yet.
| `$13` | Enters the same generic "targeted effect" state (`$c125=21`, bank 1 `$4125`) that Fire (`$03`) also uses - selected there via `$c540` (Fire=`2`, this item=`3`). After a short delay (`$c542=$20` frames) it calls `Call_001_56d2` (bank 1 `$56d2`), which walks **all 36 monster slots** (`$c5c0`-`$c800`) and, for each occupied slot whose **type byte (offset `$01`) matches a reference value in `$c420`**, calls `Call_001_4b08` (bank 1 `$4b08`) on it - which writes the monster's position/type into `$c225`-`$c227`, looks up a per-room record via the same `$206b` room-link table the warp/secret-door code uses, and subtracts a per-class size/weight-tier constant (table at `$7915`, now resolved - see [Monster System](Monster-System) "A per-class 'size/weight tier' byte") from a counter at offset `$11` of that room record. Reads like "find every monster of a specific type on this floor and decrement a per-room/per-type counter for each" - plausibly a targeted repel/banish effect, but not confirmed live and not matched to a specific StrategyWiki name | Candidate: a type-targeted effect (not a simple damage spell, since no HP field is touched) |
| `$20` | The dispatch table entry (bank 1, index 31) points at `$5acd`, which turns out to be the tail byte of an unrelated, overlapping `jp` instruction from a *different*, smaller `rst RST_00` table a few bytes earlier (`$5ac5`) - the two tables' byte ranges legitimately overlap, same as any densely packed ROM; both decode correctly from their own respective entry points. Executed from `$5acd`, the single byte there is `inc [hl]` - and `hl` at that point still holds the address of **the item's own inventory slot** (set earlier in `Call_001_5190_ItemUseEffectDispatch` and never touched since, including by the `rst RST_00` trampoline, which explicitly restores the caller's original `hl` before jumping). So **using item `$20` increments its own slot value in place, turning it into item `$21`** - rather than being consumed outright. It then calls `Call_001_76ab` (bank 1 `$76ab`), which scans the current room's whole tile grid (8×10, via the same per-tile-check helper used by other "scan for a raw tile class" items) for a match, conditionally plays sound `$55` if one is found, and finally enters a *different* generic effect state (`$c125=19`) with a target position copied from `$c225`/`$c226` - looks like a "search the room for something, then show a visual effect at a found position" item that also upgrades itself on use. `$21` never otherwise appears as a valid item type anywhere else that's been traced, and `$20` itself never appears in any of the per-quest/level item-weight pool templates documented above - both consistent with this being a rare, specially-placed item rather than a normal floor/chest drop | Candidate: unclear - the self-upgrade mechanic doesn't obviously match Faigaa/Tobu/Gold; needs a savestate with this item in inventory to confirm live |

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

That leaves "Transform a monster" (likely "Change") still fully unidentified - `$0c` is now a
strong structural match for Tobu ("Fly"), just not independently confirmed from the
item-screen name - so "Change" must be among the remaining IDs listed as "known behavior but
unconfirmed name" above (`$04`/`$05`/`$08`/`$09`/`$0b`/`$0e`), or not yet distinguished from
`$13`/`$20`.

Still fully unidentified: "Transform a monster" (Change), Gold (no slot - but see `$10`/`$11`
in [Dungeon Mechanics](Dungeon-Mechanics) for the actual loose-gold-pile item types, which may
or may not be what the wiki calls "Gold"). `$0c`'s mechanism is now fully traced and is a
strong structural match for Tobu ("Fly"), though the item-screen name itself isn't
independently confirmed.

See [Open Questions](Open-Questions) for what a savestate would need to look like to confirm
each of these - mainly: get one of these item types into inventory, use it, and watch what
actually happens on screen (does a monster weaken, does a hole get filled, etc.) to match
behavior to name.
