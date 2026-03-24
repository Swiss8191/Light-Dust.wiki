# Base Settings

This page covers the fundamental visual and performance values for Light Dust, primarily located in `config/lightdust/main.toml`. 

## Spawning & Performance

These values dictate where dust is allowed to spawn, how thick it can get, and how it is optimized.

* `ambientRadius` (Default: `10`): How far away from the player (in blocks) dust will attempt to spawn.
* `ambientHardCapRadius` (Default: `12`): The absolute max distance dust can exist. Any dust pushed or blown past this line is instantly deleted.
* `ambientBlockCap` (Default: `14`): Max dust particles allowed per single block. Lower this if you are experiencing frame drops.
* `falloffDistance` (Default: `6`): Distance from the player where dust density starts to rapidly decrease.
* `falloffMultiplier` (Default: `0.3`): Multiplier applied to the max particle cap beyond the falloff distance.
* `enableOcclusionCulling` (Default: `true`): Uses raytracing to prevent dust from spawning behind walls you can't see. Highly recommended for performance!

---

## Lighting & Weather Rules

These settings control the environmental conditions required for ambient dust to form.

* `minBlockLight` (Default: `6`): Minimum block light level required for ambient dust to spawn.
* `daytimeLightDiff` (Default: `5`): The minimum difference between Block Light and Sky Light required for dust to spawn during the day. Prevents dust from spawning in brightly sunlit houses.
* `disableDuringRain` (Default: `false`): If true, outdoor dust will despawn and stop spawning during rain.
* `disableDuringThunder` (Default: `false`): If true, outdoor dust will despawn and stop spawning during thunderstorms.

---

## Visuals & Wind

General settings for the look and speed of the dust particles.

* `ambientDustOpacity` (Default: `0.22`): Base opacity for ambient dust. (Set this to `0.45` or higher if you use Shaders!).
* `particleSize` (Default: `0.022`): Base visual size of the dust particles.
* `particleLifetime` (Default: `200`): Base lifetime of the dust particles in ticks.
* `windSpeedClear` (Default: `0.15`): Base wind speed modifier during clear weather.
* `windSpeedRain` (Default: `0.25`): Base wind speed modifier during rain.
* `windSpeedThunder` (Default: `0.4`): Base wind speed modifier during thunderstorms.

> Note: There is 2 advanced configs in the `lightdust/experimental.toml` file that are also related to wind, here is the link to the [page](https://github.com/Swiss8191/Light-Dust/wiki/LD%3A-Experimental-Features)
---

### Navigation

* [[Light Dust Home]]
* [[LD: Color & Tinting]] (Next Section)