# Multiple letters per "Include But NOT HERE" box — design

Date: 2026-12-08

## Intent

After two or more guesses, a player often knows several letters that are in
the word but not at a given position (e.g. neither `o` nor `r` is 2nd). Today
each "Include But NOT HERE" box holds one letter, so that knowledge can't be
entered. Let each box hold several letters, in a way that is quick to type on
a phone.

## Goals

- Each of the five "not here" boxes accepts more than one letter.
- Entering them on a phone is: tap the box, type the letters.
- The section takes no more vertical space than it does today, so the word
  list stays on screen.

## Non-goals

- No change to the "Known Letter Positions" row (single letter, auto-jump).
- No per-guess rows, chips, or other new widgets.
- No build step, libraries, or automated test harness (see CLAUDE.md).

## Anti-goals

- iOS zooming the page when a box is focused (font must stay >= 16px).
- Boxes overflowing the screen width at 320px.

## Approaches considered

- **A. Boxes that take several letters (chosen).** Same five boxes; each
  accepts multiple letters and the row stretches to share the width.
  Smallest change, no extra height. Costs the auto-jump on this row, which
  matters little because yellow clues are sparse and the player taps the
  specific box anyway.
- **B. One row per guess.** Mirrors the Wordle board and keeps auto-jump, but
  grows downward with each guess and pushes results off screen.
- **C. Chips under each box.** Clearest to read, but the most code and small
  tap targets for removal.

The user picked A.

## Design

**Markup (`index.html`)** — the five `ex*` inputs keep their ids. They drop
`maxlength="1"` for `maxlength="5"`, swap class `singleLetters` for a new
class `multiLetters`, and gain `inputmode="text"`, `spellcheck="false"` and an
`aria-label` naming the position ("Letters not in position 2").

**Style (`style.css`)** — `#exLetterBoxes` becomes a flex row. `.multiLetters`
shares the look of `.singleLetters` (border, radius, height, margins) but uses
`flex: 1 1 0; min-width: 0; max-width: 5.5rem`, centered text, slight letter
spacing, and `font-size: 16px` at every breakpoint.

**Behaviour (`script.js`)**

- New input handler for `.multiLetters`: normalise the value (lowercase, strip
  anything that isn't a–z, drop repeated letters), then re-filter and show
  results. No auto-jump to the next box.
- Backspace in an empty box still moves focus to the previous box (existing
  `keydown` / `beforeinput` handlers are reused). When the previous box is a
  multi-letter box the caret goes to the end of its text rather than selecting
  it all, so one more backspace removes one letter.
- `handleSingleInput` and the "Known Letter Positions" row are untouched.
- `filterIncludedLettersButNotHere` reads each box as a set of letters. A word
  is rejected if its letter at position *i* is any letter in box *i*.
- The same filter also rejects words that don't contain every letter typed
  in these boxes, so the section does what its heading says and the player no
  longer has to retype those letters in the "+" field. Proposed by the
  builder; confirmed by the user on 2026-12-08.
- `getKnownLetters` already walks every character of each box, so the stats
  list needs no change.

## Left to the builder

- Exact widths, spacing and letter-spacing values.
- Whether to share CSS between `.singleLetters` and `.multiLetters` via a
  grouped selector or duplicate the few rules.

## Verification

Manual, in a browser at phone width, per the repo's `verifier-manual-only`
skill.
