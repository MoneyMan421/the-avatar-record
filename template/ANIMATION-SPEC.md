# ANIMATION-SPEC — <Avatar name>

How this avatar moves, on the record. This spec governs
animation of the look defined in the pack's SPEC.md; the
still spec binds every frame unless this spec names a
motion state that changes the read. Clips are look-tests:
a clip is evidence about motion, never a change to the
look.

## Camera standard

- **Primary angle:** <e.g. front three-quarter (~45°),
  locked off>
- **Movement angle:** <e.g. a slow, single-direction arc
  at constant distance, opening with a ≥ 2 s identity
  hold>
- Profile and back rules: <pass-through / closing beat
  only, as applicable>
- Every brief names which is intended: a push-in held pose
  or a locked held pose.

## State languages

<The avatar's readable motion states — pose languages,
configuration changes, colour or light state changes —
each defined exactly: what changes, in which state, and
how a viewer reads it.>

## Fragile locks for animation

<Named so every brief repeats them and every clip check
tests them first: the elements that have actually drifted
in motion, each with the form it must hold.>

## How a clip is verified

1. **Frame-check the actual file** at named timestamps
   spanning every briefed state. Count from the frames;
   never verdict from the brief or the thumbnail.
2. **Element by element** against SPEC.md plus this
   spec's state languages and fragile locks: as specified
   / deviating (described exactly) / absent.
3. **The human link is the author.** His played verdict
   is the test evidence and is logged as such, in his
   words.
4. Entries are appended to ANIMATION-LOG.md, never
   edited; a correction is a new entry naming what it
   corrects.
