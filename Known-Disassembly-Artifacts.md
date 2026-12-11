# Known Disassembly Artifacts

Because mgbdis disassembles the ROM linearly, it also decodes data bytes as Z80
instructions, so inline jump tables placed directly after a computed jump appear as
bogus code in the listing. The detection rule is structural: `rst RST_00` is by project
convention always a computed-jump trampoline, so no fallthrough execution is possible and
every byte following it is guaranteed to be table data rather than instructions - but the
table's actual *length* still needs figuring out, and that turned out to need four
different techniques (see "Methodology and limitations" below). This is not a new finding
about individual game mechanics but a tooling inventory: it records where the current
disassembly is known to be wrong, primarily to warn future disassembly work away from
these regions so they get annotated as data instead of being "fixed" as code during
routine cleanup. Regenerate the list with `tools/find_misdecoded_regions.py` after any
structural change to the disassembly rather than editing it by hand - it self-tests
against hand-verified cases below and checks that no two reported regions overlap on
every run, refusing to print a scan if either check fails.

## Results

Across all eight ROM banks, `rst RST_00` occurs 291 times. 103 of those resolve to a
table size the script can actually stand behind:

| Confidence | Regions | Bytes | What it means |
|---|---|---|---|
| Mask-bound | 25 | 212 | The preceding instruction is `and $NN`, so the dispatch index can only be one of NN+1 values - an upper bound on entry count, confirmed against the forward decode (see below) rather than taken at face value, since the real table can end earlier. Also matches when exactly one `A`-preserving instruction (`pop bc`/`pop de`/`pop hl`, or a plain store of `A` to memory) sits between the `and $NN` and the `rst RST_00` - see "Methodology and limitations" below. |
| Forward-resolved | 63 | 760 | No mask available; the table's own decoded entries point at exactly where it ends (works when handlers are laid out right after the table). |
| State-signal-resolved | 13 | 178 | No mask, and the forward decode above never lands on a confirmed boundary either; the instruction right before `rst RST_00` is `ld a, [$cNNN]` (this project's other hard, unambiguous dispatch-on-a-known-state-variable convention), and every decoded target re-syncs with mgbdis's own reported instruction boundaries within at most two hand-decoded instructions - see "Methodology and limitations" below. |
| Label-boundary-resolved | 2 | 16 | No mask, no state signal; a strict exact-instruction-boundary walk of 2+ sufficiently distinct entries lands exactly on an address mgbdis gave its own externally-referenced label (`call`/`jp`/`jr`-targeted from elsewhere in the file) - independent proof real code resumes there. See "Methodology and limitations" below. |
| **High-confidence total** | **103** | **1166** | |
| Contained (not an independent site) | 1 | - | This rst site's own address falls *inside* another rst site's already-resolved table - it's a data byte that happens to equal `RST_00`'s opcode (`$c7`), not a second trampoline, so it isn't a real open question at all. Not counted in the total above (its bytes are already counted by the table containing it) and no longer counted as unresolved either - see "Methodology and limitations" below. |
| Unresolved, all individually hand-verified as garbage | 187 | - | No decoded word ever looked like a plausible address at all, and neither the state-signal nor the label-boundary strategy could confirm a boundary either. 104 of these 187 sit within 12 bytes of an mgbdis-reported invalid-opcode (`db $NN`) marker; the remaining 83 don't. Both subsets (104 + 83 = 187) have since been read by hand in full, not just by heuristic or LLM triage - see "Methodology and limitations" below for the full history. |

Per-bank breakdown (high-confidence only):

| Bank | Regions | Bytes |
|---|---|---|
| `bank_000` | 39 | 446 |
| `bank_001` | 63 | 712 |
| `bank_002` | 0 | 0 |
| `bank_003` | 1 | 8 |
| `bank_004`-`bank_007` | 0 | 0 |
| **Total** | **103** | **1166** |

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
  swallowed 8 bytes of genuine code (`Call_001_5c47_StageDefenderDefenseStat`). The mask alone can't catch this -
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
  `Call_000_05de_GameStateUpdate` with the index taken straight from `[$c008]` (a per-object state
  counter, untouched by the `cp $03` branch right before the dispatch). All 12 decoded
  targets land on real, labeled instruction starts - 11 of them begin identically with
  `ld a, [$c009]`.
- One of those 12 targets, `$0a48`, itself reloads `[$c009]` and dispatches through a
  second table, the 11-entry one at `$0a4c`-`$0a62` (dispatch site `$0a4b`). All 11
  decoded targets land on real, labeled instruction starts too, mostly `call
  Call_000_2f7c_CopyBufferByFlag`.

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
a strong basis for treating the 87 as reliable.

### A third strategy: resyncing from the `ld a, [$cNNN]` dispatch signal

The 204 originally-unresolved sites were then revisited with a specific question: for how
many of them does the instruction right before `rst RST_00` read a known state variable
(`ld a, [$cNNN]`) - this project's other hard, unambiguous "this is a real dispatch"
convention, just as solid as the `and $NN` mask, independently confirmed throughout this
wiki for `$c100`, `$c125`, `$c126`, `$c512`, etc.? 11 sites matched. Decoding their raw
target words and checking each one against mgbdis's own reported instruction boundaries
(directly, or after hand-decoding up to two instructions forward using the same GB
opcode-length table from above) confirmed all 11 as real tables, plus one more
(bank 0 `$22ff`, on `$c107`) found the same way once the search was generalized from "has
the exact `ld a, [$cNNN]` signal" to "any site this strict" - 13 in total, now folded into
`find_misdecoded_regions.py` as a third resolution strategy (`resync_prefix_end`).

This replaced an earlier, more permissive first attempt that is worth recording as a
cautionary tale: naively trusting *any* site where a forward-pointing target was found but
never reached by the every-other-byte scan cursor (the same odd-byte-offset wrinkle that
affects these `ld a, [$cNNN]` tables) "resolved" 22 sites instead of 13 - but 10 of those
were false positives (coincidental `$c7` bytes inside unrelated, already-nonsensical data,
most sitting right next to an mgbdis `db $NN` invalid-opcode marker: bank 1 `$789e`, bank 2
`$5c95`, bank 3's `$6f62`/`$6f68`/`$6f74`/`$6fa1`, bank 4's `$4c8b`/`$6799`/`$7254`, bank 5
`$4b02`), and even among the 11 genuine ones, the naive version's own reported boundary was
wrong (2-4 bytes too long - one phantom extra table entry) for three of them: `$33d8`,
`$33f8`, and `$3bbd`, all `$c126`/`$c512`-keyed tables sitting in a densely-packed run where
an early table entry's word coincidentally looked like a plausible address further out.
Gating the whole thing on the explicit `ld a, [$cNNN]` signal, and replacing "trust the
first forward-pointing word" with "walk forward only while every entry's target actually
re-syncs with a real mgbdis boundary", fixed both problems at once and is what shipped as
`resync_prefix_end`. Concretely, for `$33d8`/`$33f8`/`$3bbd`, the naive scan's reported end
landed 2-4 bytes into the *next* real instruction after the table (in two of the three
cases, literally the `ld a, [$cXXX]` setup for an adjacent, separately-dispatched table) -
decoding that address by hand each time showed real, sensible code resuming exactly where
the stricter walk now says it does.

The 191 sites still unresolved after all three strategies were spot-checked for a cheap
corroborating signal: is there an mgbdis-reported invalid opcode (`db $NN` - genuinely
undefined on GB, so unambiguous proof mgbdis is looking at non-code bytes) within 12 bytes
either side? 105 of 191 (55%) are - meaning their `$c7` byte is very likely just one more
coincidental value inside a data blob (graphics/sound/level data) that's already visibly
not code by this independent signal, not a real trampoline that strategy 3 failed to
catch. The remaining 86 had no such nearby corroboration either way.

### OpenRouter-assisted triage of the 86 remaining open sites

Those 86 were run through `tools/openrouter_assist.py` one at a time (raw byte context,
~50 bytes either side of the `rst RST_00`), asking for a GARBAGE/TABLE/UNCLEAR verdict per
the same structural criteria documented above. This is explicitly a triage pass, not a
source of fact: every verdict was then checked by hand against `mg_starts` before being
trusted, the same way every strategy above already is. Result: 81 GARBAGE (not
individually re-verified - the batch stayed a triage signal, not a finding, for these),
and 3 TABLE verdicts, which manual verification split three ways:

- **bank_001 `$789e`** - false positive, and the *same* one already caught and rejected by
  the naive strategy-3 attempt above. Its 28 decoded "entries" are overwhelmingly the same
  repeated value (`$795d`, 24 of 28 times) - the tell that distinguishes this from a real
  table even though several of those repeated values happen to coincidentally land on real
  instruction starts (so simple "does this resync?" checks alone aren't enough; a real
  table's entries are supposed to be meaningfully distinct per dispatch index).
- **bank_001 `$7a19`** - initially rejected here, then corrected (see the next section
  below) once the actual function structure made clear it's real.
- **bank_001 `$79bd`** - confirmed real. `and $03` / `pop hl` / `rst RST_00`: the `pop hl`
  provably doesn't touch `A`, so the mask bound (4 entries) still applies even though it's
  not the instruction immediately before the `rst`. Its 4 entries point backward to
  earlier call-stub code (`$4860`/`$487e`/`$4896`/`$48ae`, matching real `Call_001_48e3_CheckMonsterAtOffsetPosition`-
  style instruction starts exactly), which is why the forward-pointer heuristic couldn't
  confirm it on its own. Folded into the scanner's mask-bound check as a one-instruction
  lookback restricted to a short safelist of `A`-preserving instructions (see
  `find_misdecoded_regions.py`'s `A_PRESERVING_RE`) - this is what moved the
  high-confidence total from 100/1142 to 101/1150 bytes above.

Net lesson: the OpenRouter pass was useful exactly as a cheap first filter to avoid hand-
reading all 86 contexts, but its positive ("TABLE") verdicts needed the same manual
`mg_starts`/entry-distinctness verification as every other strategy here before being
trusted - and even that manual verification got one of the three wrong on the first pass
(see below).

### A fourth strategy, and a self-correction: `$7a19`/`$7a22`

A second OpenRouter batch was run over the 85 still-open sites (86 minus `$79bd`) for a
second opinion; 88 of 89 came back GARBAGE, and exactly one came back TABLE: bank_001
`$7a22` - the same site right after the already-rejected `$7a19`. Reading its actual
function context (not just the raw bytes) settled both at once: mgbdis's listing has
`Jump_001_7a19_RstJumpTableTrampoline`/`jr_001_7a19` as a real label, reached by a `jr` and a `jp` from elsewhere
in the file; its table (4 entries: `$45be`/`$45b0`/`$45cc`/`$45da`) ends exactly at
`Call_001_7a22_RstJumpTableTrampoline`, which is itself `call`ed once from `$79f7`. `Call_001_7a22_RstJumpTableTrampoline`'s entire body
is a single-byte `rst RST_00` - a reusable dispatch *stub*, called with a pre-set `A` the
way `Call_001_7a22_RstJumpTableTrampoline` is - and its own table (4 entries: `$45ef`/`$45e8`/`$45f6`/`$45fd`)
ends exactly at `Call_001_7a2b_CheckC241SpecialOrC242Nonzero`, which is `call`ed four separate times from elsewhere.
Both boundaries are proven by mgbdis's own call graph, not by guesswork - which means the
earlier verdict rejecting `$7a19` (because the bytes right after its table didn't look
like sensible code) was simply wrong: those bytes are `Call_001_7a22_RstJumpTableTrampoline`'s *own* one-byte
body plus its table, not nonsense, and I'd stopped looking one table too early.

This is strong enough, and general enough, to be worth a fourth scanner strategy
(`label_boundary_resync`): walk forward requiring every entry to land on an *exact*
`mg_starts` address (no 2-hop fallback, since there's no explicit dispatch signal to gate
on here), and stop - even if a coincidentally-valid word would let the walk continue
further, which it does here by one more entry (`$41fa` also happens to be a real
instruction start elsewhere in the bank) - the moment the address right after an entry is
itself an externally-referenced label. A degenerate-repeat guard (reject if any single
entry value makes up more than half of all decoded entries) keeps this from re-catching
the `$789e` false positive above. Across the whole ROM this only ever fires for these two
sites - a small win in volume, but both are about as solidly proven as any mask-bound
table, and it moved the high-confidence total from 101/1150 to 103/1166 bytes above.

The remaining 84 open sites (85 minus `$7a19`) stay open questions, not findings.

### Spot-checking the "near a `db $NN` marker" heuristic itself

The 55%-near-garbage-marker figure above is itself only a heuristic, so a sample of it was
hand-verified rather than taken on faith: a diverse spread of 12 sites, chosen across six
different banks (`$416d`/`$4b66`/`$59fa` in bank 2, `$4040` in bank 3, `$5fd2`/`$621a`/
`$7069` in bank 4, `$5026` in bank 5, `$43ec`/`$6d66` in bank 6, `$578d`/`$7f94` in bank 7),
were read by hand the same way as every confirmed finding above. All 12 show the same
tell: dense runs of other `db $NN` invalid-opcode markers and/or clustered unrelated `rst`
opcodes nearby, short repeating byte patterns (e.g. `ld b, c` / `ld b, d` alternating for
many bytes straight), or both - none decode to a plausible small number of distinct,
in-range table entries followed by code that resumes making sense, the structural bar every
confirmed table above clears. Combined with 4 sites in this same "near a marker" group that
were already independently confirmed as false positives while building strategy 3 above
(`$4c8b`, `$6799`, `$7254`, `$4b02`), that's 16 of the then-105 (~15%) directly
hand-verified as garbage with zero counterexamples found at the time - reasonable empirical
support for trusting the heuristic on the rest, though it remains a heuristic, not a
per-site proof, for the others.

One real counterexample has since turned up, though: `$7a22` (see the fourth-strategy
section above) sat only 7 bytes from a `db $fd` marker at `$7a29` and would have been
bucketed as "probably garbage" by this same heuristic - but it's a confirmed real
dispatch stub. The marker there belongs to an *adjacent*, genuinely non-code region, not
to `$7a22`'s own table; proximity to a marker is corroborating evidence, not proof, and
this is the one site among the ~104 remaining in this bucket now known for certain to be a
real table despite it. Treat the heuristic accordingly.

### A second spot-check round: 16 more of the near-garbage sites

With the 83 fully-open sites triaged (above), a second, larger sample of the 104 near-
garbage sites was hand-verified - 16 fresh ones, chosen to avoid the 16 already checked
earlier (12 spot-checked plus 4 known false positives), spread across five banks (`$49de`/
`$55f4`/`$7601` bank 2, `$41ef`/`$6541`/`$7a4d` bank 4, `$414f`/`$517c`/`$6946` bank 5,
`$4991`/`$7447`/`$7fce` bank 6, `$6a85`/`$7522`/`$77bf`/`$7fb8` bank 7). All 16 confirmed
garbage, several with signatures clean enough to be worth naming on their own:

- `$49de` sits inside a run of **monotonically increasing bytes in steps of 2**
  (`$c1 $c3 ... $d9`, then `$e0 $e2 $e4 ... $f6`) - a raw data table of ascending values,
  about as unambiguous a "this is not code" signature as exists.
- `$77bf` is immediately followed by `add $c0` / `add $80` / `add $40` / `add $00` - an
  arithmetic progression halving each time, the same kind of tell as the ascending run
  above, plus four `rst RST_00` opcodes packed into about six bytes right before it.
- `$7fce` (bank 6) and `$7fb8` (bank 7) both sit right before a **wall of 20+ consecutive
  `rst RST_38` (`$ff`) bytes** running to the end of the bank - ordinary `$ff`-fill padding
  at the tail of a ROM bank, ubiquitous and expected, not a jump table.
- `$7522` turned out to be the same already-known repeating-block cluster the main
  `$7513`/`$7515`/`$7524`/`$7539`/`$753b` group belongs to (see the unresolved-sites list
  above) - an 11-byte block (`or b`/`or a`/`and b`/`or a`/`sub b`/`and a`/`add b`/`and a`/
  `ld [hl], b`/`sub a`/`ld h, b`) repeated close to verbatim three times in a row, with a
  stray `rst RST_00` opcode landing inside each repeat.
- `$6a85` and `$7a4d` both show the other classic tell: multiple `call`/`jp` targets to
  addresses like `$fec4`, `$e1c4`, `$a4a4`, `$ff43`, `$d680` - implausible destinations
  deep in HRAM/IO/echo-RAM space or repeating-digit addresses, never real call targets in
  this codebase.

Zero counterexamples in this batch of 16 either - 32 of the 104 near-garbage sites are now
individually hand-verified as garbage in total (12 + 4 known + 16 here), leaving 72 still
resting on the heuristic alone (plus the separate, already-resolved `$7a22` real-table
exception noted above).

### All remaining 72 near-garbage sites verified: 104/104 complete

The final 72 near-garbage sites (104 minus the 32 already covered above) were then read by
hand the same way, across both bank 2 and banks 4-7: `$4baa`/`$4cfb`/`$4d7b`/`$53f8`/`$54f4`/
`$5a2b`/`$5ada`/`$5c95`/`$75fa`/`$75fd`/`$75ff`/`$76b0`/`$76b2`/`$76b4`/`$7e07`/`$7e67`/`$7e8c`
(bank 2); `$48fa`/`$4ab1`/`$4c86`/`$5dee`/`$5def`/`$5e10`/`$5e30`/`$66d9`/`$679e`/`$6a1c`/
`$6b20`/`$72de`/`$782a`/`$7fce` (bank 4); `$456e`/`$48ef`/`$4b1c`/`$4b4c`/`$4ca5`/`$4e60`/
`$5843`/`$58ca`/`$5e3e`/`$607c`/`$6466`/`$64d0`/`$6fc3`/`$7231`/`$7448`/`$7538`/`$7fce`
(bank 5); `$4992`/`$7448` (bank 6); `$6abd`/`$6abe`/`$7215`/`$7217`/`$7219`/`$737a`/`$7493`/
`$7515`/`$7524`/`$7539`/`$753b`/`$7583`/`$759a`/`$759c`/`$7710`/`$7764`/`$7766`/`$77c1`/
`$77c3`/`$77c5`/`$783a`/`$7fce` (bank 7). Every single one matches an already-named garbage
signature from this document, with no new category needed:

- Dense `rst RST_00`/`rst RST_38` clustering: `$75fa`-`$7601` (bank 2) is a 12-byte run with
  *six* `rst RST_00` opcodes alternating with `rst RST_38`; `$76b0`/`$76b2`/`$76b4` is a
  repeated `rst RST_00`/`ret nz` pair three times in a row; `$6abd`/`$6abe` and `$7215`/
  `$7217`/`$7219` (bank 7) are the same back-to-back-pair pattern.
- Repeated identical multi-byte blocks: `$7524`/`$7539`/`$753b` and `$759a`/`$759c` and
  `$77c1`/`$77c3`/`$77c5` and `$7764`/`$7766` (all bank 7) are each part of a block of code
  repeated verbatim two or three times with a stray `$c7` landing inside each repeat -
  the exact same signature already named for the `$7513`-`$753b` cluster above.
- Arithmetic-progression byte tables: `$759a` is preceded by `add $80`/`add $a0`/`add $c0`/
  `add $e0`; `$77c1` is followed by `add $c0`/`add $80`/`add $40`/`add $00` - both the same
  halving/doubling progression tell as `$77bf` above.
- End-of-bank `$ff`-padding walls: `$7fce` recurs in banks 4, 5, *and* 7 (in addition to the
  bank 6 instance already confirmed), each one sitting right before 30+ consecutive
  `rst RST_38` bytes running to the bank's end - the single most common shape in this whole
  remaining set.
- Implausible call/jp/sp targets: `$5e3e`/`$5e30` (bank 4, `ld [$888f], sp`/`jp $a4ec`),
  `$6fc3` (bank 5, preceded by a `stop $00`), `$607c` (bank 5, `call nz, $888f`), `$7231`
  (bank 5, `ld [$2690], sp`/`ld [$0020], sp` back to back), `$6ac1` region near `$6abd`/
  `$6abe` (bank 7, `ld [$f706], sp`).
- Degenerate repeated opcodes / short alternating patterns: `$4cfb`/`$4d7b` (bank 2, identical
  context to each other almost byte-for-byte - two copies of the same garbage region),
  `$4992` (bank 6, immediately preceded by another `rst RST_00` at `$4991`, already
  known-garbage), `$6b20` (bank 4, flanked by repeated `ld [bc], a`/`db $db`/`inc a` pairs).

Zero counterexamples in this final batch of 72. **All 104 of the near-garbage sites are now
individually hand-verified as garbage** (32 from the two earlier rounds + 72 here), plus the
one confirmed real exception (`$7a22`, a genuine dispatch stub, see above) already excluded
from this pool. Nothing in the "near a `db $NN` marker" heuristic bucket remains unverified.

### A spurious category found while triaging the 84 fully-open sites: "contained" sites

The 84 fully-open sites (105 near-garbage minus the 16+1 hand-verified, 191 minus 86 minus
... - see above for the running tally) were run through a third OpenRouter batch the same
way as the previous two: 82 GARBAGE, 2 TABLE. One of the two TABLE verdicts was
`$789e` again - the *same* confirmed false positive from the first batch, re-flagged by a
fresh call for the same wrong reason (its degenerate, mostly-repeated entries), which is
exactly the "don't trust a positive verdict without independent proof" lesson from before,
holding up a second time with an independent query.

The other, bank 1 `$70c3`, turned out to be a different problem entirely, not a real table
and not garbage either: it's the very first *data byte* of the table belonging to the
immediately preceding, already-resolved site at `$70c2` (`rst RST_00 at $70c2 -> table
$70c3-$70c7`, mask-bound). Because that data byte's value happens to also be `$c7`
(`RST_00`'s own opcode), mgbdis decodes it as yet another `rst RST_00` instruction and the
scanner picked it up as its own, separate, unresolved site - when it's simply one byte
already accounted for by `$70c2`'s table. This is a structural scanner gap, not a one-off:
any already-resolved table whose bytes happen to contain a `$c7` will spawn exactly this
kind of phantom "unresolved" site. Checking all 188 (then-current) unresolved sites against
every already-resolved table's byte range found exactly one instance of this in the whole
ROM (`$70c3`), now fixed in `find_misdecoded_regions.py`: `find_rst_table_regions`
reclassifies any "unresolved" site whose own address falls inside another site's resolved
range as `"contained"` - counted separately, excluded from both the high-confidence total
(its bytes are already counted by the table containing it) and the unresolved count. This
moved unresolved from 188 to **187** without changing the high-confidence total at all.

The remaining 83 (84 minus `$70c3`) GARBAGE-triaged sites were not individually hand-
verified beyond the LLM signal - same "triage, not finding" caveat as every batch above.

### Spot-checking the 83 GARBAGE-triaged fully-open sites

A diverse sample of 12 of these 83, spread across six banks (`$4378`/`$75f6` in bank 2,
`$6f62`/`$6fc2` in bank 3, `$45c4`/`$7aa8` in bank 4, `$502e`/`$613c` in bank 5,
`$71da`/`$7909` in bank 6, `$6ec1`/`$7cf9` in bank 7), were read by hand the same way as
every confirmed finding above. All 12 show a clear garbage signature, and several are
textbook cases worth naming:

- `$75f6` and `$6ec1` are the clearest: long runs where the `$c7` byte (`rst RST_00`)
  alternates densely with `$ff` (`rst RST_38`) or repeats several times within a dozen
  bytes (`$6ec1` alone sits in a stretch with *nine* separate `rst RST_00` opcodes inside
  ~20 bytes) - no real dispatch site is ever called from a position that's itself one byte
  away from another dispatch site's trampoline opcode; this only happens when the bytes are
  raw data that coincidentally contains the `$c7`/`$ff` values often.
- `$6f62` turned out to already be one of the three already-known false positives from the
  bank 3 cluster named in the strategy-3 section above (`$6f62`/`$6f68`/`$6f74`/`$6fa1`) -
  a repeating 5-byte pattern (`72 48 39 72 48...`), confirming the earlier finding rather
  than adding a new one.
- `$613c` sits right after two `ld [$cNNN], sp` writes to arbitrary-looking addresses
  (`$080f`, `$8487`) - storing the stack pointer to an essentially random address is not
  something real code does, a strong tell on its own even before the `rst RST_00` itself.
- `$7aa8` was the one genuinely ambiguous case in the 12-byte window used for the
  near-marker heuristic (no `db $NN` marker within range) - but widening the window shows
  it's deep inside the same dense garbage region as two `db $fc`/`db $e3` markers only a
  few bytes further out in each direction, plus `ld sp, $e3ef` (loading the stack pointer
  to a literal mid-ROM address) and five different `rst` vectors (`$08`/`$18`/`$28`/`$30`/
  `$38`) used nonsensically within a few dozen bytes - it just happened to fall slightly
  outside the heuristic's 12-byte radius, not outside the garbage region itself.

No counterexamples found in this sample - consistent with the 82/83 GARBAGE triage signal,
though (as with every spot-check in this document) the remaining 71 un-sampled sites stay
an unverified LLM signal, not individually confirmed findings.

### A second, independent OpenRouter pass over the remaining 71 sites

Rather than hand-verifying the remaining 71 (83 minus the 12 spot-checked above) directly,
a fourth OpenRouter batch was run over exactly that set, as a second, independent opinion
against the triage batch that originally classified them (same prompt, same model, separate
API calls, no shared state between runs). Result: **zero disagreements across all 71
sites** - every site got the identical verdict both times, 70 GARBAGE and 1 TABLE
(`$789e` again, the *same* persistent false positive already caught and rejected twice
before - see above - now flagged TABLE for a third independent time, for the same reason
each time, the degenerate mostly-repeated-entry pattern). One request in the second batch
returned an empty response and was simply retried once, which then returned GARBAGE
consistent with the rest.

This is corroborating evidence for the GARBAGE triage signal on all 71 (two independent
queries landing on the same answer every time is harder to explain by chance than one
query alone would be), but it is still not the same thing as hand-reading the raw bytes the
way every other confirmed finding in this document was checked - the model could in
principle make the *same* mistake twice given the same input, so this strengthens but does
not replace the "triage, not finding" caveat for these 71 specific sites.

### All 71 remaining fully-open sites hand-verified: 83/83 complete

The 71 were then read by hand as well, the same way as every other site in this document,
closing out the "triage, not finding" caveat entirely for the fully-open bucket:
`$53b4`/`$566a`/`$57c9`/`$58fa`/`$592f`/`$7598`/`$759a`/`$759c`/`$75f8`/`$76fe`/`$7700`/
`$7702`/`$785b`/`$7f3d` (bank 2); `$6f68`/`$6f74`/`$6f8f`/`$6fa1` (bank 3, confirming they
belong to the same already-known repeating-5-byte cluster as `$6f62`); `$40eb`/`$42d8`/
`$42d9`/`$42da`/`$44af`/`$4593`/`$45c6`/`$45c8`/`$4887`/`$496d`/`$4ca1`/`$5e4e`/`$68fa`/
`$6e52`/`$6e54`/`$6f21`/`$707e`/`$70d9`/`$7a73` (bank 4); `$428c`/`$4b3a`/`$4b49`/`$4f7d`/
`$4f85`/`$50a7`/`$50af`/`$50e5`/`$5126`/`$5267`/`$568d`/`$5b9a`/`$5cfe`/`$5d3e`/`$5d3f`/
`$5ffc`/`$60fc` (bank 5); `$71db`/`$72c0`/`$7907`/`$7909` (bank 6); `$5230`/`$5799`/
`$6ebe`/`$6ebf`/`$6ec2`/`$6ec4`/`$6ec5`/`$6ec9`/`$6eca`/`$6ed2`/`$7260`/`$7513`/`$75ff`
(bank 7), plus `$789e` (bank 1) one more time, read directly rather than relying on the
earlier two confirmations. Every one matches an already-named garbage signature; the one
new thing worth recording is how often sites from this batch turned out to be the *same*
regions already described elsewhere, just approached from a different address:

- `$6f68`/`$6f74`/`$6f8f`/`$6fa1` (bank 3) are literally the same repeating 5-byte
  `72 48 39 72 48` block as `$6f62` above - five separate scanner hits inside one single
  stretch of data, all explained by the one already-named pattern.
- `$6ebe`/`$6ebf`/`$6ec2`/`$6ec4`/`$6ec5`/`$6ec9`/`$6eca`/`$6ed2` (bank 7) are eight more
  hits inside the exact same "nine `rst RST_00` opcodes in ~20 bytes" cluster already named
  for `$6ec1` above - the single densest garbage region found in this whole project,
  responsible for 9 of the 104+83 total sites across both pools.
- `$7513`/`$7515` (bank 7, in the near-garbage pool) and `$7522`/`$7524`/`$7539`/`$753b`
  (also near-garbage) are all one repeating-block cluster; `$75ff` here is immediately
  adjacent to the already-documented `$75f6`-`$7601` dense cluster in bank 2's near-garbage
  pool, a mirror-image case in bank 7.
- `$42d8`/`$42d9`/`$42da` (bank 4) is a three-in-a-row `rst RST_00` run, the same
  back-to-back-pair/triple pattern already named for `$76b0`/`$76b2`/`$76b4` and
  `$6abd`/`$6abe` in the near-garbage pool.
- `$50a7`/`$50af` (bank 5) sit either side of two `call`s to addresses with the exact same
  low byte reused (`$cd83`, `$b983`) eight bytes apart - another variant of the
  "implausible/degenerate call target" tell.
- `$60fc` (bank 5) is preceded by `call nz, $888f`, the identical repeating-digit call
  target already named for `$607c` in the near-garbage pool - the same garbage data
  apparently recurs with this exact byte pattern in more than one place in bank 5.

Zero counterexamples in this final batch of 71 (`$789e` is, as always, the one TABLE
*verdict* among them - but reading the raw bytes directly confirms it's GARBAGE, consistent
with every prior check of this specific site). **All 83 of the fully-open sites are now
individually hand-verified as garbage** (12 from the first spot-check round + 71 here).
Combined with the 104/104 near-garbage sites verified above, every site this scanner left
open after its four structural resolution strategies - 83 + 104 = 187, i.e. the entire
unresolved count - has now been individually checked by hand, not just by heuristic or LLM
triage. Nothing in either bucket remains an unverified signal.
