This page contains bunch of useful information for various different topics. Suggestions are welcomed!

# Sound Hints
_GMod Wiki: https://wiki.facepunch.com/gmod/Enums/SOUND_
| Enum Name | Number | Default Triggers |
| :--- | :--- | :--- |
| SOUND_NONE | 0 | No Sounds |
| SOUND_COMBAT | 1 | Grenade explosions |
| SOUND_WORLD | 2 | N/A |
| SOUND_PLAYER | 4 | Footsteps |
| SOUND_DANGER | 8 | Critical explosive barrel, the beep of a grenade |
| SOUND_BULLET_IMPACT | 16 | Bullet holes |
| SOUND_CARCASS ❌ | 32 | UNUSED in Source |
| SOUND_MEAT ❌ | 64 | UNUSED in Source |
| SOUND_GARBAGE ❌ | 128 | UNUSED in Source |
| SOUND_THUMPER | 256 | HL2 Combine Thumper |
| SOUND_BUGBAIT | 512 | Impact Location (Not squeeze!) |
| SOUND_PHYSICS_DANGER | 1024 | N/A |
| SOUND_DANGER_SNIPER | 2048 | N/A (Supposed to scare Combine Snipers) |
| SOUND_MOVE_AWAY | 4096 | N/A |
| SOUND_PLAYER_VEHICLE | 8192 | Airboats |
| SOUND_READINESS_LOW ❌ | 16384 | UNUSED, purpose was for player companion |
| SOUND_READINESS_MEDIUM ❌ | 32768 | UNUSED, purpose was for player companion |
| SOUND_READINESS_HIGH ❌ | 65536 | UNUSED, purpose was for player companion |
| SOUND_CONTEXT_FROM_SNIPER | 1048576 | Combine Sniper aim position |
| SOUND_CONTEXT_GUNFIRE | 2097152 | Added to SOUND_COMBAT, only used by AR2/SMG1/Pistol |
| SOUND_CONTEXT_MORTAR | 4194304 | Mortars from `func_tank` |
| SOUND_CONTEXT_COMBINE_ONLY | 8388608 | Combine Dropship deployment location, hacked friendly Rollermines, Combine throwing grenades |
| SOUND_CONTEXT_REACT_TO_SOURCE | 16777216 | _Made for reacting to the source's origin, not the sound's location_: Combine Sniper laser position, Strider minigun impact position, enemy/friendly Rollermines moving, Gunship's belly cannon impact position, Dropship's turret impact position, Hunter's Flechette impact position |
| SOUND_CONTEXT_EXPLOSION | 33554432 | RadiusBlast, Combine ball exploding |
| SOUND_CONTEXT_EXCLUDE_COMBINE | 67108864 | Things that Combine should ignore: Strider Legs, Attacking Rollermine, Hunter Flechette |
| SOUND_CONTEXT_DANGER_APPROACH | 134217728 | enemy/friendly Rollermines |
| SOUND_CONTEXT_ALLIES_ONLY | 268435456 | Only used for barnacles + does NOT work |
| SOUND_CONTEXT_PLAYER_VEHICLE | 536870912 | Jeep or Jalopy |

```
bit.bor(SOUND_DANGER, SOUND_CONTEXT_PLAYER_VEHICLE) --> Detects when a player is driving a Jeep or Jalopy (Not Airboats!)
```

