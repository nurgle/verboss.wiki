
***
**Welcome to the verboss wiki!**

# How it works?
_verboss_ is a game engine, that interprets lua code in runtime. So, when it starts, it loads the **'main.lua'** file. This file usually specifies which scenes will be played in the game. What is a scene? For example: main menu, options screen, the main game can be game scenes. A whole scene in _verboss_ can be written in a simple .lua file. A scene is a lua table, that have special callbacks, that verboss will invoke during runtime. This callbacks are:

* load
* update
* render 
* cleanup
For example:



`Scene = {}`

`function Scene.load()`
    `print 'Scene loaded'`
`end`

`function Scene.update(dt)`
    `print ('Scene is updating with time ' .. dt)`
`end`

`function Scene.render()`
    `print 'Scene is rendering'`
`end`

`function Scene.cleanup()`
    `print 'Scene cleanup'`
`end`