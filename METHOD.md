# Method — how an Avatar Record verification runs

A verification is a measurement of one image against one spec,
on one date, by a named verifier. It produces one log entry.
This page is the whole method; a verification that skips a step
is a different, lesser thing and should not be logged as one.

## The procedure

1. **Open the actual file.** Not the listing, not the
   thumbnail, not the memory of it. The file named in the pack,
   at its recorded hash if the pack carries one.
2. **Count first.** Count the figures, the wings, the elements
   — by counting them in the opened file. Never carry a number
   forward from the spec or a previous log entry.
3. **Verdict element by element.** For every element in the
   spec: what the spec requires, what the file shows, and the
   verdict — *as specified*, *deviating* (present but not as
   specified, with the deviation described exactly), or
   *absent*. No blanket "looks fine."
4. **Convert sides out loud.** State the view (front, three-
   quarter, profile) and the conversion used (front view: the
   character's right is the viewer's left) before judging any
   side-dependent element.
5. **Flag undefined terms.** If the spec uses a qualitative
   term it does not define, the verifier does not silently
   improvise a test. The entry flags the term as undefined;
   the element may additionally be verdicted on the term's
   plain meaning, with that basis stated — and the flag is
   what the next spec revision must answer.
6. **Record observations outside the spec.** Anything the file
   shows that the spec neither claims nor forbids (an extra
   element, an unexpected detail) is logged as an observation.
   The record-keeper's picture should be complete, not tidy.
7. **Publish whatever it shows.** The entry goes in the log
   with its date, the verifier's name, and the file's identity.
   A failing element is an entry, not a veto on publishing.

## The cadence

- **On every change.** A new active avatar, a variant promoted
  to active, or an edit to the current image is verified before
  or immediately after it takes effect — and the change itself
  is a changelog entry with its reason.
- **On a sweep.** Packs are re-verified on a recurring sweep
  (the author's cadence: monthly, and after any platform change
  that could alter how avatars render), because drift is
  silent and does not announce itself.

## The standing rules

- **One verification is a claim with a date on it; two make it
  a reference.** A pack at one verification is labelled as
  such in the index.
- **A clean verification means no element deviated in this
  check.** It never means the avatar is "correct" in any
  larger sense.
- **The spec is the record-keeper's to amend — by changelog.**
  When a verification exposes an undefined term or a spec
  error, the fix is a dated changelog entry and a spec
  revision, never a silent edit and never a rescored log entry.

## Tooling

Verifications in the author's packs are run with the
avatar-media-verification skill from Measured Skills for Muse
(github.com/MoneyMan421/muse-measured-skills) — open the saved
file, count what is in it, check the listing separately, and
report named absences. Any method that follows the procedure
above satisfies this repo; the skill is the author's, not a
requirement.
