## Features

Adds ability to easily make smooth camera animations. The player is dropped off at the final location of the camera when the animation is done at their original gamemode.

## Limitations

The pack does not work in peaceful - it uses an invisible skeleton as the camera per player.

## Timelines

Execute the below functions as the target player.

`data modify storage cccc:keyframe new set value {transition:"lerp",pos:"11.4 -55 7.1",rot:"-94, 53",duration:40,fsm:"none",exit:"end"}` - create the keyframe 
- transition - `instant` to have the camera teleport and stay in a certain place for the duration. `lerp` to have the camera smoothly animate to the location. `lerp` by default.
- pos - the final position of the camera. 
- rot - the final rotation of the camera. MUST include the comma in the middle, sorry.
- duration - the duration of the keyframe. `20` by default.
- fsm - the finite state machine attached to the keyframe. (See Finite State Machines in Armor Stand Scripting.) To add an external fsm location, modify `data\cccc\function\interface\fsm_packs.mcfunction`.
- exit - when the keyframe should exit. `end` to have it exit when the duration elapses, `sequence` to have it exit when the duration elapses while there's another keyframe after, and `never` to have it only exit when forced to with a command. `end` by default.

`function cccc:interface/push_keyframe` - add the keyframe to the player's timeline.

`function cccc:interface/exit_keyframe` - the current keyframe exits immediately, if there is one.

`function cccc:interface/exit_timeline` - the current keyframe exits immediately, if there is one. The rest of the timeline is erased.