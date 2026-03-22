# Experimental Features

This page covers mechanics that are either still being tested or might have a higher performance impact on your game. These settings are located in `config/lightdust/experimental.toml`.

## Dust Physics & Settling

* `enableDustSettling` (Default: `true`): If true, dust particles will visually settle and rest when hitting the ground. When disabled, dust will continue to slide or float slightly above the ground.

---

## Entity Disturbance

By default, only the player interacts with and pushes dust around. You can enable this feature to allow the rest of the world to do the same. 

* `enableEntityDisturbance` (Default: `false`): If true, non-player entities (mobs, animals, and projectiles) will kick up and disturb dust as they move through it. *(Note: This can be performance-heavy if you are standing next to massive mob farms!)*
* `entityPushStrength` (Default: `0.05`): How strongly non-player entities push dust when moving through it. You can increase this if you want arrows or sprinting zombies to leave a massive wake of disturbed dust behind them.

---

### Navigation

* [[Light Dust Home]]
* [[LD: Handheld Lights & Thermal Updrafts]] (Previous Section)
