# Personal Context Map (PCM)

Personal Context Map is an exploratory project investigating structured, evolving, and transferable representations of personal context for LLM personalization. The project is currently in the design stage.

## Purpose and scope

PCM explores how information such as preferences, goals, and constraints might be represented in a form that a person can inspect and that different language models can use. The initial direction is a model-neutral JSON representation, not a particular application or automated profiling system.

This is a personal exploratory project, not a production system or a formal academic research project. The analysis pipeline is not implemented. Initial work is limited to clarifying concepts, sketching a schema, and planning evaluations. Examples must be synthetic; do not add real personal data, conversation logs, credentials, or personal analysis results.

## Conceptual architecture

The initial representation is intended to combine:

- **Hierarchical classifications** to group context, such as `learning.preferences`.
- **Entries** that express a piece of context, with references to its supporting evidence.
- **Graph-like relationships** between entries, such as one preference supporting another.
- **Evidence provenance** describing where an entry came from, without requiring raw conversation logs.
- **Temporal attributes** to distinguish when something was observed from when it is considered applicable.

`schema/pcm.schema.json` is an initial, deliberately small schema sketch, and `examples/` contains fabricated data to illustrate it. Neither is a finalized specification.

## Evolving schema

The schema is expected to change as concepts are tested. Proposed changes and design trade-offs can be recorded in `decisions/`; schema versions and migration needs should be considered before representations are treated as stable. Compatibility, uncertainty, and user control are open design questions.

## Planned cross-model evaluation

Future experiments may compare how different models use the same synthetic context map on representative personalization tasks. The evaluation should consider usefulness and consistency across models, as well as whether context remains interpretable and portable. No evaluation has been conducted yet, and no real personal data is needed for the planned exploratory work.

## Repository layout

- `docs/` — project notes and conceptual documentation
- `schema/` — draft JSON schema
- `decisions/` — design decisions and open questions
- `experiments/` — plans for exploratory evaluation
- `examples/` — synthetic JSON examples only
- `src/` — reserved for future implementation; no analysis pipeline yet
