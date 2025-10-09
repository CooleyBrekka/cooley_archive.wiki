## Features

This pack is a dependency for some of my other packs.

Features generic tech that is convenient to have access to.

## Input Testing

Each input with a testable predicate has multiple press scoreboards. (For now they are forward, backward, right, left, sneak, sprint, jump).\
A player's score in one of these scoreboards is 1 if true and 0 if false.

`co_<action>_input` stores whether the input is held down.
`co_<action>_input_prev` stores whether the input was held down last tick.
`co_<action>_input_this_tick` stores whether the input was not held last tick but pressed this tick.

The datapack will not treat these scoreboards as existing because they are initialized using macros! I am working on a solution to this.

## Storage Utility

`function coco:storage/strcmp {1:"<storage location>", 2:"<storage location>"}` compares whether the storage contents are the same. Score `#strcmp co_math` becomes 0 if they are the same and 1 otherwise.

`function coco:storage/strcat {1:"string1",2:"string2"}` concatenates strings and puts the result in storage `coco:storage root.strcat`. Does not work with strings with the " character.

`function coco:storage/print {message:"message"}` prints a message to chat.

`function coco:storage/print_storage {storage:"<storage location>"}` prints contents of a storage to chat, or prints an error if the storage is empty.

`function coco:storage/operation {str:"<storage location>",op:"<mathematical operator from {"+","-","*","/",""}>",mod:<the int to perform the operation with>}` completes a mathematical operation on a storage. Rounded to integer!

`function coco:storage/operation {str:"<storage location>",op:"<mathematical operator from {"+","-","*","/",""}>",mod:<storage location>}` completes a mathematical operation on a storage with a value from another storage. Rounded to integer!

`function coco:storage/forloop {iter:0,max_iter:<N>,command:"<command to execute>",current:"<player and scoreboard like "@s co_temp_value">"}` executes the command N times. When the command is executed, the current iteration number is stored in the current scoreboard. Starts from 0 and ends at N-1.

`function coco:storage/forloop_array {str:"<storage namespace>",path:"<storage path>",cmd:"<command to execute>"}` executes the command for each element in storage. Use macro `$(data)` inside the command to get the element. This function modifies the array during execution, so don't access it until the loop finishes. I am working on changing this.

## Misc

`/execute as <player> run loot replace <location> loot coco:head` places the player's head in that location. 

