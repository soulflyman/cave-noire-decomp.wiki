# Open Questions

Things that are either unconfirmed (plausible from static analysis only) or not found at
all, each with the kind of savestate/game state that would help close the gap. If you have
savestates matching any of these, or know how to reach them quickly, this is the
fastest way to contribute.

## Dungeon mechanics ([Dungeon Mechanics](Dungeon-Mechanics))

- ~~**Darkness/torch mechanic**~~ — confirmed: dither tile is raw VRAM id `$5f`, the
  monster shows as a 2-sprite eye-pair (OAM tile `140`), and it's a real dynamic
  fog-of-war with memory (revealed tiles stay revealed). `Akari` (item `$0d`) is a
  one-shot "reveal more of this room now" burst, consumed on use, that does **not** reveal
  hidden monsters (those need separate approach). The exact per-move reveal routine itself
  is still unlocated — see [Dungeon Mechanics](Dungeon-Mechanics).
- ~~**"!!" floor-crack warning / hole-jump mechanic**~~ — confirmed, and it turns out
  they're the same tile: raw tile value `$1d` is completely harmless to stand on, but a
  fast double-press of the facing direction jumps two tiles at once, skipping it entirely.
  The `Call_000_3772_CheckRoomTileFor0F`/`$0f` "hole-jump icon" hypothesis was a dead end - no such tile exists
  in the tested room; what the community calls "a hole" is this same crack tile. See
  [Dungeon Mechanics](Dungeon-Mechanics). Still open: the exact code that detects the fast
  double-press and triggers the 2-tile jump.
- ~~**"?" secret-wall warning icon**~~ — confirmed, and the `Call_000_2f48_SetRoomTileMatch09Or7F`/`$09` hypothesis
  was wrong (same lesson as the hole-jump one): the real mechanism is `$c125` state 23
  (`Jump_000_3e89_SecretPassageDispatch`), gated by a per-room, per-direction bitmask at
  `$c20f`. Bumping a wall with its bit set starts a ~64-tick delay, then permanently clears
  the bit, links the neighbor room via the same `$206b` table the warp mechanic uses, and
  lets the player walk straight through - matching "opens via simply walking into it". Still
  open: the exact render routine for the "?" bubble itself, and how/when `$c20f`'s bits get
  set in the first place. See [Dungeon Mechanics](Dungeon-Mechanics).
- ~~**Warp mechanic**~~ — confirmed exactly as hypothesized: `$c427`/`$c428` are a warp
  pair's two room-index endpoints, and stepping onto the tile + pressing A teleports to
  whichever endpoint isn't the current room, same floor, different room. See
  [Dungeon Mechanics](Dungeon-Mechanics).
- ~~**Lava**~~ — confirmed live by movement test: raw tile `$1b` zeroes `wPlayerHP` in a
  single step and drops the main dispatcher into the death/floor-transition state cluster,
  reproduced twice independently. See [Dungeon Mechanics](Dungeon-Mechanics) "Lava -
  confirmed live". `$19` is confirmed live as the same lethal lava field (stood on it by
  accident twice, HP drained `10`→`0` both times); `$1a` is the same texture cluster but
  still untested individually.
- ~~**Candidate Bridge deck tiles `$15`/`$16`/`$17`**~~ — resolved live via Gearboy play:
  all three are confirmed walkable bridge-deck tiles (stepped onto each, no HP loss), while
  `$1b` remains the separate pillar/pier graphic the deck sits on top of (never itself
  walkable). See [Dungeon Mechanics](Dungeon-Mechanics) "Lava".
- ~~**`$18`/`$1e` (pillar-looking tiles)**~~ — resolved live: both are solid, blocking
  movement with no HP loss (`$18` the pillar cap, `$1e` the pillar body). See
  [Dungeon Mechanics](Dungeon-Mechanics) "`$c125` movement-substates".
- ~~**`$20`**~~ — confirmed live (gearboy-mcp session, full HP): it's the **Warp** tile.
  Standing on it and pressing A reproduced the already-documented warp mechanic exactly
  (`$c500` 1→2, same floor) - see [Dungeon Mechanics](Dungeon-Mechanics) "Warp".
- ~~**`$23`**~~ — the secret-passage hypothesis is ruled out directly: `$c20f` (the
  per-room secret-passage bitmask) reads `0` for this room, meaning there's nothing for
  that mechanism to reveal here. The movement block found while approaching it turned out
  to be a more fundamental finding than `$23` itself - see the next bullet.
- **Collision doesn't reliably match raw tile value**: found while testing `$23` above -
  the player walked freely across four `$09`-valued cells, then bumped into a wall
  one cell further that has the **exact same raw byte value** `$09` (confirmed by reading
  WRAM directly). Partially traced (see [Dungeon Mechanics](Dungeon-Mechanics) "Movement
  collision, partially traced"): found and confirmed the room-bounds check (8 rows x 10
  columns, matching `tools/tile_grid.py`'s viewport dimensions) and a monster-occupancy
  check with a class `18`/`19` exemption (now documented in
  [Monster System](Monster-System)), but neither explains this specific block - no monster
  was present at the blocking cell and it's well inside the 8x10 bounds. **Still open:**
  the actual generic terrain-solid check, if one exists as a separate routine at all.
  Reproduced twice more in a later gearboy-mcp session (different rooms, both times a raw
  `$09` cell blocking movement into another raw `$09` cell with no monster at the blocked
  destination) - see [Dungeon Mechanics](Dungeon-Mechanics) "Movement collision, partially
  traced" for both cases. Still no code-level explanation.
- **`$0f`, `$11`, `$24`**: resolved as harmless walkable floor/decoration variants (no
  effect observed stepping onto any of them) - no longer open, see
  [Dungeon Mechanics](Dungeon-Mechanics) terrain-ID table.
- **A second autowalker.py run turned up a new candidate decorative room**: raw terrain
  `$12`/`$13`/`$14` form a symmetric pattern (a vertical line of `$13` down two columns, `$12`
  at the top, `$14` at the bottom) around a room already containing the confirmed stairs
  tile (`$10`) and several inner-corner-wall "pillar" pairs - possibly a themed
  shrine/altar room, not investigated further. See `scratch/states/autowalker/
  terrain_id_12_0002.state` (same room also has `terrain_id_13_0003.state`/
  `terrain_id_14_0004.state`).
- ~~Candidate secret-passage transition tile `$25`~~ — **identified**: a carved
  secret-passage corridor cell on the east/west axis (walled north and south), written by a
  table at bank 1 `$4086` as part of the carve mechanism; `$24` is its north/south-axis
  counterpart (bank 1 `$402d`). `662141e` (wiki repo) had retracted a candidate
  identification for `$25` after watching one savestate's countdown finish with the cell
  unchanged and `$c20f=0` - a real observation, but of post-carve state, once that side's
  carve cursor had already run off the room edge, not evidence against the connection. See
  [Dungeon Mechanics](Dungeon-Mechanics) "The secret-passage mechanic" for the full trace
  (the write tables, the bit-7-of-class neighbor check, and the cross-savestate geometric
  confirmation against `terrain_id_25_0005.state` and `c125_state_10_0001.state`).
  `sprite_index.yaml`'s `0x25` entry updated accordingly.
- **The carve mechanism's remaining write-table entries `$26`-`$29`** (the "one perpendicular
  side solid" partial variants of `$24`/`$25`) are now also identified, after deduping aliased
  room/coordinate pairs (same trap as the `(5,10)` case above - room bases can be `$0a` apart):
  `$26` (the `$402d` table's index 1, north/south corridor walled east-only) has exactly one
  live sighting and it matches the prediction exactly, with a self-consistent corridor shape
  around it. `$27` (index 2, walled west-only) has two sightings: one matches and sits
  directly south of a confirmed `$24` (inside an actual carved run), the other doesn't match
  at all - so `$27` is also reused as plain static decoration outside the carve. `$28`/`$29`
  (the `$4086` table's index 1/2, predicted "walled north-only"/"walled south-only") don't
  match at all in their one live sighting each - likely always static decoration where seen so
  far. Left `Open` in `sprite_index.yaml` for `$28`/`$29` (and noted for `$27`'s
  decoration-reuse case), with the write tables themselves still solidly confirmed either way.
  See [Dungeon Mechanics](Dungeon-Mechanics)
  "The secret-passage mechanic" for the detail.
- ~~Side note from the above: `$c125=0x0a` is an undocumented dispatcher state~~ —
  **identified**: it's the Kagi (key, item `$14`) "found a Fairy Cage, confirm or cancel"
  wait state (entered via bank 1 `$5726`; its per-frame handler is bank 0 `$3d33`, confirmed
  as state 10's handler from the dispatch table at bank 0 `$3360`, entry 10 at `$3374` reading
  `$3d33`; A continues via bank 1 `$5758`, B cancels via bank 0 `$3ce8`) - see
  [Item System](Item-System)'s `$14` row for the full live-confirmed trace. Added to
  `known_ids.py`'s `C125_STATES`.
- ~~Tile class `$07`'s mechanic (sets `$c126` state `3`)~~ — **live-confirmed end-to-end**:
  raw tile `$10` ("stairs down") triggers it (the dispatcher's own `$08` row, the
  floor-depth/quest-type transition, is actually triggered by raw `$11`, the door/exit tile,
  instead). The `$c126=3` handler itself (bank 0 `$34c9`) just resets `$c125` to idle and sets
  `$c10a=1`; tested live on `save_002.state` by pressing A on the stairs tile - `$c104` (floor
  depth) incremented `1`→`2` and `$c100` changed to `4`, a real floor descent. The reader is
  now located too: bank 0 `$0b50` has its own `RST_00` jump table on `$c10a`, also fed by
  `$c10a=2` (written at `$348c` and the `$3e89` secret-passage fallback, so it's multi-valued,
  not a boolean) - not traced further. See [Dungeon Mechanics](Dungeon-Mechanics)
  "The tile-class dispatcher".
- ~~This dispatcher's actual entry condition~~ — **resolved**: `$3696` is the A-button
  "interact with the current tile" dispatcher (`$c512=5`, confirmed by the raw table bytes at
  bank 0 `$33f9`-`$3406`), not a per-move handler - `$c512=1`-`4` (the four directions) instead
  reach `$357d`/`Call_000_3610_ResolveDirectionalMove`, the actual per-move tile-ahead resolver. Live-confirmed by
  hooking both addresses in PyBoy (`terrain_id_12_0002.state`): a direction press fired
  `$357d`+`$3610` only; an A press fired `$3696` only, and landed in `$c126=4` → `$c125=2`
  (the item-use popup), exactly matching "A with nothing special underfoot opens the item
  menu". [Dungeon Mechanics](Dungeon-Mechanics)' "The tile-class dispatcher" section rewritten
  accordingly, with a new "The real per-move resolver" subsection for `$357d`/`Call_000_3610_ResolveDirectionalMove`.
- **A room with an archway/door-like decorative structure also has a raw tile with bit 7
  set and the low 7 bits all zero** (seen in a gearboy-mcp session's warp-destination room,
  one cell left of the archway's visual center): approaching it opens combat/pickup
  target-selection (`$c125=6`, the same adjacency-based trigger documented in
  [Combat System](Combat-System)) exactly like a monster or a real chest would, but
  confirming the "pickup" produced no item, no inventory change, and no visible effect.
  Possibly a non-functional placeholder byte (item type `0` doesn't correspond to anything
  in the confirmed item-type table), or the decoration's hit-test deliberately triggers the
  targeting UI without a real payload. Not matched to the door/exit mechanism either (no
  `$c100=12` transition observed). **Narrowed down further:** `$c523`/`$c524` (the combat
  participant staging bytes, see [Combat System](Combat-System)) read `3`/`0` right after
  selecting it - `$c524<2` means the game's own logic considers this "nothing valid
  selected", i.e. entering `$c125=6` here is real but the cell fails whatever check
  `Call_000_3c4f_TrySelectDirection` uses to actually confirm a target, which is why A does
  nothing. Needs a savestate with this exact room, and a trace of
  what `Call_000_35ef`/the pickup path actually do with item type `0`.
- ~~**Fire (`$03`)'s effect**~~ — fully confirmed live (gearboy-mcp session). Input model
  (user-clarified, then verified): select Fire in the item menu (use → pick Fire → A to
  confirm) drops straight back to the dungeon view with a **free-moving targeting cursor**
  active (`$c125=8`, previously unidentified in the dispatcher table above - not `21` as
  earlier guessed), steered independently of the player with the d-pad and confirmed with a
  second A. The cursor renders as the same 4-sprite corner-bracket box (VRAM tile `44`/`46`,
  i.e. `$2c`/`$2e`, see [Sprite Glossary](Sprite-Glossary) "UI overlay / cursor sprites")
  used for combat/chest targeting - confirmed via OAM, tracking the d-pad one cell per
  press, independent of player position. Landed cleanly on a Tarantula (class `3`) once the
  cursor's OAM position was checked for an exact row/col match against the monster's struct
  position before confirming: **12 damage** in one hit (vs. melee's observed 1-4 range),
  killing it outright from 6 HP. Quest-kill counter (`$c16a`) incremented the same as a
  melee kill, after the death animation finished (~1-2 seconds later, not instant). So Fire
  is a real, high-damage single-target spell with its own manually-aimed cursor, not an
  environmental/tile effect - the two earlier null-effect tests were simply cursor
  misalignment, not a different mechanism.
- **A possible "fake hole" / invisible walkable tile**: the official booklet warns "What at
  first sight looks like a hole, may actually be an 'invisible tile' that can be walked
  upon. If a Centipede or Tarantula walks above the hole, it could be an invisible tile."
  Not matched to any raw tile value yet. Needs a savestate of a room with such a tile and
  a ground-based monster observed crossing it.
- ~~**Door** (dungeon exit)~~ — confirmed: approaching it and pressing A sets `$c100=12`,
  triggering a fade + corridor-run animation and a results screen with a looping
  per-monster kill list (name/weight/height). The exit tile's raw ID is now also
  identified: `$11` (user-reported, independently corroborated - an `autowalker.py`-found
  `$11` sighting had its quest progress already at 3/3, matching "door appears once the
  objective is met"). Still open: the exact input to dismiss the results screen (nothing
  tried advanced past it), and reconciling this against an earlier, differently-sourced
  test that read a bit-7-set (item-overlay-class) byte at the exit instead of a plain
  terrain byte - see [Dungeon Mechanics](Dungeon-Mechanics) "Dungeon exit" for both.
- ~~**Fairy Cage**~~ — confirmed live end-to-end (gearboy-mcp session, quest 4/level 1, user
  walked through the exact sequence beforehand): stand adjacent to the cage (raw tile `$22`),
  open the item menu, select Kagi (`$14`) and confirm - enters a cursor/effect state
  (`$c125=21`, the same generic state Fire uses) that **takes a real while to resolve**: the
  fairy sprite visibly flies across the screen and off it before control returns, roughly
  4-5 real-time seconds, not an instant transition - trying to act before it finishes just
  gets ignored (confirmed: repeated A presses and direction presses during the flight did
  nothing). Kagi is consumed on use (one key per cage, confirmed - needs a fresh key for the
  next cage). The quest progress counter (`$c16f`) incremented from `0` to `1` the instant
  the animation finished, and the exit door (`$11`) appeared in the same frame - same
  "door spawns on objective met" mechanic as the Monster quest, not Fairy-specific.
- ~~**Ganseki item effect** (fill hole/rock barrier)~~ — resolved and name live-confirmed:
  item `$05`'s item-use menu shows がんせき/Ganseki directly; its handler clears a hole/lava
  overlay flag at the facing cell and writes a replacement tile ID into the room's tile
  grid, exactly matching the booklet's "creates a tile" text. See [Item System](Item-System).
- ~~**Oriru item effect** (place stairs on adjacent tile)~~ — resolved and name
  live-confirmed: item `$04`'s item-use menu shows おりる/Oriru directly (not `$0c` as first
  guessed). Checks current floor is below some max-floor limit, clears any hole/lava
  overlay via the same routine `$05`/Ganseki uses, then writes raw terrain `$10` (confirmed
  Stairs) directly into the room's tile grid, via the same register-provenance as `$05`'s
  confirmed write (traced instruction-by-instruction, see [Item System](Item-System)).
  Explains why `$04` scans for raw tile `$09` specifically - see [Item System](Item-System)
  and the `$09` collision note below.
- ~~What is item `$0c`, now that it's neither Ganseki nor Oriru~~ — **resolved, name
  live-confirmed**: item-use menu shows とぶ/Tobu directly. Opens the same free-moving
  cursor Fire (`$03`) uses, starting at the player's own position; on confirm, if the
  cursor cell is clear and floor-class, teleports the player there (the header-byte-decoded
  destination from the earlier reading was a misread - that byte is the room's own position
  on the floor's room grid, used by `Call_000_2db5_RoomLocalToFloorGlobalPos`'s coordinate conversion, which the warp
  mechanic also uses). A player-aimed in-room teleport, matching the booklet's Tobu ("Fly")
  exactly. See [Item System](Item-System).
- ~~**What is item `$0e`**~~ — resolved and corrected live: not a static "scan all 4
  neighbors" effect after all - it opens its own free-moving aim cursor (`$c125=$0b`,
  starting at the player's own position, moved with the shared direction-offset table),
  and A checks a 2x2 area around the *cursor's current position* against a per-room
  monster-occupancy grid (bank 0 `$2059`, a separate table from the terrain grid at
  `$2047` - confirmed by comparing the two tables' room-base addresses, which never
  match) before funneling into the generic adjacent-monster-hit check (`$c540`=5, bank 1
  `$43af`). Confirmed live: aiming it at an adjacent monster and confirming dealt lethal
  damage in one hit (HP 5→0, slot zeroed) - a cursor-aimed attack effect, not a transform.
  `$0c`'s teleport-destination check reads the same `$2059` grid, not terrain class. Name
  confirmed as **Faigaa**, Fire's 2×2-area sibling ("deals damage to each square in 2×2
  square" vs. Fire's "one square") - per StrategyWiki's gameplay page; the real
  instruction booklet's own item list only separately describes Fire's single-square
  version. See [Item System](Item-System).
- ~~**The "real" two-phase treasure chest**~~ — resolved: it's the same `$d500`
  tile-overlay mechanism after all, the bit 7 meaning was just initially read backwards.
  Bit 7 set = still-closed chest (select with direction + A opens it, revealing the item
  without collecting it); bit 7 clear = item lying exposed (walk onto it + A collects it).
  Gold-pile item types `$10`/`$11` skip the closed-chest step and are found already
  exposed. See [Dungeon Mechanics](Dungeon-Mechanics).

## Monster system ([Monster System](Monster-System))

- ~~**Monster type → stats table**~~ — resolved: the per-class stat table is fully decoded
  (32 classes), and there's no single static type→class table - class and type are both
  supplied directly by the room/quest's own encounter descriptor data at spawn time (see
  [Monster System](Monster-System) "Type -> class resolution"). Crab (`$01`) = class `6`,
  Tarantula (`$03`) = class `3`, the stationary boulder (`$02`) = class `4`, all confirmed
  byte-for-byte against live captures. ~20 StrategyWiki types still unidentified, each
  needing a savestate with a visible, undamaged specimen.
- **What struct offset `$09` actually is**: confirmed from the stat table to generally
  differ from current HP (`$06`), contradicting the old "max HP" assumption. Searched
  statically for every direct reader of this offset in bank 0/1 - found none outside the
  spawn-time bulk copy (the confirmed damage formula only reads offsets `$03`/`$06`). So
  either it's read through a path not yet located, or it's write-only in the traced code.
  Needs a live combat test on a class where it clearly differs from HP, to narrow down what
  it affects (if anything observable).
- ~~**A `$01`-type conflict**~~ — explained: the user confirmed type isn't a reliable
  species indicator (Barokusu and Minotaur both turn up under multiple different type
  bytes), so the HP-8 creature was just a different class reusing type `$01`, not a
  stronger Crab variant. See [Monster System](Monster-System) "Type is not a reliable
  species indicator".
- ~~A possible **real Minotaur**~~ — confirmed: class `19` = Minotaur (user-reported from
  the [Sprite Glossary](Sprite-Glossary)), seen under both type `$01` and type `$03`.
- **Sprite glossary images for classes `4`/`5`/`18`/`19`/`22`**: now identified
  (Barokusu/Skeleton ("Death")/Pester/Minotaur/fog-of-war eye-pair respectively - see
  [Monster System](Monster-System)), but only `$01`/`$02`/`$03` (Crab/Barokusu/Tarantula)
  have a *live, dynamic* confirmation (HP-decrease combat test). The rest are static/visual
  identifications only - a combat test for each would raise confidence further.
- **Why the collision-avoidance code treats class `18`/`19` occupants as non-blocking**: now
  that both are confirmed real monsters (not decoration), the likely explanation is a
  monster-AI movement-pathing allowance rather than "walkable prop" - not traced to its
  actual callers yet. See [Monster System](Monster-System) "What's still open".

## Item system ([Item System](Item-System))

- ~~**Four item type IDs never traced at all**: `$0f`, `$15`, `$16`, `$17`~~ — resolved
  statically: all four `Call_001_5190_ItemUseEffectDispatch` entries point to the same
  address `$525c`, the confirmed shared no-op handler also used by `$10`/`$11` (gold) and
  `$12` - using any of these four items does nothing. This rules them out as "Fly" or
  "transforms a monster", which must be among the IDs with known-but-unnamed behavior
  instead. The item-screen name test backs this up at the display layer too: poking each of
  the four into a slot and opening the item-use menu shows the same generic placeholder icon
  with no readable name text for all of them - consistent with unused/cut IDs. See
  [Item System](Item-System) "Resolved: the remaining dispatch entries are no-ops".
- ~~**`$04`/`$05`/`$08`/`$09`/`$0b`/`$0c`/`$13`/`$20`: known behavior but unconfirmed exact
  name**~~ — live-tested across two sessions (poking each ID into an inventory slot and
  reading its item-use menu name): `$04`/`$05`/`$08`/`$09`/`$0c` all now have their exact
  item-screen name confirmed, settling what had only been strong structural/mechanism
  matches: `$04` = おりる/Oriru, `$05` = がんせき/Ganseki, `$08` = こうげき/Kougeki (atk 5→9 on
  use, matching the booklet's level-scaled attack-buff wording), `$09` = まもり/Mamori (def
  4→8, the booklet's matching defense-buff wording), `$0c` = とぶ/Tobu (the in-room teleport
  effect, matching the booklet's "Fly" description exactly). `$0b` **overturned** - it's a
  Lucky-scaled *heal* (HP += Lucky, clamped to max HP), not a permanent Lucky increase,
  commit site found (`$c51b`=6 selects `$c120` in a 7-entry stat-animation table at bank 1
  `$5de8`); **and settled further: `$0b` turns out to be the exact same effect as
  `$01`/Kaifuku, down to the displayed name** - Kaifuku's own dispatch entry runs the
  identical shared heal-by-Lucky code, selectors 0 (Kaifuku) and 6 (`$0b`) resolve to the
  same stat and the same completion sound in the commit-state tables, and reading both
  items' names off the item-use menu shows the identical かいふく text for both (the wiki's
  older katakana カイフク for `$01` was just this page's own transliteration, not a real
  second form). The only traced difference is `$0b`'s on-screen icon flickering on a
  different frame-counter bit during the animation (`Call_000_1066_CampStatsCommitRedraw`, bank 0 `$1066`) -
  cosmetic, not mechanical. So Kaifuku itself is Lucky-scaled (new fact), and `$0b` is a
  duplicate/leftover item ID, not a distinct item - see [Item System](Item-System); `$13`
  **confirmed live and by name as "Change"** - the real booklet's own text is "Transforms a
  monster in the room" (no "weaker" qualifier - that's a separate StrategyWiki paraphrase,
  not fully borne out by the evidence, see [Item System](Item-System)). Confirming it
  uncovered a loose end: the monster array actually spans the whole floor at once, and
  `$13`'s "room" scoping comes from matching each monster's offset `$01` (previously thought
  to be a species "type", now confirmed to really be a room-of-origin tag, directly proven
  by `$13`'s own removal code indexing a per-room header table with it - see
  [Monster System](Monster-System)) against `$c420` (just the current room number) rather
  than any explicit room-bounds check - confirmed with a live multi-monster, multi-room
  test (`save_004.state`, 5 monsters across 3 rooms: only the 2 belonging to the current
  room changed). The replacement class is a floor-depth-indexed RNG pick (`Call_000_10c3_RollReplacementMonsterClass`
  rolling between two candidates staged from a per-floor table at bank 1 `$794d`), not
  anything to do with `Call_000_2eb6_DispatchByOccupantSizeTier` as first thought (that's an unrelated
  footprint/occupancy-grid cleanup step, not a respawn chooser). Live-tested: Crab
  (class `6`) → Tarantula (class `3`), and separately Minotaur (class `19`) → Tarantula in
  the multi-room test - not an in-place byte edit, the slot is cleared and respawned.
  Whether Tarantula actually counts as "weaker" than Crab/Minotaur by the game's own
  metric isn't confirmed - its HP is higher than Crab's, though it also inflicts Poison -
  which is part of why the real booklet's plainer wording (no "weaker" claim) fits better;
  `$20` **corrected**: not a real item at all - the dispatch table only has 31 entries
  (`$01`-`$1f`); type `$20` is one index past the end and reads Kaifuku's own opcode bytes
  as a bogus target address, landing in unrelated code that happens to execute `inc [hl]`
  on the item's own inventory-slot byte before falling through further (the previously
  observed "self-upgrade into `$21`, no animated effect" was real, but it's a table-overrun
  artifact, not a designed mechanic - see [Item System](Item-System)'s `$20` row for the
  full byte-level trace). `$0e` was resolved and named in an earlier session too (Faigaa).
  Every item ID this project has traced the use-dispatch behavior for now has its exact
  item-screen name settled as well. See [Item System](Item-System).
- ~~**Item `$06` may not actually be an attack buff**~~ — resolved and live-confirmed this
  session: `$06` is a permanent **+1 Lucky**, applied automatically on pickup (bank 1
  `$52e7`, dispatched via `$50ac`, not `Call_001_5190_ItemUseEffectDispatch`), not an
  attack buff. The earlier inventory-poke-and-use-via-menu test found nothing because
  `$06` never goes through that menu at all - it's caught by the pickup-popup-dismiss
  dispatcher instead. Confirmed via a real floor pickup (item placed on an exposed floor
  tile in `save_006.state`, walked onto, collected, popup dismissed with A): `$c123`
  climbed from `4` to `5` and held, through the same `$c125=14` animated-commit state
  `$0b`/`$12` use. This makes `$08` the better fit for "Kougeki" (temporary attack
  increase), and moves the old "Lucky (+1 Lucky)" candidate name from `$0b` to `$06`. See
  [Item System](Item-System).
- **Still fully unidentified**: Gold (no slot - see `$10`/`$11` in
  [Dungeon Mechanics](Dungeon-Mechanics) for the likely actual candidates).
- **Raw tile `$22`**: statically deduced to be the Fairy Cage (item `$14`/Kagi's effect
  code scans for it) - needs a Fairy-quest savestate with a visible cage to confirm.
- ~~**Sword/shield bonus actually applied in combat**~~ — confirmed live (gearboy-mcp
  session): picking up Mahou no Ken (`$18`, Sword +1) auto-equipped it (no separate equip
  step observed) and immediately set attack bonus byte `$c12d=1`, with effective attack
  `$c129` reading `5` = base `wPlayerAttack` (`4`) + `1`, matching the character sheet's
  displayed ATK going from 4 to 5. A full combat-damage comparison (with vs. without the
  sword) wasn't run this session, but the bonus byte chain itself is now live-verified end
  to end from pickup to the effective-stat calculation in
  [Combat System](Combat-System) "The damage formula".

## Loose ends

- ~~**Stairs missing in the Monster-quest test room (quest 1, level 1)**~~ — explained by a
  second, independent playthrough (gearboy-mcp session): the room has no stairs because its
  floor-transition tile is a **Warp** (`$20`) instead, in the exact grid position a stairs
  tile occupies in the equivalent room template one floor up. Still open whether this is
  specific to quest 1/level 1 or a more general "some rooms warp instead of stairs" pattern.
- **Secret passages in the same test room**: searched, not found — possibly the same
  room-specific anomaly. Worth retrying in a different dungeon/quest type.
- ~~**Ambiguous labels in `bank_002.asm`** (`jr_002_6e0d`, `jr_002_6e39`)~~ — resolved
  statically: both are pure disassembly artifacts, not reachable code. Every reference to
  either label is itself another `jr` instruction inside the same byte range
  (`$6d19`-`$6e6b`); nothing outside that range ever calls or jumps in. That whole range
  shows the classic signature of raw data mis-decoded as Z80 opcodes (endlessly repeating
  register-pair ops like `ld l,c`/`xor d`/`ld a,[bc]`), running right up to the already
  -confirmed real quest-objective table at `$6e10`. See [Quest System](Quest-System).
- ~~**Game Over trigger #3's game state**~~ — resolved statically: it's main dispatcher
  state `$c100 = 11`, found by reading the inline `rst RST_00` jump table at bank 0 `$0af8`
  directly from the ROM bytes (entry 11 = `$0d4c`'s handler at `$0d48`). The handler looks
  like part of the stairs-down/corridor-run floor-transition animation cluster (states
  `4`, `8`-`12`), so this is likely a defensive fallback rather than a distinct timed death
  cause. Still open: no literal store ever sets `$c100` to `11`, so how/when the dispatcher
  actually enters this state wasn't found — would need a savestate shortly before this
  Game Over to trace live. See [Player Death and Game Over](Player-Death-and-Game-Over).
- ~~**Quest type 3/4 (Orb/Fairy) objective addresses**~~ — confirmed live: an autowalker-
  found Orb-quest savestate showed `$c16d=1` matching its confirmation scroll text ("search
  for 1 orb"), and a Fairy-quest savestate showed `$c170=1` matching its "0/1" HUD readout.
  See [Quest System](Quest-System).
- ~~**The actual code that writes the resolved quest target into `$c16b`/`$c16d`/`$c16e`/
  `$c170` at quest start**~~ — fully resolved live (gearboy-mcp session, write-breakpoints on
  all four addresses, re-firing live on every quest-select screen change): bank 0
  `$1044`-`$1045` (`LD A,(HL)` / `LD (DE),A`, reached from `Call_000_05de_GameStateUpdate` → `$0834` →
  `$1034`). Both operands come from one indirect lookup: `$1034` switches to ROM bank 2 and
  indexes a 4-byte-per-type header at `$6dfc`+`4*type` (bank 2, `$6e00`-`$6e0f`) whose entry
  directly supplies `DE` (the WRAM target address, read as the entry's first 2 bytes) *and*,
  after one more dereference, `HL` (a pointer one byte before the matching per-type value
  table `$6e10`/`$6e1a`/`$6e24`/`$6e2e` - the same "store pointer-1" trick as
  `BaseStatsByLevel`); the quest level then indexes into that value table for the final
  byte. See [Quest System](Quest-System) for the full trace including the raw header bytes.
  **All four quest types confirmed live** at level 1, matching the value table and the
  confirmation-scroll text exactly in every case: Monster → `$c16b`=`03`, Gold → `$c16e`=`02`,
  Orb → `$c16d`=`01`, Fairy → `$c170`=`01`.
- ~~**A second, independent per-floor "bonus feature" system** (`$c271`-`$c27a`)~~ — resolved:
  it's a guaranteed-item "bonus slot" roll, confirmed live end-to-end without needing a
  floor-generation-time capture (the reader, `Call_001_759c_CheckAIn10ByteRange`, scans *downward* from `$c27b`,
  which is why a literal-address grep for `$c272`-`$c27a` never found it). One of 10 fixed
  items (Orb, four Sword/Shield tiers, or Kagi) is guaranteed to appear somewhere on the
  floor, as a normal closed chest (or bare floor item for Gold's `$10` default and Kagi) -
  see [Dungeon Mechanics](Dungeon-Mechanics) "A per-floor guaranteed-item 'bonus slot' roll".
