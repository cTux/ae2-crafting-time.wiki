# Configuration

**Options > Client > Displays > Compact hover numbers** starts on. Turn it off
to restore two-decimal throughput in hover details. It is independent of
**Compact crafting amounts** and detailed tooltips, and never changes chat.
**Done** saves the choice, **Cancel** discards edits and reset restores On.
The client file stores it as `compactHoverNumbers`.

Server settings belong to a world and live in `<world>/serverconfig/ae2craftingtime-server.toml`. Starting a world creates this file if it is missing. In singleplayer, `<world>` is the save under `saves`; on a dedicated server, it is the world selected by `level-name`, so the path is `<level-name>/serverconfig/ae2craftingtime-server.toml` under the server directory. This is the active server file; the top-level `config` directory is not where you edit these settings.

`config/ae2craftingtime-common.toml` is a legacy migration source, not the active server settings file. If a world's server file does not exist at startup, known legacy server values are copied into the new world file and other settings use their defaults. The common file stays in place. Once the world file exists, it takes precedence; changing the common file does not override it.

Client settings belong to one client and live in `config/ae2craftingtime-client.toml` inside that client's game directory. Client startup does not create the file; saving Client Options with **Done** does.

Use **Options** to edit settings when possible. Client changes apply and save on that client when you press **Done**. Server changes are submitted to the world and apply when the server accepts them; you need permission to edit server options. Each player has their own client settings, while server settings are shared by everyone in that world.

You can also edit the files by hand. Stop the client before editing its client file, and stop the world or server before editing its server file. External file edits are read when the client or world/server starts again. Existing files are not rewritten just to add comments.

**Detect recurrent ingredients** in Server → Diagnostics is off by default. Turn it on to mark proven recipe loops as Recurrent in Crafting Plan, or set `recurrentDetection = true` in the server file. Existing files that explicitly enable it keep that choice; Reset returns it to off.

**Allow crafting suspension** in Server → General starts off for Minecraft
1.20.1 Forge. In builds with AE2 Crafting Core, this setting lives in
`<world>/serverconfig/ae2craftingcore-server.toml` as `craftingSuspension = false`.
Turning it off resumes paused jobs on supported CPUs on their next
logic tick, including after an unloaded CPU loads. It works independently of
`enabled` profiling. See [Crafting suspension](Feature-Crafting-Suspension).

**Chance output status** in Client → Warnings and **Detect chance outputs** in
Server → Diagnostics are experimental and off by default. Turn on both to use
the diagnosis. It currently supports only the Mekanism Precision Sawmill on
Minecraft 1.20.1 Forge, with a direct Pattern Provider and a matching live
recipe. Other machines still show Delayed. Support may expand as more machine
recipes can be verified. Existing saved choices stay as set; Reset turns both
options off. See [Chance output](Status-Chance-Output) for details.

Client options live in `config/ae2craftingtime-client.toml`. In Client → Appearance, **Text shadow** controls shadows on text drawn by AE2 Crafting Time. It is off by default. Turn it on for shadowed text; AE2's own text keeps its original shadow setting. You can also set `textShadow = true` in the client file. Save with Done, or use Reset section or Reset all to restore the default.

In Client → Appearance, **Badge background** is off by default. Turn it on to show AE2 Crafting Time's dark rounded backgrounds while keeping the badge text visible. Your Badge opacity and Badge background color stay saved, so turning it on restores your chosen look. This does not change AE2's own window, row, or tooltip backgrounds. You can also set `badgeBackground = true` in the client file. Done saves the switch; Cancel discards a draft change, and Reset section or Reset all restores the default.

**Fast-to-slow colors** and **Compact crafting amounts** in Client → Displays also start off. Turn them on for the TTC color scale or shortened row amounts. Existing saved choices stay as you set them.

If **Badge background** and **Fast-to-slow colors** are both off, ordinary time estimates and compact amounts in Crafting Plan and Crafting Status use the same text color as AE2's nearby amounts, including on tinted rows. Collecting, waiting, delayed, and blocked labels keep their warning colors; compact amounts beside them use that color too. Your chosen colors and badge opacity stay saved when you turn either option off. This also applies to compact amounts when profiling is off.

In Client → Appearance, **Show emoji** is on by default. It adds symbols to TTC times, status labels, tooltip headings, and local chat. Set `showEmoji = false` in `config/ae2craftingtime-client.toml` or turn it off in the options screen for text-only labels. Done saves it; Reset section or Reset all turns it back on. Each player controls their own display.

- `enabled` turns profiling and server-owned stats on or off.
- `showInTree` controls Crafting Tree badges, tooltips, spacing, and clicks on
  supported pre-26 targets.
- `showChatMessages` controls Ctrl-click details and reset notices. It does not
  block the reset itself.
- `maxSamples` keeps 1–100 recent throughput and runtime accuracy samples per
  output; the default is 10.
- `outlierMultiplier` accepts 1.0–1000.0 and defaults to 4.0.

For example, set `maxSamples = 20` to retain a longer recent history. Accepted
server changes made with **Done** apply to the running profiler immediately.
Changes made directly in the file take effect the next time that world/server
starts. Invalid fields keep their defaults; values outside the allowed ranges are rejected.

![Crafting Tree with TTC display enabled](images/features/crafting-tree-tooltip.png)

*The seeded tooltip shows the Crafting Tree display controlled by `showInTree`.*

[Previous: Saved history](Feature-Saved-History) | [Features](Features) |
[Next: AE2: Crafting Tree](Feature-Crafting-Tree) | [Confidence](Feature-Confidence)
