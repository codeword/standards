# COG: Cognitive Load

**Standard ID prefix:** `COG`
**Applies to:** functions, files, modules, specs, docs, prompts, and any view a person or agent reads.
**Changes and exceptions:** see [README](README.md) (STD-02, STD-03).
**See also:** [README](README.md) for how the standards fit together.

## Definition

Keep the cognitive load of every unit low: no single thing is too big to read whole without scrolling.

Every unit, and every view of the system, fits on one screen and within one reader's working memory: a person's attention, or the share of an agent's context it can read closely. When something grows past that, it is split, and the parts are reached by **zooming in**: the top level names a handful of parts, each part names its own handful, and detail appears only at the level where it is needed.

**The test:** *Can I read this whole thing in one go, without scrolling, and explain it?* If not, it is too big.

## Why it matters

- **People** hold only a handful of things in mind at once. Past one screen, they lose the start by the time they reach the end.
- **Agents** read small units completely. Long ones get skimmed, and skimming is where shortcuts, missed cases and spec violations come from.
- **Review.** A change to a small unit can be checked in full. A change to a huge one gets a rubber stamp.
- **Zooming beats scrolling.** A tree you can zoom into (product → area → requirement → code) can be understood at any level. A long flat list can only be scrolled.

---

## Limits

These are the default limits. This table is their only home (DRY-07); other standards and projects reference it rather than repeating the numbers.

| ID | Unit | Limit |
| --- | --- | --- |
| **COG-01** | Function or method | 40 lines |
| **COG-02** | Source file | 300 lines |
| **COG-03** | Children per level (items in a list, sections in a doc, functions in a file's public interface, files in a folder, areas in a spec) | 7, ideally; 9 at most |
| **COG-04** | Nesting depth (indentation, if/loop nesting, heading levels within one page) | 3 |
| **COG-05** | Function parameters | 4 |
| **COG-06** | Spec requirement, including its acceptance criteria | One screen (about 40 lines) |
| **COG-07** | Doc page, prompt, or other single readable view | One screen per section; a page that needs more is split into linked pages |

A project may tighten a limit, or loosen one with a stated reason (STD-03).

## Rules

- **COG-08: Zoom, don't scroll.** When something passes a limit, split it into parts and give the parent a short list of them (COG-03). What each level may hold is set by DRY-03 and DRY-05.
- **COG-09:** Retired. Moved to STD-03.

---

## When size is fine

Limits are a signal, not the goal. Don't split for the number's sake:

- **Data, not logic.** Lookup tables, fixtures, translations and generated files can be long; nobody reads them top to bottom. Mark them (STD-03).
- **Linear steps.** A function that does one job in a clear straight line, slightly over the limit, can beat the same job scattered across five tiny functions. Check SRP first: if it's one job, a small overage is acceptable.
- **Splitting must reduce what you hold in mind.** If the pieces only make sense read together, the split made things worse. Merge them back.

## How a reviewer checks

A change violates COG if any of these are true:

1. It pushes a unit past a limit in the table, with no STD-03 note.
2. A list, folder, interface or spec level grows past COG-03 instead of gaining a new level.
3. Reading the changed unit requires scrolling or jumping around to understand it.

**The fix** is to find the natural parts (usually its separate responsibilities, SRP-01), give each its own unit, and leave the parent as a short list that zooms into them.
