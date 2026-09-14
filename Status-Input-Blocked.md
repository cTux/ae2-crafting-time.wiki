# INPUT BLOCKED

**Label:** `INPUT BLOCKED`

This appears on scheduled Crafting Status rows when a usable destination exists
but blocking mode or an observed insertion rejection prevents dispatch. Higher
priority reasons remain visible first. Active batches may still finish.

## What to check

1. Check the Pattern Provider's blocking mode.
2. Free input space in the destination.
3. Check filters, enabled sides, and machine input rules.

A successful, unknown, or changed evaluation clears the observation; otherwise
it expires after 20 server ticks and a refresh. Partial acceptance followed by a
successful dispatch is not blocked input. The label does not identify which
slot, side, or filter rejected the ingredients.

![INPUT BLOCKED row and destination advice](images/statuses/crafting-status-input-blocked.png)

*The destination exists, but it is not accepting this pattern's inputs.*

[Previous: LOCKED](Status-Locked) | [Statuses](Statuses) |
[Next: NO TARGET](Status-No-Target) | [Delay diagnostics](Feature-Delay-Diagnostics)
