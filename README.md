# org-relative-date

[![CI](https://github.com/RobertPlant/org-relative-date/actions/workflows/ci.yml/badge.svg)](https://github.com/RobertPlant/org-relative-date/actions/workflows/ci.yml)

Show "3d away" and "2d ago" after every Org timestamp, inline in the file
itself, without ever changing it.

```org
* TODO Renew domain
  SCHEDULED: <2027-01-09 Sat>          166d away
* DONE Ship release
  CLOSED: [2026-07-27 Mon 15:30]       today
* Meeting notes
  <2026-07-28 Tue 10:00>               tomorrow
```

The labels are overlays, so nothing is written to disk and the timestamps stay
editable. Unlike the agenda, a plain `TODO` list or journal reads at a glance.

## Installation

### Via MELPA

```elisp
(use-package org-relative-date
  :hook (org-mode . org-relative-date-mode))
```

### Via Doom

```elisp
;; packages.el
(package! org-relative-date)

;; config.el
(add-hook 'org-mode-hook #'org-relative-date-mode)
```

## Examples

Turn it on for every Org buffer without a hook:

```elisp
(global-org-relative-date-mode 1)
```

Use your own wording and only annotate active timestamps:

```elisp
(setq org-relative-date-include-inactive nil)
(setq org-relative-date-formatter
      (lambda (days)
        (cond ((=  days 0) " (today)")
              ((>  days 0) (format " (in %d days)" days))
              (t           (format " (%d days ago)" (- days))))))
```

Append the ISO week number, as `<2026-09-23 Wed> 3d away W39`:

```elisp
(setq org-relative-date-extra-format " W%V")
```

Note only the visible part of a buffer is scanned, so large journals stay
responsive, and the labels repaint when the date changes.

## Customization

| Option | Default | Meaning |
|---|---|---|
| `org-relative-date-include-inactive` | `t` | Also annotate inactive `[…]` timestamps (`CLOSED:`, logbook lines), not just active `<…>` ones. Set to `nil` for a quieter, appointment-only view. |
| `org-relative-date-formatter` | `org-relative-date-format-days` | Function mapping a day delta (integer; negative = past, `0` = today) to the label string. Override to change wording, e.g. `"in 3 days"` instead of `"3d away"`. |
| `org-relative-date-extra-format` | `nil` | When non-nil, a `format-time-string` spec appended after the label, applied to *the timestamp's own date*. `" W%V"` gives the ISO week number, `" (day %j)"` the day of the year. Independent of the formatter, so a custom one keeps it. |
| `org-relative-date-face` | italic, light grey on dark backgrounds / dark grey on light ones | Face applied to the overlay text. Brighter than a plain comment so labels scan easily; falls back to `font-lock-comment-face` on terminals that report neither background. |
