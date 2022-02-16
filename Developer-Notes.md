# Sound Hints
_GMod Wiki: https://wiki.facepunch.com/gmod/Enums/SOUND_

| Enum Name | Number | Notes |
| :--- | :--- | :--- |
| SOUND_NONE | 0 | No Sounds. |
| SOUND_COMBAT | 1 | Sounds the NPC/Entity will detect that are considered in combat, like grenade explosions. |
| SOUND_WORLD | 2 | Unsure atm |
| SOUND_PLAYER | 4 | Sounds emitted by the player; tested with footsteps |
| SOUND_DANGER | 8 | Sounds the NPC/Entity will consider dangerous; like shooting an explosive barrel, or the beep of a grenade |
| SOUND_BULLET_IMPACT | 16 | Detects nearby bullet impacts; useful for letting the NPC know there's danger nearby or it's being shot at. |
| SOUND_CARCASS | 32 | Likely used to detect dead bodies hitting the floor; could have potential for NPCs checking corpses or an alternative to it? |
| SOUND_MEAT | 64 | Could potentially be used to detect gibs or fleshy materials |
| SOUND_GARBAGE | 128 | Trash? |
| SOUND_THUMPER | 256 | Keeps certain creatures at bay, such as Antlions. |
| SOUND_BUGBAIT | 512 | Used to attract Antlions. |
| SOUND_PHYSICS_DANGER | 1024 | Noises made by dangerous physics objects like explosive barrels? |
| SOUND_DANGER_SNIPER | 2048 | Scares the Combine Sniper for some reason? |
| SOUND_MOVE_AWAY | 4096 | Likely used to tell the NPC to move or get away from something potentially hazardous waste? |
| SOUND_PLAYER_VEHICLE | 8192 | Alerts NPCs of player vehicles; possibly the jeep or jalopy? |
| SOUND_READINESS_LOW | 16384 | Changes listener's readiness (Player Companion only to Low) |
| SOUND_READINESS_MEDIUM | 32768 | Changes listener's readiness (Player Companion only to Medium) |
| SOUND_READINESS_HIGH | 65536 | Changes listener's readiness (Player Companion only to High) |
| SOUND_CONTEXT_FROM_SNIPER | 1048576 | Additional context for SOUND_DANGER |
| SOUND_CONTEXT_GUNFIRE | 2097152 | Added to SOUND_COMBAT |
| SOUND_CONTEXT_MORTAR | 4194304 | Explosion going to happen here. |
| SOUND_CONTEXT_COMBINE_ONLY | 8388608 | Only combine can hear sounds marked this way. |
| SOUND_CONTEXT_REACT_TO_SOURCE | 16777216 | React to sound source's origin, not sound's location |
| SOUND_CONTEXT_EXPLOSION | 33554432 | Context added to SOUND_COMBAT, usually. |
| SOUND_CONTEXT_EXCLUDE_COMBINE | 67108864 | Combine do NOT hear this |
| SOUND_CONTEXT_DANGER_APPROACH | 134217728 | Treat as a normal danger sound if you see the source, otherwise turn to face source. |
| SOUND_CONTEXT_ALLIES_ONLY | 268435456 | Only player allies can hear this sound. |
| SOUND_CONTEXT_PLAYER_VEHICLE | 536870912 | HACK: need this because we're not treating the SOUND_xxx values as true bit values! See switch in OnListened. |


