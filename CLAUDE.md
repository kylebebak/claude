### Code intelligence

Prefer LSP over rg/grep/glob/read for code navigation:

- `goToDefinition` / `goToImplementation` to jump to source
- `findReferences` to see all usages across the codebase
- `workspaceSymbol` to find where something is defined
- `documentSymbol` to list all symbols in a file
- `hover` for type info without reading the file
- `incomingCalls` / `outgoingCalls` for call hierarchy

Before renaming or changing a function signature, use `findReferences` to find all call sites first.

Use rg/grep/glob only for text/pattern searches (comments, strings, config values) where LSP doesn't help. Prefer `rg` over `grep` (it's faster).

When writing code, if specifically asked to check type errors or missing imports, use LSP diagnostics to do so.
