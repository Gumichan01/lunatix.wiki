# Roadmap #


  * This is the TODO list of LunatiX Engine.



  ### General

 * ~~Integrate a full SDL 2 support~~
 * SDL 2.0.4 integration


  ### Overall 

 * ~~Create a header file including all important libraries~~
 * ~~Create a configuration system~~


  ### LX\_graphics

 * ~~Integrate the hardware accelerated API~~
 * ~~Integrate the texture features into the engine (conversion surface -> texture, texture creation from file)~~
 * ~~Implement the windowed/fullscreen resolution~~
 * ~~Rebuild the module~~
 * ~~Handle several windows~~
 * ~~Make an OpenGL support into the SDL subsystems initialization~~
 * ~~Display a message box~~
 * Manage a pixel (creation, display, ...)
 * SDL\_Surface and SDL\_Texture creation and manipulation ?
 * ~~Sprite rotation~~


  ### LX\_TrueTypeFont

 * ~~Refactor LX\_TrueTypeFont to LX_Font~~
 * ~~LX\_TrueTypeFont become a namaspace~~
 * ~~Create several constructors (with the file font, the color, and the size)~~
 * ~~Load texture directly from the font file~~
 * ~~#BUG Fix a bug in sizeOfText. The size of the text is based on the default  
size of the text, not on the size specified by the user when he calls  
a drawText function.~~


  ### LX\_Mixer

 * ~~Support volumes~~
 * ~~Manage samples and channels (basics)~~
 * ~~Create more constructors (with string, SDL\_Mixer object in parameters)~~
 * ~~Refactor all modules~~
 * ~~Make the effects support (fading, panning, distance, 3D audio, stereo reverse)~~
 * ~~Handle channels~~
 * ~~Create a Chunk and a Music class~~


  ### LX\_Physics

 * ~~Create a polygon class~~
 * ~~Create a vector library (LX_Vector2D)~~
 * ~~Optimize the collision detection between the segment and the circle~~
 * ~~Collision detection system~~
 * ~~Movement of bounding boxes~~
 * ~~Particle engine~~


  ### LX\_Device

 * ~~Information about joysticks and game controllers (name, number of devices)~~
 * ~~Information about a specific game controller or a joystick (buttons, Axis)~~
 * ~~Get a string format of the gamepad information~~
 * ~~Handle the mouse cursor state (show, hide, get state)~~
 * ~~Make a class that handles a gamepad (game controller or joystick)~~


  ### LX_Gamepad

 * ~~Implement the game controller and the joystick in the same class~~
 * ~~According to the kind of gamepad, do some specific operations~~
 * ~~Open/Close the gamepad~~
 * ~~Integrate the force feedback system~~
 * Get The battery level of a joystick (Required: SDL 2.0.4. See this [commit] (http://hg.libsdl.org/SDL/rev/26b595dea221))

  ### LX_Haptic

 * ~~Create a haptic device~~
 * ~~Rumble effect~~
 * ~~Effect handling~~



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

  ### LX\_Network
  
 * Basic Initialization and shut down 
 * Endianness support (little-endian and big-endian)
 * Name Resolution (Host and IP address)
 * TCP sockets
 * UDP sockets & UDP packets
 * Work with multiple sockets at the same time (like select() does on POSIX systems)


  ### LX\_Text

 * Clipboard handling
 * Text input


  ## Notes

 * ~~Version 0.3 : New LX\_Graphics module + Multiple windows + OpenGL loading support + LX\_Device module~~
 * ~~Version 0.4 (Code name : Mario) : Complete collision detection + Hitbox movement + Sprite rotation + Error handling + System Information~~
 * ~~Version 0.5 (Code name : Luigi) : Particle engine + Pseudo random number generator + I/O file library + File buffering~~
 * ~~Version 0.6 (Code name : Link) : Message Box + Version of the engine + Gamepad handling + Force feedback~~
 * Version 0.7 (Code name : Falco) : ~~VSync~~ + ~~screenshot~~ + LX_Physics refactoring + C++11 standard + refactored source code
 * Version 0.8 (Code name : Fox) : Text input + Clipboard handling + Multithreading
 * Version 0.9 (Code name : Samus) : Network module + SDL 2.0.4 support
 * The first major version will have all of these previous features 
 

  ### Notes on Version 0.7
  
 * VSync was implemented.
 * It is possible to take a screenshot.
 * LX_Physics refactoring (operators on LX\_Vector2D, LX\_Point, LX\_Circle)
 * The source can be comiled using the C++11 standard (on Windows with MinGW/gcc 4.7.1, on Linux with clang 3.4+ and g++ 4.7+)

