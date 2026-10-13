# Time estimates

Crafting Plan shows TTC beside every row that has learned timing data. The row
time covers the full **To Craft** amount, not one pattern operation. The total
below the CPU details adds the known plan rows; if some rows have no data, it is
only the known part of the job.

With **Compact crafting amounts** on, the plan shows available and to-craft
amounts on one line: `4/10`. With only one amount, `A4` means available and
`C10` means to craft. Missing and
recurrent warnings stay separate. Hover for AE2's full labeled amounts.

Crafting Status uses the same row estimates while a job runs. Its total follows
the longest remaining dependency path, so parallel branches are not added as if
they ran one after another. For example, two independent ten-second branches
can still finish in about ten seconds, while two dependent steps take about
twenty. Estimates are not deadlines: machine speed, other work, and server load
can change the result.

When a total is known, the Crafting Status title shows `TTC: ⏱ ...` in its normal dark color instead of AE2's elapsed estimate. Without a total, it shows the normal CPU name. The red storage warning remains. Turn off **Crafting Status total** to restore AE2's title.

At GUI scale 1, Crafting Plan and Crafting Status use one wider column so row
text stays readable. Fewer rows fit at once; scroll to reach the rest. A line
that is too long for its cell shows an ellipsis, with the full line on hover.
CPU-card TTC also uses full-size text at scale 1. If its preview ends in an
ellipsis, hover the card for the complete estimate. Other GUI scales keep their
usual layout. The row and CPU-card display options control these corrections.

With the same option on, Crafting Status puts available, crafting, and scheduled
amounts on one line, in that order: `4/10/200`. A missing amount is `-`; one amount uses its `A`,
`C`, or `S` prefix. Hover for the full labeled amounts. **Compact crafting
amounts** starts off under **Options > Client > Displays**. Turn it on for the
compact line in both windows. This setting works independently of row TTC.

In Crafting Plan and Crafting Status rows, symbols match their text color. Ordinary row text uses AE2's default color without a badge and the light Total color with a badge. Red warnings and the fast-to-slow TTC colors stay as configured; tooltip colors do not change. The Crafting Plan total uses the CPU details text color without a badge and the light Total color with a badge. Other screens keep their symbol colors.

With Show emoji on, each displayed time value starts with ⏱, including approximate estimates, sample timings, chat, CPU cards and addon displays. For example, `~12s?` appears as `⏱ ~12s?`. Rates such as items/s are unchanged. Turn it off in Client → Appearance to keep the original text-only values.

![Crafting Plan with row and total TTC](images/features/crafting-plan-estimate.png)

*Seeded test values show two learned recipe estimates and their known total.*

[Features](Features) | [Next: Learning throughput](Feature-Learning-Throughput) |
[Make your first estimate](Getting-Started)

## Upcoming millisecond estimates

[Issue #692](https://github.com/cTux/ae2-crafting-time/issues/692) changes times
below one second to ms and replaces sample tick timings with ms (one tick = 50ms).
The minimum numeric display is `5ms`; fractional ms round up for display.
Reliable TTC of 5ms or less shows green `🥇 Instant`. Low confidence shows `5ms?`.
**Instant status** starts on under **Options > Client > Displays**; Off restores
numeric time. **Show emoji** hides only the medal. Chat recipients use their own
settings, and incomplete or unreliable totals never show Instant.
These changes are being implemented and are not yet part of a published release.
