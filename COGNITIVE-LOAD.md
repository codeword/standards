# COG: Cognitive Load

**Applies to:** functions, files, modules, specs, docs, prompts, and any view a person or agent reads.
**Changes and exceptions:** see [README](README.md) (STD-2, STD-3).

## Definition

Keep the cognitive load of every unit low: no single thing is too big to read whole without scrolling.

Every unit, and every view of the system, fits on one screen and within one reader's working memory: a person's attention, or the share of an agent's context it can read closely. When something grows past that, it is split, and the parts are reached by **zooming in**: the top level is a short list of one-line items, each opens into its own short list, and detail appears only at the level where it is needed.

**The test:** *Can I read this whole thing in one go, without scrolling, and explain it?*

## Rules

### COG-1: Nothing is too big to read without scrolling.

These limits are the only home for these numbers (DRY-1.2). A project may tighten one, or loosen one with a stated reason (STD-3).

| ID | Unit | Limit |
| --- | --- | --- |
| **COG-1.1** | Function or method | 40 lines |
| **COG-1.2** | Source file | 300 lines |
| **COG-1.3** | Function parameters | 4 |
| **COG-1.4** | Spec requirement, including its acceptance criteria | One screen (about 40 lines) |
| **COG-1.5** | Doc section, prompt, or other single readable view | One screen; longer means split into linked pages |

### COG-2: Zoom, don't scroll.

- **COG-2.1: Top level is the pitch.** Every top-level item (a rule, a spec area, a module's public interface) is one line that can be read as an elevator pitch. Detail lives only in its children.
- **COG-2.2: Short lists.** Each level has 7 children, ideally; 9 at most (items in a list, sections in a doc, files in a folder, areas in a spec).
- **COG-2.3: Shallow nesting.** At most 3 levels deep: indentation, if/loop nesting, heading levels within one page, and ID depth (`COG-2.3` is depth 2).
- **COG-2.4: Split by adding a level.** When something passes a limit, split it into parts and leave the parent as a short list of them. What each level may hold is set by DRY-1.1.

## Why it matters

- **People** hold only a handful of things in mind at once. Past one screen, they lose the start by the time they reach the end.
- **Agents** read small units completely. Long ones get skimmed, and skimming is where shortcuts, missed cases and spec violations come from.
- **Review.** A change to a small unit can be checked in full. A change to a huge one gets a rubber stamp.
- **Zooming beats scrolling.** A tree you can zoom into (product → area → requirement → code) can be understood at any level. A long flat list can only be scrolled.

## When size is fine

- **Data, not logic.** Lookup tables, fixtures, translations and generated files can be long; nobody reads them top to bottom. Mark them (STD-3).
- **Linear steps.** A function that does one job in a clear straight line, slightly over the limit, can beat the same job scattered across five tiny functions. Check SRP first: if it's one job, a small overage is acceptable.
- **Splitting must reduce what you hold in mind.** If the pieces only make sense read together, the split made things worse. Merge them back.

## How a reviewer checks

A change violates COG if any of these are true:

1. It pushes a unit past a COG-1 limit, with no STD-3 note.
2. A top-level item carries detail instead of a one-line pitch. (COG-2.1)
3. A list, folder, interface or spec level grows past COG-2.2, or nesting passes COG-2.3, instead of gaining a new level. (COG-2.4)
4. Reading the changed unit requires scrolling or jumping around to understand it.

**The fix:** find the natural parts (usually its separate responsibilities, SRP-1), give each its own unit, and leave the parent as a short list that zooms into them.
