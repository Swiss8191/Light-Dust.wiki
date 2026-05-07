# Base Settings

This page covers the fundamental visual, performance, and lighting values for Light Dust, primarily located in `config/lightdust/main.toml`. 

## Spawning & Performance

These values dictate where dust is allowed to spawn, how thick it can get, and how it is optimized.

* **`spawnMode` (Default: `FANCY`)**: FANCY or FAST, FANCY uses BFS to map caves and corners is more expensive compared to FAST which uses random sampling.
* **`ambientRadius` (Default: `10`)**: How far away from the player (in blocks) dust will attempt to spawn.
* **`ambientHardCapRadius` (Default: `12`)**: The absolute max distance dust can exist. Any dust pushed or blown past this line is instantly deleted.
* **`ambientBlockCap` (Default: `12`)**: Max dust particles allowed per single block. Lower this if you are experiencing frame drops.
* **`enableMaxYLevel` (Default: `false`)**: If true, ambient dust will stop spawning above the `maxYLevel`. False is recommended to keep outdoor wind dust active.
* **`maxYLevel` (Default: `60`)**: Maximum Y-level (height) where ambient dust is allowed to spawn. Set to ~60 to avoid dust appearing in surface houses.
* **`falloffDistance` (Default: `6`)**: Distance from the player where dust density starts to rapidly decrease to save on performance.
* **`falloffMultiplier` (Default: `0.3`)**: Multiplier applied to the max particle cap beyond the falloff distance.
* **`enableOcclusionCulling` (Default: `true`)**: Uses raytracing to prevent dust from spawning behind walls you cannot see. Highly recommended for performance.

---

## Lighting & Weather Rules

These settings control the environmental conditions required for ambient dust to form.

* **`minBlockLight` (Default: `6`)**: Minimum block light level required for ambient dust to spawn.
* **`daytimeLightDiff` (Default: `5`)**: The minimum difference between Block Light and Sky Light required for dust to spawn during the day. This prevents dust from spawning in brightly sunlit houses.
* **`disableDuringRain` (Default: `false`)**: If true, outdoor dust will despawn and stop spawning during rain.
* **`disableDuringThunder` (Default: `false`)**: If true, outdoor dust will despawn and stop spawning during thunderstorms.

---

## Visuals & Wind

General settings for the look and speed of the dust particles.

* **`useHdParticles` (Default: `true`)**: Toggle for the high-definition dust particles. Note that if you use this you should lower the values for particle size and opacity slightly (suggested: 0.016 and 0.18 respectively). 
* **`ambientDustOpacity` (Default: `0.18`)**: Base opacity for ambient dust. Increase this to `0.45` or higher if you use Shaders.
* **`particleSize` (Default: `0.016`)**: Base visual size of the dust particles.
* **`particleLifetime` (Default: `200`)**: Base lifetime of the dust particles in ticks (20 ticks = 1 second).
* **`enableDynamicBlockColors` (Default: `true`)**: If true, block-breaking dust and heavy landing dust will inherit the exact color of the block being interacted with.
* **`windSpeedClear` (Default: `0.25`)**: Base wind speed modifier during clear weather.
* **`windSpeedRain` (Default: `0.35`)**: Base wind speed modifier during rain.
* **`windSpeedThunder` (Default: `0.5`)**: Base wind speed modifier during thunderstorms.

> Note: There are advanced configs in the `lightdust/experimental.toml` file related to wind aerodynamics and cave drafts. You can find more details on the [[LD: Experimental Features]] page.

---

### Navigation

* [[Light Dust Home]]
* [[LD: Interactions & Action Dust]] (Next Section)