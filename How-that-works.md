## Overview
**Neuter** allows you to alter hostile mobs' AI in a way, that makes them less aggressive. Basically, every mob (every entity, to be more precise) behaves in one of following three ways:
- **Hostile** - the AI is not changed. Mob is as aggressive as normally (skeletons attack you, cows still don't)
- **Neutral** - mobs become neutral (more or less like wolves). You are not attacked by them, but if you hit a hostile mob, it'll start behave normally for some time (called Angry Time, set by [`/neuter angry`](Commands#neuter-angry)). After that, they return to being passive
- **Passive** - mobs never attack you, even when provoked
Remember, that *"doesn't attack"* means you don't get targeted. You can still be damaged by contact damage (for example slimes).

## Technical details# 
The **Neuter** mod only affects mob's targeting. Each tick, if their target is a player and they are not angry (and they are not set to *Hostile*), their target is removed, and they get back to roaming free. All other aspects of mobs remain unaffected.

Neuter's effect on game performance has not been tested, but it should be minimal. In vanilla Minecraft every mob does tens of lines of code every tick anyway, so Neuter's actions shouldn't be noticeable in performance.