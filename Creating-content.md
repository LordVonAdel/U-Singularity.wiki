# Adding content to the Game
Content is everything, that extends the Game with stuff for the player to do. Content is defined in js files, laying in the content directory. 
Currently there are these different types of content:
* Items
* Tiles
* Commands
* Actions
* Objects

Different types can be defined in one "module"(the content js file). The file is internally handled as a normal Node.js module. It returns an Object with objects of different types of content.

```javascript
module.exports = {
  items: {...},
  tiles: {...}
}
```

## Items
To add items to the game, create in the root structure of the File a key with the value "items", which value is an object. This is only necessary, if there is not already this object. A file with an item looks like this:
```javascript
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

**onUseEnt** here goes the id of an action. The action will be executed, when someone uses this item on an entity

**image** is the path to the sprite of the item. The path is relative for the client

**actions** is an array of actions. When you use this item on an object it will be checked if the action does something on the object. A screwdriver for example can "screw" and "stab".

**range** is the distance the user can have to interacted object

## Tiles
Tiles are the things you see at the floor. Walls are also tiles. Tiles are the things the world is made of. Entities are not tiles. This game don't use tilesets. It has for every graphic for a tile a seperate file. If you still can't think of what a tile is, look in programs like the RPG Maker. 

Tiles are special, because the use numeric ids. They are not saved in an object and not an array. The key for a tile is its ID. A tile can be defined as follows:
```javascript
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
```javascript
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

## Actions
An action is a piece of code, which will be executed, when something is done with an item. For example when an item used on the ground, it can execute some code to manipulate it. Currently I have no idea if I want to support this system or do something else. Because usage on floors and entities is the only thing actions are used for.

## Objects
Objects are the entities in the world, which the players are interacting with. They can have events and stuff. A file with an object looks like this:
```javascript
module.exports = {
  objects: {
    lamp_standing: {
      image:[{source: "objects/lamp_standing.png", number:1, width: 32, height: 32}],
      sync: {isOn: true},
      draggable: true,
      collision: true,
      onInit: function(){ this.update() }
      onUpdate: function(){
        if (this.sync.isOn){
          this.setLight(0, {radius: 512, color: 0xfffee8}); 
        }else{
          this.setLight(0, null);
        }
      },
      actions: {
        hand: function(){ //Someone uses his hand to interact
          this.sync.isOn = !this.sync.isOn;
          this.update();
        }
      }
    }
  }
}
```
Follow attributes are usable here:

**image** is an array of objects, which describes how the entity looks like. Every object is one sprite. The sub objects can have following keys: `number`, `source`, `width`, `height`, `x`, `y`, `animation` and a few more. x and y are the relative offset to the top left of the tile in the world.

**sync** is an object with the default sync object of the entity. The sync object is used to store variable used by the custom entity code. The sync object can be manipulated and is the same after saving and loading the world again.

**draggable** is a bool, which says if it is allowed for players to drag and push this object through the world.

**collision** do things collide with it, or can everything go through?

**onInit** is the function which is called when this object spawns in the world. In alle events is `this` a reference to the instance of the entity.

**onUpdate** will be called when `Entity.update()` is called.

**onPush** will be called when the entity is moved by dragging or pushing of a player.

**onStep** will be called every tick. (60 time per second),

**extends** can be used to extend another object. Type here the name of another objects and the one, where extends is written in, have the properties of the other. Currently you can only extend an object from the file where the parent is defined or of an object from a file which is loaded before,

**actions** is a object that is storing all the things that happen, when something interacts with it. The keys are the same as in the action array of items.