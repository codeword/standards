# Standards

Cross-project standards that agents check code, specs and docs against. Projects cite them by ID (DRY-2.3) and never restate them.

**Status:** draft. IDs may still be renumbered (STD-1.3).

| Standard | Prefix |
| --- | --- |
| [DRY: Don't Repeat Yourself](DRY.md) | `DRY` |
| [Single Responsibility](SRP.md) | `SRP` |
| [Cognitive Load](COGNITIVE-LOAD.md) | `COG` |

Each standard's top-level rules are its pitch (STD-1.2). DRY gives each fact one home, SRP gives each home one job, and COG keeps each home small enough to read whole.

## Rules for all standards

### STD-1: Every rule has a dotted ID.

- **STD-1.1: Format.** `PREFIX-N` for a top-level rule, `PREFIX-N.N` for a detail under it, `PREFIX-N.N.N` for a detail under that. No deeper (COG-2.3).
- **STD-1.2: Top level is the pitch.** A top-level rule is one line (COG-2.1); its sub-rules hold the detail.
- **STD-1.3: Clean while draft, frozen once cited.** While draft, removed rules are deleted and the rest renumbered. Once anything outside this repo references them, IDs are never renumbered or reused, and a removed rule keeps its number, marked retired.

### STD-2: Standards change slowly.

- **STD-2.1:** A standard is edited only to improve it for every project. A need from one project, one case or one discussion is never written into a standard.

### STD-3: Exceptions are local.

- **STD-3.1:** When a project breaks a rule on purpose, it says so where it does it, citing the rule's ID and the reason.
