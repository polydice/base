---
name: shortcut-ticket-check
description: Cross-checks a pull request's diff against the Shortcut ticket it references, using the get_shortcut_story MCP tool. Use during code review of any pull request whose title or branch name contains an sc-<id> reference (e.g. sc-118624), to verify the diff actually implements what the ticket describes.
---

# Cross-check a pull request against its Shortcut ticket

Use this skill whenever you are reviewing a pull request in this repository.

## When to use it

Look at the pull request's title AND its branch (head ref) name for a Shortcut
story reference matching the pattern `sc-\d+` (e.g. `sc-118624`). It may appear
either place, not necessarily both — for example a title like
`fix(sc-118624): switch to a direct Beehiiv API client` or a branch like
`dlackty/sc-117419/google-favorites-text`.

If no such reference exists, skip this skill and review normally.

## What to do

1. Extract the numeric ID from the `sc-<id>` reference (e.g. `118624` from
   `sc-118624`).
2. Call the `get_shortcut_story` MCP tool with that `storyPublicId` to fetch
   the story's name, description, type, and labels.
3. Compare the story's description/acceptance criteria against the actual
   diff:
   - Does the diff implement everything the story describes? Call out
     anything in the story that the diff does not appear to address.
   - Does the diff do something materially beyond what the story describes
     (significant unrelated changes)? Call it out as worth double-checking,
     not necessarily as a problem — PRs sometimes legitimately bundle a
     small fix found along the way.
   - If the story's description is vague or just a title with no detail,
     say so plainly rather than guessing at intent.
4. Post this as a normal review comment/summary, clearly labeled so it's
   distinguishable from your usual code-quality findings, e.g. under a
   "Shortcut ticket check" heading.

## What NOT to do

- Don't fabricate or guess the story's content if the tool call fails or the
  story isn't found — say that you couldn't verify it against the ticket.
- Don't treat a mismatch as an automatic blocker. Flag it; let the human
  reviewer decide.
- Don't call Shortcut write tools (there aren't any exposed to you here) or
  attempt to modify the story.
