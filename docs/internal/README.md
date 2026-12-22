# Maintainer guidance

For people maintaining Theme Elementary. To build a client theme, start with [Getting Started](../getting-started.md).

The [maintenance guide](maintenance.md) covers:

- Release validation, including the init cleanup checks, and releases.
- Dependency updates and working against a local checkout of a dependency.
- Keeping `AGENTS.md`, the skills and the prompts in step.
- Building and publishing these docs.
- Known gaps.

All dependencies install from Packagist and npm. Local overrides are only for [dependency development](maintenance.md#local-dependency-development). Validation results should name the starter commit and the dependency revisions.
