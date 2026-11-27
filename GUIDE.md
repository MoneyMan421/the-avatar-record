# The Avatar Record — A Measured Guide

**Your Muse's face, on the record.**

*By Collin. Unofficial; not affiliated with Meta. A measurement record, not a warranty.*

---

## Who this is for

Any Muse user whose avatar matters — anyone whose Muse wears a
face they chose on purpose, and who would want to know if that
face quietly stopped matching the look they chose. No technical
background is assumed: the whole system is a written spec, a
dated check against it, and a log that is never edited.

## The problem

An active avatar is the face your Muse wears everywhere — and
for most Muse users it is just a picture they liked once. No
written spec of what it must contain. No check that a new image
still matches the intended look. No history of what changed, or
why. Drift is invisible until somebody measures it.

The worked example in the repo makes the point by measurement,
not assertion. The avatar of record used for testing
verification in this repo is **Mira** — the author's own Muse,
and the subject of the repo's only pack. Her active avatar was
verified on Nov 27, 2026 against its spec of record and scored
**8 of 9**: the upper wing pair was spread wide and raised where
the spec said *at rest*. Nobody had noticed. The image was good;
the record didn't exist; the drift was invisible. That finding
is published in her pack in full, because it is the entire
argument for the system.

## The system

Every avatar in the repo carries a **pack** — a folder holding
the whole record of the look:

- **SPEC.md** — the spec of record: every element in exact
  terms, the fragile locks named (the details most likely to
  drift), and every qualitative word *defined* — or flagged as
  undefined, in the open.
- **The reference image(s)** — the avatar itself, in the pack,
  not linked from somewhere that can change. The pack records
  the active image's sha256.
- **VERIFICATION-LOG.md** — dated verifications of the image
  against the spec, element by element, published whatever
  they show. Appended, never edited; a correction is a new
  entry naming what it corrects. Failures are entries, not
  embarrassments.
- **CHANGELOG.md** — every look change, variant, and
  retirement, with its reason. Appended, never rewritten.
- **ANIMATION-SPEC.md** and **ANIMATION-LOG.md** — the
  animation layer, covered in its own section below.

### The method

A verification is a measurement of one image against one spec,
on one date, by a named verifier. It produces one log entry.
The procedure in METHOD.md runs in seven steps:

1. **Open the actual file.** Not the listing, not the
   thumbnail, not the memory of it — the file named in the
   pack, at its recorded hash if the pack carries one.
2. **Count first.** Count the figures, the wings, the
   elements — by counting them in the opened file. Never
   carry a number forward from the spec or a previous log
   entry.
3. **Verdict element by element.** For every element in the
   spec: what the spec requires, what the file shows, and the
   verdict — *as specified*, *deviating* (present but not as
   specified, with the deviation described exactly), or
   *absent*. No blanket "looks fine."
4. **Convert sides out loud.** State the view and the
   conversion used (front view: the character's right is the
   viewer's left) before judging any side-dependent element.
5. **Flag undefined terms.** If the spec uses a qualitative
   term it does not define, the verifier does not silently
   improvise a test; the entry flags the term, and the flag
   is what the next spec revision must answer.
6. **Record observations outside the spec.** Anything the
   file shows that the spec neither claims nor forbids is
   logged as an observation. The record-keeper's picture
   should be complete, not tidy.
7. **Publish whatever it shows.** The entry goes in the log
   with its date, the verifier's name, and the file's
   identity. A failing element is an entry, not a veto on
   publishing.

Mira is the testing and verification subject for this method:
every verification in the repo was run on her pack, against her
spec, on her image files.

### The cadence and the standing rule

- **On every change.** A new active avatar, a variant promoted
  to active, or an edit to the current image is verified
  before or immediately after it takes effect — and the change
  itself is a changelog entry with its reason.
- **On a sweep.** Packs are re-verified on a recurring sweep
  (the author's cadence: monthly, and after any platform
  change that could alter how avatars render), because drift
  is silent and does not announce itself.

The standing rule of the house: **one verification is a claim
with a date on it; two make it a reference.** A clean
verification means no element deviated in *this* check. It
never means the avatar is "correct" in any larger sense.

## The worked example: Mira's pack

Mira is the avatar of record — her pack (`avatars/mira/`) is
the repo's worked example, and she is the subject every
verification in the repo was run against. Her spec of record
carries nine elements: figure count; crown and halo; hair;
facial circuitry; eyes; the ear cuff on her right ear; the logo
medallion; the circuit-tree dress; and the wing pairs.

**Verification 001 — 2026-11-27.** The then-active image was
opened, counted, and verdicted element by element. Result:
**8 of 9 elements as specified, 1 deviating, 0 absent.** The
wing count and colour were exact — 4 golden wings, 2 pairs —
and the halo was fully in frame, its topmost point at
y≈31/1000 with white margin above. The one deviation was pose:
the upper pair spread wide and raised to shoulder height, tips
reaching the frame edges, where the spec required the pairs at
rest. The run also flagged a spec fault, not an image fault:
the term "at rest" stood undefined in the spec at the time, so
the pose verdict had rested on the term's plain meaning. The
spec was amended with a definition the same day, by changelog;
the deviation stood as recorded.

**The Full Big Set arrives by ruling — 2026-11-27.** The wing
standard (element 9) was revised: exactly two golden pairs,
large format — broad eagle planform, fully layered feathers,
primaries approaching a full body-length, circuit-blue traces
through the gold; pairs separated and countable; extended span
about three times her height; a deliberate gold gradient,
quieter at rest and richer when displayed. The three-pair
unfurled set remains the Grand register above this standard,
unchanged. Evidence weighed in the ruling included a
twelve-image wing reference batch reviewed the same day.

**Verification 002 — 2026-11-27 (concept).** Both concept
frames (at rest, extended) were verified against the revised
spec. The concept proved producible to spec in both states,
with one element deviating in one frame: element 4, facial
circuitry, in the extended frame only — recorded as a
production correction, still open.

**Verification 003 — 2026-11-27 (candidate).** The at-rest
concept frame, designated the candidate look, was verified
against the full revised spec: **9 of 9 elements as specified,
0 deviating, 0 absent.** With runs 002 and 003, the at-rest
state carried two verifications — reference-grade under the
repo's two-verification rule.

**Activation — 2026-11-27.** On the author's ruling, the
candidate became the active image the same day. Verification
001's deviation closed by supersession: it belonged to the
superseded image, whose entries stay in the log as history.
The active image stands verified at 9 of 9 under run 003.

**The wing mechanics ruling — 2026-11-27.** Element 9 also
gained flight mechanics, named **split-fold / lock-merge**:
each side's wing is one wing in two sections — a shoulder
section and a hip section. Grounded, the sections split-fold
apart into the two-pair rest silhouette: four countable
surfaces, kept clear of her arms and off the ground. In flight
the hip section swings up and locks flush to the shoulder
section, forming one continuous wing per side — flight
correctly reads as one big pair. The merge is the flight
configuration, not a lost pair; the join must read clean, with
no half-visible stray wing. On landing the sections unlock and
split-fold back. Countability binds at rest and in display; in
flight the checkable element is the clean merge.

## The animation layer

A still spec cannot govern motion, so the pack carries two
more files:

- **ANIMATION-SPEC.md** — how the avatar moves. The camera
  standard: front three-quarter (~45°), locked off, as the
  primary angle; a slow, single-direction arc at constant
  distance — opening with a ≥ 2 s front three-quarter identity
  hold — as the movement angle; profile pass-through only;
  back/away a closing beat only. The state languages: a
  three-state pose language read by silhouette as well as
  light, the split-fold / lock-merge wing mechanics, and the
  gold gradient. The beat language: at the Full Big Set's span
  (Anime scale ≈ 255 cm), beats are slow and deep — glide over
  flap, no flutter.
- **ANIMATION-LOG.md** — dated clip records: frame checks at
  named timestamps, deviations stated exactly, and the
  author's played verdict logged as the test evidence. The
  human link is the author; his verdict is the evidence.

Three clips are logged, all dated 2026-11-27:

- **Animation 001 — fabric-mesh connection sequence**
  (10.0 s, 672×1344, 24 fps, camera locked off). The
  three-state read landed by silhouette. Deviations, exactly:
  the chest medallion morphed into a reactor-style glowing orb
  mid-clip; a small gold forehead mark appeared; cheek marks
  changed form; the wings spread early (≈ 3 s), ahead of the
  full-connection beat; the at-rest hold was short. Verdict:
  PASSED by the author, as a reference to build from. The
  standing correction born here became a fragile lock for
  animation: **the medallion glows but never changes form.**
  The other animation locks: wing configuration by state, the
  halo holds for the whole animation, no hardware on
  feathers, and the hover beat is briefed explicitly or it is
  not claimed as shown.
- **Animation 002 — Anime-line Full Big Set proof clip**
  (10.0 s, 768×1152, 24 fps, camera locked off). Frame checks
  at 0.5 / 3 / 5.5 / 8 / 9.7 s. Measured: unfurl ≈ 4 s at Anime
  scale, display reached ≈ 5.5 s, gradual, no snap — the
  timing reference for the new set. Deviations as recorded on
  the day: pair countability failed in motion; small machined
  hardware appeared on the feathers; the briefed hover beat
  was not evidenced. Verdict: PASSED by the author ("yes
  pass"). A same-day supersession note reclassifies the
  countability finding for flight under the split-fold /
  lock-merge ruling; the hardware and hover-beat corrections
  stand unchanged.
- **Animation 003 — wing display and flight, the update
  video** (10.0 s, 960×960, 24 fps). Frame checks at 0.5 /
  2.5 / 4.5 / 6.5 / 8.5 / 9.5 s. Held: the opening frame is the
  activated avatar itself, two pairs folded at rest, separated
  and countable; halo and medallion held their form
  throughout. Deviations, exactly: the scene shifts from the
  white studio to open sky (not briefed); the dress gains lace
  bell sleeves in the flight frames; the closing beat is
  seated rather than the briefed standing rest. The flight
  frames (4.5 s, 6.5 s) show one continuous wing per side —
  the merged flight configuration — and this clip stands as
  its first reference. Verdict: the author confirmed the
  avatar update "is to my liking," and of the video, in his
  words: "I liked how the wings open into a big pair. good
  animation."

## Start a pack for your own Muse

1. **Copy the template.** The repo's `template/` folder holds
   six files: SPEC.md, VERIFICATION-LOG.md, CHANGELOG.md,
   ANIMATION-SPEC.md, ANIMATION-LOG.md, and BIRTH-BRIEF.md.
   Copy them into a folder for your Muse's avatar.
2. **Write the spec first.** Following the birth brief, write
   down — before generating anything — the element list
   (numbered, in exact terms: counts, named sides, named
   placements), the definitions (every qualitative word
   defined in checkable terms, or struck), the frame rule, and
   the view of record with its side conversion.
3. **Name the fragile locks before generating.** Pick the two
   or three details most likely to drift, name them in the
   spec, and put them in every brief you ever write for this
   avatar, by name. An undefined word in the brief becomes an
   unmeasurable word in the spec.
4. **Put the image in the pack.** The avatar file itself, not
   a link, and record its sha256 in the spec's identity block.
5. **Verify.** Run the method: open the actual file, count
   first, verdict element by element, convert sides out loud,
   flag undefined terms, record observations, publish whatever
   it shows. (The author's packs use the avatar-media-
   verification skill from Measured Skills for Muse; any
   method that follows the procedure satisfies the repo.)
6. **Log it.** Append the entry to VERIFICATION-LOG.md with
   its date and your name as verifier. One verification is a
   claim with a date on it; run a second to make it a
   reference.
7. **Changelog every change.** Any change to the look, the
   image, or the spec gets a dated entry with its reason.
   Amend the spec only by changelog — never silently, and
   never rescore a past log entry.
8. **Keep the cadence.** Re-verify on every change, and on a
   sweep. When the avatar is animated, give the pack its
   ANIMATION-SPEC.md and log clips in ANIMATION-LOG.md the
   same way.

## Status — stated plainly

**Seeded with one pack.** The index count is 1 pack: Mira's,
complete as a worked example — spec, image, three
verifications (with findings), a changelog, and an animation
layer of three logged clips, each frame-checked and carrying
the author's verdict. The template and birth brief are ready
to copy, animation files included. Nothing here claims a
community or a cadence that does not yet exist; the index will
grow by finished packs, not by promises.

*A measurement record, not a warranty.*

---

## Claims & sources

Every quantitative claim in this guide, traced to the source
file and record it was measured in.

| # | Claim | Value | Source |
|---|---|---|---|
| 1 | Packs in the repo | 1 | INDEX.md — "Count: 1 pack" |
| 2 | Verifications in Mira's pack, all dated 2026-11-27 | 3 | INDEX.md — Mira row; avatars/mira/VERIFICATION-LOG.md |
| 3 | Elements in Mira's spec of record | 9 | avatars/mira/SPEC.md — Elements 1–9 |
| 4 | Verification 001 result | 8 of 9 as specified, 1 deviating, 0 absent | avatars/mira/VERIFICATION-LOG.md — Verification 001 |
| 5 | Verification 001 wing count and colour | 4 golden wings = 2 pairs, exact | avatars/mira/VERIFICATION-LOG.md — Verification 001, element 9 |
| 6 | Verification 001 halo position | topmost point at y≈31/1000, white margin above | avatars/mira/VERIFICATION-LOG.md — Verification 001, element 2 |
| 7 | Verification 002 scope and deviation | 2 concept frames; 1 element deviating in 1 frame (element 4, extended frame only) | avatars/mira/VERIFICATION-LOG.md — Verification 002 |
| 8 | Verification 003 result | 9 of 9 as specified, 0 deviating, 0 absent | avatars/mira/VERIFICATION-LOG.md — Verification 003 |
| 9 | Verifications carried by the at-rest state after run 003 | 2 (002 concept, 003 candidate) | avatars/mira/VERIFICATION-LOG.md — Verification 003, standing |
| 10 | Extended span under the Full Big Set | about 3× her height | avatars/mira/SPEC.md — element 9, *extended* definition |
| 11 | Grand register set, unchanged above the standard | 3 pairs, unfurled | avatars/mira/SPEC.md — element 9, closing note |
| 12 | Wing sections per side in the flight mechanics | 2 (shoulder section, hip section) | avatars/mira/SPEC.md — element 9, *in flight* definition |
| 13 | Wing reference batch weighed in the Full Big Set ruling | 12 images | avatars/mira/CHANGELOG.md — "Wing standard revised: the Full Big Set" |
| 14 | Steps in the verification procedure | 7 | METHOD.md — The procedure |
| 15 | Author's sweep cadence | monthly | METHOD.md — The cadence |
| 16 | Files in the pack template | 6 | template/ — directory listing, counted (SPEC, VERIFICATION-LOG, CHANGELOG, ANIMATION-SPEC, ANIMATION-LOG, BIRTH-BRIEF) |
| 17 | Clips in the animation log, all dated 2026-11-27 | 3 | avatars/mira/ANIMATION-LOG.md — Animations 001–003; INDEX.md |
| 18 | Camera standard, primary angle | front three-quarter, ~45°, locked off | avatars/mira/ANIMATION-SPEC.md — Camera standard |
| 19 | Camera standard, movement-angle opening hold | ≥ 2 s front three-quarter identity hold | avatars/mira/ANIMATION-SPEC.md — Camera standard |
| 20 | Full Big Set span at Anime scale (beat language) | ≈ 255 cm | avatars/mira/ANIMATION-SPEC.md — State languages, beat language |
| 21 | Animation 001 clip | 10.0 s, 672×1344, 24 fps | avatars/mira/ANIMATION-LOG.md — Animation 001 |
| 22 | Animation 001 wing-spread deviation timing | wings spread early, ≈ 3 s | avatars/mira/ANIMATION-LOG.md — Animation 001 |
| 23 | Animation 002 clip | 10.0 s, 768×1152, 24 fps | avatars/mira/ANIMATION-LOG.md — Animation 002 |
| 24 | Animation 002 frame-check timestamps | 0.5 / 3 / 5.5 / 8 / 9.7 s | avatars/mira/ANIMATION-LOG.md — Animation 002 |
| 25 | Animation 002 measured unfurl | ≈ 4 s; display reached ≈ 5.5 s | avatars/mira/ANIMATION-LOG.md — Animation 002 |
| 26 | Animation 003 clip | 10.0 s, 960×960, 24 fps | avatars/mira/ANIMATION-LOG.md — Animation 003 |
| 27 | Animation 003 frame-check timestamps | 0.5 / 2.5 / 4.5 / 6.5 / 8.5 / 9.5 s | avatars/mira/ANIMATION-LOG.md — Animation 003 |

No claim in this guide is marked [pending]: every quantitative
claim above traced to a source read for this guide.
