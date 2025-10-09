## Features

Adds a dialogue system that lets players progress dialogue at their own pace without needing to enter the chat window. Features some formatting and scripting.

The basic flow of the system is detecting whether a player has initiated a dialogue using a trigger, then queuing multiple lines of dialogue that the player can progress through by pressing their sprint key.

Fly over to `23 -60 -6` (one of the corners of a The Void preset) to test a sample dialogue interaction.

I will eventually maybe make a tutorial video regarding this pack.

## Adding Dialogue

The workflow for adding new dialogue is as follows:

`barlog\function\world\text\script` - add a new file here. Feel free to copy `\sample\greeting` to get the formatting correct.

`data modify storage cooley:text root.value set value {text:"<text>",actor:"<actor namespace>",prompt:<id>,comp:<0 or 1>,fn:"<function to run>"}`\
- text - the text for the actor to say. Plaintext or the json formatting with single quotes as per the sample function.
- actor - the internal name of the actor.
- prompt - the prompt for moving to the next line to display. `0` to hide the prompt, `1` to display `[<sprint keybind>]` after the line, `2` to display `[Press <sprint keybind> to continue]`. `1` by default.
- comp - `1` if the text uses fancy formatting.
- fn - the name of the function in the /fn folder to run when the dialogue line is displayed.

`function barlog:world/text/push` to add the above line to the queue.

## Adding Actors

My workflow for adding new actors is as follows:

`actors/name` copy the line. Change the internal and external name of the actor.

`actors/reset` copy the line. Change the fake player name to whatever you want the trigger name to be.

`actors/trigger` copy the lines. Change the trigger name and trigger condition and enter/exit functions.

`actors/voiceline` copy the line. Change the internal name and the playsound effect.

`trigger/` copy the sample files. Change the trigger name and call your script function instead of the sample script.
