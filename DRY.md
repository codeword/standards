# DRY: Don't Repeat Yourself

**Standard ID prefix:** `DRY`
**Applies to:** code, specs, docs, config, prompts, and anything else in a repo that states a fact.
**Changes:** rarely. A project that needs an exception records it in that project, never by editing this file (see DRY-12).

## Definition

Every piece of knowledge has exactly one authoritative home. Everywhere else, it is referenced, not restated.

"Knowledge" means a fact, rule, decision, number, behavior or definition: something that, if it changed, would need to change everywhere it appears. DRY is about knowledge, not about text. Two passages that look alike but would change for different reasons are not duplicates. One fact stated in two different wordings *is* a duplicate.

**The test:** *If this fact changed, how many places would I have to edit?* The answer should be one.

## Why it matters

- **Drift.** Copies fall out of sync. Then nobody knows which one is true, and agents pick whichever they read first.
- **Weight.** Repeated detail makes specs too long to hold in your head, so people stop reading them, and reviews stop catching things.
- **Cost of change.** A one-line decision turns into a hunt across files.

---

## Rules

### General

- **DRY-01: One home per fact.** Each fact, rule, number or definition is stated in exactly one place.
- **DRY-02: Reference, don't restate.** Elsewhere, point to it by ID or link. A pointer may carry a short label so the reader knows what it is ("see GEN-03, the writer's inputs"), but not the content.
- **DRY-03: The home is the most specific place that owns it.** A detail lives at the lowest level where it matters. Higher levels summarize and link down; they never copy up.
- **DRY-04: Change it at home.** When a fact changes, edit its home and nothing else. If anything else needs editing too, that is a DRY violation to fix in the same change.

### Specs

- **DRY-05: Specs are a tree, and each level has its own job.**

  | Level | Holds | Never holds |
  | --- | --- | --- |
  | Product | Name, one-line purpose | Features, behaviors |
  | Vision | Areas and the outcome of each, in a sentence | Behaviors, numbers, UI details |
  | Release | Which requirement IDs ship, and the release goal | The requirements' content |
  | Area | The requirements for one area of the product | Other areas' requirements |
  | Requirement | One behavior, with its exact details and acceptance criteria | Anything another requirement already says |

  Zooming in adds detail. Zooming out never repeats it.

- **DRY-06: One requirement, one ID, one home.** A requirement is written in full once, in its area. Release plans, roadmaps, issues, tests and commits list its ID; they never paraphrase it.
- **DRY-07: Numbers and names are facts.** A limit (e.g. "250–400 words"), a default, a model name or a label is stated in one requirement. Other places reference that requirement instead of repeating the number.
- **DRY-08: Shared terms go in a glossary.** If a term ("beat", "fork", "read pointer") needs defining, define it once in the project glossary. Specs use the word; they don't redefine it.
- **DRY-09: Cross-cutting rules live in standards.** Rules that apply to every project (this file, file-size limits, KISS) live in the standards repo. A project spec says which standards it follows by ID; it does not restate them.
- **DRY-10: Examples illustrate; they don't specify.** An example may appear where it helps understanding, but it is never the only place a rule is stated, and changing an example never changes behavior.

### Code

- **DRY-11: Code follows the same rule.** Logic, constants, schemas and prompts each have one home. Configuration and types are derived from a single source where possible, not hand-copied.

### Governance

- **DRY-12: Exceptions are local and explicit.** If a project needs to repeat something on purpose, it says so where it does it, citing DRY-12 and the reason. The standard itself is not edited to fit one case.

---

## When repetition is fine

DRY is about knowledge, not keystrokes. These are not violations:

- **Coincidental likeness.** Two things that look alike today but would change for different reasons. Merging them couples things that should be independent.
- **Rule of three.** One copy is fine; on the second, take note; by the third, extract a single home.
- **Tests.** A test may restate the expected value it checks. The test is the second, independent statement that catches drift.
- **A one-line orientation.** A summary at a higher level ("MVP: text only, fork on any word") is fine if it carries no detail that could drift: no numbers, no rules, no edge cases.

## How a reviewer checks

A change violates DRY if any of these are true:

1. It states a fact that already has a home elsewhere (search for the key nouns and numbers).
2. It changes a fact in one place, and the same fact still appears elsewhere unchanged.
3. A higher-level doc gains detail that belongs to a requirement (DRY-05).
4. A release, issue or test describes a requirement instead of citing its ID (DRY-06).
5. A number, name or default appears in more than one spec (DRY-07).
6. A term is defined outside the glossary (DRY-08), or a standard is restated in a project (DRY-09).

**The fix** is always the same: pick the home (DRY-03), keep the fact there, and replace every other copy with a reference.
