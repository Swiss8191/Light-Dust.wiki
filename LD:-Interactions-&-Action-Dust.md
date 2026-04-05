
# Interactions & Action Dust

This page covers how dust reacts to the player, including block breaking dust spawns, dust 'ricochets', and heavy landing shockwaves. These values are located in `config/lightdust/main.toml`.

## Player Interaction

* `playerInteractRadius` (Default: `4.0`): Radius squared for player interaction (slashing/moving). This dictates how far away dust will be pushed when you swing a weapon, raise a shield, or sprint past it.

> Note: Dust interactions with non-player entities (mobs, arrows, thrown items) are controlled separately. You can find these settings in the `lightdust/experimental.toml` file. See the [[LD: Experimental Features](https://github.com/Swiss8191/Light-Dust/wiki/LD%3A-Experimental-Features)](https://github.com/Swiss8191/Light-Dust/wiki/LD%3A-Experimental-Features) page for more details.

---

## Block Breaking (Action Dust)

These settings control the fast moving Action Dust that explodes outward when you break a block, as well as the vacuum effect it creates. Action Dust is different from ambient dust.

* `breakParticleCount` (Default: `12`): Number of dust particles spawned when a block is broken. Set this to `0` to completely disable block-breaking dust.
* `breakParticleSpeed` (Default: `0.1`): How fast the dust shoots out from a broken block.
* `actionDustGravity` (Default: `0.002`): How fast block-breaking dust falls downwards over time.
* `actionDustBounce` (Default: `0.2`): How bouncy block-breaking dust is when hitting walls or ceilings. `0.0` means it will slide against walls, while `1.0` makes it extremely bouncy.
* `breakVacuumRadius` (Default: `1.2`): When a block turns to air, it creates a momentary vacuum. This defines how far away (in blocks) ambient dust will be sucked toward the broken block.
* `breakVacuumForce` (Default: `0.01`): How strong the dust is pulled toward the broken block.

---

## Heavy Landings

When you take fall damage (falling 3 or more blocks), a ring of action dust kicks up from the ground and pushes the surrounding ambient dust away. 

* `heavyLandingMaxParticles` (Default: `96`): The absolute maximum number of dust particles that can spawn from a heavy landing.
* `heavyLandingParticleMultiplier` (Default: `12`): Multiplier for landing dust. The math is: *(Blocks fallen * Multiplier = Particles spawned)*.
* `heavyLandingUpwardSpeed` (Default: `0.2`): Base upward speed for heavy landing action dust.
* `heavyLandingOutwardSpeed` (Default: `0.12`): Base outward speed for heavy landing action dust.
* `heavyLandingAmbientPush` (Default: `0.001`): How strongly a heavy landing pushes preexisting ambient dust away. (The shockwave force).
* `heavyLandingAmbientRadius` (Default: `4.0`): The radius (in blocks) that ambient dust is pushed away from a heavy landing. (The shockwave size).

---

### Navigation

* [[Light Dust Home]]
* [[LD: Color & Tinting]] (Previous Section)
* [[LD: Handheld Lights & Thermal Updrafts]] (Next Section)