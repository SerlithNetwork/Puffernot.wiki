# Welcome to the Puffernot wiki!

As with the official Pufferfish project, you can configure it in the `pufferfish.yml` file found in the same directory as the server jar!

Before starting, you might want to give the official configuration guide a look: \
https://docs.pufferfish.host/setup/pufferfish-fork-configuration/ \
Pufferfish inherited some of its patches from Airplane, while it is no longer around, its documentation explains in a bit more detail some of its features: \
https://blog.airplane.gg/about/

## Configuration

### Books: `enable-books`
Allows every user to write books, its main purpose is to allow servers sensitive to duping exploits to prevent book-related exploits. \
At the time this patch was created, most of the duping exploits were (and some still are) centered around books.

### Suffocation optimization `enable-suffocation-optimization`
Instead of checking if entities are being suffocated, this patch prevents the server from checking for suffocation every tick. \
Part of the suffocation check (LivingEntity#isInWall) is very expensive and completely pointless most of the time, since living entities are completely invulnerable for a while after getting damaged. \
This config allows the server to skip the ticks where the entity might be invulnerable, its completely unnoticeable but a toggle was provided in case the slight difference from vanilla (<1%) is not desirable. \
This patch does not affect the Wither.

### Async Mob Spawning: `enable-async-mob-spawning`


### Dynamic Activation of Brain: `dab`
Original guide: https://blog.airplane.gg/dear-configuration/ \
DAB or DEAR (Dynamic Entity Activation Range)

### Flare `flare`
Original guide: https://blog.airplane.gg/flare-tutorial/ \
Flare is Airplane's async profiler

### Method profiler: `misc.disable-method-profiler`

### Inactive goal selector throttle: `inactive-goal-selector-throttle`

### Tps Catchup: `tps-catchup`

### End Crystal Respawn: `allow-end-crystal-respawn`
Allows using End Crystals to respawn the Ender Dragon. \
This patch was specifically made for servers that have end-crystal fights in the end dimension, since every crystal placed there will pointlessly try to respawn the dragon with no success, which is an expensive operation (EndDragonFight#tryRespawn).
