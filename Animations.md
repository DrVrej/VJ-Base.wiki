**Brief description on how animations work and which activities a developer can use in VJ Base.**

**NOTE:** Walk frames are required for there to be any movement. (Unless you make your own system.)

# Animation Types
Base animation functions such as `VJ_ACT_PLAYACTIVITY` use the system described below:
| Type | Examples | Prefix |
| :--- | :----: | :----: |
| Activity | [ACT_*](https://wiki.facepunch.com/gmod/Enums/ACT) enums, `idle2`, `dance` | N/A |
| Sequence | `vj_seq_idle`, `vj_seq_im_a_sequence` | `vj_seq` |
| Gesture | `vj_ges_shoot`, `vj_ges_im_a_gesture` | `vj_ges` |


# Reserved Activities
_Following are reserved for specific animations things and should only be used for their reserved actions._

**✅ = Translatable and editable! ⛔ = Engine's animation control activities, should not translate / edit!**
| Activity | Description | Edit | Source | Base |
| :--- | :---- | :---: | :---: | :---: |
| ACT_IDLE | Idle stand, sequences in the QC should be flagged with `loop` | ✅ | Engine & Lua | N/A |
| ACT_IDLE_ANGRY | Idle stand replacement when aiming gun | ✅ | Engine & Lua | Human |
| ACT_COWER | Idle stand replacement when scared & hiding | ✅ | Lua | Human |
| ACT_WALK | Walking movement | ✅ | Engine | N/A |
| ACT_WALK_AIM | Walking movement replacement while aiming a gun | ✅ | Engine & Lua | Human |
| ACT_RUN | Running movement | ✅ | Engine | N/A |
| ACT_RUN_AIM | Running movement replacement while aiming a gun | ✅ | Engine & Lua | Human |
| ACT_RUN_PROTECTED | Running movement replacement when scared & hiding | ✅ | Lua | Human |
| ACT_JUMP | Movement jump start | ✅ | Engine | N/A |
| ACT_GLIDE | Movement jump in air, played after `ACT_JUMP` has finished! | ✅ | Engine | N/A |
| ACT_LAND | Movement jump land (finish) | ✅ | Engine | N/A |
| ACT_CLIMB_UP | Movement climb up | ✅ | Engine | N/A |
| ACT_CLIMB_DOWN | Movement climb down | ✅ | Engine | N/A |
| ACT_CLIMB_DISMOUNT | Movement climb finish | ✅ | Engine | N/A |
| ACT_TURN_RIGHT | Turn right if `ang <= -45` | ✅ | Engine | N/A |
| ACT_90_RIGHT | Turn right if `ang <= -80` and `ang >= -100` | ✅ | Engine | N/A |
| ACT_TURN_LEFT | Turn left if `ang >= 45` | ✅ | Engine | N/A |
| ACT_90_LEFT | Turn left if `ang >= 80` and `ang <= 100` | ✅ | Engine | N/A |
| ACT_180_LEFT | Turn left if `ang >= 160` | ✅ | Engine | N/A |
| ACT_INVALID ( -1 ) | Used to check for invalid / non-existent animations | ⛔ | Engine & Lua | N/A |
| ACT_RESET ( 0 ) | Used to force `m_Activity` to `m_IdealActivity` | ⛔ | Engine | N/A |
| ACT_DO_NOT_DISTURB | Keeps `MaintainActivity` from overriding sequences | ⛔ | Engine & Lua | N/A |
| ACT_TRANSITION | For transitions between animations | ⛔ | Engine | N/A |