# Chapter 1: Your first estimate

## Make and open the guide

Combine a book, an uncharged Certus Quartz Crystal, and a clock in any order in your crafting grid. You get this guide, and all three ingredients are used up. Hold the guide and use it to open these pages. You can read it as often as you like.

## Let your network learn

1. Use an AE2 network that can already autocraft an item. This mod observes your existing setup; the book does not configure a network for you.
2. Request a small craft through an AE2 crafting terminal. Before confirming, look at Crafting Plan. Missing estimates or “No data yet” mean there is no usable timing history for that output yet, not that the recipe is broken.
3. Start the job and let the network produce its output. Open Crafting Status to follow progress and the available estimates. Learning happens as real outputs arrive; you do not need to keep this book open.
4. Request the same output again. Once usable samples exist, its estimate uses your network's measured production speed. There is no fixed number of crafts that guarantees an accurate estimate.

Each network learns its own crafting times, even without an ME Controller. If you update from a version that pooled samples from networks without controllers, those networks start learning again. The old samples don’t say which network produced them.

## Read the estimate

A row's time describes the requested crafting amount for that output, not just one item. Early estimates can be uncertain, and shared machines or a changed setup can affect the result. A delay warning is a reason to inspect the craft, not proof that a particular machine is broken.

The mod learns on the server, including in singleplayer, and saves its timing history with the world. Reading this guide does not start crafts, clear samples, or change your network.

## Installing on a client or server

Install the build for your Minecraft version and loader, alongside its required AE2 dependencies. Crafting Time can be installed on both sides, only on the server, only on the client, or on neither side:

- **Both:** You see Crafting Time estimates and other features.
- **Server only:** The server profiles crafts and saves its history. Players without the mod see AE2's native screens.
- **Client only:** You see AE2's native screens on servers without the mod. Crafting Time features return when you join a server that has it.
- **Neither:** AE2 works normally.

You can switch servers without restarting your client. Crafting Time does not send its custom packets to a peer without the mod, and your client preferences stay saved while its features are unavailable.

On Fabric 1.20.1, the guide recipe now makes a marked vanilla book. Back up your world and player data before upgrading: older `ae2craftingtime:guide` items may be lost when inventories load because that item ID was removed. Craft new guide books after upgrading.

[Back to the introduction](Home) | [Next: Features](Features) |
[Statuses](Statuses)
