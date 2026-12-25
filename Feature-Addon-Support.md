# Addon support

In development: [PR #755](https://github.com/cTux/ae2-crafting-time/pull/755).

On Forge 1.20.1, compatible Applied Enhancements 1.1.4 AELIS material tables
have a TTC column and plan total. Plan row TTC and Plan total control them.
Stored-only rows have no remaining work; missing history collects data. Quantities
outside the supported normalized range show unknown. Missing/cyclic or partly
known plans show a partial total. Filters don't change the whole-plan estimate.
The column stays hidden when the window cannot fit it. Craft Tree stays unchanged;
use AE2 view for native plan controls. This display doesn't promise exact timing
for cyclic planner execution.


Applied Mekanistics chemical keys use the same normalized millibucket units as
AE2 fluids, so learned rates and TTC stay meaningful. Compatible crafting CPUs
from AdvancedAE, NeoEco, and AE2 Lightning Tech can also contribute normal
profiling events on their supported targets.

For example, a supported addon CPU processing a chemical recipe teaches its
network/output history and later shows TTC through the usual AE2 screens. The
integration does not make an addon required: when one is absent or unsupported,
AE2 Crafting Time skips only that adapter and keeps its core behavior. Addon
screens do not automatically gain badges unless a dedicated UI integration is
listed separately. Installed addon versions may require a restart before the
compatible integration is selected.

## NeoEco Status

On Forge 1.20.1 with NeoEco 20.5.9 or 20.5.10, Status can show a time to
craft (TTC) for each active or scheduled item with learned timing. The ETA
at the top covers the selected ECO CPU's whole job. Stored-only items and
items without timing history keep their usual quantity labels.

The Crafting Time setting **Crafting Status row times** controls the item estimates in
both the grid and the hover card. Hover an item to see its full estimate
when the cell is crowded.

Development build: [PR #768 and verification](https://github.com/cTux/ae2-crafting-time/pull/768).

On NeoForge 1.21.1 with Data Energistics 3.3.5, the Trinity Plan shows
learned times beside materials. AE2 Status shows the active worker's estimate.
Only the worker records a sample when it accepts output.

The **Data Energistics Trinity CPU profiling** server option is on by default. Turning off
this option or **Profiling** stops tracking the current job. Learned times
stay available. Tracking starts again with a new job after you enable both
options.

![Optional Crafting Tree integration using shared TTC data](images/features/crafting-tree-tooltip.png)

*The seeded Crafting Tree tooltip demonstrates an optional addon reading the same server-owned statistics.*

[Previous: ME Requester](Feature-Me-Requester) | [Features](Features) |
[Next: The guide book](Feature-Guide-Book) | [AE2: Crafting Tree](Feature-Crafting-Tree)
