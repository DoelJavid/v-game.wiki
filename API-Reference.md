# V-GAME API Reference

This is a list of all currently implemented functions that you can use at the moment:

## Base Library
*The base library for all things V-GAME.*

V-GAME's base library is significantly stripped down from Lua's base library for sandboxing reasons. Here's a list of all Lua functions that are removed:

- `dofile`
- `loadfile`
- `loadstring`
- `load`
- `module`
- `require`
- `getfenv`
- `setfenv`
- `getmetatable`
- `setmetatable`

Apart from the functions above, the rest of Lua's base library remains untouched, _(except for `type()`)_ and you can view a good chunk of the documentation for the available functions from Lua 5.1's API reference: (https://www.lua.org/manual/5.1/manual.html#5.1)

### `sleep(frames)`
Stops the code from executing for the given amount of frames. `sleep(60)` is equivalent to sleeping for 1 second, since the frame rate is capped at 60 FPS.  
**This function will interrupt the program upon called! You must call this function or another function that interrupts, or else the program will freeze.**

### `type(value)`
Returns the type of the given value. Unlike Lua's `type()` function, V-GAME's `type()` function allows you to define custom types by defining an optional `__type` field within a table. If the `__type` field within a table is defined, this function will return the value of the `__type` field within the table. Otherwise, it will return `"table"` for all other tables. Be weary, though, as this function will throw an error if the `__type` field is not a string.

## `math` Library
*Important math functions for important calculations.*

This library remains unchanged from Lua's `math` library. You can view Lua 5.1's math API here: (https://www.lua.org/manual/5.1/manual.html#5.6)

## `string` Library
*You won't be able to use strings otherwise. (No really, try using brackets on strings.)*

Like the `math` library, the `string` library remains mostly unchanged from Lua's `string` library, with the only difference being that you can't use `string.dump`. You can view the API reference for Lua 5.1's string library here: (https://www.lua.org/manual/5.1/manual.html#5.4)

## `graphics` Library
*Used for drawing objects and getting screen info.*

V-GAME's graphics library contains functions for drawing to the screen, and also includes some other queries that allow the programmer to obtain information on the screen, like the width, height, or aspect ratio. The vast majority of calls to the graphics library are stored internally in graphics memory. For all graphics commands to be used, you need to call `graphics.draw()`. Graphics memory presents a major catch in V-GAME's API, as you're limited to a maximum of 255 graphics calls until you make a call to `graphics.draw()`. If you were to ever reach this limit, V-GAME will stop drawing without further notice. Furthermore, `graphics.draw()` interrupts the game, which means that it will cause the game to advance to the next frame. With this in mind, calling `graphics.draw()` twice will cut your framerate in half. With this in mind, one should be weary of how many times he/she's calling into the graphics library before calling `graphics.draw()`.

### `graphics.width()`
Returns V-GAME's current screen width in pixels. In case you're wondering, no, you don't need to call `graphics.draw()` to use this function.

### `graphics.height()`
Returns V-GAME's current screen height in pixels. Just like `graphics.width()`, you don't need to call `graphics.draw()` to use this function.

### `graphics.aspect()`
Returns the aspect ratio of V-GAME's screen, in the form of a number equal to `graphics.height() / graphics.width()`. This function is useful when you want to scale your graphics based on the screen's current height. Like `graphics.width()` and `graphics.height()`, you don't need to call `graphics.draw()` to use this function.

### `graphics.draw()`
Executes all draw commands.  
**This function will interrupt the program upon called! You must call this function or another function that interrupts, or else the program will freeze.**

### `graphics.clear()`
Clears the screen after a call to `graphics.draw()`.

### `graphics.color(id)`
Sets the color to the given ID after a call to `graphics.draw()`. Currently, there are only X colors you can choose from:
1. White
2. Red
3. Orange
4. Yellow
5. Green
6. Light Blue
7. Blue
8. Pink

### `graphics.move(x, y)`
Sets the draw position to the given position without drawing anything. The function's effects will only be used at a call to `graphics.draw()`.

### `graphics.plot(x, y)`
Draws a line between the current draw position and the given position and sets the graphics position to the given position. The function's effects will only be visible after a call to `graphics.draw()`.

## `input` library 
*Used to detect (simulated) controller input.*

V-GAME's input library allows you to detect input from the user's controller. The V-GAME controller is a basic controller with a set of 12 buttons. If V-GAME's controller was real, it would probably look as if it was an SNES controller bought for your younger brother. All buttons along with their associated button IDs are as follows:
1. Start
2. Select
3. D-pad Up (Named "Up")
4. D-pad Right (Named "Right")
5. D-pad Down (Named "Down")
6. D-pad Left (Named "Left")
7. A
8. B
9. C
10. D
11. L
12. R

Each input method from the input library allows you to use either an internal button name or a button ID to detect whether or not the button is pressed. Eventually, you will be able to detect multiple controllers. However, I'm yet to implement that feature.

### `input.pressed(button[, controller])`
Returns `true` if the given controller button is being held down, and `false` if otherwise.  
`button` can either be a button ID (`number`) or a button name (`string`).  
Currently, `controller` does nothing.

### `input.tapped(button[, controller])`
Returns `true` if the given controller button was just pressed, and `false` if otherwise. This function differs from `input.pressed()`, as this function will be `false` if the button is held.  
`button` can either be a button ID (`number`) or a button name (`string`).  
Currently, `controller` does nothing.

### `input.grab([controller])`
Grabs all the input from player 1's controller.  
Currently, `controller` does nothing.

********************************************************************************

_Apart from the libraries and functions mentioned above, the remaining Lua API remains missing for sandboxing and security purposes._

********************************************************************************
## Command-Line Reference

Below is a list of the current command-line flags and command-line syntax used for V-GAME.

```bash
vgame <game_path> [-f, --flags]
```

### `<game_path>`
The path to the game you want to play. If `<game_path>` is a directory, then V-GAME will attempt to find the file named `init.lua` within the directory. If `<game_path>` points to a file, yet doesn't have a Lua file extension, then the Lua file extension will be auto-inserted to the end of the file name.

### `-f`, `--fullscreen`
Runs V-GAME in full-screen mode.

### `-h`, `--help`
Displays the help dialogue.
