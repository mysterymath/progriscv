# Working in this repo

## Editing files the user has open

README.md may be open in the user's nvim while Claude reviews it. Writing the
file from outside makes nvim reload the buffer.

- Review by reading. Give replacement text in chat unless asked to edit.
- When asked to fix or restore something, never fill a gap from an earlier read
  of the file: text the user wrote since then may be what was lost. Ask what
  belongs there, or look for it first with `jj op log`, then
  `jj --at-op <op> --ignore-working-copy file show -r @ README.md`.
- jj only snapshots when a jj command runs. Text that was never saved, or was
  written and lost between snapshots, exists only in nvim's undo history
  (`g-` or `:earlier 10m`).
