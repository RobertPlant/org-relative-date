# AGENTS.md

## Code style

Run `make` before committing: byte-compile with warnings as errors, `checkdoc`, then the ERT suite. CI runs
the same three on Emacs 27.1 to 31.1, so nothing newer than `Package-Requires` allows.

- Every symbol starts with `org-relative-date-`, and internal ones with `org-relative-date--`. A single dash
  only for what users call or set (the modes, options, face, `-format-days`). Delete what nothing uses,
  `require`s included, and any function that only passes its arguments on to another.
- `defgroup`, `defcustom`, `defface` and `defvar` at the top of the file. Every `defcustom` has `:type` and
  `:group`, and the options keep `:set` / `:initialize` so changing one repaints open buffers.
- A one-line docstring on every function and variable, in the imperative ("Remove overlays between BEG and
  END."). `checkdoc` must stay clean.
- `;;;###autoload` on the modes and interactive commands only.
- `let*` names each step and each condition (`(is-org (derived-mode-p 'org-mode))`), then `when` for guards
  and `cond` / `pcase` for cases. Close parens on the last line, never on their own.
- Helpers compute and return values. Overlays, timers and hooks only change in the mode functions and the
  `jit-lock` callback. Buffer-local hooks use the `nil t` local arguments.
- A list read back from storage drops only the entries that fail their check, with a `message` for each,
  never the whole list.
- Dates, URL encoding and parsing come from the built-ins (`format-time-string`, `iso8601-parse`,
  `url-hexify-string`) or a well-used package, built-ins first. A hand-written version gets the edge cases
  wrong.
- `seq-*` and `mapcar` over loops. `dolist` only where the body is a side effect (making overlays).
- Nothing destructive on values you were given: `remove` not `delete`, `append` not `nconc`, `reverse` not
  `nreverse`. No `setq` on an argument, plain `let` for temporaries.
- Nor change a value once it's made, a list a call returned included: no `sort`, `setcar` or `nconc` on it.
  `seq-sort` copies (keyword `sort` is Emacs 30, newer than `Package-Requires`). A list the function is still
  building with `push` is fine.
- Values first, then effects: the `let*` bindings work out everything the body needs, label text included,
  then the body makes the overlays and changes timers and hooks together. Only a value that needs an effect's
  result comes after it.
- A list is plural and each thing in it singular, a lambda's argument included: `(dolist (overlay (overlays-in
  beg end)) ...)`, never `o`, `buf` or `x`. A sort's comparator keeps `(a b)` and a `condition-case` error
  `err`. Never `i` / `j`, which don't say what's being walked. No abbreviations.
- A function's name is a verb and its object: `count` / `format` for a value worked out from what it's given,
  `add` / `remove` for overlays, `-p` for a predicate. Not a bare noun (`--days`, `--labels`) or a noun and a
  preposition.
- No banner comments over a group of functions or tests (`;;;; Helpers`); the names say what they are.
  `;;; Commentary:` and `;;; Code:` are package headers and stay.
- Never `funcall` a symbol looked up from an alist or built with `intern`. Calling the user's
  `org-relative-date-formatter` is fine.
- Share a helper at its third copy, not its second. A `format` or `concat` of a string isn't worth a helper.
- No fallbacks for what can't happen: no `bound-and-true-p` on a variable this file defines, no `(or x
  default)` on a value that is never nil. Drop it, or fix whatever lets it be unbound.
- Functions under ~50 lines. Comments are rare one-line notes on why, with no ticket or spec references
  (`#12:`), which go stale once the ticket closes.
- New behaviour gets an ERT test in `test/org-relative-date-test.el`. Every new test has to fail with the line
  it covers broken (drop a check, flip a comparison) before it's kept; one that still passes tests nothing.
- No em-dashes in code, comments or docs. Use a comma, hyphen or full stop.
- Wrap Markdown prose at 80 columns. Tables, headings, URLs and code blocks stay on one line.
- Commit messages are one line, past tense, full stop, under about 60 characters: `Added an optional
  format-time-string suffix after the label.` Say what changed, not how. A body only for the why the diff
  can't show.
- Review fixes fold into the commit they fix (`git commit --fixup`, then autosquash), not a `fix review`
  commit on the end.

## Development

```bash
make            # byte-compile (warnings fatal), checkdoc, then run the tests
make compile
make checkdoc
make test
make clean
```

Set `EMACS` to test against another build, e.g. `make test EMACS=emacs-27.1`.

CI runs the same three targets on Emacs 27.1, 28.2, 29.4, 30.2 and 31.1, and separately runs `package-lint`.
The `snapshot` job is advisory: keep it out of the branch's required status checks, but do look at it, since
it reports failure honestly rather than being masked.

`make test` fails if fewer than `run-tests-minimum` tests actually run, so a suite that quietly stops being
discovered can't report a green build.

Overlays are `after-string`s painted lazily through `jit-lock`, so only the visible part of a buffer is
scanned. A timer checks the date every minute and repaints when it changes. Where `time-uuid-mode` replaces
text with a `display` property, this appends, keeping the original text visible and editable.
