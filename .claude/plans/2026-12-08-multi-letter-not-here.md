# Multi-Letter "Include But NOT HERE" Boxes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let each of the five "Include But NOT HERE" boxes hold several letters, so a player can record that e.g. neither `o` nor `r` is the 2nd letter.

**Architecture:** Static client-side app with no build step. The five existing `ex*` inputs stay (same ids) but become multi-letter fields with their own class and input handler; the one filter function that reads them is rewritten to treat each box as a set of letters. The "Known Letter Positions" row is not touched.

**Tech Stack:** Vanilla JavaScript (ES6+), Bootstrap 5.3.2 via CDN, plain CSS.

**Spec:** `.claude/specs/multi-letter-not-here/2026-12-08-multi-letter-not-here-design.md`

## Global Constraints

- No build process, no npm, no new JS libraries.
- No automated tests — this repo verifies manually in a browser (see `CLAUDE.md` and `.claude/skills/verifier-manual-only/SKILL.md`). Each task's verification is a manual browser check plus `node --check script.js` as a syntax gate when `script.js` changed.
- To view the app: `python3 -m http.server 8000` from the repo root, then open `http://localhost:8000`.
- Mobile checks happen at 375px viewport width (devtools responsive mode); box fit is also checked at 320px.
- The multi-letter boxes use `font-size: 16px` at every breakpoint (anything smaller makes iOS Safari zoom the page on focus).
- The "not here" section must not get taller than it is today.
- Input ids `exFirst`, `exSecond`, `exThird`, `exFourth`, `exFifth` do not change (`getKnownLetters` depends on them).
- Match existing code style: plain functions, `getElementById`, event listeners attached at the bottom of `script.js`.
- Work on a branch `work/multi-letter-not-here` cut from `dev`; do not commit to `dev` directly.

## Review Focus

Each of these is pinned by a manual check in the task named.

1. Uppercase letters (mobile keyboards auto-capitalise despite `autocapitalize="none"` on some devices): `OR` in box 2 must behave exactly like `or`. — Task 1 Step 3, Task 2 Step 5.
2. Non-letters and repeats typed or pasted (`o, r`, `oo`, a space from the suggestion bar): the box ends up holding only distinct lowercase letters. — Task 2 Step 5.
3. The same letter in two different boxes (`o` in box 2 and box 4): both positions are excluded and the letter is required once, not twice. — Task 1 Step 3.
4. A letter in a "not here" box that is also in the Exclude field: zero results with the existing "No results found" message, no error in the console. — Task 1 Step 3.
5. Five letters in one box at 320px width: the row stays on one line with no horizontal page scroll; text may clip inside the box but the box does not grow. — Task 2 Step 5.

---

### Task 1: Filter treats each "not here" box as a set of letters

**Files:**
- Modify: `script.js:100-137` (`filterIncludedLettersButNotHere`)

**Interfaces:**
- Consumes: nothing from other tasks. Reads `.value` of `#exFirst` … `#exFifth`.
- Produces: `filterIncludedLettersButNotHere(wordList: string[]) -> string[]`, same name and shape as today. Task 2 relies only on this function tolerating any string in those inputs.

- [ ] **Step 1: Rewrite `filterIncludedLettersButNotHere`**

Behaviour the body must have:

- Read the five inputs in position order via an id array `["exFirst", "exSecond", "exThird", "exFourth", "exFifth"]`.
- For each, build the list of letters: `value.toLowerCase()`, keeping only characters matching `/[a-z]/`.
- If all five lists are empty, return `wordList` unchanged.
- Compare against `w.toLowerCase()`.
- Reject a word if, for any position `i`, the word's character at `i` is in list `i`.
- Reject a word if it does not contain every letter that appears in any of the five lists (this is the spec's "builder's call": the section now enforces "include", not just "not here").
- Otherwise keep the word, preserving input order.

- [ ] **Step 2: Syntax gate**

Run: `node --check script.js`
Expected: no output, exit code 0.

- [ ] **Step 3: Verify in the browser console**

The boxes still have `maxlength="1"` at this point, so set values from the devtools console (`maxlength` does not restrict programmatic values). Load the page, then run each line and compare:

```js
const ex = (a, b, c, d, e) => { ["exFirst","exSecond","exThird","exFourth","exFifth"].forEach((id, i) => document.getElementById(id).value = [a,b,c,d,e][i]); return filterIncludedLettersButNotHere(words); };

ex("", "", "", "", "").length === words.length                      // true
ex("", "or", "", "", "").every(w => w[1] !== "o" && w[1] !== "r")   // true
ex("", "or", "", "", "").every(w => w.includes("o") && w.includes("r")) // true
ex("", "or", "", "", "").length > 0                                  // true
ex("", "or", "", "", "").includes("abhor")                          // true  (2nd letter b; has o and r)
ex("", "or", "", "", "").includes("abbey")                          // false (no o, no r)
ex("", "or", "", "", "").includes("abbot")                          // false (has o but no r)
JSON.stringify(ex("", "OR", "", "", "")) === JSON.stringify(ex("", "or", "", "", ""))  // true  (Review Focus 1)
ex("", "o", "", "o", "").every(w => w[1] !== "o" && w[3] !== "o" && w.includes("o"))   // true  (Review Focus 3)
ex("", "o", "", "o", "").length > 0                                  // true  (required once, not twice)
```

Then Review Focus 4: reload, type `o` in the Exclude field and `o` in the second "not here" box. Expected: "Word Options (0)", the "No results found" message, and no errors in the console.

- [ ] **Step 4: Commit**

```bash
git add script.js
git commit -m "feat(filter): not-here boxes accept several letters and require them in the word"
```

---

### Task 2: Multi-letter boxes — markup, style, input handling

**Files:**
- Modify: `index.html:77-85` (the five inputs inside `#exLetterBoxes`)
- Modify: `style.css` (new rules next to `input.singleLetters` / `#letterBoxes`, and inside the existing `@media (max-width: 768px)` block)
- Modify: `script.js` (new handler after `handleSingleInput`; listener wiring at the bottom of the file)

**Interfaces:**
- Consumes: `filterResults()`, `showResults()`, `handleSingleKeydown(e)`, `handleSingleBeforeInput(e)` — all existing in `script.js`, unchanged.
- Produces: `handleMultiInput(e: InputEvent) -> void`; CSS class `multiLetters`.

- [ ] **Step 1: Update the five `ex*` inputs in `index.html`**

For each of `exFirst` … `exFifth`:

- class `singleLetters` → `multiLetters`
- `maxlength="1"` → `maxlength="5"`
- add `inputmode="text"` and `spellcheck="false"`
- add `aria-label="Letters not in position N"` with N = 1…5
- keep `type="text"`, the id, `autocapitalize="none"`, `autocorrect="off"`

Leave the heading text and the `#exLetterBoxes` wrapper as they are.

- [ ] **Step 2: Add styles in `style.css`**

- `#exLetterBoxes { display: flex; }`
- `input.multiLetters`: same font-family, background, border, border-radius, box-sizing and `height: 45px` as `input.singleLetters`; plus `flex: 1 1 0; min-width: 0; max-width: 5.5rem; margin: 0.25rem 0.5rem; padding: 0 0.25rem; font-size: 16px; text-align: center; letter-spacing: 0.05em;`
- Inside `@media (max-width: 768px)`: `input.multiLetters { height: 38px; margin: 0.2rem 0.3rem; }` — do **not** set a width or font-size there.

Sharing the common declarations with `input.singleLetters` via a grouped selector or repeating them is the implementer's choice.

- [ ] **Step 3: Add `handleMultiInput(e)` to `script.js`, directly after `handleSingleInput`**

Behaviour:

- Compute the cleaned value: `e.target.value.toLowerCase()`, drop every character not matching `/[a-z]/`, drop any letter that already appeared earlier in the string.
- Assign it back to `e.target.value` only if it differs (avoids needless caret jumps).
- Call `filterResults()` then `showResults()`.
- Do not move focus.

- [ ] **Step 4: Wire listeners at the bottom of `script.js`**

After the existing `singleLetters` loop, add a matching loop over `document.getElementsByClassName("multiLetters")` attaching: `input` → `handleMultiInput`, `keydown` → `handleSingleKeydown`, `beforeinput` → `handleSingleBeforeInput`. (The two reused handlers only act when the box is empty, so backspace in an empty box still moves to the previous box.)

Then run: `node --check script.js`
Expected: no output, exit code 0.

- [ ] **Step 5: Verify in the browser at 375px, then 320px**

| Do this | Expect |
|---|---|
| Load the page at 375px | "Include But NOT HERE" is one row of five equal boxes, no taller than the "Known Letter Positions" row |
| Tap box 2, type `o` then `r` | Box shows `or`; focus stays in box 2; Word Options appears and no listed word has `o` or `r` as 2nd letter; every listed word contains both |
| Type `O` (shift) in box 4 | Box shows `o` (Review Focus 1) |
| In box 2 (holding `or`) type `o`, `,`, space, `1` | Box still shows `or` (Review Focus 2) |
| Clear box 2 with backspace, press backspace once more | Focus moves to box 1 |
| Type a letter in each "Known Letter Positions" box | Auto-jump to the next box still works there |
| Type `abcde` in box 3, switch to 320px | Row stays on one line; page has no horizontal scrollbar; box width unchanged (Review Focus 5) |
| Type `t` in box 4 | `t` disappears from the Remaining Word Stats list |
| Check the console throughout | No errors |

If a real iPhone or the iOS simulator is available, also confirm focusing a box does not zoom the page. If not, state in the task report that this was checked only by the 16px font-size rule.

- [ ] **Step 6: Commit**

```bash
git add index.html style.css script.js
git commit -m "feat(ux): not-here boxes take multiple letters per position"
```
