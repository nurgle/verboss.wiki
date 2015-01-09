
***
**Welcome to the verboss wiki!**

# How it works?
_verboss_ is a game engine, that interprets lua code in runtime. So, when it starts, it loads the **'main.lua'** file. This file usually specifies which scenes will be played in the game. What is a scene? For example: main menu, options screen, the main game can be game scenes. A whole scene in _verboss_ can be written in a simple .lua file. A scene is a lua table, that have special callbacks, that verboss will invoke during runtime. This callbacks are:

* load
* update
* render 
* cleanup

For example:
```lua
Scene = {}

function Scene.load()
    print 'Scene loaded'
end

function Scene.update(dt)
    print ('Scene is updating with time ' .. dt)
end

function Scene.render()
    print 'Scene is rendering'
end

function Scene.cleanup()
    print 'Scene cleanup'
end
```


The **load** callback for current scene and the **cleanup** callback for the previous scene will be called each time, when the user is changing the scene. The **update** callback will called each frame and **render** callback each render step. (Currently **render** callback is deprecated).

# How works the resource manager?
_verboss_ will load each asset only once. So, if you loading a tile map in your code twice  `vgb.resourceManager:loadTileMap('map', 'assets/bigMap.tmx')`  in memory it will store only one instance of the tilemap. How to draw the tile map? Its very simple! Just load the tilemap as I showed and assign it to the tile map system. But before you must create a physics world. Example: ```lua
vgb.physicsSystem:createWorld(0, -10)
vgb.tileMapSystem.tileMap  = vgb.resourceManager:loadTileMap('map', 'assets/bigMap.tmx')```
Verboss will process it and draw.

# Entities and entity manager
What is and entity? Its a game object with different components. Currently, verboss entities can have those components:
* GraphicsComponent
* PhysicsComponent
* AnimationComponent

**GraphicsComponent** contains:
* filename - the sprite will be loaded from this filename
* renderOrder

**PhysicsComponent** contains:
* (see test_entity.lua from examples)

**AnimationComponent** contains:
* animation names and frames to this animation

To create an entity first you must write a lua file with the entity name. But this file contains only info about the entity. This is NOT an object. The concrete entity object you can create manually from an file, that descripts the entity or the engine will create all automatic. Example:
```lua
local playerSize = { x = 384 / 12, y = 256 / 8 }

test_entity2 = {
    type = 'basic_type',

    GraphicsComponent = {
        filename = 'assets/player2.png',
        renderOrder = 1
    },

    PhysicsComponent = {
        type = 'dynamic',
        restitution = 0.1,
        friction = 0.2,
        awake  = false
    },

    AnimationComponent = {
        walkLeft = {
            time = 0.3,
            { 0, playerSize.y, playerSize.x, playerSize.y },
            { playerSize.x, playerSize.y, playerSize.x, playerSize.y },
            { playerSize.x * 2, playerSize.y, playerSize.x, playerSize.y }
        }
    }
}
```

The engine creates the entity automatic, when loads the tile map. It is parsing for a property _'entity_name'_ which is the name of the table, that descripts the entity. Manually creating entities is currently deprecated.