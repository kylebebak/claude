Generate a commit message for the current staged changes.

Run `git diff --staged`. If the output is empty, run `git diff` instead. And if this output is empty, run `git diff HEAD~1`.

Summarize the changes as a commit message in GFM syntax:

- A short imperative subject line (50 chars or less, no special formatting, no `#` prefix) as a top-level heading
- A bulleted, unindented list below with one bullet per logical change, each concise and specific
- Wrap names for "code objects" (classes, functions, vars, etc) in backticks, e.g. `Foo`

When you have the PR description ready, pipe the "original" GFM plaintext to `pbcopy`, and render it to the terminal. Output only the commit message text — no explanation, no code fences.
