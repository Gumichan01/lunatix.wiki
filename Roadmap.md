# Roadmap #


  * This is the TODO list of LunatiX Engine.



  ### General

 * ~~Integrate a full SDL 2 support~~
 * ~~Make a Linux version of the engine~~


  ### Overall 

 * ~~Create a header file including all important libraries~~
 * ~~Create a configuration system~~
 * ~~Refactor all classes to get a well-organized source code~~


  ### LX\_graphics

 * ~~Integrate the hardware accelerated API~~
 * ~~Integrate the texture features into the engine (conversion surface -> texture, texture creation from file)~~
 * ~~Implement the windowed/fullscreen resolution~~
 * ~~Rebuild the module~~
 * ~~Handle several windows~~
 * ~~Make an OpenGL support into the SDL subsystems initialization~~
 * ~~Display a message box~~
 * Manage a pixel (creation, display, ...)
 * SDL\_Surface creation and manipulation
 * SDL\_Texture creation and manipulation
 * ~~Sprite rotation~~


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


  ### LX\_Physics

 * Creates bodies ( with mass, friction, and other features)
 * Manage the gravity
 * ~~Create a polygon class~~
 * ~~Create a vector library (LX_Vector2D)~~
 * ~~Optimize the collision detection between the segment and the circle~~
 * ~~Collision detection system~~
 * ~~Movement of bounding boxes~~
 * ~~Particle engine~~


  ### LX\_Network
  
 * Basic Initialization and shut down 
 * Endianness support (little-endian and big-endian)
 * Name Resolution (Host and IP address)
 * TCP sockets
 * UDP sockets & UDP packets
 * Work with multiple sockets at the same time (like select() does on POSIX systems)


  ### LX\_Device

 * ~~Information about joysticks and game controllers (name, number of devices)~~
 * ~~Information about a specific game controller or a joystick (buttons, Axis)~~
 * ~~Get a string format of the gamepad information~~
 * ~~Handle the mouse cursor state (show, hide, get state)~~
 * Make a class that handles a gamepad (game controller or joystick)


  ### LX_Gamepad

 Some gamepads can be recognized as game controller on a specific platform, 
and a joystick on another one. LX_Gamepad will implement a gamepad that will  
be used on any platform.        

 * Implement the game controller and the joystick in the same class
 * According to the kind of gamepad, do some specific operations
 * Open/Close the gamepad


  ### LX\_SystemInfo

 * ~~Get the system where your program is running~~
 * ~~Get number of CPU cores (logical cores)~~
 * ~~Get the RAM value~~
 * ~~Get a list of different displays~~


  ### LX_Text (Draft)

 * Clipboard handling
 * Text input


  ### LX\_Error

 * ~~Create an alias of SDL error handling functions (SDL\_GetError, SDL\_SetError)~~
 * ~~Integrate these functions to existing functions~~


  ### LX\_Random

 * ~~Xorshift* generator~~
 * ~~Add the standard C pseudorandom generator support~~
 

  ### LX_FileIO

 * ~~Open and close a file~~
 * ~~Store the content in SDL_RWops~~
 * ~~Read and write files~~
 * ~~Create a buffer of a file~~


  ### LX_Version
 
 * ~~Get the version of the engine~~

 
  ## Notes

 * ~~Version 0.3 : New refactored LX\_Graphics module + Multiple windows + OpenGL support + LX\_Device module~~
 * ~~Version 0.4 (Code name : Mario) : Complete collision detection + Hitbox movement + Sprite rotation + Error handling + System Information~~
 * ~~Version 0.5 (Code name : Luigi) : Particle engine + Pseudorandom number generator + I/O file library + File buffering~~
 * Version 0.6 (Code name : Link) : Surface and texture handling + ~~Message Box~~ + ~~Version of the engine~~ + Gamepad handling
 * Version 0.7 (Code name : Fox) : Bodies + Gravity
 * Version 0.8 (Code name : Samus) : Text handling + Network module
 * It is possible the new major version will be released instead of version 0.8
 


