# Roadmap #

*   This is the TODO list of the LunatiX Engine.

### Overall ###

*   ~~Clang support on Linux.~~
*   ~~C++11 standard support~~
*   **Visual C++ support on Windows**
*   ~~Remove the dependency with the Lua library in the configuration handling~~
*   ~~Some strings internally used in the engine must be UTF8string objects~~
*   **Refactor the documentation**

### LX\_graphics ###

*   ~~Integrate the hardware accelerated API~~
*   ~~Integrate the texture features into the engine (conversion surface → texture, texture creation from file)~~
*   ~~Implement the windowed/fullscreen resolution~~
*   ~~Rebuild the module~~
*   ~~Handle several windows~~
*   ~~Make an OpenGL support into the SDL subsystems initialization~~
*   ~~Display a message box~~
*   ~~Sprite rotation~~
*   ~~Refactor the window creation~~
*   ~~Deprecate the old methods of the window creation~~
*   ~~Deprecate the use of SDL_Surface while saving image (window that use the surface)~~
*   ~~Remove the fullscreen flag~~
*   ~~One class for images (adapt the engine to use that)~~
 -  ~~LX\_Image: Class that defines an image~~
 -  ~~LX_Sprite: Defined a static image~~
 -  ~~LX_Streaming_Image: Defined an image for streaming rendering~~
 -  ~~LX\_AnimatedSprite: Class that defines an animated image~~
 -  ~~Add new function signatures for handling these new classes.~~
 -  ~~Remove the old functions that used SDL\_Texture and SDL\_Surface~~
 - ~~Add new Rendering functions
→ [new 2D accelerated rendering support](https://wiki.libsdl.org/CategoryRender)~~
 - ~~Line, point, rectangle and circle rendering~~
 - ~~Device independent size resolution for rendering (logical size)~~
 - ~~Blend mode~~
 - ~~Handle viewport~~
 - ~~LX\_Image: setColor(), constructor with color~~

### LX\_TrueTypeFont ###

*   ~~Refactor LX\_TrueTypeFont to LX_Font~~
*   ~~LX\_TrueTypeFont become a namaspace~~
*   ~~Create several constructors (with the file font, the color, and the size)~~
*   ~~Load texture directly from the font file~~
*   ~~Refactor the module in order to use LX\_Sprite instead of SDL\_Surface/SDL\_Texture~~

### LX\_Mixer ###

*   ~~Support volumes~~
*   ~~Manage samples and channels (basics)~~
*   ~~Create more constructors (with string, SDL\_Mixer object in parameters)~~
*   ~~Refactor all modules~~
*   ~~Make the effects support (fading, panning, distance, 3D audio, stereo reverse)~~
*   ~~Handle channels~~
*   ~~Create a Chunk and a Music class~~
*   ~~Refactor the volume handling (get overall volume and some volumes that depends on it)~~
*   ~~Handle channel groups~~

### LX\_Physics ###

*   ~~Optimize the collision detection between the segment and the circle~~
*   ~~Collision detection system~~
*   ~~Movement of bounding boxes~~
*   ~~Particle engine (refactor it)~~
*   ~~Improved the collision detection of polygons~~
*   ~~LX_Polygon: refactoring (calculateCentroid)~~

### LX\_Device ###

*   ~~Information about joysticks and game controllers (name, number of devices)~~
*   ~~Information about a specific game controller or a joystick (buttons, Axis)~~
*   ~~Get a string format of the gamepad information~~
*   ~~Handle the mouse cursor state (show, hide, get state)~~
*   ~~Make a class that handles a gamepad (game controller or joystick)~~
*   ~~Mouse haptic feedback~~

### LX\_Gamepad ###

*   ~~Implement the game controller and the joystick in the same class~~
*   ~~According to the kind of gamepad, do some specific operations~~
*   ~~Open/Close the gamepad~~
*   ~~Integrate the force feedback system~~

### LX\_SystemInfo ###

*   ~~Get the system where your program is running~~
*   ~~Get number of CPU cores (logical cores)~~
*   ~~Get the RAM value~~
*   ~~Get a list of different displays~~

### LX\_Error ###

*   ~~Create an alias of SDL error handling functions (SDL\_GetError, SDL\_SetError)~~
*   ~~Integrate these functions to existing functions~~

### LX\_Random ###

*   ~~Xorshift* generator~~
*   ~~Add the standard C pseudorandom generator support~~

### LX\_FileIO ###

*   ~~Open and close a file~~
*   ~~Store the content in SDL_RWops~~
*   ~~Read and write files~~
*   ~~Create a buffer of a file~~

### LX\_Version ###

*   ~~Get the version of the engine~~
*   ~~Get the versions of the SDL libraries.~~
*   ~~Pretty printing of the version~~

### LX_Log ###

*   ~~Message log~~

### LX\_Text ###

*   ~~Clipboard handling~~
*   ~~Text input (write the text on the screen,...)~~

### LX\_Network (in an external plugin) ###

*   Basic Initialization and shut down
*   Endianness support (little-endian and big-endian)
*   Name Resolution (Host and IP address)
*   TCP sockets
*   UDP sockets/packets
*   Work with multiple sockets at the same time (like select() does on POSIX systems)

### LX\_Thread ###

*   ~~Thread creation/synchronization (based on TinyThread++)~~
*   ~~Mutex, Condition variable~~
*   ~~Go Channel, based on [channel-c](https://github.com/Gumichan01/channel-c)~~

### LX\_FileSystem ###

-   ~~Get the current working directory~~
-   ~~Get the reference directory (to save options)~~
-   ~~Portable basename() and dirname()~~
-   **Information about directories and files**
-   ~~Temporary files~~

### LX\_Event ###

*   ~~LX\_Event will be an alias of SDL\_Event~~
*   **LX_KeyboardInput**
*   **LX_MouseInput**
*   ~~User events~~
*   Documentation

## Notes ##

*   ~~Version 0.3: New LX\_Graphics module + Multiple windows + OpenGL loading support + LX\_Device module~~
*   ~~Version 0.4 (Code name : Mario): Complete collision detection + Hitbox movement + Sprite rotation + Error handling + System Information~~
*   ~~Version 0.5 (Code name : Luigi): Particle engine + Pseudo random number generator + I/O file library + File buffering~~
*   ~~Version 0.6 (Code name : Link): Message Box + Version of the engine + Gamepad handling + Force feedback~~
*   ~~Version 0.7 (Code name : Falco): VSync + screenshot + LX_Physics refactoring + C++11 standard~~
*   ~~Version 0.8 (Code name : Fox): Version of the SDL libraries + Log + Text input + Clipboard handling +
UTF-8 support~~
*   **Version 1.0** (Code name : Reimu Hakurei): ~~Remove the Lua dependency~~ +
~~New configuration system~~ + ~~LX\_Mixer improvement~~ + ~~New 2D rendering~~ +
~~Multithreading~~ + File System + Events + debugging + tests
