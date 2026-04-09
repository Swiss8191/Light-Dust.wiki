# Experimental Features

This page covers mechanics that are either still being tested or might have a higher performance impact on your game. These settings are located in `config/lightdust/experimental.toml`.

## Advanced Wind Aerodynamics

The weather wind system was made to simulate real fluid dynamics with dust. Wind utilizes prevailing weather directions mixed with localized gusts, causing dust to naturally swirl, sweep, and flow. Additionally, wind exposure is calculated using a sky light gradient, allowing drafts to naturally bleed under trees and overhangs as well as tunnels and holes.

* `enableAdvancedWindMath` (Default: `true`): Makes the wind look realistic and natural. Instead of blowing in a straight line, the wind will swirl, sweep, and create gusts of dust. [Performance Impact: MODERATE-HIGH].
* `enableWindDeflection` (Default: `true`): Allows wind to blow dust down tunnels and bounce off obstacles instead of getting stuck and disappearing. [Performance Impact: LOW].

---

## Entity Disturbance

By default, only the player interacts with and pushes dust around. You can enable this feature to allow the rest of the world to do the same. 

* `enableEntityDisturbance` (Default: `true`): If true, non-player entities (mobs, animals, and projectiles) will kick up and disturb dust as they move through it. 
* `entityPushStrength` (Default: `0.05`): How strongly non-player entities push dust when moving through it.
* `entityScanRate` (Default: `4`): How many ticks between each scan for entities (also affects the rate dust is pushed by mobs).

> Note: The system is hard capped to only track the 6 closest moving entities. This is to ensure that mob farms and crowded areas do not cause significant lag.

---

## Dust Physics & Settling

* `enableDustSettling` (Default: `true`): If true, dust particles will visually settle and rest when hitting the ground. When disabled, dust will continue to slide or float slightly above the ground.

---

## Performance & LOD Systems

These are built in experimental optimizations that manage how the mod handles high speed movement and complex environments.

* **LOD & Movement Prediction:** When moving quickly (Sprinting or Elytra), the system dynamically shifts the spawn area into a forward facing hemisphere. This predicts your path and spawns dust directly into your line of sight to maintain high FPS.
* **Occlusion Culling Update:** The ambient dust raytracing system is optimized with a strict hardware budget cap to prevent CPU bottlenecks. The system also automatically skips line-of-sight checks if both the player and the target block are outdoors.

---

### Navigation

* [[Light Dust Home]]
* [[LD: Handheld Lights & Thermal Updrafts]] (Previous Section)