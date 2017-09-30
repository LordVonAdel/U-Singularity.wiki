# Adding content to the Game
Content is everything, that extends the Game with stuff for the player to do. Content is defined in js files, laying in the content directory. 
Currently there are these different types of content:
* Items
* Tiles
* Commands
* Actions
* Objects

Different types can be defined in one "module"(the content js file). The file is internally handled as a normal Node.js module. It returns an Object with arrays of different types of content

`
module.exports = {
  items: {...},
  tiles: {...}
}
`

## Items
To add items to the game, create in the root structure of the File a key with the value "items", which value is an object. This is only necessary, if there is not already this object. A file with an item looks like this:
```
module.exports = {
  items: {
    crowbar: {
      id: "crowbar", //The id to identify this item
      name: "Crowbar", //The name of the item, which is displayed at the client
      onUseFloor: "crowbar", //What action will be called, when this item is used with the floor
      image: "items/item_crowbar.png", //The path to the sprite of this item
      actions: ["crowbar"] //An array with actions, that can influence entities, if clicked on them
    }
  }
}
```
**id** is the id of the item. You need it, when you want to spawn this item

**name** is the name of the item

**onUseFloor** here goes the id of an action. The action will be executed, when this item is used on a tile

**image** is the path to the sprite of the item. The path is relative for the client

**actions** is an array of actions. When you use this item on an object it will be checked if the action does something on the object. A screwdriver for example can "screw" and "stab".

## Tiles
Tiles are the things you see at the floor. Walls are also tiles. Tiles are the things the world is made of. Entities are not tiles. This game don't use tilesets. It has for every graphic for a tile a seperate file. If you still can't think of what a tile is, look in programs like the RPG Maker. 

Tiles are special, because the use numeric ids. They are not saved in an object and not an array. The key for a tile is its ID. A tile can be defined as follows:
```
module.exports = {
  tiles: {
    2: { 
      id: 0, //The ID of the file
      name: base.wall, //The name of the file
      collision: true, //If things collide with it
      image: "tiles/tile_wall.png", //The sprite for the client
      connectionType: "wall",
      connectionGroup: "walls"
    }
  }
}
```

**id** is the ID of the tile. Make sure it is unique. It needs to be numeric as of the system we use to save and send maps.

**name** is the name of tile. I have forgot what this does and where it is displayed later on.

**collision** is a boolean. If its true, nothing can pass through.

**image** is the path to sprite of the tile, so the client knows what it looks like

**connectionType** is optional. If it is set, tiles with the same connectionGroup connect. There are currently 2 types of connections: "wall" and "simple".

**connectionGroup** says with what tiles to connect.

## Commands
Commands are functions that will be called, when a special message is written into the chat by a player. Those messages starts with this "/" character. To define a command, it needs to be written into the commands object. The key in the commands object is the command the player needs to type. This example is executed when a player types: "/tp 50 50".
```
module.exports = {
  commands: {
    tp: {
      permission: "master.player.teleport",
      argNum: 2,
      fun: function(sender, args){
        sender.teleport(args[1], args[2]);
      }
    }
  }
}
```
**permission** is the permission a player needs to execute this. If a player don't have the requiered permission he gets an error messages, which says that he don't have the rights to do that.

**argNum** is the minimal number of arguments the player needs to give.

**fun** is the function which will be executed, when a player types the command. It gets two parameters. The first "sender" is a reference to the player which executed this command. The second is an array with arguments. The first index of the array is the command it self. In this case it would look like this: `["tp", "50", "50"]`.
