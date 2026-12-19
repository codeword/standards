# DRY: Don't Repeat Yourself

**Applies to:** code, specs, docs, config, prompts, and anything else in a repo that states a fact.
**Changes and exceptions:** see [README](README.md) (STD-2, STD-3).

## Definition

Every piece of knowledge has exactly one authoritative home. Everywhere else, it is referenced, not restated.

"Knowledge" means a fact, rule, decision, number, behavior or definition: something that, if it changed, would need to change everywhere it appears. DRY is about knowledge, not text. Two passages that look alike but would change for different reasons are not duplicates. One fact stated in two different wordings *is* a duplicate.

**The test:** *If this fact changed, how many places would I have to edit?* The answer should be one.

## Rules

### DRY-1: Every fact has one home.

- **DRY-1.1: The home is the most specific place that owns it.** Detail lives at the lowest level where it matters; higher levels summarize and link down. For specs, each level holds only its own kind of content:

  | Level | Holds | Never holds |
  | --- | --- | --- |
  | Product | Name, one-line purpose | Features, behaviors |
  | Vision | Areas and the outcome of each, in a sentence | Behaviors, numbers, UI details |
  | Release | Which requirement IDs ship, and the release goal | The requirements' content |
  | Area | The requirements for one area of the product | Other areas' requirements |
  | Requirement | One behavior, with its exact details and acceptance criteria | Anything another requirement already says |

- **DRY-1.2: Values are facts.** A limit, default, model name or label is stated in one requirement or table; everything else references it.
- **DRY-1.3: Terms are defined once.** Definitions live in the project glossary. Specs use the word; they don't redefine it.
- **DRY-1.4: Cross-project rules live in the standards repo.** Rules that apply to every project (such as this file) are written here, not in projects.
- **DRY-1.5: Code too.** Logic, constants, schemas and prompts each have one home. Configuration and types are derived from a single source where possible, not hand-copied.

### DRY-2: Point to it, don't copy it.

- **DRY-2.1: Reference by ID or link.** A pointer may carry a short label so the reader knows what it is ("see GEN-03, the writer's inputs"), but not the content.
- **DRY-2.2: Plans, issues and tests cite IDs.** Release plans, roadmaps, issues, tests and commits list requirement IDs; they never paraphrase them.
- **DRY-2.3: Projects cite standards.** A project says which standards it follows by ID; it does not restate them.
- **DRY-2.4: Examples illustrate; they don't specify.** An example is never the only place a rule is stated, and changing an example never changes behavior.

### DRY-3: Change it in one place.

- **DRY-3.1: Edit the home only.** When a fact changes, edit its home and nothing else. If anything else also needs editing, that is a duplicate to remove in the same change.

## Why it matters

- **Drift.** Copies fall out of sync. Then nobody knows which one is true, and agents pick whichever they read first.
- **Weight.** Repeated detail makes specs longer than they need to be, which raises their cognitive load (see COG).
- **Cost of change.** A one-line decision turns into a hunt across files.

## When repetition is fine

- **Coincidental likeness.** Two things that look alike today but would change for different reasons. Merging them couples things that should be independent.
- **Rule of three.** One copy is fine; on the second, take note; by the third, extract a single home.
- **Tests.** A test may restate the value it checks. It is the independent second statement that catches drift.
- **A one-line orientation.** A higher-level summary ("MVP: text only, fork on any word") is fine if it carries no detail that could drift: no numbers, no rules, no edge cases.

## How a reviewer checks

A change violates DRY if any of these are true:

1. It states a fact that already has a home elsewhere (search for the key nouns and numbers). (DRY-1)
2. A higher-level doc gains detail that belongs lower down. (DRY-1.1)
3. A value appears in more than one spec, or a term is defined outside the glossary. (DRY-1.2, DRY-1.3)
4. A plan, issue, test or project describes a requirement or standard instead of citing its ID. (DRY-2)
5. It changes a fact in one place, and the same fact still appears elsewhere unchanged. (DRY-3)

**The fix:** pick the home (DRY-1.1), keep the fact there, and replace every other copy with a reference (DRY-2.1).
