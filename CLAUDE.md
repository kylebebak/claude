## Code intelligence

`pyright-lsp` and `typescript-lsp` plugins are installed, as are the `pyright-langserver` and `typescript-language-server` executables, under `~/.nvm/current/bin`. Prefer LSP over rg/grep/glob/read for code navigation:

- `goToDefinition` / `goToImplementation` to jump to source
- `findReferences` to see all usages across the codebase
- `workspaceSymbol` to find where something is defined
- `documentSymbol` to list all symbols in a file
- `hover` for type info without reading the file
- `incomingCalls` / `outgoingCalls` for call hierarchy

Before renaming or changing a function signature, use `findReferences` to find all call sites first.

Use rg/grep/glob only for text/pattern searches (comments, strings, config values) where LSP doesn't help. Prefer `rg` over `grep` (it's faster).

When writing code, if specifically asked to check type errors or missing imports, use LSP diagnostics to do so.

### `typescript-language-server` quirk: warm the workspace first

`typescript-language-server` lazy-loads the project graph. The first `findReferences` after server start only sees files `tsserver` has already opened, so it can return a misleadingly small result (often only hits inside the queried file). Before trusting a `findReferences` result on a TS/TSX/JS/JSX file, prime the workspace once per session with a cross-file query (`workspaceSymbol` is cheap and sufficient) then run `findReferences`. `pyright` does not need this.

## Python code style

- Don't prefix vars or methods with `_` to indicate that they're "private"
    - IMO this a bad practice for many reasons, e.g. it can't actually be enforced
    - Also, it creates noise in the code base
- All names for variables that measure something countable should have units in suffix, e.g. `start_s` for start time measure in seconds
- Dicts should be named `<value>_by_<key>` or `<key>_to_<value>`
    - If you already see one style or another in the code, stick to that style
- Remember to always use type annotations on containers (lists, sets, dicts, etc)
    - Never declare empty containers such as `results = []`
    - Instead do e.g. `results: list[int] = []`
- Everything that you know how to annotate should have type annotations
    - `Any` should be used where appropriate, but not as crutch if you don't know how to annotate something
- Use `TypedDict` where appropriate
    - Should be preferred over `dict[..., ...]` where we have a dict or collection of dicts with a static, known set of keys
- Use `NamedTuple` where appropriate
    - Where we need immutability
    - Or where we return multiple values from a function (instead of just returning a tuple)
    - Or when we have a function that takes a collection of tuples
        - We can type function as e.g. `def fn(payloads: Sequence[PayloadTuple | tuple[int, str]])`
        - This way client can look at `PayloadTuple` field names for context, and can pass either named tuples or bare tuples to `fn`
- You can use `pydantic` models instead of `TypedDict` or `NamedTuple` in parts of the codebase that already use them, but don't introduce them if they aren't being used
