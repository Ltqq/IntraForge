# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Layout

This repo uses a multi-context layout.

- Read `CONTEXT-MAP.md` at the repo root first.
- Use `CONTEXT-MAP.md` to find the relevant per-context `CONTEXT.md` files.
- Read `docs/adr/` for system-wide architectural decisions.
- Also check each context's `docs/adr/` directory for context-specific decisions.

## Expected file structure

```text
/
|-- CONTEXT-MAP.md
|-- docs/adr/
`-- src/
    |-- <context-a>/
    |   |-- CONTEXT.md
    |   `-- docs/adr/
    `-- <context-b>/
        |-- CONTEXT.md
        `-- docs/adr/
```

If these files do not exist yet, proceed silently. Do not flag their absence or suggest creating them upfront.

## Use the glossary's vocabulary

When output names a domain concept, use the term as defined in the relevant `CONTEXT.md`. Do not drift to synonyms the glossary explicitly avoids.

If the concept is missing, note it as a possible gap for `grill-with-docs`.

## Flag ADR conflicts

If output contradicts an existing ADR, surface the conflict explicitly instead of silently overriding it.
