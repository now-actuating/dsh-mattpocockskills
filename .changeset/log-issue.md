---
"mattpocock-skills": minor
---

New `log-issue` skill logs a not-yet-refined idea as an issue already in the spec's shape, labelled with its category and `needs-triage`, without grilling it. `to-spec` now rewrites such a logged issue in place (swapping `needs-triage` for `ready-for-agent`) instead of filing a second issue, so one idea stays one issue from logging to tickets.
