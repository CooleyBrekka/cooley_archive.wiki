## Features

Adds ability to easily make smooth camera animations. The player is dropped off at the final location of the camera when the animation is done at their original gamemode.

## Limitations

The pack does not work in peaceful - it uses an invisible skeleton as the camera per player.

## Timelines

`data modify storage cccc:keyframe new set value {transition:"lerp",pos:"11.4 -55 7.1",rot:"-94, 53",duration:40}` - create the keyframe 
- transition - `instant` to have the camera teleport and stay in a certain place for the duration. `lerp` to have the camera smoothly animate to the location. `lerp` by default
- pos - the final position of the camera. 
- rot - the final rotation of the camera. MUST include the comma in the middle, sorry.
- duration - the duration of the keyframe. `20` by default.
- fsm - the finite state machine attached to the keyframe.

`function cccc:camera/timeline/push_keyframe` - add the keyframe to the player's timeline