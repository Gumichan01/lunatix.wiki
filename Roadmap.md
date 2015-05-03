# Roadmap #


  * This is the TODO list of LunatiX Engine.



 ### General

  * ~~Integrate a full SDL 2 support~~
  * ~~Make a Linux version of the engine~~
  


 ### Overall 

  * ~~create a header file including all important libraries~~
  * ~~create a configuration system~~
  * ~~Refactor all classes to get a well-organized source code~~

  
  
 ### LX_Configuration
  
  * ~~Refactor the class (Clean the Lua part of the source code)~~ 
  

 ### LX\_graphics

  * ~~integrate the hardware accelerated API~~
  * ~~integrate the texture features into the engine (conversion surface -> texture, texture creation from file)~~
  * ~~Implement the windowed/fullscreen resolution~~
  * ~~Rebuild the module~~
  * ~~Handle several windows~~
  * ~~make an OpenGL support into the SDL subsystems initialization~~
  * Display a message box
  * manage a pixel (creation, display, ...)
  * SDL\_Surface creation and manipulation
  * SDL\_Texture creation and manipulation
  * make a basic animation support (rotation ?)



 ### LX\_TrueTypeFont

  * ~~Refactor LX\_TrueTypeFont to LX_Font~~
  * ~~LX\_TrueTypeFont become a namaspace~~
  * ~~Create several constructors (with the file font, the color, and the size)~~
  * ~~Load texture directly from the font file~~



 ### LX\_Mixer

  * ~~support volumes~~
  * ~~manage samples and channels (basics)~~
  * ~~create more constructors (with string, SDL\_Mixer object in parameters)~~
  * ~~Refactor all modules~~
  * ~~make the effects support (fading, panning, distance, 3D audio, stereo reverse)~~
  * ~~Handle channels~~
  * ~~Create a Chunk and a Music class~~



 ### LX\_Physics

  * creates bodies ( with mass, friction, and other features)
  * manage the gravity
  * create a polygon class
  * ~~Optimize the collision detection between the segment and the circle~~
  * collision detection (~~point/AABB~~, ~~rectangle/rectangle~~, ~~circle/rectangle~~, ~~segment/rectancle~~, ~~segment/circle~~, point/polygon, polygon/circle, polygon/polygon, AABB/polygon )
  * Particle engine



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

  
  
  ### LX\_SystemInfo (Draft)
  
  * Get the system where your program is running
  * Get number of CPU cores (logical cores)
  * Get the RAM value
  

  ### LX_Text (Draft)
  
  * Clipboard handling
  * Text input
   
   
  ### LX\_Error
  
  * ~~Create an alias of SDL error handling functions (SDL_GetError, SDL_SetError)~~
  * ~~Integrate these functions to existing functions~~


 
  
  
 ## Notes

  * ~~Version 0.3 : New refactored LX\_Graphics module + Multiple windows + OpenGL support + LX\_Device module~~
  * Version 0.4 (Code name : Mario) : Complete collision detection + Gravity + ~~Error handling~~
  * Version 0.5 (Code name : Luigi) : Surface and texture creation + Bodies + System information
  * Version 0.6 (Code name : Fox) : Animation + Particle engine
  * Version 0.7 (Code name : Samus) : Text handling + Network module
  * It is possible the new major version will be released instead of version 0.7
  


