# Chapter 3: Statuses

Crafting Status labels explain what the selected CPU is doing or what currently
blocks it. Start at the top and use the first label you see:

1. [No space](Status-No-Space)
2. [No provider](Status-No-Provider)
3. [No power](Status-No-Power)
4. [No channel](Status-No-Channel)
5. [Locked](Status-Locked)
6. [Input blocked](Status-Input-Blocked)
7. [No target](Status-No-Target)
8. [Waiting](Status-Waiting)
9. [Chance output](Status-Chance-Output)
10. [Delayed](Status-Delayed)
11. [No data yet](Status-No-Data-Yet)
12. [A TTC estimate such as ~12s](Status-Estimated)

Crafting Plan has one separate diagnosis before you submit a job:
[Recurrent](Status-Recurrent). It reports a proven recipe self-dependency, not a
running-job priority shared with the labels above.

Crafting Plan can also show a gold **Stored variant** label when the network has
the missing item with different saved data. It keeps AE2's Missing amount and
doesn't change whether you can start the job. Like the other mod status labels,
it uses your Badge background color and opacity. Turning Badge background off
hides the rounded fill while keeping the text visible.

With Show emoji on, ⌚ marks each time value; ⌛ marks Waiting; ℹ marks No data yet and informational details. Gold ⚠ marks Delayed, low confidence, Stored variant, and expired provider links. Red ⚠ marks Chance output, No provider, No channel, No target, Input blocked, Locked, and No space; red ⚡ marks No power. ↻ marks Recurrent, → marks locate hints and throughput, ⚙ marks suggestions, and ✓ marks a successful stats reset. Full labels remain visible beside the symbols. Turn Show emoji off in Client → Appearance for text-only labels.

Red status labels use normal-weight text, including their tooltip headings.

The order matters. `No space` applies to stored output. The other blocking
labels apply to scheduled batches; a row can still have an active batch that
finishes while its next batch is blocked. The mod reports observed conditions,
not a diagnosis of a particular machine.

[Introduction](Home) | [Chapter 1](Getting-Started) |
[Chapter 2: Features](Features) | [Delay diagnostics](Feature-Delay-Diagnostics)
