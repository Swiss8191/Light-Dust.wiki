# Base Settings

This page covers the fundamental visual, performance, and physical interaction values for Light Dust, primarily located in `config/lightdust/main.toml`. 

## Spawning & Performance

These values dictate where dust is allowed to spawn, how thick it can get, and how it is optimized.

* `ambientRadius` (Default: `10`): How far away from the player (in blocks) dust will attempt to spawn.
* `ambientHardCapRadius` (Default: `12`): The absolute max distance dust can exist. Any dust pushed or blown past this line is instantly deleted.
* `ambientBlockCap` (Default: `12`): Max dust particles allowed per single block. Lower this if you are experiencing frame drops.
* `enableMaxYLevel` (Default: `false`): If true, ambient dust will stop spawning above the maxYLevel. (False recommended to keep outdoor wind dust).
* `maxYLevel` (Default: `60`): Maximum Y-level (height) where ambient dust is allowed to spawn. Set to ~60 to avoid surface houses.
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
* `enableDynamicBlockColors` (Default: `true`): If true, block-breaking dust and heavy landing dust will inherit the exact color of the block being interacted with. Provides a massive visual upgrade for physics interactions.
* `windSpeedClear` (Default: `0.25`): Base wind speed modifier during clear weather.
* `windSpeedRain` (Default: `0.35`): Base wind speed modifier during rain.
* `windSpeedThunder` (Default: `0.5`): Base wind speed modifier during thunderstorms.

> Note: There is 2 advanced configs in the `lightdust/experimental.toml` file that are also related to wind, here is the link to the [page](https://github.com/Swiss8191/Light-Dust/wiki/LD%3A-Experimental-Features)

---

## Player & Block Breaking Physics

Controls how dust reacts to player movements and block interactions.

* `playerInteractRadius` (Default: `4.0`): Radius squared for player physical interaction (slashing swords, moving quickly).
* `breakParticleCount` (Default: `12`): Number of dust particles spawned when a block is broken.
* `breakParticleSpeed` (Default: `0.1`): How fast the dust shoots outward from the broken block face.
* `actionDustGravity` (Default: `0.002`): How fast block-breaking dust falls downwards over time.
* `actionDustBounce` (Default: `0.2`): How bouncy block breaking dust is when hitting walls/floors. (0.0 = no bounce, 1.0 = super bouncy).
* `breakVacuumRadius` (Default: `1.2`): When a block turns to air, it creates a momentary vacuum. This defines how far away (in blocks) ambient dust will be sucked toward the broken block.
* `breakVacuumForce` (Default: `0.01`): How strong the dust is pulled toward the broken block.

---

## Heavy Landing Physics

Settings for the visual dust shockwave caused by falling from a height.

* `heavyLandingMaxParticles` (Default: `96`): The absolute maximum number of dust particles that can spawn from a hard fall.
* `heavyLandingParticleMultiplier` (Default: `12`): Multiplier for landing dust. (Blocks fallen * Multiplier = Particles spawned).
* `heavyLandingUpwardSpeed` (Default: `0.2`): Base upward velocity for dust kicked up by a heavy landing.
* `heavyLandingOutwardSpeed` (Default: `0.12`): Base outward ring velocity for dust kicked up by a heavy landing.
* `heavyLandingAmbientPush` (Default: `0.001`): How strongly a heavy landing violently pushes preexisting floating ambient dust away.
* `heavyLandingAmbientRadius` (Default: `4.0`): The radius (in blocks) that ambient dust is pushed away from the landing site.

---

## Explosions & Cave Tremors

Controls the massive volume of falling dust during explosions or Warden sonic booms.

* `caveTremorParticleCount` (Default: `90`): Controls the volume of falling dust. Note: This is a multiplier against the expanding wave circumference, not a hard particle cap.
* `tremorEpicenterMultiplier` (Default: `5.0`): Multiplies particle density at the epicenter (within 10% of the max radius).
* `tremorFalloffExponent` (Default: `6.0`): Exponential Falloff. Controls how fast the tremor loses intensity as it travels outward.
* `tremorCeilingBias` (Default: `0.75`): The probability that dust drops from the ceiling instead of kicking up from the floor.
* `tremorFloorKickForce` (Default: `2.1`): Multiplier for the upward force applied to tremor dust that spawns on the ground.
* `tremorWavefrontThickness` (Default: `6.0`): How thick (in blocks) the expanding ring of dust is. Higher = deeper 3D effect.
* `tremorMaxGravity` (Default: `0.04`): Gravity applied to dust at the epicenter (makes center dust fall like heavy rocks).
* `tremorMinGravity` (Default: `0.001`): Gravity applied to dust at the edge of the blast (makes distant dust float like mist).

---

## Thermal Updrafts & Handheld Lights

* `heatBlocks`: List of blocks that emit heat, causing dust to swirl upwards. Format: `modid:block_name=upward_speed,reach_height,radius`.
* `enableHandheldLights` (Default: `false`): If true, items held in your hand will act as fake light sources, allowing ambient dust to spawn and be colored by the item.
* `handheldLightItems`: List of items/tags and their light properties. Format: `modid:item_name=radius,#HEXCOLOR`.

---

### Navigation

* [[Light Dust Home]]
* [[LD: Color & Tinting]] (Next Section)