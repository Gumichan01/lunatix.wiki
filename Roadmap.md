# Roadmap #

* This is the TODO list of the LunatiX Engine.

### Overall

* ~~Clang support on Linux.~~
* ~~C++11 standard support~~
* Visual C++ support on Windows
* Remove the dependency with the Lua library in the configuration handling
* ~~Every strings internally used in the engine must be UTF8string objects (v0.9)~~

### LX\_graphics

* ~~Integrate the hardware accelerated API~~
* ~~Integrate the texture features into the engine (conversion surface -> texture, texture creation from file)~~
* ~~Implement the windowed/fullscreen resolution~~
* ~~Rebuild the module~~
* ~~Handle several windows~~
* ~~Make an OpenGL support into the SDL subsystems initialization~~
* ~~Display a message box~~
* ~~Sprite rotation~~
* ~~Refactor the window creation~~
* ~~Deprecate the old methods of the window creation~~
* Deprecate the use of SDL_Surface while saving image (window that use the surface)
* ~~Remove the fullscreen flag~~
* One class for images (adapt the engine to use that)
 - LX\_Image: Class that defines an image
 - LX\_AnimatedImage: Class that defines an animated image
 - Added new function signatures for handling these new classes.
 - Deprecate the old functions that used SDL\_Texture and SDL\_Surface
* Add new Rendering functions
([new 2D accelerated rendering support](https://wiki.libsdl.org/CategoryRender))
 - Line, point, and rectangle rendering
 - Device independent size resolution for rendering (logical size)
 - Blend mode
 - Handle viewport

> Notes about LX_Image

LX\_Image defines a fixed or animated image.

**ImageAccess** -> kind of access:
- LX\_IMG\_STATIC   : Image that does not change frequently
- LX\_IMG\_STREAMING: Image that changes frequently
- LX\_IMG\_TARGET   : Use the image as a render target


    #LX_Image
    -Field:

    texture : SDL_Texture pointer;
    win     : LX_Window reference;
    access  : kind of access;

    -Methods:

    LX_Image(string/utf-8 string filename, LX_Window& w,
             ImageAccess ty=LX_IMG_STATIC, Uint32 format=SDL_PIXELFORMAT_RGBA8888);
    LX_Image(LX_FileBufffer& buffer, LX_Window& w,
             ImageAccess ty=LX_IMG_STATIC, Uint32 format=SDL_PIXELFORMAT_RGBA8888);

    // Update a texture if it is used for frequent modification
    void update();
    // Draw the image on a window
    // (It should the window used at construction or a window given in argument)
    virtual bool draw(LX_Window * w=nullptr);

    #LX_AnimatedImage
    -Field:

    coord          : dynamic array of coordinates (LX_AABB);

    -Methods:

    LX_AnimatedImage(string/utf-8 string filename, LX_Window& w,
                     std::vector<LX_AABB>& coordinates, Uint32 delay);
    LX_AnimatedImage(LX_FileBufffer& buffer, LX_Window& w,
                     std::vector<LX_AABB>& coordinates, bool,Uint32 delay);

    // draw() function inherited from LX_Image
    virtual bool draw(LX_Window * w=nullptr);



### LX\_TrueTypeFont

* ~~Refactor LX\_TrueTypeFont to LX_Font~~
* ~~LX\_TrueTypeFont become a namaspace~~
* ~~Create several constructors (with the file font, the color, and the size)~~
* ~~Load texture directly from the font file~~

### LX\_Mixer

* ~~Support volumes~~
* ~~Manage samples and channels (basics)~~
* ~~Create more constructors (with string, SDL\_Mixer object in parameters)~~
* ~~Refactor all modules~~
* ~~Make the effects support (fading, panning, distance, 3D audio, stereo reverse)~~
* ~~Handle channels~~
* ~~Create a Chunk and a Music class~~
* ~~Refactor the volume handling (get overall volume and some volumes that depends on it)~~
* ~~Handle channel groups~~

### LX\_Physics

* ~~Create a polygon class~~
* ~~Create a vector library (LX_Vector2D)~~
* ~~Optimize the collision detection between the segment and the circle~~
* ~~Collision detection system~~
* ~~Movement of bounding boxes~~
* ~~Particle engine (refactor it)~~
* ~~Improved the collision detection of polygons~~

### LX\_Device

* ~~Information about joysticks and game controllers (name, number of devices)~~
* ~~Information about a specific game controller or a joystick (buttons, Axis)~~
* ~~Get a string format of the gamepad information~~
* ~~Handle the mouse cursor state (show, hide, get state)~~
* ~~Make a class that handles a gamepad (game controller or joystick)~~

### LX\_Gamepad

* ~~Implement the game controller and the joystick in the same class~~
* ~~According to the kind of gamepad, do some specific operations~~
* ~~Open/Close the gamepad~~
* ~~Integrate the force feedback system~~

### LX\_SystemInfo

* ~~Get the system where your program is running~~
* ~~Get number of CPU cores (logical cores)~~
* ~~Get the RAM value~~
* ~~Get a list of different displays~~

### LX\_Error

* ~~Create an alias of SDL error handling functions (SDL\_GetError, SDL\_SetError)~~
* ~~Integrate these functions to existing functions~~

### LX\_Random

* ~~Xorshift* generator~~
* ~~Add the standard C pseudorandom generator support~~

### LX\_FileIO

* ~~Open and close a file~~
* ~~Store the content in SDL_RWops~~
* ~~Read and write files~~
* ~~Create a buffer of a file~~

### LX\_Version

* ~~Get the version of the engine~~
* ~~Get the versions of the SDL libraries.~~
* ~~Pretty printing of the version~~

### LX\_Network

* Basic Initialization and shut down
* Endianness support (little-endian and big-endian)
* Name Resolution (Host and IP address)
* TCP sockets
* UDP sockets & UDP packets
* Work with multiple sockets at the same time (like select() does on POSIX systems)

### LX_Log

* ~~Message log~~

### LX\_Text

* ~~Clipboard handling~~
* ~~Text input (write the text on the screen,...)~~

## Notes

* ~~Version 0.3: New LX\_Graphics module + Multiple windows + OpenGL loading support + LX\_Device module~~
* ~~Version 0.4 (Code name : Mario): Complete collision detection + Hitbox movement + Sprite rotation + Error handling + System Information~~
* ~~Version 0.5 (Code name : Luigi): Particle engine + Pseudo random number generator + I/O file library + File buffering~~
* ~~Version 0.6 (Code name : Link): Message Box + Version of the engine + Gamepad handling + Force feedback~~
* ~~Version 0.7 (Code name : Falco): VSync + screenshot + LX_Physics refactoring + C++11 standard~~
* ~~Version 0.8 (Code name : Fox): Version of the SDL libraries + Log + Text input + Clipboard handling +
UTF-8 support~~
* Version 0.9 (Code name : Reimu Hakurei): ~~Remove the Lua dependency~~ + Update 2D rendering (Q4 2016)
* Version 0.10 (Code name : Samus): Multithreading + Network module (2017)
