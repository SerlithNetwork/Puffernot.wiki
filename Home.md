# Welcome to the Puffernot wiki!

As with the official Pufferfish project, you can configure it in the `pufferfish.yml` file found in the same directory as the server jar!

Before starting, you might want to give the official configuration guide a look: \
https://docs.pufferfish.host/setup/pufferfish-fork-configuration/ \
Pufferfish inherited some of its patches from Airplane, while it is no longer around, its documentation explains in a bit more detail some of its features: \
https://blog.airplane.gg/about/

## Configuration

### 1. Books: `enable-books`
Allows every user to write books, its main purpose is to allow servers sensitive to duping exploits to prevent book-related exploits. \
At the time this patch was created, most of the duping exploits were (and some still are) centered around books.

### 2. Suffocation optimization `enable-suffocation-optimization`
Instead of checking if entities are being suffocated, this patch prevents the server from checking for suffocation every tick. \
Part of the suffocation check (LivingEntity#isInWall) is very expensive and completely pointless most of the time, since living entities are completely invulnerable for a while after getting damaged. \
This config allows the server to skip the ticks where the entity might be invulnerable, its completely unnoticeable but a toggle was provided in case the slight difference from vanilla (<1%) is not desirable. \
This patch does not affect the Wither.

### 3. Async Mob Spawning: `enable-async-mob-spawning`
One of the signature features of both Airplane and Pufferfish. \
It offloads part of the mob spawning process into a different thread.

#### Side effects
1. It can slightly reduce/increase the amount of mobs being spawned in any particular tick

Ticks take 0.05 second, so the difference is not noticeable for the human eye, nor for automated farms.

### 4. Dynamic Activation of Brain: `dab`
Original guide: https://blog.airplane.gg/dear-configuration/ \
One of the signature features of both Airplane and Pufferfish. \
DAB or DEAR (Dynamic Entity Activation Range) is a feature similar in concept to [LOD](https://en.wikipedia.org/wiki/Level_of_detail_(computer_graphics)) in game development, but used to limit the amount of Brain activations for every mob (that has one) depending of their relative distance to the player. \
Despite its name, DAB also limits goal targeting and path finding decisions of mobs, even if they don't have a Brain.


<div align="center">
<img src="https://blog.airplane.gg/static/79036e3d9d743fce4fbd3b0b9c6acda5/7330c/index.webp" width=800 height=325 />
</div>

From the image above, mobs slightly far away will tick once every 2 ticks, while mobs in the background will tick once every 16 ticks.

#### Side effects
1. Mob farms that require mobs to move themselves to fall into a trap (like Creeper farms) will reduce their output if players are not close to the farm.
2. Mobs with a Brain might drown if they're far away from the player.

This optimization is completely unnoticeable for the naked eye, unless you intentionally create the appropriate conditions. \
However, it will be noticeable for mob farms and your console when Villagers drown.

<div align="center">
<img src="https://github.com/SerlithNetwork/Puffernot/blob/ver/1.21.6/assets/pufferfish-dab.gif?raw=true" />
</div>

#### Possible fixes
It is possible to prevent mobs from drowning if an additional validation (LivingEntity#wasInWater) is made before skipping the Brain tick on every non-aquatic entity with a Brain. \
This goes against the original Pufferfish patch so it won't be fixed here, feel free to make a fork and edit [the patch](https://github.com/SerlithNetwork/Puffernot/blob/ver/1.21.6/pufferfish-server/minecraft-patches/features/0010-Pufferfish-Dynamic-Activation-Of-Brain.patch). \
Besides mobs in the wilderness, there are few-to-no scenarios where players will keep their Villagers floating in deep enough water for them to drown, so there's no real reason to fix it and lose some performance.

### 5. Flare `flare`
Original guide: https://blog.airplane.gg/flare-tutorial/ \
One of the signature features of both Airplane and Pufferfish. \
Flare is Airplane's async profiler, similar to spark but focused on analyzing the impact in performance in multiple threads. \
Flare has always been one of the selling points (paywalled) of both Airplane and Pufferfish, which only [Pufferfish Host's instance](https://flare.pufferfish.host/) remains to this day.

### 6. Method profiler: `misc.disable-method-profiler`

### 7. Inactive goal selector throttle: `inactive-goal-selector-throttle`

### 8. Tps Catchup: `tps-catchup`

### 9. End Crystal Respawn: `allow-end-crystal-respawn`
Allows using End Crystals to respawn the Ender Dragon. \
This patch was specifically made for servers that have end-crystal fights in the end dimension, since every crystal placed there will pointlessly try to respawn the dragon with no success, which is an expensive operation (EndDragonFight#tryRespawn).
