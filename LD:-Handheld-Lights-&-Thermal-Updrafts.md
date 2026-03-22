# Handheld Lights & Thermal Updrafts

This page covers how dust interacts with handheld light sources and heat emitting blocks. These settings are located in `config/lightdust/main.toml`.

## Dynamic Handheld Lights

**You need to turn this on! By default it is off**

Light Dust features a built in pseudo dynamic lighting system (more on this below) specifically for the dust particles. It scans your main hand, off hand, and equipped armor slots. It also natively hooks into the Curios and Accessories API if you have them installed.

The pseudo dynamic light system doesn't actually provide the light, **you still need another mod for that eg. sodium dynamic light.** All this does is spawn the dust when any of your listed items is emitting light when held in your main hand, off hand, equipped armor slots, curios slots, and accessories slots.

* `enableHandheldLights` (Default: `false`): If true, items held in your hand will act as fake light sources, allowing dust to spawn and coloring the dust.
* `handheldLightItems`: List of items/tags and their light properties.
>**Format:** `'modid:item_name=radius,#HEXCOLOR'` or `'#modid:tag=radius,#HEXCOLOR'`.<br>
>**Note:** You can use item tags (by placing a `#` at the start of the mod ID) to apply the light to an entire group of items at once (e.g., `#minecraft:torches=14,#FFDB8A`).

---

## Thermal Updrafts (Heat Blocks)

Heat sources will catch falling dust and push it back up into the air.

* `heatBlocks`: List of blocks that emit heat, causing dust particles to swirl upwards in a thermal updraft.
>**Format:** `'modid:block_name=speed,reach,radius'`.<br>
> * **Speed:** How fast the dust is pushed upward.<br>
> * **Reach:** How many blocks high the updraft travels vertically above the heat source.<br>
> * **Radius:** How wide the updraft column is horizontally.

---

### Navigation

* [[Light Dust Home]]
* [[LD: Interactions & Action Dust]] (Previous Section)
* [[LD: Experimental Features]] (Next Section)
