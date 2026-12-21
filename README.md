# Personal Context Map (PCM)

Personal Context Map (PCM) is an exploratory project about structuring long-term personal context so it can be inspected, selectively shared, and evaluated across language models. The project is in an early design and schema-validation stage, not a production system or a completed research study.

## Current version

Schema v0.1.0 is an initial, revisable format proposal. It is not a finalized ontology or a claim that personal analysis is reliable. The specification is the source of truth for field meaning and cross-record rules:

- [Specification](schema/pcm_v0.1_specification.md): design decisions, field semantics, and validation rules
- [JSON Schema](schema/pcm_v0.1.schema.json): Draft 2020-12 structural constraints for datasets and taxonomy documents
- [Taxonomy](schema/pcm_v0.1.taxonomy.json): eight initial top-level categories with provisional subcategories
- [Synthetic example](examples/pcm_v0.1_example.json): fabricated dataset for schema and logic checks

The model separates four dimensions: Classification, Relational, Epistemic, and Temporal. Records are organized by abstraction layer: L0 source index, L1 observations, L2 structured context, and L3 synthesis. Information type is independent of classification; evidence links and relation records are separate, traceable objects. `scope` carries situational qualifiers without defining a fifth dimension.

Passing JSON Schema validation does not establish referential integrity, factual accuracy, or personalization quality. Cross-record rules in the specification require separate logical checks. Taxonomy subcategories, concrete enums, temporal handling, and other v0.1 choices remain subject to review in synthetic experiments.

## Data and privacy boundary

Examples in the public repository must remain synthetic. Do not commit raw conversations, excerpts from real conversations, real PCM records, detailed evaluations, credentials, or other personal data. Local private material belongs outside this repository in the sibling `../PCM-Private/` directory, organized by the project owner. The public repository contains no analysis pipeline, automated extraction, or search system.

The `synthetic` field is a data declaration, not proof that content is synthetic; review examples before publishing them.

## Repository layout

- `schema/` - versioned specification, JSON Schema, and taxonomy
- `examples/` - synthetic fixtures only
- `docs/` - supporting concepts and project documentation
- `decisions/` - design decisions and unresolved questions
- `experiments/` - exploratory evaluation plans and, later, synthetic results
- `src/` - reserved for possible future implementation

No real personal-data analysis or cross-model evaluation has been conducted. Any future experiment should define its protocol, evaluation criteria, and privacy handling before processing personal data.
