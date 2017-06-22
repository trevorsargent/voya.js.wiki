Gamefiles are set up in JSON. The gameplay is outlined in a series of objects, which are described below. 

## Settings
- title:   
The title of the game! This is displayed in the title bar of the browser, and in the bottom right hand corner of the prompt. 
- background-url:   
A path to an image for the background of the game.
- prepend: 
1-3 characters that are displayed at the prompt, and in the transcript to indicate player input. 

## Player
- name:     
The character's name. At this point, mostly for the developer's enjoyment and creative delight. 
- age:    
The character's age. 
- height:   
The character's height.

### Pockets
This is the mechanism that is used for the character's inventory. 

## Commands

each of these needs to be enumerated. There are no defaults. 

- move:   
The command to move your main character from place to place. 'to' will automatically be consumed, e.g. if the command is "walk", then "walk to [...]" will also work.

- observe:   
The command to take in the surroundings. 

- takeInventory
- gainItem
- loseItem
- perceiveItems
- help
- useItem