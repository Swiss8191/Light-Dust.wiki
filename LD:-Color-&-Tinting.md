
# Color & Tinting

This page covers the color and environmental tinting values for Light Dust, located in `config/lightdust/colors.toml`. 

## Light Tinting

These settings control how the dust reacts to nearby light emitting blocks.

* `tintStrength` (Default: `0.75`): How strongly colored lights (like soul fire) tint the dust. `0.0` = no tint, `1.0` = full color (suggest higher values for HD dust ex: 0.75).
* `customTints`: List of blocks and their hex colors for dust tinting.
>  **Format:** `modid:block_name=#RRGGBB`<br>
>  **Note:** The block must actually emit light for the tint to apply. Make sure to include the '#' before the hex code.

---

## Ambient Biome Colors

These settings dictate the natural color of the dust based on the biome you are currently standing in. 

* `customBiomeTints`: List of biomes and their base ambient dust colors.
>  **Format:** `modid:biome_name=#RRGGBB`<br>
>  **Note:** These act as the base color of the dust before any block lights affect it. If a biome is not listed here, the dust will default to a neutral, desaturated gray.

---

## Underground Cave Triggers

Because Minecraft treats many underground areas as the same biome above them, this system tints the dust color based on the physical blocks around you when you are below Y=60.

* `caveBiomeTriggers`: List of blocks that trigger a specific ambient dust color when found underground. Useful for modded caves or overriding vanilla ones.
>  **Format:** `modid:block_name=#RRGGBB`<br>
>  **Note:** The mod will scan for these blocks and change the dust color if enough are nearby. Blocks sharing the same hex color are counted together.

---

### Navigation

* [[Light Dust Home]]
* [[LD: Interactions & Action Dust]] (Previous Section)
* [[LD: Handheld Lights & Thermal Updrafts]] (Next Section)
