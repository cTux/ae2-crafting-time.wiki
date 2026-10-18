# Delayed

**Label:** `Delayed`

This appears on active Crafting Status rows when production stops for both the
configured minimum (10 seconds by default) and the configured multiple of the
learned average completion interval (2.0 by default). Scheduled
blocking labels apply to scheduled work instead.

## What to check

Both thresholds are server options. Reload clears live timers; a remembered
status can remain until fresh observations replace it.

1. Hover the row for recent activity and capacity details.
2. Check the active machine, its output path, fuel, and required inputs.
3. Restore production, or cancel a job that cannot continue.

Any accepted output restarts the idle timer and clears the label. Finishing,
cancelling, resetting that output, or reloading also clears runtime delay state.
The threshold needs learned history, and a delay points to the recipe flow rather
than proving which machine caused it.

If a pattern promises a random byproduct, check for a chance-based output.
Confirmed Mekanism sawmill outputs use the red [Chance output](Status-Chance-Output)
status instead; a regular Delayed label does not prove a random recipe.

![Delayed row after output stops](images/statuses/crafting-status-delayed.png)

*A processing recipe has exceeded both parts of its learned delay threshold.*

[Previous: Chance output](Status-Chance-Output) | [Statuses](Statuses) |
[Next: No data yet](Status-No-Data-Yet) | [Delay diagnostics](Feature-Delay-Diagnostics)
