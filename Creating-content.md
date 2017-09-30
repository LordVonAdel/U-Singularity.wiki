# Adding content to the Game
Content is everything, that extends the Game with stuff for the player to so. Content is defined in ja filed, laying in the content directory. 
Currently there are these different types of content:
* Items
* Tiles
* Commands
* Actions
* Entities

Different types can be defined in one "module"(the content js file). The file is handled as a normal Node.js module intern. It returns an Object with arrays of different types of content

`
module.exports = {
  items: [...],
  tiles: [...]
}
`

## Items
To add items to the game, create in the root structure of the File a key with the value "items", which value is an array. This is only necessary, if there is not already this array. A file with an item looks like this:
```
module.exports = {
  items: [
    {
      id: "crowbar", //The id to identify this item
      name: "Crowbar", //The name of the item, which is displayed at the client
      onUseFloor: "crowbar", //What action will be called, when this item is used with the floor
      image: "items/item_crowbar.png", //The path to the sprite of this item
      actions: ["crowbar"] //An array with actions, that can influence entities, if clicked on them
    }
  ]
}
```
**id** is the id of the item. You need it, when you want to spawn this item

**name** is the name of the item

**onUseFloor** here goes the id of an action. The action will be executed, when this item is used on a tile

**image** is the path to the sprite of the item. The path is relative for the client

**actions** is an array of actions. When you use this item on an object it will be checked if the action does something on the object. A screwdriver for example can "screw" and "stab".