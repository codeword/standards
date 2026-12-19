# SRP: Single Responsibility

**Standard ID prefix:** `SRP`
**Applies to:** functions, modules, files, services, specs, docs, prompts and agents.
**Changes:** rarely. A project that needs an exception records it in that project, never by editing this file (see SRP-10).
**Related:** [DRY](DRY.md) gives each fact one home; SRP gives each home one job; [FIH](FITS-IN-YOUR-HEAD.md) keeps each home small enough to read whole.

## Definition

Every unit has one job, and one reason to change.

"One reason to change" means one source of change: one concern, one owner, one decision that, if it moved, would require editing this unit. If you can imagine two unrelated reasons to edit something (say, "the story prompt changed" and "the storage format changed"), it has two responsibilities and should be two units.

**The test:** *Can I say what this does in one sentence, without "and"?* If the sentence needs "and", "or", or "also", it is probably doing more than one job.

## Why it matters

- **Comprehension.** A unit with one job can be read whole, by a person or by an agent, and understood without holding the rest of the system in mind.
- **Safe change.** Editing one responsibility can't break another one that happens to share the same function or file.
- **Testing and tracing.** One job means one set of behaviors to test, and a clean line from each requirement ID to the code that implements it.
- **Agents.** Models read small, focused units completely. Large mixed units get skimmed, and skimming is where shortcuts and missed cases come from.

---

## Rules

### General

- **SRP-01: One job per unit.** Each function, module, file, service, spec and prompt has one responsibility, describable in one sentence without "and".
- **SRP-02: One reason to change.** If two unrelated changes would both touch the same unit, split it so each change touches only its own unit.
- **SRP-03: Size is a symptom.** A unit over the size limits in [FIH](FITS-IN-YOUR-HEAD.md) is a prompt to check SRP-01: it is often doing more than one job. Size alone is not an SRP violation.
- **SRP-04: Names state the job.** A unit's name says its one job. A name that needs "and", "manager", "utils", "helpers", "misc" or "common" usually hides several jobs.

### Code

- **SRP-05: Separate deciding from doing.** Logic that decides (rules, calculations, choices) is kept apart from code that does I/O (network, storage, UI, model calls), so each can change and be tested on its own.
- **SRP-06: Layers don't leak.** UI code doesn't build prompts, prompt code doesn't touch storage, storage code doesn't format for display. Each layer talks to the next through a small interface.

### Specs

- **SRP-07: One requirement, one behavior.** Each spec ID describes one behavior with one set of acceptance criteria. A requirement with "and" in its title is split into two IDs.
- **SRP-08: One area, one concern.** Each spec area (or file) covers one part of the product. A requirement that belongs to two areas is placed in the one that owns it, and the other references it (DRY-02).

### Prompts and agents

- **SRP-09: One prompt, one task.** A model call does one task with one output shape (e.g. "classify the input", "write the next beat"), not several tasks at once. An agent has one role.

### Governance

- **SRP-10: Exceptions are local and explicit.** If a project keeps two responsibilities together on purpose (e.g. a tiny script), it says so where it does it, citing SRP-10 and the reason. The standard itself is not edited to fit one case.

---

## When it's fine to keep things together

SRP is about reasons to change, not about making everything tiny. These are not violations:

- **Cohesion.** Things that always change together belong together. Splitting them only makes every change touch two places.
- **Clear, linear code.** A longer function that does one job step by step can be clearer than the same job chopped into pieces just to hit a size. Don't split for the number's sake.
- **Glue.** A short function whose one job is to call a few others in order (an orchestrator) has one responsibility: the sequence.
- **Throwaway code.** Spikes and one-off scripts can bend the rule if marked as such (SRP-10).

## How a reviewer checks

A change violates SRP if any of these are true:

1. A unit's one-sentence description needs "and" (SRP-01).
2. The change edits one unit for two unrelated reasons, or two unrelated requirement IDs trace to the same function (SRP-02).
3. A unit is over the FIH limits, and on inspection does more than one job (SRP-03).
4. A name is vague or compound: `utils`, `manager`, `handleAndSave` (SRP-04).
5. Business logic is mixed into I/O, UI, prompt-building or storage code (SRP-05, SRP-06).
6. A spec requirement covers more than one behavior, or a spec area covers more than one concern (SRP-07, SRP-08).
7. A prompt asks the model to do several tasks or return several unrelated things (SRP-09).

**The fix** is always the same: name each responsibility, give each its own unit, and connect them through a small interface.
