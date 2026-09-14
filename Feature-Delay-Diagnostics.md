# Delay diagnostics

Crafting Status replaces TTC with red **DELAYED** only when pending work has
learned history and no accepted output has arrived for both the fixed idle
threshold and at least twice its normal production-window duration. Any partial
output restarts the timer.

Hover the row to see its estimate, idle time, active and scheduled amounts, and
recent parallel-slot use. Advice follows the evidence: free recent slots can
suggest more Pattern Providers or machines, saturated slots can suggest
Crafting Co-Processors, and the active machine may need attention. When a
clickable provider hint appears, click it to highlight the relevant provider.
A warning points to where work stopped; it does not prove a machine is broken.

![Delayed output diagnostics tooltip](images/features/crafting-status-ttc-bottleneck-diagnostics.png)

*A deliberately unfuelled furnace demonstrates the delayed row and its bottleneck hints.*

[Previous: Job accuracy](Feature-Job-Accuracy) | [Features](Features) |
[Next: Sorting and colors](Feature-Sorting-And-Colors) | [Statuses](Statuses)
