# SkyblockGambit

SkyblockGambit is a competitive Minecraft minigame developed in Java using the Spigot API. Combining procedurally generated Skyblock islands with the competitive mechanics of Destiny 2's Gambit, the game pits two teams against each other in a race to defeat the Ender Dragon.

Each team must gather resources, trade with villagers, complete a randomized series of objectives, and unlock its End portal while defending its island from opposing players.

## Gameplay

- **Procedurally generated islands:** An external Python program generates a randomized sky island. The Minecraft plugin reconstructs the generated terrain for the competing teams from serialized block data.
- **Team-based progression:** Red and blue teams develop their own islands, gather resources, and work together to reach the End.
- **Randomized objectives:** A new set of tasks is selected between rounds and displayed through Minecraft's built-in advancement menu. Objectives include crafting items, reaching experience levels, collecting resources, and defeating opposing players. Completing the required objectives unlocks access to the End portal.
- **Custom villager trading:** Players can purchase both vanilla Minecraft items and custom items that accelerate progression or provide strategic advantages.
- **Resource generators:** Players can construct generators that periodically produce resources such as iron, diamonds, emeralds, and redstone.
- **Island invasions:** Players can activate portals to temporarily invade the opposing team's island, disrupt its progress, and return to their own island when the invasion timer expires.

The objective is to be the first team to defeat the Ender Dragon.

## Technical Highlights

### Custom Process Queue

One of the primary engineering challenges was handling computationally expensive world operations without blocking Minecraft's main server thread. Although Minecraft uses multiple threads internally, most Spigot world modifications must run on the main thread.

To address this constraint, I developed a custom process scheduling system:

- Represent deferred operations as executable callbacks using the `Queueable` interface.
- Associate each process with a scheduled execution tick.
- Use a recurring server task to identify and execute eligible processes and remove completed work.
- Divide large terrain-pasting and clearing operations into batches, allowing work to be distributed across server ticks rather than executed as one large operation.

This system also provides a mechanism for scheduling dependent game actions after world generation.

### Procedural World Generation

The Python terrain generator and Java plugin separate terrain generation from in-game reconstruction. The plugin reads JSON containing block coordinates and Minecraft block data, translates those coordinates to the team's island location, and schedules the placement of blocks through its process queue.

### Dynamic Advancement System

The plugin selects objectives from a pool of custom advancements and updates their parent relationships in the advancement JSON files. This creates a changing progression path between rounds while using Minecraft's native advancement interface.

### Event-Driven Architecture

Spigot event listeners respond to gameplay events such as crafting, player deaths, experience changes, inventory interactions, block placement, and portal interactions. Dedicated managers coordinate game state, world generation, trading, custom items, generators, portals, and advancement progression.

## Technologies

| Technology | Purpose |
| --- | --- |
| Java | Minecraft plugin and game logic |
| Python | External procedural island generation |
| Spigot API (Minecraft 1.20.4) | Server integration, event handling, and world manipulation |
| Maven | Dependency management and plugin packaging |
| JSON / Gson | Serialized block data, custom items, and advancement configuration |
| YAML | Plugin metadata and trading configuration |

## Source Structure

| Component | Responsibility |
| --- | --- |
| `GameManager` | Game lifecycle, team management, and periodic updates |
| `EventManager` | Minecraft gameplay event listeners |
| `CustomWorlds/` | Island reconstruction and world management |
| `Processes/` | Custom tick-based process scheduling |
| `CustomAdvancements/` | Objective selection and advancement tracking |
| `CustomItems/` and `CustomVillagers/` | Custom items, trading, and gameplay abilities |
| `GeneratorInfo/` | Timed resource generation |
| `Portals/` | Portal interactions and timed invasions |

## Development and Setup

This repository contains the Java plugin source and Maven project. It targets the Spigot 1.20.4 API.

The full gameplay environment also requires the external Python island generator (or its generated `output.json`), a configured `void_world`, advancement datapack templates, and custom game assets. These are not included in this source snapshot. The plugin is intended to be built with Maven and installed on a compatible Spigot server; additional configuration is required to run a complete match.

