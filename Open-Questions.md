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
  The `Call_000_3772`/`$0f` "hole-jump icon" hypothesis was a dead end - no such tile exists
  in the tested room; what the community calls "a hole" is this same crack tile. See
  [Dungeon Mechanics](Dungeon-Mechanics). Still open: the exact code that detects the fast
  double-press and triggers the 2-tile jump.
- ~~**"?" secret-wall warning icon**~~ — confirmed, and the `Call_000_2f48`/`$09` hypothesis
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
  confirmed live". Two neighboring values (`$15`, `$19`) in the same tile field are very
  likely also Lava but untested individually.
- **Candidate Bridge deck tiles `$16`/`$17`** (and `$15`'s exact role): resolved that `$1b`
  is the bridge's pillar/pier graphic (user-clarified - sits in the lava, directly below a
  deck tile, not walkable itself; see [Dungeon Mechanics](Dungeon-Mechanics) "Lava"). Still
  open: which of `$15`/`$16`/`$17` is the actual walkable deck vs. more pillar/support art -
  every direct path from the one tested savestate's spawn crosses `$1b` first, so none of
  these have been individually movement-tested yet. Needs a different savestate/room, or a
  way to approach from the opposite side, to test them without dying on `$1b` first.
- **`$18`/`$1e` (pillar-looking tiles)**: movement test was inconclusive - an adjacent
  monster's attack-targeting state corrupted the position reading mid-test (see
  [Dungeon Mechanics](Dungeon-Mechanics) "`$c125` movement-substates", state `22`). Needs a
  retest in a room with no monster nearby.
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
- ~~Candidate secret-passage transition tile `$25`~~ — tested and ruled out: let the
  `$c125=23` countdown in that savestate run to completion, and the cell never changed
  from `$25` (`$c20f` was `0` throughout - no passage was actually pending in that room).
  `$25`'s real meaning is back to unidentified, and now so is why state 23 was entered
  there at all with a "?" bubble showing but nothing to reveal. See
  [Dungeon Mechanics](Dungeon-Mechanics) terrain-ID table.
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
- ~~**Ganseki item effect** (fill hole/rock barrier)~~ — matched statically to item `$05`:
  its handler clears a hole/lava overlay flag at the facing cell and writes a replacement
  tile ID into the room's tile grid, exactly matching the booklet's "creates a tile" text.
  See [Item System](Item-System) "Partially understood" table. Still needs a live
  savestate (standing next to a hole with `$05` in inventory) to confirm end-to-end, but the
  static mechanism match is strong.
- ~~**Oriru item effect** (place stairs on adjacent tile)~~ — matched statically to item
  `$04` (not `$0c` as first guessed): checks current floor is below some max-floor limit,
  clears any hole/lava overlay via the same routine `$05`/Ganseki uses, then writes raw
  terrain `$10` (confirmed Stairs) directly into the room's tile grid, via the same
  register-provenance as `$05`'s confirmed write (traced instruction-by-instruction, see
  [Item System](Item-System)). Explains why `$04` scans for raw tile `$09` specifically -
  see [Item System](Item-System) and the `$09` collision note below. Still needs a live
  savestate to confirm end-to-end.
- **What is item `$0c`, now that it's neither Ganseki nor Oriru**: teleports the player to a
  position decoded from the current room's own `$206b` header (offset `$0e`), gated on the
  facing cell being clear and floor-class. No tile-grid write found. Closest booklet match is
  Tobu ("Fly"), but the destination isn't random/anywhere-in-room, it's a fixed per-room slot
  - doesn't cleanly fit either description. See [Item System](Item-System).
- **What is item `$0e`, now that it's not Oriru either**: examines all 4 neighbors for
  terrain class `>1`, then funnels into the same generic adjacent-monster-hit check ordinary
  combat uses (traced the `$c540`=5 sub-handler at bank 1 `$43af`) - reads as an
  auto-targeted attack effect, not "transforms a monster". See [Item System](Item-System).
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
  instead. See [Item System](Item-System) "Resolved: the remaining dispatch entries are
  no-ops".
- **~7 item type IDs with known behavior but unconfirmed exact name**: `$04`/`$05`/`$08`/
  `$09`/`$0b`/`$0c`/`$0e`/`$13`/`$20` (see [Item System](Item-System) "Partially understood"
  for what each one's code actually does - a real master dispatch table was found at
  `Call_001_5190_ItemUseEffectDispatch`, bank 1 `$5190`). `$14` = Kagi is a confident static
  deduction from that same table but still not live-confirmed. `$13` and `$20` are now also
  fully traced statically: `$13` scans all 36 monster slots for a type match against
  `$c420` and decrements a per-room/per-type counter for each hit (plausible repel/banish
  effect); `$20` **increments its own inventory slot in place** (turning it into the
  never-otherwise-seen item `$21`) and then scans the room's tiles for something before
  showing a visual effect - unusually, it's not a normal "use and consume" item at all. For
  each: a savestate with that specific item in inventory (`wInventory`, `$c140`-`$c147`),
  then use it and watch what actually happens on screen.
- **Still fully unidentified**: Tobu (warp), Gold (no slot - see `$10`/`$11` in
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
- **The actual code that writes the resolved quest target into `$c16b`/`$c16d`/`$c16e`/
  `$c170` at quest start**: searched further and ruled out two more false leads. First, a
  literal `$6e1c` operand in bank 0 that turned out to belong to a sound-engine routine with
  bank 4 paged in, unrelated to the bank 2 quest table. Second - and more substantial -
  `Call_001_6169` (bank 1 `$6169`), the only place that loads these four addresses into `de`
  at all (via a per-quest-type `rst RST_00` jump table), was fully traced and turns out to
  only *read* them to build the initial HUD digit tiles, not write them - see
  [Quest System](Quest-System) "One promising lead ruled out". Still not found - these four
  addresses are never written via a literal store anywhere in bank 0/1, only ever read (for
  HUD display). Must happen through a fully computed/indirect write not yet isolated, and
  apparently not through `Call_001_6169` either. Needs a savestate right at quest start with
  a memory-write watchpoint on these four addresses.
  **Static search now exhausted further:** grepped every one of the 8 ROM banks for any
  literal operand matching `$c16b`/`$c16d`/`$c16e`/`$c170` (the targets) or
  `$6e00`/`$6e10`/`$6e1a`/`$6e24`/`$6e2e` (the bank 2 header/tables themselves) - the only
  hits anywhere are the already-known `Call_001_6169` read-only path. The RST-table scanner
  (`tools/find_misdecoded_regions.py`) doesn't flag that bank 2 region as a dispatch site
  either, and the handful of `Call_000_04b7` (bank 2 switch) callers that land near
  `$6d00`-`$6fff` all resolve to the unrelated item-pool/weight-template tables (`$6d4e`,
  `$6da6`). So the write genuinely isn't reachable through any literal address anywhere in
  the disassembly - it must be a fully runtime-computed destination, meaning this is now a
  live-watchpoint-only question, not a remaining static-analysis gap.
- **A second, independent per-floor "bonus feature" system** (`$c271`-`$c27a`, distinct from
  the known `$c300` object table): found and structurally traced (see
  [Dungeon Mechanics](Dungeon-Mechanics) "A second, separate per-floor 'bonus feature'
  roll"), but what it actually controls in-game is unconfirmed - nothing reads
  `$c272`-`$c27a` back via a literal address. Needs a savestate at floor generation with
  `$c271`-`$c27a` and the bank 3 `$5655` per-quest/floor template dumped.
