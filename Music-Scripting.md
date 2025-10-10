## Features

Pack that can handle simple music loops and changes in the Noteblock/Jukebox sound channel. Does not interact with biome music crossfade.

For legal reasons I was unable to include sample music that was already in the datapack, I am working on providing a sample to test that the pack was installed correctly.

## Interface

`function cmusic:interface/force {music:"<track name>"}` - forcefully end the currently playing track and start the selected one.

`function cmusic:interface/start {music:"<track name>"}` - forcefully end the currently playing track and start the selected one, unless it's the same as the one already playing.

`function cmusic:interface/stop` - stop the currently playing track.

## Adding Music

My workflow for adding new tracks:

Open the resource pack and navigate to `assets/minecraft/`. Open the `sounds.json` and extend the list to include your tracks. Open the `sounds\music` folder and copy in your music oggs.

Open the datapack and navigate to `data/cmusic/function/music/custom/`. Open `credits` and add credits. Open `length` and copy one of the lines, changing track name and length in ticks for automatic looping. Open `volume` and copy one of the lines, changing track name and volume, though this step is optional.


