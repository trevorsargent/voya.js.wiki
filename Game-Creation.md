Gamefiles are set up in JSON. The gameplay is outlined in a series of objects, which are described below. 

## Settings
- title:   
The title of the game! This is displayed in the title bar of the browser, and in the bottom right hand corner of the prompt. 
- background-url:   
A path to an image for the background of the game.
- prepend: 
1-3 characters that are displayed at the prompt, and in the transcript to indicate player input. 

## Player
- name: string   
The character's name. At this point, mostly for the developer's enjoyment and creative delight. 
- age: int   
The character's age. 
- height: int   
The character's height.
- pockets: object   
This is the mechanism that is used for the character's inventory. The objects that the player starts the game with are defined here in a hash with string:int associations. The object names should be singular, plurals are automatically calculated. 

## Commands

each of these needs to be enumerated. There are no defaults. 

- move:   
The command to move your main character from place to place. 'to' will automatically be consumed, e.g. if the command is "walk", then "walk to [...]" will also work.

- observe:   
Generates, and displays a description of the surrounding locations, and displays the "newText" of the location if the location has not been visited before. 

- takeInventory:   
Produces a list of items in the player's 'pockets'

- gainItem:   
moves and item from the player's current location into their pockets.

- loseItem:   
Moves an item from the player's pockets to their current location. Items persist in locations. 

- perceiveItems:   
Generates and displays a list of the items in the player's current location. 

- help:   
displays the 'helpText'

- useItem:  
Allows the player to 'use' an item at an exchange 