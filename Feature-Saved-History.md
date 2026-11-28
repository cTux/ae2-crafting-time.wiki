# Saved history

Completed throughput samples are saved with the world, scoped by AE2 network
and output. Each output retains only the configured number of newest samples.
Restarting therefore does not require learning every recipe from zero.

Pending batches, live no-progress timers, recent parallel capacity and job
accuracy are runtime-only. A separate remembered-status fallback can preserve
Delayed, Waiting and No provider labels until live observations
replace them; it does not restore live warning plates by itself. Missing mod
outputs can leave harmless saved entries that are not displayed. Reset removes
one output's retained history when you choose to relearn it.

Version 1.3.2 can also retain No power. Builds with the [fix for #770](https://github.com/cTux/ae2-crafting-time/pull/771) use current dispatch checks and discard old saved power warnings.

![Retained production samples in the TTC tooltip](images/features/ttc-production-sample-details.png)

*Seeded retained samples show the bounded history that survives a world save.*

[Previous: Details and reset](Feature-Details-And-Reset) | [Features](Features) |
[Next: Configuration](Feature-Configuration) | [Learning throughput](Feature-Learning-Throughput)
