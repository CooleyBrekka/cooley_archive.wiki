## Dependencies and Tools
```diff
- Using gu is required for this datapack to work! Get gu here: 
```
https://github.com/gibbsly/gu

This website is very handy for generating armor stand poses: https://haselkern.com/Minecraft-ArmorStand/

## Features

- Keyframe driven armor stand animations
- Simple creation and deletion process
- Unlimited timelines per actor for independent limb animations
- Custom interpolation curves per keyframe
- Finite state machine support for complex movesets and scripting
- Optional resource pack that adds custom hand models to simulate real players

## How to Use

Note: Files in the `public/` folder are currently a sample scripted enemy implementation. Feel free to remove or change those files, or reference them while learning about the system. I know that this is a staggering wall of text, and I'm working on making it better.

## Creating and Deleting Actors

Use this syntax to merge information about the actor into storage. The default values for actors are shown in the command below.
```mcfunction
data modify storage crass:statue root merge value {Rotation:[0.0f,0.0f],position:"0.5 -60.0 0.5",clothes:"player_head_leather_armor",hands:1,pose:"default",actor:-1,NoGravity:0b}
```
- clothes - the actor will run `function crass:public/clothes/outfits/<clothes>` as itself. This function intended to be designed by the user and should contain `/item` commands that equip the actor. Do not perform calculations here since this command runs an undefined number of times (three, but that's not guaranteed.) See Player Heads for information on retrieving a player head.
- hands - if using the optional resource pack, this is the type of custom hand texture the actor uses. See Resource Pack for information on modifying the resource pack.
- pose - the actor will run `function crass:animation/statue/pose/<pose>` as itself. There are multiple pre-made starting poses, but additional ones may be added. Again, this command runs an undefined number of times.

Once the actor information is merged, request an actor using this function.
```mcfunction
function crass:interface/create_statue
```
After running the create request, the actor's UUID is stored in `crass:statue root.new.marker`. Consider storing this UUID, since this is the entity that you will add keyframes to.
(Below is one way to store the UUID. Consider using a `.uuid` extension on your storage path to make deleting the actor easier.)
```mcfunction
data modify storage crass:sample root.uuid set from storage crass:statue root.new.marker
```

When done with the actor, delete them using the uuid despawn function.
```mcfunction
function crass:interface/despawn_uuid with storage crass:sample root
```
Again, if you stored the UUID in `crass:sample root.uuid`, make sure to only pass in `crass:sample root` so that `uuid` can be a macro argument.

## Keyframes and Timelines

To animate your actors, you will need to add keyframes to their timelines. This is done using storage payloads.
(Note that all of these functions should be run `as` the actor you wish to perform them.)
Let's say we want the actor to raise their left arm (like winding up an attack).

This command will create the base for our payload. It contains some metadata about the keyframe itself.
```mcfunction
data modify storage crass:sample root.payload set value {time:8,fsm:"none",lerp:"icbrt"}
```
- time - how long the animation lasts. `-1` means that this action doesn't end until another action is added to the timeline after it. (For example, an idle state that eventually adds a non-idle action.) Note that actual limb animations should use positive time values and interrupt themselves if they need to exit early. See Other Interface for more information. `-1` by default.
- fsm - the finite state machine that's attached to this animation. See Finite State Machines for information on scripting. `"none"` by default.
- lerp - the interpolation algorithm used to smooth out the animation. See Lerps for a list. `"linear"` by default.

This command will add a limb to our payload. The name of the limb must exactly match one of the limbs in Pose. (Head, Body, RightArm, LeftArm, RightLeg, LeftLeg)
```mcfunction
data modify storage crass:sample root.payload.LeftArm set value {values:[0f,-78f,-70f],type:"absolute",dir:"nearest"}
```
- values - the rotation components that limbs use. 
- type - `"absolute"` or `"relative"`. absolute means that the values are the final rotation of the limb, relative means that the values are added to current rotation to determine final rotation. `"absolute"` by default
- dir - `"nearest"` or `"specified"`. nearest means that the limb will pick the shortest path to get to the final position, specified means that the limb will interpolate between the old and new values as they are given. specified may have strange behavior when using values outside of [-359,359]. `"nearest"` by default

This command will add the payload to the timeline.
```mcfunction
function crass:interface/add_action {storage:"crass:sample root.payload",timeline:2}
```
- storage - the location of the payload
- timeline - the timeline to append to. limb positions applied by timelines added later will override limb positions applied by timelines that are added earlier, **regardless of the timeline id**. This means that if you wish to have an animation in timeline 2 take precedence over an animation in timeline 1 when affecting the same limb, timeline 1 must be added first and timeline 2 after.

Sometimes, it is useful to exit an action or an entire timeline early.\
This command causes the currently playing action in timeline 0 to exit during the next update loop.
```mcfunction
function crass:interface/stop_action_as {timeline:0}
```
- timeline - the timeline that the action was in

This command deletes the currently playing action and all other actions in timeline 0. They do not activate exit functions.
```mcfunction
function crass:interface/clear_timeline_as {timeline:0}
```
- timeline - the timeline to erase

## Finite State Machines

Every action can have a state (like in a finite state machine) attached to it. This makes it easy to create enemy movesets and other scripted events.

- When an action starts, `function crass:public/fsm/<fsm>/init` is run as the actor.
- Every tick that the action is active, `function crass:public/fsm/<fsm>/tick` is run as the actor.
- When the action exits, `function crass:public/fsm/<fsm>/exit` is run as the actor.

- It is possible to add fsm locations in other datapacks. In `data\crass\function\interface\fsm_packs.mcfunction`, duplicate the function call line and modify the path. All fsm calls will now try to call fsm functions in that path as well.

- The `#fsm_tick co_math` scoreboard contains the current tick of the action, in the range [1, maximum time].
- The `#fsm_unlerped co_math` scoreboard contains the fraction of the action that has elapsed in the range [0, 10000].
- The `#fsm_lerped co_math` scoreboard contains the fraction of the action elapsed in the range [0, 10000], but with the interpolation function applied. (Useful for measuring out exactly how far an attack swing has traveled, for example.)

**Important!** The entity running fsm functions is a marker at the position of the actor. If you need to modify equipment or position of the armor stands, use `function crass:interface/as_child {command:"<command to run>"}` inside an fsm function to have each child armor stand run your desired command/function.

## Other Interface

- `function crass:interface/clear_all` deletes all actors and erases storage. intended to fully reset the system out of any possible irreversible bugs
- `function crass:interface/resource_enable` enables hand models. Requires the optional resource pack
- `function crass:interface/resource_disable` disables hand models

Actions can be stopped early by using the following setup:
```mcfunction
data modify storage crass:sample root.uuid set from <the location where you're storing your actor's uuid>
data modify storage crass:sample root.timeline set value <the timeline id of the action to stop>

function crass:interface/stop_action_uuid with storage crass:sample root
```
During the next update step, the action will exit without ticking.

## Misc

## Player Heads

Running `function crass:public/clothes/player_head` with arguments `{player:<player uuid>,statue:<armor stand uuid>}` will put that player's head on the armor stand.

See `crass:public/clothes/outfits/player_head_leather_armor` for an example of how to do this.

## Resource Pack

Currently, the resource pack has six hand textures, accessible when creating an actor with `hand:1`, `hand:2` etc. It is possible to add more.

`\assets\minecraft\models\item\nautilus_shell.json` -> duplicate the custom model data line and increment the numbers

`\assets\minecraft\models\item\nautilus_shell` -> duplicate one of the numbered jsons, change its name to the custom model data number. Inside the json, change the value under `"textures"` to `"item/nautilus_shell/<custom model data number>"`.

`\assets\minecraft\items` -> duplicate one of the numbered jsons, change its name to the custom model data number. Inside the json, change the model number.

Now, either open the new model in Blockbench and paint it there, or go to `\assets\minecraft\textures\item\nautilus_shell` and duplicate one of the textures there, changing its name and repainting it.

## Lerps

Animation progress is measured from 0 - 10000 to use cheaper scoreboard operations without losing too much precision. Lerp algorithms can modify this value while still remaining in this range.
- `linear` - default, does not modify the value
- `sqrt` - causes the animation to start slowly and accelerate over time
- `cbrt` - causes the animation to start extremely slowly and accelerate rapidly over time
- `isqrt` - causes the animation to start quickly and decelerate over time
- `icbrt` - causes the animation to start extremely quickly and decelerate rapidly over time
