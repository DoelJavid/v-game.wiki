# Welcome to the V-GAME wiki!

V-GAME is a basic console runtime that's made using C and Lua. It's based off of vector-based arcade games made back in the 90s. In a way, you can almost compare the console runtime to the [Vectrex](https://en.wikipedia.org/wiki/Vectrex) game console.

The entire runtime was written using C and Raylib, and the console uses an incredibly stripped down version of Lua as it's runtime. Metatables are disabled along with a lot of other base functionality of Lua, like coroutines. All programs _(or, I guess you can say ROMs)_ are contained within single files and are designed to run completely independently of each other. Furthermore, there are more limitations presented by the API:

* All graphics are drawn through a set of immediate-mode commands, and you only have the ability to call 255 of them (not counting `graphics.draw()`, which resets the command count).
* When it comes down to input, you only have a set of 12 pre-defined buttons.
* All games require some kind of "interrupt" function in order to run properly, otherwise, the program will lock up and crash.

V-GAME isn't finished yet, but more features are along the way. Please stay tuned!
