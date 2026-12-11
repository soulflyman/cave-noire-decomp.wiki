# Quest System

## Quest types

The quest/level select screen isn't a simple number counter — it's a cursor over 4 map
icons. `$c101` holds the selected quest type:

| `$c101` | Quest type |
|---|---|
| 1 | Monster (kill N monsters) |
| 2 | Gold (collect N gold) |
| 3 | Orb |
| 4 | Fairy |

`$c102` holds the selected level (1-based index into several per-level tables — see below).

## Objective progress tracking

| Quest type | Progress address | Target address |
|---|---|---|
| 1 (Monster) | `$c16a` | `$c16b` |
| 2 (Gold) | `$c128` | `$c16e` |
| 3 (Orb) | `$c16c` | `$c16d` |
| 4 (Fairy) | `$c16f` | `$c170` |

Found via the HUD-drawing routines (`Call_000_2b5d_DrawObjectiveTargetTiles` and
`Call_000_2b72_DrawObjectiveProgressTiles`, bank 0), which look up the right pair of
addresses from a table at `$2b8f`/`$2b97` indexed by `$c101`.

**Live kill→counter increment confirmed** (gearboy-mcp session, quest 1/level 1): defeating
a monster in combat (its HP struct field dropping to `0`, per [Monster System](Monster-System))
incremented `$c16a` from `0` to `1` on the very next frame the slot was cleared, and the HUD
"0/3" readout updated to "1/3" in lockstep. Previously this address pair was only confirmed
from static savestate snapshots (e.g. `3`/`3` already complete) - this is the first time the
actual increment was watched happen live. Followed the same run all the way to `3`/`3`
(third kill) and watched the dungeon exit door (raw tile `$11`) appear live in the same
instant - see [Dungeon Mechanics](Dungeon-Mechanics) "Dungeon exit" for that confirmation.

## Per-level target values (ROM bank 2)

The actual numeric targets per level live in ROM bank 2, CPU address `$6e10`-`$6e37`
(file offset `$ae10`-`$ae37`), one 10-byte BCD table per quest type (levels 1-9 + "M"):

```
$6e10 (Monster): 03 04 05 07 10 12 15 18 20 25   → 3,4,5,7,10,12,15,18,20,25
$6e1a (Gold):    02 04 06 09 15 25 38 55 79 99   → 2,4,6,9,15,25,38,55,79,99
$6e24 (Orb):     01 02 03 04 05 06 06 06 07 08   → 1,2,3,4,5,6,6,6,7,8
$6e2e (Fairy):   01 02 03 04 05 06 07 08 09 09   → 1,2,3,4,5,6,7,8,9,9
```

These match the StrategyWiki walkthrough table exactly. A 16-byte header right before this
data (`$6e00`-`$6e0f`) links each quest type to its `[WRAM target address, table pointer]`
pair.

**Confirmed live** (via `tools/autowalker.py` savestates, quest types 3/4 reached by chance
during an unattended random-movement run): a Level-1 Orb quest's confirmation scroll reads
"クエスト3 レベル1 / オーブを 1つさがす。" ("Quest 3 Level 1. Search for 1 orb.") with
`$c16d` (the documented Orb target address) already holding `1` at that exact moment -
matching the ROM table's `$6e24` level-1 entry exactly. A Level-1 Fairy quest, captured
later and already deep into the dungeon (floor 3), showed the HUD reading "フェアリー 0/1"
with `$c170` (the documented Fairy target address) holding `1` - again matching the ROM
table. Both quest types' target-address mapping from the table above is therefore now
confirmed live, not just statically derived. The exact write-time code still wasn't pinned
down (see below and [Open Questions](Open-Questions)), but the *result* is now
cross-checked against real gameplay for every quest type.

A second `autowalker.py` run also turned up **level-2** instances of both: `$c170=2` for an
Orb quest at level 2, and `$c170=2` for a Fairy quest at level 2 - both matching the ROM
table's level-2 entries (`$6e24`/`$6e2e`, value `02`) exactly, extending the live
cross-check beyond level 1.

**Found and fully traced** (gearboy-mcp session, live write-breakpoints on all four target
addresses, hit on every quest-select screen change - not just once at confirm): the write
happens at bank 0 `$1044`-`$1045` (`LD A,(HL)` / `LD (DE),A`), a single-byte copy reached
from `Call_000_05de_GameStateUpdate` → (bank 0 `$0834`) `CALL $1034`. Both operands of that copy come from
one indirect lookup, not a literal address, which is exactly why the earlier static search
(every literal operand in every bank, see below) never found it. The write re-fires live
every time the player changes the quest type or level on the select screen (keeping the
confirmation-scroll text always in sync), not just once at the final "OK" - that's also why
the first breakpoint hit was caught mid-navigation rather than on confirm.

`$1034` calls the bank-switch helper at `$04B7` (switches the ROM1 window to bank 2), loads
the quest *type* (`$c101`, 1-4), and calls the generic "4-byte-strided table" helper at
`$042A` (`A*4` via `ADD A,A`×2, `RST $28` adds the offset to `HL=$6dfc`, landing on a 4-byte
header entry). That helper reads the entry as `[target_lo, target_hi, ptr_lo, ptr_hi]`:
`LD E,(HL)`/`LD D,(HL)` give **`DE` directly as the WRAM target address** (no separate
dispatch needed - this single header entry supplies *both* operands), then `RST $08`
(`HL = *HL`, a plain 16-bit dereference) resolves the remaining 2 bytes into **`HL` as a
pointer one byte before the per-type value table** - the same "store pointer-1 for a
1-based index" trick already documented below for `BaseStatsByLevel`. Back in `$1034`, the
quest *level* (`$c102`, 1-based) is loaded and added via a second `RST $28`, landing `HL`
exactly on the right BCD byte, which is then copied to `[DE]`.

Read directly from bank 2 (`$6e00`-`$6e0f`, i.e. `$6dfc + 4*type`), the header confirms this
byte-for-byte:

```
$6e00 (type 1, Monster): 6B C1 0F 6E  → target $c16b, table ptr $6e0f (+1 = $6e10 ✓)
$6e04 (type 2, Gold):    6E C1 19 6E  → target $c16e, table ptr $6e19 (+1 = $6e1a ✓)
$6e08 (type 3, Orb):     6D C1 23 6E  → target $c16d, table ptr $6e23 (+1 = $6e24 ✓)
$6e0c (type 4, Fairy):   70 C1 2D 6E  → target $c170, table ptr $6e2d (+1 = $6e2e ✓)
```

**All four quest types live-confirmed**, each at level 1, by quickly cycling through the
quest-select screen and reading the registers at the write breakpoint:

| Type | `DE` (dest) | `HL` (source, after level offset) | Value written | Matches table? |
|---|---|---|---|---|
| 1 Monster | `$c16b` | `$6e10` | `03` | yes (`$6e10` level 1 = 3) |
| 2 Gold | `$c16e` | `$6e1a` | `02` | yes (`$6e1a` level 1 = 2) |
| 3 Orb | `$c16d` | `$6e24` | `01` | yes (`$6e24` level 1 = 1) |
| 4 Fairy | `$c170` | `$6e2e` | `01` | yes (`$6e2e` level 1 = 1) |

Each confirmation scroll's displayed objective text ("3ひきモンスターをたおせ",
"2ゴールドをあつめる", etc.) matched the written value exactly in every case. This
mechanism is now considered fully resolved for all four quest types, live and statically
cross-checked against each other.

The table itself was originally located by directly searching the ROM bytes for the known
StrategyWiki numbers, not by following the code path - the code path above was found
afterwards, live, with the gearboy-mcp debugger.

**One promising lead ruled out:** `Call_001_6169_InitHudDigitTiles` (bank 1, `$6169`) is the only place in
bank 0/1 that loads `$c16b`/`$c16d`/`$c16e`/`$c170` into `de` via a literal `ld de, $cXXXX`
(dispatched per quest type through a `rst RST_00` jump table at `$6199` - another
raw-data-decoded-as-code region, same pattern as the bank 2 table above), and it's called
exactly once, from the same floor/quest setup routine that also resets `$c031`/`$c02d`/
`$c02e` (bank 1 `$60fb`-`$611e`) - so it looked like a strong candidate for the write site.
Tracing what it actually does with `de`, though: it only ever **reads** `[de]` (`ld a,[de]`
at bank 0 `$3957`/`$39ff`/`$39f9`), extracts both BCD nibbles, and writes *those* into an
8-byte scratch buffer at `$da10`-`$da17` as HUD tile indices (`Call_000_3a0b_SuppressLeadingZeroDigit`/
`Jump_000_39ff_RenderHudDigit`, bank 0 `$3a0b`-`$3a0a`/`$39ff`-`$3a0a`) - a generic "render this one-byte
number as two HUD digit tiles" routine, not specific to quests at all. So this call builds
the *initial HUD digit tiles* for the objective counter display, it does not set the
objective's target value - whatever writes the real number into `$c16b` etc. must run
*before* this point in the same setup sequence, still unidentified.

The ROM bank 2 region just before this table (`$6d19`-`$6e0f`-ish) disassembles as garbage
Z80 opcodes rather than clean data — the classic sign of raw bytes being mis-decoded, since
mgbdis has no way to know this is data. Two of the "jump" instructions inside that garbage
(`jr_002_6e0d`, `jr_002_6e39`) looked at first like they might be real, reachable code, since
they're referenced by `jr` instructions elsewhere in the file — but every single reference
to either label turned out to be *another* `jr` inside that same garbage byte range; nothing
outside it ever calls or jumps in. So both are confirmed pure disassembly artifacts, not real
code. The table values above are still documented by reading the ROM file directly rather
than converting the region to `db` statements in the source, since that's a bigger, separate
cleanup.

## Base per-level player stats

Separately from quest targets, `Call_000_31ad_InitPlayerStatsFromLevel` (bank 0, `$31ad`)
initializes HP/Attack/Defense/Lucky from a table (`BaseStatsByLevel`, bank 0, `$31cc`):

| Level | HP | Attack | Defense | Lucky |
|---|---|---|---|---|
| 1–3 | 10 | 4 | 4 | 4 |
| 4–6 | 11 | 4 | 4 | 5 |
| 7–9 | 12 | 4 | 4 | 6 |
| M | 13 | 5 | 6 | 7 |

Matches the StrategyWiki stats table exactly. A notable implementation quirk: the pointer
loaded for this table is `BaseStatsByLevel - 4`, not the table's real start — because the
level index (`$c102`) is 1-based, "row 0" would otherwise be unused; pointing 4 bytes
early means row 0 harmlessly overlaps the tail end of the init function's own code
(`call $5d07; ret`), which is never actually read since the level index is never 0. A small
space-saving trick, not a bug.

## Floor depth

`wCurrentFloor` (`$c104`) tracks the current dungeon floor. Confirmed via
`Call_000_0ec9_DrawFloorNumberTile`, which draws the floor digit to the HUD and fires
exactly at floor transitions. Going down a floor requires standing on the stairs tile and
pressing **A** — simply walking onto it does nothing (this is why early exploration
attempts that just walked around never found a floor transition).
