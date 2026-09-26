# Chapter 3: Statuses

Crafting Status labels explain what the selected CPU is doing or what currently
blocks it. Start at the top and use the first label you see:

1. [NO SPACE](Status-No-Space)
2. [NO PROVIDER](Status-No-Provider)
3. [NO POWER](Status-No-Power)
4. [NO CHANNEL](Status-No-Channel)
5. [LOCKED](Status-Locked)
6. [INPUT BLOCKED](Status-Input-Blocked)
7. [NO TARGET](Status-No-Target)
8. [Waiting](Status-Waiting)
9. [DELAYED](Status-Delayed)
10. [No data yet](Status-No-Data-Yet)
11. [A TTC estimate such as ~12s](Status-Estimated)

Crafting Plan has one separate diagnosis before you submit a job:
[Recurrent](Status-Recurrent). It reports a proven recipe self-dependency, not a
running-job priority shared with the labels above.

Crafting Plan can also show a gold **Stored variant** label when the network has
the missing item with different saved data. It keeps AE2's Missing amount and
doesn't change whether you can start the job. Like the other mod status labels,
it uses your Badge background color and opacity. Turning Badge background off
hides the rounded fill while keeping the text visible.

The order matters. `NO SPACE` applies to stored output. The other blocking
labels apply to scheduled batches; a row can still have an active batch that
finishes while its next batch is blocked. The mod reports observed conditions,
not a diagnosis of a particular machine.

[Introduction](Home) | [Chapter 1](Getting-Started) |
[Chapter 2: Features](Features) | [Delay diagnostics](Feature-Delay-Diagnostics)
