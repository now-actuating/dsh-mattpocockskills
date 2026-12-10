---
name: log-issue
description: Log a not-yet-refined idea (a feature to add, change or remove someday) as an issue on the project issue tracker, without grilling it now.
disable-model-invocation: true
---

First, call the Skill tool with "skills-target-repo" to decide the target repository. Every path and command in this skill is relative to that target repository (TARGET_ROOT).

The issue tracker and triage label vocabulary should have been provided to you, from the target repository's `docs/agents/`. If not, follow the "Missing setup" step of `skills-target-repo`: ask whether to run `/skills-setup-matt-pocock-skills <target>` now, never borrow a home repo's configuration, and stop if the user declines.

# Log Issue

Log an idea on the issue tracker so it keeps until someone has time for it. **Capture, don't refine**: deciding belongs to `/skills-grill-with-docs`, which later sharpens this same issue, and `/skills-to-spec`, which rewrites it in place into a spec. One idea stays one issue for its whole life.

## Process

1. **Take the idea as given.** Keep the user's wording. Ask at most one question, and only when the change type or the category cannot be guessed. Record every other gap as an open question in the issue.
2. **Search for duplicates** on the tracker by domain concept, using the `GLOSSARY.md` vocabulary, not just the idea's wording. On a near match, ask whether to add the idea to that issue as a comment or file a new one.
3. **Write the issue** from the template below. Title: a short phrase in the project's domain vocabulary. Write the content in the user's language; keep the headings as they are, since `/skills-to-spec` rewrites by them.
4. **Publish** it to the issue tracker with one category label (`bug` or `enhancement`; removing a feature is an `enhancement`) and the `needs-triage` state role. Reply with the issue link only.

<logged-idea-template>

## Problem Statement

The situation or pain that prompted the idea, from the user's perspective, in their words.

## Solution

**Change type:** add | change | remove

The idea as the user sees it now. Provisional: grilling may overturn it.

## User Stories

_Not yet written: `/skills-to-spec` fills this in after grilling._

## Implementation Decisions

_Not yet decided._

## Testing Decisions

_Not yet decided._

## Out of Scope

_Not yet decided._

## Further Notes

**Open questions**

- Every gap you noticed, phrased as a question.

> Logged idea, not yet grilled. Refine it with `/skills-grill-with-docs`, referencing this issue; `/skills-to-spec` then rewrites this issue in place.

</logged-idea-template>
