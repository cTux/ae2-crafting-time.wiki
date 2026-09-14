# Chapter 3: Statuses

Crafting Status labels explain what the selected CPU is doing or what currently
blocks it. Start at the top and use the first label you see:

1. [NO SPACE](Status-No-Space)
2. [NO PROVIDER](Status-No-Provider)
3. [NO POWER](Status-No-Power)
4. [LOCKED](Status-Locked)
5. [INPUT BLOCKED](Status-Input-Blocked)
6. [NO TARGET](Status-No-Target)
7. [Waiting](Status-Waiting)
8. [DELAYED](Status-Delayed)
9. [No data yet](Status-No-Data-Yet)
10. [A TTC estimate such as ~12s](Status-Estimated)

The order matters. `NO SPACE` applies to stored output. The other blocking
labels apply to scheduled batches; a row can still have an active batch that
finishes while its next batch is blocked. The mod reports observed conditions,
not a diagnosis of a particular machine.

[Introduction](Home) | [Chapter 1](Getting-Started) |
[Chapter 2: Features](Features) | [Delay diagnostics](Feature-Delay-Diagnostics)
