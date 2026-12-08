# Known Disassembly Artifacts

Because mgbdis disassembles the ROM linearly, it also decodes data bytes as Z80
instructions, so inline jump tables placed directly after a computed jump appear as
bogus code in the listing. The detection rule is structural: `rst RST_00` is by project
convention always a computed-jump trampoline, so no fallthrough execution is possible and
every byte following it is guaranteed to be table data rather than instructions - but the
table's actual *length* still needs figuring out, and that turned out to need two
different techniques (see "Methodology and limitations" below). This is not a new finding
about individual game mechanics but a tooling inventory: it records where the current
disassembly is known to be wrong, primarily to warn future disassembly work away from
these regions so they get annotated as data instead of being "fixed" as code during
routine cleanup. Regenerate the list with `tools/find_misdecoded_regions.py` after any
structural change to the disassembly rather than editing it by hand - it self-tests
against five hand-verified cases below and checks that no two reported regions overlap on
every run, refusing to print a scan if either check fails.

## Results

Across all eight ROM banks, `rst RST_00` occurs 291 times. Only 87 of those resolve to a
table size the script can actually stand behind:

| Confidence | Regions | Bytes | What it means |
|---|---|---|---|
| Mask-bound | 23 | 196 | The preceding instruction is `and $NN`, so the dispatch index can only be one of NN+1 values - an upper bound on entry count, confirmed against the forward decode (see below) rather than taken at face value, since the real table can end earlier. |
| Forward-resolved | 64 | 768 | No mask available; the table's own decoded entries point at exactly where it ends (works when handlers are laid out right after the table). |
| **High-confidence total** | **87** | **964** | |
| Unresolved (needs manual review) | 204 | - | No decoded word ever looked like a plausible address at all - the scan stops at the very first byte in 177 of these 204 cases. Overwhelmingly concentrated in banks 2, 4, 5, 6, 7 (179 of 204) - those banks are mostly non-code data (graphics/sound/level data), so most of their `$c7` bytes are coincidental data, not real `rst RST_00` trampolines in the first place. |

Per-bank breakdown (high-confidence only):

| Bank | Regions | Bytes |
|---|---|---|
| `bank_000` | 28 | 292 |
| `bank_001` | 58 | 664 |
| `bank_002` | 0 | 0 |
| `bank_003` | 1 | 8 |
| `bank_004`-`bank_007` | 0 | 0 |
| **Total** | **87** | **964** |

Three regions were already identified and documented individually, by hand, before this
scan existed: the quest-target-write dispatch at bank 1 `$6199` (see
[Quest System](Quest-System)), the item-use effect dispatch at bank 1 `$519c` (see
[Item System](Item-System)), and the `$c540` effect-subtype dispatch at bank 1 `$4128`
(also [Item System](Item-System)). All three resolve cleanly and are part of the 87.

## Methodology and limitations

The first version of this scanner used mgbdis's own bogus instruction boundaries
(stopping at the next address carrying an externally-referenced label, capped at 32
"instructions") to guess where a table ends. That approach got 2 of the 3 hand-verified
cases *wrong* - it cut `$519c`'s real 31-entry table short at the 32-instruction cap, and
mislabeled real code right after `$6199`'s 5-entry table as more garbage. The current
version decodes the table directly as little-endian 16-bit words instead.

Two decoding strategies are used together:

1. **Forward-pointer decode.** The script tracks the smallest in-range, forward-pointing
   address among the decoded words and stops once its scan position reaches it (correct
   when handlers are laid out directly after the table, true for all hand-verified
   cases), *and* stops immediately at the first word that doesn't look like a plausible
   address at all, even after a plausible-looking target has already been found earlier.
   That second part matters: without it, one lucky-looking early word can make the scan
   blow straight through the table's real end and into whatever comes next (real code,
   or another table's own entries) before anything stops it.
2. **Mask bound.** If the instruction right before `rst RST_00` is `and $NN`, the
   dispatch index is provably limited to NN+1 values, capping the table at that many
   entries - but only as an upper bound: bank 1 `$5c3e`'s `and $07` allows 8 values, yet
   the real table has only 4 entries before genuine code resumes, so the script always
   takes the *smaller* of the mask cap and the forward-decode stop, not the mask alone.

Two bugs were found and fixed while building this, both from the same root cause (the
implausible-word check only firing while no target had been found yet):

- **Mislabeled real code as data.** Before the "stop even after finding a target" fix,
  `$5c3e`'s `and $07` table was reported as a flat 8-entry (16-byte) block, which silently
  swallowed 8 bytes of genuine code (`Call_001_5c47`). The mask alone can't catch this -
  it only says "at most 8", not "exactly 4".
- **Overlapping regions, double-counted.** Three reported regions fully contained another
  reported region inside their own byte range (e.g. bank 1 `$6810`'s table ran straight
  through `$6822`'s own `rst RST_00` byte without stopping). The same fix resolved all
  three, since the inner table's own `$c7` byte is itself part of an out-of-range address
  word (its high byte) that the containing table's decode now correctly stops at.

A third, unrelated failure mode confirmed while building this: bank 1 `$4875` is a real
4-entry `and $03` table, but forward-decoding alone (before the mask bound existed)
stretched it to 88 bytes because some unrelated later word happened to look like a
plausible address. This - plus the dense run of 15+ small (8-16 byte) `and $NN`-masked
tables back-to-back in bank 1 around `$7a76`-`$7fa5`, which an earlier version of this
script merged into a single oversized blob - is why the mask bound takes priority over a
bare forward decode whenever one is available.

A fourth, broader heuristic was also tried (flagging labels only ever referenced from
nearby code, preceded by an unconditional `ret`/`jp`/`jr`) but produced ~550 hits, mostly
ordinary local helper routines and shared branch tails rather than real data - being
called from only one nearby place is completely normal for small subroutines, so this
signal isn't selective enough on its own, and it isn't included in the script.

Treat the 87 high-confidence regions as a strong starting point for manual review, not as
ground truth to blindly convert to `db` statements - and treat the 204 unresolved sites as
exactly that: open questions, not findings. Two bank 0 regions have now also been checked
by hand beyond the 3 already-known cases, and turned out to chain together:

- The 12-entry table at `$05f4`-`$060c` (dispatch site bank 0 `$05f3`), reached from
  `Call_000_05de` with the index taken straight from `[$c008]` (a per-object state
  counter, untouched by the `cp $03` branch right before the dispatch). All 12 decoded
  targets land on real, labeled instruction starts - 11 of them begin identically with
  `ld a, [$c009]`.
- One of those 12 targets, `$0a48`, itself reloads `[$c009]` and dispatches through a
  second table, the 11-entry one at `$0a4c`-`$0a62` (dispatch site `$0a4b`). All 11
  decoded targets land on real, labeled instruction starts too, mostly `call
  Call_000_2f7c`.

`$0a48` landing exactly on one of `$05f3`'s own targets is a strong cross-check: it means
these two tables are a genuine nested state/sub-state dispatch (`[$c008]` picks a state,
one of its handlers reloads `[$c009]` for a sub-state), not two coincidentally-overlapping
false positives.

All 21 of bank 1's masked tables in the dense `$79ab`-`$7fa5` run (listed above) were also
spot-checked the same way, decoding their raw target words directly rather than trusting
mgbdis's own instruction grouping - every target lands on a real instruction start. Many
reuse the same handful of handler addresses in different orders (e.g. `$45b0`/`$45be`/
`$45cc`/`$45da` across several 4-entry tables), consistent with small per-direction
dispatches (4 entries = 4 facings) rather than coincidental decodes.

A broader pass then checked every decoded target across all 87 regions against whether an
"`; $XXXX:`" comment exists at that address anywhere in the file - a cheap but imprecise
proxy, since mgbdis emits one of those on every byte, including bytes buried inside
still-undetected data. 16 regions came back flagged by that proxy; hand-checking all 16
against the *raw bytes* at the flagged address (not mgbdis's own, often locally
mis-grouped, instruction boundary) showed every single one was a false alarm, for one of
two reasons:

- The flagged target is exactly the table's own end address - which, by construction (see
  `decode_table_end` above), is itself frequently the second byte of whatever bogus
  multi-byte instruction mgbdis grouped the table's own last data word into, so no
  standalone `; $XXXX:` line exists for it even though real code starts there.
- The flagged target lands on a real instruction that mgbdis never auto-labelled
  (`Call_000_xxxx`), because the only thing calling it was this table, which mgbdis itself
  misdecoded as garbage. Decoding the raw bytes at the target address by hand always
  produced a sensible instruction (e.g. bank 0 `$6129`'s table points at `$6150`, which
  looks unlabelled because mgbdis's bogus decode swallowed it into the operand of a fake
  `add sp, -$33` two bytes earlier - the real byte there is `$fa`, i.e. `ld a, [$c031]`, a
  perfectly ordinary WRAM read matching the style of every other handler nearby).

That raw-byte-decode technique was then generalized into a one-off script covering every
one of the 87 regions, not just the 16 flagged ones: for each decoded target, check
whether it's already one of mgbdis's own reported instruction starts (trivially fine),
exactly the table's own end (the expected self-reference case above), or - if neither -
manually decode instructions forward from it using a hand-written GB opcode-length table
(all 256 primary opcodes, `$CB`-prefixed treated as a fixed 2 bytes, the handful of
opcodes undefined on GB flagged as invalid) until it re-syncs with one of mgbdis's own
reported boundaries, or hits an invalid opcode first (a genuine failure). Across all 87
regions' decoded targets, only one needed more than a single extra instruction to
re-sync - the same `$6129`/`$6150` case above, which takes two hops (`ld a, [$c031]` then
`or a`) before landing exactly on mgbdis's own `$6154` boundary - and none hit an invalid
opcode.

**Net result: all 87 of the 87 high-confidence regions have now been checked this way,
with zero failures.** That is not the same as the deeper, by-hand review done for the 23
regions singled out above (tracing what the index register actually holds, confirming
handlers make sense as a group, cross-checking against other known tables) - it only
confirms that every decoded target is a real, addressable instruction rather than noise -
but combined with the self-test, the overlap check, and the 23 deeper manual reviews, it's
a strong basis for treating the 87 as reliable. The 204 unresolved sites remain open
questions, not findings.
