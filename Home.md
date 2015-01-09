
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

# How to move an entity? (camera and input)
To move an entity you must write a special controller. The controller is a table with many actions. The action contains a callback, which will be process the entity, which attached this controller. To attach a controller to an entity, add a property in tiled map editor to the entity _'controller'_ and the controller table name. Example:

```lua
player1_input = {    
    move_left = {
        hid = 'keyboard',
        key = 'Left',
        actionType = 'hold',
        callback = function (this)
            local vel = this.body.linearVelocity
            local force = 0
                
            if (vel.x > -2.5) then 
                force = -10 
            end
                
            this.body:applyForceToCenter (vgb.b2Vec2(force, 0), true)
            end
        end
    }
}
```
This controller contains an action 'move_left'. **hid** currently is only keyboard available. **key** is converted by thor::toKeyboardKey. **actionType** is same as in thor input api. The callback will be invoked each frame and move the body by the given force (read more about box2d if it is too complicated)

To attach a camera to a entity do this:
```lua
player = vgb.entityManager:getEntityByName('player')
vgb.camera:centerViewEntity(player)
```
To get a entity by name you must specify the entity name in tiled map editor

# Collision events
To interact with other entities the engine has collision events. Its a callback, that will be called, when two entities with physics bodies collide. Example:
```lua
function collisionCallback(event)
    if (event.type == 'CollisionBegan') then
        local left = vgb.entityManager:getEntityFromBody (event.left.body)
        local right= vgb.entityManager:getEntityFromBody (event.right.body)

        if (left:getProperty ('type') == 'basic_type' and left:getProperty ('name') == 'player') then
            left:setProperty ('onGround', 'true')
        
        elseif (right:getProperty ('type') == 'basic_type' and right:getProperty ('name') == 'player') then
            right:setProperty ('onGround', 'true')
        end
    end
end

...in scene.load function
vgb.physicsSystem:addCollisionCallback (collisionCallback)
```