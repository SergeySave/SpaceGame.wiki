# Lua Reference Guide

## General
The SpaceGame uses Lua 5.2, so newer features may not work. [Lua 5.2 Reference Manual](https://www.lua.org/manual/5.2/)  
Only the base, package, bit32, table, string, and math packages of the default lua function set are available.

When calling a method on a Java Instance the first parameter must be the object that you called the method on. Example:  
`foo.bar(foo)`
This can be circumvented by using `:` notation. It allows you to simplify it to this:  
`foo:bar()`
However accessing fields in Java Instances works the same way as it did before

## Custom functions
Custom functionality is added to lua for interacting with the game.  
### Function list
* `postDelayEvent(millis, id, parameter)`: posts a LuaDelayEvent after a certain delay
    - `millis`: the delay in milliseconds [integral type]
    - `id`: an id to be used for quick identification in the delay receiver [any type]
    - `parameter`: a parameter value for the delay receiver [any type]
* `addObjective(id, title, desc)`: creates a new objective
    - `id`: the objective id (only used in code to identify the objective) [string type]
    - `title`: the objective title (unlocalized) [string type]
    - `desc`: the objective description (unlocalized) [string type]
* `getObjective(id)`: gets a Java Objective instance
    - `id`: the objective id (only used in code to identify the objective) [string type]
* `removeObjective(objective)`: removes an objective
    - `objective`: the objective to remove [Java Objective instance]
* `setPlayer1Money(money)`: sets the amount of money that player 1 has
    - `money`: the new amount of money [floating point type]
* `getPlayer1Money()`: gets the amount of money that player 1 has
* `setPlayer2Money(money)`: sets the amount of money that player 2 has
    - `money`: the new amount of money [floating point type]
* `getPlayer2Money()`: gets the amount of money that player 2 has
* `getTag(entity)`: gets the tag of the given entity or `NIL`
    - `entity`: the entity to get the tag of [Java Entity instance]
* `spawnEntity(name)`: spawns a new entity of the given type and returns its instance
    - `name`: the name of the entity to spawn [string type]
* `addOrder(entity, order, class)`: adds an order to the given entity
    - `entity`: the entity to add the order to [Java Entity instance]
    - `order`: the order to add to the entity (must be of the class `class`) [Java Order instance]
    - `class`: the class of the order to [Java Class instance]
* `spawnParticle(image, x, y, w, h, vx, vy, life)`: spawns a particle with the given parameters
    - `image`: the image name for the particle [string type]
    - `x`: the x coordinate to spawn the particle at [floating point type]
    - `y`: the y coordinate to spawn the particle at [floating point type]
    - `w`: the width of the particle [floating point type]
    - `h`: the height of the particle [floating point type]
    - `vx`: the x component of the velocity of the particle [floating point type]
    - `vy`: the y component of the velocity of the particle [floating point type]
    - `life`: the amount of milliseconds that the particle should be around for [integral type]
* `data`: a table containing get and set methods for the 10 global data fields
    - `data.get0()`: returns the value in field 0
    - `data.set0(value)`: sets the value in field 0 to `value`
    - ...
    - `data.get9()`: returns the value in field 9
    - `data.set9(value)`: sets the value in field 9 to `value`
* `orders`: a table containing classes of all lua-accessible orders
    - see Orders section for more information
* `component`: a table containing values to access components
    - general form: `component.<name/alias>.<has/get/new>([entity])`
    - see Components section for more information
* `playSound(sound, volume, pitch, pan)`: plays a sound
    - `sound`: the sound file to play [string type]
    - `volume`: (Optional; default = 1) the volume to play the sound at [floating point type; min: 0; max:1]
    - `pitch`: (Optional; default = 1) the pitch to play the sound at [floating point type; min: 0.5; max:2]
    - `pan`: (Optional; default = 0) the pan to play the sound at [floating point type; min: -1; max:1]
* `sendMessage(image, message, seconds)`: Sends a message to all players
    - `image`: the image path used for the message [string type]
    - `message`: the unlocalized message [string type]
    - `seconds`: the amount of time for the message to be visible [floating point type]
* `viewport`: a table containing methods for controlling the viewport
    - `viewport.setControllable(isControllable)`: sets whether the viewport is controllable [boolean type]
    - `viewport.isControllable()`: returns whether the viewport is controllable [boolean type]
    - `viewport.setX(value)`: sets the X coordinate of the center of the viewport [floating point type]
    - `viewport.getX()`: gets the X coordinate of the center of the viewport [floating point type]
    - `viewport.setY(value)`: sets the Y coordinate of the center of the viewport [floating point type]
    - `viewport.getY()`: gets the Y coordinate of the center of the viewport [floating point type]
    - `viewport.setWidth(value)`: sets the width of the viewport [floating point type]
    - `viewport.getWidth()`: gets the width of the viewport [floating point type]
    - `viewport.setHeight(value)`: sets the height of the viewport [floating point type]
    - `viewport.getHeight()`: gets the height of the viewport [floating point type]
* `setControllable(isControllable)`: set whether the game is controllable
    - `isControllable`: should the game be set to be controllable [boolean type]
* `isControllable()`: gets whether the game is controllable
* `switchLevel(level)`: switches to a different level or exits the level
    - `level`: if `NIL` then exits the level, if it starts with `internal://` it loads an internal level, or else it simply loads the level at the `level` subpath of the parent directory of this level file [string type]

### Orders
All of these orders are Java Class instances. Calling a new method with the correct arguments on any of them will create a Java Order instance of the given order.  
**Valid orders**  
Each will also give the valid possible argument lists in the following format: `[parameter type] parameter name, ...`  
If no parameter lists are given then it takes no parameters
* `BuildShipOrder`
    - `[string] entity name, [float] construction time, [float] price`
* `BuildBuildingOrder`
    - `[string] entity name, [float] construction time, [float] x, [float] y, [float] price`
* `FaceOrder`
    - `[float] direction, [float] speed`
* `MoveOrder`
    - `[float] x, [float] y`
    - `[float] x, [float] y, [float] speed`
* `TimeMoveOrder`
    - `[float] x, [float] y, [float] time`
* `StopOrder`
    - This does not have a new method instead use the INSTANCE variable of the class

### Components  
The components table contains tables that contain has, get, and new functions.  
The has functions accept Java Entity instances and return boolean values.  
The get functions accept Java Entity instances and return Java Component instances  
The new functions accept no parameters and return Java Component instances  
The tables contained within the components table are named using the name of the components below or by the aliases.
* `PositionComponent`
    - name: `position`
    - aliases: `pos`, `p`
    - important methods:
        * `setX([float] x)`: sets the x coordinate
        * `setY([float] y)`: sets the y coordinate
        * `getX()`: gets the x coordinate
        * `getY()`: gets the y coordinate
* `RotationComponent`
    - name: `rotation`
    - aliases: `rot`, `r`
    - important fields:
        * `r`: the direction
* `RotationVelocityComponent`
    - name: `rotationVelocity`
    - aliases: `rotVel`, `rotV`, `rV`
    - important fields:
        * `vr`: the rotation velocity
* `SizeComponent`
    - name: `size`
    - aliases: `s`
    - important fields:
        * `w`: the width
        * `h`: the height
* `VelocityComponent`
    - name: `velocity`
    - aliases: `vel`, `v`
    - important fields:
        * `vx`: the x velocity
        * `vy`: the y velocity
* `ShipComponent`
    - name: `ship`
    - important fields:
        * `moveSpeed`: the movement speed
        * `rotateSpeed`: the rotation speed
* `HealthComponent`
    - name: `health`
    - aliases: `h`
    - important methods:
        * `setHealth([float] h)`: sets the health
        * `setMaxHealth([float] mh)`: sets the max health
        * `getHealth()`: gets the health
        * `getMaxHealth()`: gets the max health
* `ParticleComponent`
    - name: `particle`
    - aliases: `prtl`
    - important methods:
        * `setEndTime([integral] time)`: set the end time in milliseconds when this particle should be removed
        * `getEndTime()`: get the end time in milliseconds when this particle will be removed
* `VisualComponent`
    - name: `visual`
    - aliases: `vis`
    - important methods:
        * `setRegionName([string] texture)`: set the texture to use
        * `getRegionName()`: get the used texture
        * `getVisualData()`: WARNING ADVANCED METHOD - may or may not return a visual data object

## Command Executables
Command executables written in lua have a couple special global values.  
`count` is an integral value representing the amount of entities  
`x1` is the x position of the command's start position (0 when requiresInput is false)  
`y1` is the x position of the command's start position (0 when requiresInput is false)  
`x2` is the x position of the command's end position (0 when requiresTwoInput is false)  
`y2` is the x position of the command's end position (0 when requiresTwoInput is false)  
`selected` is a Java EntityIterable object that has a lua function in it.  
This function is `iterator()` (it is called like `selected.iterator()`).  
This returns a Java EntityIterator object that has two lua functions in it.  
These are `hasNext()` and `next()` (both called with only a `.` and not a `:`).  
The `hasNext()` method returns true or false.  
The `next()` method returns a Java Entity instance.  

## Events
**WARNING: Events should not be stored in any way as they may be modified externally. This includes being used as IDs or parameters in delay events, or values in the global fields.**  
Event listeners written in lua all have a single special global value: event.
This contains the Java Event instance for the given handled event.  
The following is a list of events and their important fields/methods.  
All methods will require `:` calls.  
**Valid Events**  
* `com.sergey.spacegame.common.event.BeginLevelEvent`: Called when the level begins
    - `getLevel()`: returns the newly begun level [Java Level instance]
* `com.sergey.spacegame.common.event.LuaDelayEvent`: Called some amount of time after it was posted
    - `getId()`: returns the id that was set when the event was posted
    - `getParameter()`: returns the parameter that was set when the event was posted
* `com.sergey.spacegame.common.event.SelectionChangeEvent`: Called when the selection changes
    - `getSelected()`: returns a list of the selected entities [Java List instance]
* `com.sergey.spacegame.common.event.CommandIssuedEvent`: Called when a command is issued
    - `getTargets()`: returns an iterator over the targeted entities [Java Iterator instance]
    - `getCount()`: returns the number of targeted entities [integral type]
    - `getId()`: returns the id of the command [string type]
* `com.sergey.spacegame.common.event.OrderInitializedEvent`: Called when an order was initialized (aka added)
    - `getOrder()`: returns the order that was just initialized [Java IOrder instance]
* `com.sergey.spacegame.common.event.EntityEvent`: Called whenever any entity event is called
    - `getEntity()`: returns the entity that caused the event [Java Entity instance]
* `com.sergey.spacegame.common.event.EntityAddedEvent`: Called whenever an entity is added
    - `getEntity()`: returns the entity that was added [Java Entity instance]
* `com.sergey.spacegame.common.event.EntityRemovedEvent`: Called whenever an entity is removed
    - `getEntity()`: returns the entity that was removed [Java Entity instance]
* `com.sergey.spacegame.common.event.BuildingConstructedEvent`: Called whenever a building entity finishes being constructed
    - `getEntity()`: returns the building entity that was just finished [Java Entity instance]
    - `getId()`: returns the type of building entity that was just finished [string type]
* `com.sergey.spacegame.common.event.EntityTickEvent`: Called whenever a tickle entity ticks
    - `getEntity()`: returns the entity that was just ticked [Java Entity instance]
    - `getCount()`: returns the number of ticks that have occurred since the start of the level [integral type]






