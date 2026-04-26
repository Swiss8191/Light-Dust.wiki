# Experimental Features

This page covers mechanics that are either still being tested or might have a higher performance impact on your game. These settings are located in `config/lightdust/experimental.toml`.

## Advanced Wind Aerodynamics

The weather wind system simulates real fluid dynamics with dust. Wind utilizes prevailing weather directions mixed with localized gusts, causing dust to naturally swirl, sweep, and flow. Additionally, wind exposure is calculated using a sky light gradient, allowing drafts to naturally bleed under trees and overhangs as well as tunnels and holes.

* **`enableAdvancedWindMath` (Default: `true`)**: Makes the wind look realistic and natural. Instead of blowing in a straight line, the wind will swirl, sweep, and create gusts of dust. [Performance Impact: MODERATE-HIGH].
* **`enableWindDeflection` (Default: `true`)**: Allows wind to blow dust down tunnels and bounce off obstacles instead of getting stuck and disappearing. [Performance Impact: LOW].

---

## Cave Drafts

The Cave Drafts system works by simulating air pressure movement through underground tunnels this makes dust follow the natural flow of the cave geometry.



### How it Works

* **Sensing the Air (6-Directional Probes):** To understand the shape of the cave, the mod performs a "probe" in six directions (East, West, Up, Down, South, and North). It scans up to 6 blocks away to determine how much empty space is available in every direction.
* **The Pressure Gradient:** Air moves from high pressure areas to low pressure areas (narrow to open areas). The mod compares probe results to identify low pressure zones and generates a vector to pull the dust in that direction. A Wall Repulsion factor is also added to push particles back toward the center of a tunnel if they get too close to a wall.
* **Spatial Caching:** To maintain performance, the system uses Spatial Caching. The first particle to enter a block performs the math and saves a wind map to a cache. All subsequent particles in that block simply read from the cache, skipping the complex calculations.

* **`enableCaveDrafts` (Default: `true`)**: Enables air pressure and realistic drafts inside caves.
* **`caveDraftStrength` (Default: `1.5`)**: Multiplier for the speed of wind drafts inside caves.

---

## Entity Disturbance

By default, the player interacts with and pushes dust around. Enabling this allows the rest of the world to do the same. 

* **`enableEntityDisturbance` (Default: `true`)**: If true, non-player entities will kick up and disturb dust as they move through it. This includes mobs, animals, projectiles, and **Minecarts**.
* **`entityPushStrength` (Default: `0.05`)**: How strongly entities push dust when moving through it.
* **`entityScanRate` (Default: `4`)**: How many ticks between each scan for entities.

> **Minecart Wakes:** Minecarts traveling through tunnels create air wakes that disturb ambient dust particles, allowing them to be swept down tracks.

---

## Dust Physics & Interactions

* **Cobweb Catchers:** Ambient dust that drifts into a cobweb will now get caught and permanently stick to it. If the cobweb is broken, the dust is freed and will return to normal physics.
* **`enableDustSettling` (Default: `true`)**: If true, dust particles will visually settle and rest when hitting the ground. When disabled, dust will continue to slide or float slightly above the ground.
* **Dead Physics Culling:** Particles that have landed and come to a complete stop automatically disable their internal collision boxes to save on per-tick performance.

---

### Navigation

* [[Light Dust Home]]
* [[LD: Handheld Lights & Thermal Updrafts]] (Previous Section)