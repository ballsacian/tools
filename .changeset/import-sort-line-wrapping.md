---
'shadcn-drift': patch
---

Sort imports the same way whether or not Prettier wrapped them.

Imports were sorted as raw text before the formatter pass, and the two sides
are wrapped at different widths: upstream at the registry's, your copy at your
`printWidth`. A wrapped `import {` sorts ahead of `import { Command…` (a newline
is below a space) while the same import on one line sorts after it, so a stock
file reported drift and no on-disk import order could make it match. Measured on
new-york-v4 `command.tsx` vendored at 120 columns. Imports are now ordered by
their one-line, single-quoted, semicolon-free form with comments dropped, so
line wrapping, quote style, a trailing semicolon and a trailing comma before a
comment no longer affect the order.

**If you use `--offline`:** a lock written by an earlier version hashed the old
order. A file whose imports now sort differently may report
`changed-since-lock` although nobody edited it. This is not limited to wide
`printWidth`s: any file with a wrapped `import {` next to a one-line
`import { X…` can move, at the default 80 columns too. Refresh the lock with
`--update-lock`, which runs the network check and prints its report before
writing.
