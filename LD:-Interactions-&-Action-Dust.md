# Interactions & Action Dust

This page covers how dust reacts to the world and the player, including block-breaking debris, vacuum effects, and seismic tremors. These values are primarily located in `config/lightdust/main.toml`.

## Player Interaction

* **`playerInteractRadius` (Default: `4.0`)**: Radius squared for player physical interaction. This dictates how far away dust will be pushed when you swing a weapon, raise a shield, or sprint past it.

> Note: Dust interactions with non-player entities (mobs, projectiles, and minecarts) are enabled by default but are controlled in the `lightdust/experimental.toml` file. See the [[LD: Experimental Features]] page for more details.

---

## Block Breaking (Action Dust)

These settings control the fast-moving "Action Dust" that explodes outward when a block is broken, as well as the micro-vacuum effect created in its wake. Action Dust is physically distinct from ambient air dust.

* **`breakParticleCount` (Default: `12`)**: Number of dust particles spawned when a block is broken. Set this to `0` to completely disable block-breaking debris.
* **`breakParticleSpeed` (Default: `0.1`)**: How fast the debris shoots out from a broken block face.
* **`actionDustGravity` (Default: `2.0`)**: Controls the weight of the debris. Higher numbers make the dust fall faster like gravel, while lower numbers let it float like wood shavings.
* **`actionDustBounce` (Default: `0.2`)**: Controls bounciness when hitting surfaces. `0.0` means it will slide against walls, while `1.0` makes it extremely bouncy.
* **`breakVacuumRadius` (Default: `1.2`)**: When a block turns to air, it creates a momentary vacuum. This defines how far away (in blocks) ambient dust will be sucked toward the empty space.
* **`breakVacuumForce` (Default: `10.0`)**: The strength of the suction pull toward the broken block.

---

## Heavy Landings

When you take fall damage (falling 3 or more blocks), the impact kicks up a ring of action dust and creates a shockwave that displaces surrounding ambient particles.

* **`heavyLandingMaxParticles` (Default: `96`)**: The absolute maximum number of dust particles that can spawn from a single heavy landing.
* **`heavyLandingParticleMultiplier` (Default: `12`)**: Multiplier for landing dust. The math is: *(Blocks fallen * Multiplier = Particles spawned)*.
* **`heavyLandingUpwardSpeed` (Default: `0.2`)**: Base upward velocity for the kicked-up dust ring.
* **`heavyLandingOutwardSpeed` (Default: `0.12`)**: Base outward expansion speed for the landing ring.
* **`heavyLandingAmbientPush` (Default: `1.0`)**: The strength of the shockwave force that pushes preexisting ambient dust away from the landing site.
* **`heavyLandingAmbientRadius` (Default: `4.0`)**: The maximum radius of the shockwave that displaces ambient dust.

---

## Explosions & Cave Tremors

Loud noises like TNT explosions or Warden sonic booms trigger a massive seismic shockwave. This system creates an expanding wave that shakes debris loose from the ceiling and kicks up dust from the floor.

* **`caveTremorParticleCount` (Default: `90`)**: Controls the volume of falling debris. Note: This is a multiplier against the expanding wave circumference rather than a hard cap.
* **`tremorEpicenterMultiplier` (Default: `5.0`)**: Multiplies particle density at the blast epicenter (within 10% of the max radius).
* **`tremorFalloffExponent` (Default: `6.0`)**: Controls how fast the tremor loses intensity as it travels outward. A value of `6.0` means the center is incredibly violent, but intensity drops to a gentle dusting at the edges.
* **`tremorCeilingBias` (Default: `0.75`)**: The probability that dust drops from the ceiling instead of kicking up from the floor. `0.85` means 85% of particles simulate rocks falling from above.
* **`tremorFloorKickForce` (Default: `2.1`)**: Multiplier for the upward force applied to tremor dust kicked up from the ground.
* **`tremorWavefrontThickness` (Default: `6.0`)**: How thick (in blocks) the expanding ring of dust is. Higher numbers create a deeper 3D "wall" of debris.
* **`tremorMaxGravity` (Default: `40.0`)**: Gravity applied to dust at the epicenter (makes center debris fall like heavy rocks).
* **`tremorMinGravity` (Default: `1.0`)**: Gravity applied to dust at the edge of the blast (makes distant dust float down like mist).
* **`tremorRoofMultiplier` (Default: `0.4`)**: Multiplier for the gravity applied to dust falling from the ceiling.
* **`tremorFloorMultiplier` (Default: `0.2`)**: Multiplier for the gravity applied to dust kicked up from the floor.

---

### Navigation

* [[Light Dust Home]]
* [[LD: Base Settings]] (Previous Section)
* [[LD: Color & Tinting]] (Next Section)