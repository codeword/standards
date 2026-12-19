# Standards

Cross-project standards that agents check code, specs and docs against. Projects cite them by ID (DRY-09) and never restate them.

**Status:** draft. IDs may still be renumbered (STD-01).

| Standard | Prefix | Its one job |
| --- | --- | --- |
| [DRY: Don't Repeat Yourself](DRY.md) | `DRY` | Each fact has one home. |
| [Single Responsibility](SRP.md) | `SRP` | Each home has one job. |
| [Cognitive Load](COGNITIVE-LOAD.md) | `COG` | Each home is small enough to read whole. |

## Rules for all standards

- **STD-01: IDs.** Every rule has an ID, `PREFIX-NN`. While these standards are in draft, IDs are kept clean: removed rules are deleted and the rest renumbered. Once anything outside this repo references them, IDs are frozen: never renumbered or reused, and a removed rule keeps its number, marked retired.
- **STD-02: Standards change slowly.** A standard is edited only to improve it for every project. A need that comes from one project, one case or one discussion is never written into a standard.
- **STD-03: Exceptions are local.** Every exception is explicit: when a project breaks a rule on purpose, it says so where it does it, citing the rule's ID and the reason.
