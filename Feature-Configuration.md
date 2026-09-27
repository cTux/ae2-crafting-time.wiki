# Configuration

Server settings live in `<world>/serverconfig/ae2craftingtime-server.toml`. Starting a world creates this file if it is missing. In singleplayer, `<world>` is the save under `saves`; on a dedicated server, it is the world selected by `level-name`. Valid old server settings from `config/ae2craftingtime-common.toml` are copied into the new file, with defaults for the rest. The old file stays in place, and an existing world file is not rewritten on startup.

**Detect recurrent ingredients** in Server → Diagnostics is off by default. Turn it on to mark proven recipe loops as Recurrent in Crafting Plan, or set `recurrentDetection = true` in the server file. Existing files that explicitly enable it keep that choice; Reset returns it to off.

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

For example, set `maxSamples = 20` to retain a longer recent history. Restart
the game or server after changing the sample window or outlier boundary because
they are applied when the profiler is created. Invalid fields keep their defaults; values outside the allowed ranges are rejected.

![Crafting Tree with TTC display enabled](images/features/crafting-tree-tooltip.png)

*The seeded tooltip shows the Crafting Tree display controlled by `showInTree`.*

[Previous: Saved history](Feature-Saved-History) | [Features](Features) |
[Next: AE2: Crafting Tree](Feature-Crafting-Tree) | [Confidence](Feature-Confidence)
