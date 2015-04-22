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
  
  * Add OpenGL and Joystick support
  * ~~Refactor the class (Clean the Lua part of the source code)~~ 
  

 ### LX\_graphics

  * ~~refactoring of some functions and classes~~
  * ~~integrate the hardware accelerated API~~
  * ~~integrate the texture features into the engine (conversion surface -> texture, texture creation from file)~~
  * ~~Implement the windowed/fullscreen resolution~~
  * Handle several windows
  * manage a pixel (creation, display, ...)
  * SDL\_surface creation and manipulation
  * make an animation support
  * make an OpenGL support into the SDL subsystems initialization.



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
  * re-create a polygon class
  * collision detection (~~point/AABB~~, ~~rectangle/rectangle~~, ~~circle/rectangle~~, ~~segment/rectancle~~, ~~segment/circle~~,polygon/circle, polygon/polygon, AABB/polygon )



 ### LX\_Event
 
  * Handle event (push, pop, peek,...)
  * Handle Keyboard event
  * Handle Joystick Event (connection, input,...)



 ### LX\_Network
  
  * Basic Initialization and shut down 
  * Endianness support (little-endian and big-endian)
  * Name Resolution (Host and IP adress)
  * TCP sockets
  * UDP sockets & UDP packets
  * Work with multiple sockets at the same time (it is like select() in POSIX system)

  

 ## Notes

  * The SDL\_net plugin support will be made later. (in version 1.0 ?)



