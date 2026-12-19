# CL: Cognitive Load

**Standard ID prefix:** `CL`
**Applies to:** functions, files, modules, specs, docs, prompts, and any view a person or agent reads.
**Changes:** rarely. A project that needs an exception records it in that project, never by editing this file (see CL-09).
**Related:** [SRP](SRP.md) says each unit has one job; CL (cognitive load) says each unit is small enough to read whole. [DRY](DRY.md) keeps the size down by not repeating things.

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
| **CL-01** | Function or method | 40 lines |
| **CL-02** | Source file | 300 lines |
| **CL-03** | Children per level (items in a list, sections in a doc, functions in a file's public interface, files in a folder, areas in a spec) | 7, ideally; 9 at most |
| **CL-04** | Nesting depth (indentation, if/loop nesting, heading levels within one page) | 3 |
| **CL-05** | Function parameters | 4 |
| **CL-06** | Spec requirement, including its acceptance criteria | One screen (about 40 lines) |
| **CL-07** | Doc page, prompt, or other single readable view | One screen per section; a page that needs more is split into linked pages |

A project may tighten a limit, or loosen one with a stated reason (CL-09).

## Rules

- **CL-08: Zoom, don't scroll.** When something passes a limit, split it into parts and give the parent a short list of them (CL-03). Each level shows only names and one-line summaries of the level below; detail lives at the bottom (DRY-03, DRY-05).
- **CL-09: Exceptions are local and explicit.** A unit that must exceed a limit (generated code, a data table, a long but linear algorithm) is marked where it lives, citing CL-09 and the reason. The standard itself is not edited to fit one case.

---

## When size is fine

Limits are a signal, not the goal. Don't split for the number's sake:

- **Data, not logic.** Lookup tables, fixtures, translations and generated files can be long; nobody reads them top to bottom. Mark them (CL-09).
- **Linear steps.** A function that does one job in a clear straight line, slightly over the limit, can beat the same job scattered across five tiny functions. Check SRP first: if it's one job, a small overage is acceptable.
- **Splitting must reduce what you hold in mind.** If the pieces only make sense read together, the split made things worse. Merge them back.

## How a reviewer checks

A change violates CL if any of these are true:

1. It pushes a unit past a limit in the table, with no CL-09 note.
2. A list, folder, interface or spec level grows past CL-03 instead of gaining a new level.
3. Reading the changed unit requires scrolling or jumping around to understand it.
4. A higher level of a doc or spec has filled up with detail instead of linking down (CL-08).

**The fix** is to find the natural parts (usually its separate responsibilities, SRP-01), give each its own unit, and leave the parent as a short list that zooms into them.
