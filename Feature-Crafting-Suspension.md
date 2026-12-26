# Crafting suspension

On Minecraft 1.20.1 Forge, enable **Allow crafting suspension** in
**Server Options → General**. Open a standard AE2 crafting CPU or select a
supported CPU in Crafting Status. Press **Suspend** beside **Cancel** to stop
that job from sending more patterns. Press **Resume** to continue the same job.
You can still cancel it while it's suspended.

Work already inside machines keeps running, and its outputs can return to the
CPU. They can even finish the job while it's suspended. The CPU keeps its
reserved ingredients and completed work. Suspending a large job can give
smaller jobs on other CPUs a turn at shared providers once those machines clear;
it does not free a machine immediately or release the CPU.

The server remembers suspension across a world restart. A suspended job shows
**Suspended** instead of a finish estimate, and its intentional pause does not
produce delay warnings. On resume, a new delay interval begins.

The setting starts off (`craftingSuspension = false`). Each world keeps its
saved choice. Reset turns it off. When you turn it off, loaded CPUs resume
on their next logic tick. Unloaded CPUs resume when they load.
This switch works even if profiling is off.

In Crafting Status, you can also select a Quantum Computer from AdvancedAE
1.3.6-1.20.1, an ECO CPU from NeoEco AE 20.3.0 or 20.4.2, or a time wheel
from Lightning Tech 2.1.0-beta.4. Only verified builds show the control.
Other builds may still show time estimates. The world switch also controls
the addon's own player pause. Resume leaves internal ECO pauses in place.

[Features](Features) | [Configuration](Feature-Configuration)
