# Adding content to the Game
Content is everything, that extends the Game with stuff for the player to so. Content is defined in ja filed, laying in the content directory. 
Currently there are these different types of content:
* Items
* Files
* Commands
* Actions
* Entities

Different types can be defined in one "module"(the content js file). The file is handled as a normal Node.js module intern. It returns an Object with arrays of different types of content

`
module.exports = {
    items: [...],
    Files: [...]
}
`

## Items
To add items to the game, create in the root structure of the File a key with the value "items", which value is an array. This is only necessary, if there is not already this array. 

