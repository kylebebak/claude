Generate a PR description for the current branch.

The base branch is: $ARGUMENTS (default to `main` if not provided).

Run `git diff $ARGUMENTS` to get the full diff against the base branch.

Summarize the changes as a PR description in GFM syntax:

- A short imperative subject line (50 chars or less, no special formatting, no `#` prefix) as a top-level heading
- A bulleted, unindented list with one bullet per logical change, each concise and specific
- Wrap names for "code objects" (classes, functions, vars, etc) in backticks, e.g. `Foo`

When you have the PR description ready, pipe the "original" GFM plaintext to `pbcopy`, and render it to the terminal. Output only the commit message text — no explanation, no code fences.

Also, given that you've just looked at the diff, flag anything that looks "weird" or "wrong" to you, but only if it's subtantial. Output a bulleted list after the PR summary. If you find nothing worthy of inclusion it's fine if the list is empty.
