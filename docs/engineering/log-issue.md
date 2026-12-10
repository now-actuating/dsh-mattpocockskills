## What it does

`log-issue` logs an idea you are not ready to work on (a feature to add, change or remove someday) as one issue on your issue tracker, so it keeps until you have time for it.

It captures and does not refine. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) keeps your wording, asks at most one question, and writes every gap down as an open question instead of settling it. The issue is already in the shape of a [spec](https://www.aihero.dev/ai-coding-dictionary/spec), with only the sections you can fill today filled in, so the same issue can grow into the spec later.

## When to reach for it

You invoke this by typing `/skills-log-issue`, and the agent won't reach for it on its own.

| Where you are | What to run |
| --- | --- |
| An idea for someday, no time to think it through now | `/skills-log-issue` |
| Ready to think it through now | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) straight away, no need to log first |
| Someone else reported a bug or a request | [triage](https://aihero.dev/skills-triage) |

## Prerequisites

It publishes to your issue tracker, so [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) must first configure a tracker and the triage-label vocabulary for the target repository.

## One idea, one issue

The logged issue carries its category label (`bug` or `enhancement`) and `needs-triage`, and ends with a line marking it as a logged idea. That line is what lets the rest of the chain reuse the issue instead of piling new ones beside it:

| Step | What happens to the logged issue |
| --- | --- |
| `/skills-log-issue` | Created with the spec's headings, the category label and `needs-triage` |
| `/skills-grill-with-docs <repo> #<n>` | Read as the starting point; labels unchanged |
| `/skills-to-spec` | Rewritten in place into the full spec; `needs-triage` becomes `ready-for-agent` |
| `/skills-to-tickets` | Left as is; each ticket becomes its sub-issue |
| Dropped after [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) | Closed as `wontfix`, with the reason in a comment |

## Common questions

**Will `/skills-to-spec` file a second issue next to mine?**
No. When the conversation works from a logged issue, `to-spec` replaces that issue's title and body with the spec and swaps its state label. The tracker's edit history keeps the logged version.

**It shows up in triage's list. Should I triage it?**
No. `needs-triage` only says nobody has evaluated it yet. Triage is for issues that arrive from someone else; for your own logged idea, start `grill-with-docs` with the issue instead.

## It's working if

- Logging an idea takes one message and at most one question back.
- The new issue has all the spec's headings, with the undecided ones marked as not yet decided.
- After `/skills-to-spec`, the issue count did not go up: the logged issue became the spec.

## Where it fits

The step before the main build chain, for ideas that have to wait:

```txt
log-issue → grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

[grill-with-docs](https://aihero.dev/skills-grill-with-docs) makes the decisions this skill leaves open, and [to-spec](https://aihero.dev/skills-to-spec) turns the same issue into the spec. For the whole map, see [ask-matt](https://aihero.dev/skills-ask-matt).
