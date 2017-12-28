# Roadmap #

*   This is the TODO list of LunatiX.

### Overall ###

*   ~~Clang support on Linux.~~
*   ~~C++11 standard support~~
*   **Mac OS X support**
*   ~~Remove the dependency with the Lua library in the configuration handling~~
*   ~~Some strings internally used in the library must be UTF8string objects~~
*   ~~Remove some deprecated flags and function~~

### LX\_Graphics ###

*   ~~Integrate the hardware accelerated API~~
*   ~~Integrate the texture features into the library (conversion surface → texture, texture creation from file)~~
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
*   ~~One class for images (adapt the library to use that)~~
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
 - ~~LX\_Image: setColour(), constructor with colour~~
 - ~~LX_Sprite: construct a sprite from a spritesheet → 0.10.0~~
*   ~~LX_TextTexture: Update a text texture if and only if it is necessary (text/size/colour)~~
*   ~~LX_TextTexture: build an instance with a text and a font but without give the size of the text.
In this specific case, the size is provided by the font~~
*   ~~LX\_ShadedTextTexture: Const LX\_Colour in argument~~

### LX\_TrueTypeFont ###

*   ~~Refactor LX\_TrueTypeFont to LX_Font~~
*   ~~LX\_TrueTypeFont become a namaspace~~
*   ~~Create several constructors (with the file font, the colour, and the size)~~
*   ~~Load texture directly from the font file~~
*   ~~Refactor the module in order to use LX\_Sprite instead of SDL\_Surface/SDL\_Texture~~
*   ~~Refactoring of LX\_Font~~
*   ~~Get information from a font (file name, colour)~~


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
*   ~~Music Metadata~~
*   ~~Rebuild the music and the chunk and remove the exceptions classes (not adapted for RAII)~~

### LX\_Physics ###

*   ~~Optimize the collision detection between the segment and the circle~~
*   ~~Collision detection system~~
*   ~~Movement of bounding boxes~~
*   ~~Particle engine~~
*   ~~Improved the collision detection of polygons~~
*   ~~LX_Polygon: refactoring (calculateCentroid)~~
*   Create a floating position (logical part)
*   Create a float value object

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

*   ~~Get the version of the library~~
*   ~~Get the versions of the SDL libraries.~~
*   ~~Pretty printing of the version~~

### LX_Log ###

*   ~~Message log~~

### LX\_Text ###

*   ~~Clipboard handling~~
*   ~~Text input (write the text on the screen,...)~~
*   ~~Text composition (i18n)~~

### LX\_Network (as a plugin? based on SDL\_Net or to build from scratch?) ###

*   Basic Initialization and shut down
*   Endianness support (little-endian and big-endian)
*   Name Resolution (Host and IP address)
*   TCP sockets
*   UDP sockets/packets
*   Work with multiple sockets at the same time (like select() does on POSIX systems)

### LX\_Thread ###

*   Thread creation/synchronization
*   Replace TinyThread++ with std::thread
*   ~~Mutex, Condition variable~~
*   Go-like Channel improvement, based on [channel-c](https://github.com/Gumichan01/channel-c)

### LX\_FileSystem ###

-   ~~Get the current working directory~~
-   ~~Get the reference directory (to save options)~~
-   ~~Portable basename() and dirname()~~
-   ~~Temporary files~~

### LX\_Event ###

*   ~~Event handling~~
*   ~~Keyboard/Mouse/Gamepad/Window input~~
*   ~~Event registering~~


## Notes ##

*   ~~Version 0.4: Complete collision detection + Hitbox movement + Sprite rotation + Error handling + System Information~~
*   ~~Version 0.5: Particle engine + Pseudo random number generator + I/O file library + File buffering~~
*   ~~Version 0.6: Message Box + Version of the library + Gamepad handling + Force feedback~~
*   ~~Version 0.7: VSync + screenshot + LX_Physics refactoring + C++11 standard~~
*   ~~Version 0.8: Version of the SDL libraries + Log + Text input + Clipboard handling + UTF-8 support~~
*   ~~Version 0.9: Remove the Lua dependency + New configuration system +
LX\_Mixer improvement + new 2D rendering + Multithreading + File system + Full OpenGl support~~
*   ~~Version 0.10: Music tag + 2D rendering refactoring + Event handling + Text edition (i18n)~~
*   ~~Version 0.11: Remove some exceptions and flags + texture enhancement + new physics object~~
*	~~Version 0.12: Better error handling + image effect(negative, greyscale)~~
*	Version 0.13: Multithreading implementation + LX\_Physics rebuild + SDL 2.0.4
*	Version ????: Full OpenGL integration? + Network?
