# SRP: Single Responsibility

**Applies to:** functions, modules, files, services, specs, docs, prompts and agents.
**Changes and exceptions:** see [README](README.md) (STD-2, STD-3).

## Definition

Every unit has one job, and one reason to change.

"One reason to change" means one source of change: one concern, one owner, one decision that, if it moved, would require editing this unit. If you can imagine two unrelated reasons to edit something (say, "the story prompt changed" and "the storage format changed"), it has two responsibilities and should be two units.

**The test:** *Can I say what this does in one sentence, without "and"?*

## Rules

### SRP-1: Every unit has one job.

- **SRP-1.1: One sentence, no "and".** Each unit's job can be described in one sentence without "and", "or" or "also".
- **SRP-1.2: Names state the job.** A name that needs "and", "manager", "utils", "helpers", "misc" or "common" usually hides several jobs.
- **SRP-1.3: Size is a symptom.** A unit over the COG limits is a prompt to check SRP-1.1: it is often doing more than one job. Size alone is not an SRP violation.

### SRP-2: Split anything with two reasons to change.

- **SRP-2.1: Separate deciding from doing.** Logic that decides (rules, calculations, choices) is kept apart from code that does I/O (network, storage, UI, model calls), so each can change and be tested on its own.
- **SRP-2.2: Layers don't leak.** UI code doesn't build prompts, prompt code doesn't touch storage, storage code doesn't format for display. Each layer talks to the next through a small interface.
- **SRP-2.3: One behavior per requirement.** Each spec ID describes one behavior with one set of acceptance criteria. A requirement with "and" in its title becomes two IDs.
- **SRP-2.4: One concern per spec area.** A requirement that seems to belong to two areas lives in the one that owns it; the other references it (DRY-2.1).
- **SRP-2.5: One task per prompt.** A model call does one task with one output shape (e.g. "classify the input", "write the next beat").
- **SRP-2.6: One role per agent.**

## Why it matters

- **Comprehension.** A unit with one job can be understood on its own, without holding the rest of the system in mind.
- **Safe change.** Editing one responsibility can't break another one that happens to share the same function or file.
- **Testing and tracing.** One job means one set of behaviors to test, and a clean line from each requirement ID to the code that implements it.

## When it's fine to keep things together

- **Cohesion.** Things that always change together belong together. Splitting them only makes every change touch two places.
- **Glue.** A short function whose one job is to call a few others in order has one responsibility: the sequence.
- **Throwaway code.** Spikes and one-off scripts can bend the rule if marked as such (STD-3).

## How a reviewer checks

A change violates SRP if any of these are true:

1. A unit's one-sentence description needs "and", or its name is vague or compound. (SRP-1.1, SRP-1.2)
2. A unit is over the COG limits, and on inspection does more than one job. (SRP-1.3)
3. The change edits one unit for two unrelated reasons, or two unrelated requirement IDs trace to the same function. (SRP-2)
4. Business logic is mixed into I/O, UI, prompt-building or storage code. (SRP-2.1, SRP-2.2)
5. A requirement covers more than one behavior, or a spec area covers more than one concern. (SRP-2.3, SRP-2.4)
6. A prompt asks for several tasks, or an agent has several roles. (SRP-2.5, SRP-2.6)

**The fix:** name each responsibility, give each its own unit, and connect them through a small interface.
