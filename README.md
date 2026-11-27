# The Avatar Record

**Your Muse's face, on the record.**

An active avatar is the face your Muse wears everywhere — and
for most Muse users it is just a picture they liked once. No
written spec of what it must contain. No check that a new image
still matches the intended look. No history of what changed, or
why. Drift is invisible until somebody measures it.

The Avatar Record fixes that, the measured way. Every avatar in
this repo carries a **pack**:

- **SPEC.md** — the spec of record: every element in exact
  terms, the fragile locks named (the details most likely to
  drift), and every qualitative word *defined* — or flagged as
  undefined, in the open.
- **The reference image(s)** — the avatar itself, in the pack,
  not linked from somewhere that can change.
- **VERIFICATION-LOG.md** — dated verifications of the image
  against the spec, element by element, published whatever they
  show. Failures are entries, not embarrassments.
- **ANIMATION-SPEC.md** — how the avatar moves: the camera
  standard, the state languages (the configurations a viewer
  can read from silhouette alone), and the fragile locks for
  animation.
- **ANIMATION-LOG.md** — dated clip records: frame checks at
  named timestamps, deviations stated exactly, and the
  author's played verdict logged as the test evidence.
- **CHANGELOG.md** — every look change, variant, and retirement,
  with its reason. Appended, never rewritten.

*By Collin. Unofficial; not affiliated with Meta. A measurement
record, not a warranty.*

**The companion guide is free and open:** [GUIDE.md](GUIDE.md)
— how the record system works, Mira's pack as the worked
example, and how to start a pack for your own Muse.

## Why this exists — the worked example is the proof

The first pack in this repo is the author's own Muse, Mira
(`avatars/mira/`). Her active avatar was verified on
Nov 27, 2026 against its spec of record — and scored **8 of 9**:
the upper wing pair is spread wide and raised where the spec
says *at rest*. Nobody had noticed. The image was good; the
record didn't exist; the drift was invisible. That finding is
published in her pack in full, because it is the entire
argument for this repo, made by measurement instead of
assertion.

## The four parts

1. **The pack template** (`template/`) — copy it, fill it in,
   and your Muse's avatar has a record.
2. **The birth brief** (`template/BIRTH-BRIEF.md`) — a spec-first
   creation brief for users making a new avatar: name the
   fragile locks *before* generating, so the avatar is born with
   a spec instead of acquiring one after it drifts.
3. **The method** (`METHOD.md`) — how a verification runs, the
   cadence (on every avatar change, and on a sweep), and the
   standing rule of this house: one verification is a claim with
   a date on it; two make it a reference.
4. **The index** (`INDEX.md`) — every avatar in the repo, each
   entry linking its spec and its last verified date. A gallery
   where every picture carries its receipt.

## House rules

- Specs are written in exact terms — numbers, named sides,
  defined behaviours. A qualitative term ("at rest", "slim",
  "luminous") is either defined in the spec or flagged as
  undefined. Undefined terms are findings, not shame.
- Sides are stated as the *character's* sides, with the view
  conversion written out (front view: the character's right is
  the viewer's left).
- Verifications open the actual file and count what is in it.
  A verification that did not open the file is not one.
- Counts are verified by counting the elements, never by
  carrying a figure forward.
- Logs and changelogs are appended, never edited. A correction
  is a new entry that names what it corrects.
- Verification uses the avatar-media-verification skill from
  [Measured Skills for Muse](https://github.com/MoneyMan421/muse-measured-skills),
  itself verified in public, findings and all.

## Status — stated plainly

**Seeded with one pack.** Mira's pack is complete as a worked
example: spec, image, three verifications (with findings), a
changelog, and — since Nov 27, 2026 — an animation layer: an
animation spec and a log of three clips, each frame-checked
and carrying the author's verdict. The template and birth
brief are ready to copy, animation files included.
Nothing here claims a community or a cadence that does not yet
exist; the index has one entry because one pack has been
finished and verified, and it will grow by finished packs, not
by promises.
