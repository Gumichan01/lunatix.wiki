# Roadmap #

*   This is the TODO list of LunatiX.

### Overall ###

*   ~~C++11 standard support~~
*   **Mac OS support**

### LX\_Graphics ###

 - ~~Add new Rendering functions
→ [new 2D accelerated rendering support](https://wiki.libsdl.org/CategoryRender)~~
*   ~~LX\_ShadedTextTexture: Const LX\_Colour in argument~~
*	OpenGL texture (it will implements bind() and unbind())

### LX\_Physics ###

*   Create a floating position (logical part)
*   Create a real AABB
*   Create a float value object

### LX\_Network (as a plugin? based on SDL\_Net or to build from scratch?) ###

*   Basic Initialization and shut down
*   Endianness support (little-endian and big-endian)
*   Name Resolution (Host and IP address)
*   TCP sockets
*   UDP sockets/packets
*   Work with multiple sockets at the same time (like select() does on POSIX systems)

### LX\_Thread ###

*   ~~Remove deprecation~~
*   ~~Replace TinyThread++ with std::thread~~


## Notes ##

*   ~~Version 0.10: Music tag + 2D rendering refactoring + Event handling + Text edition (i18n)~~
*   ~~Version 0.11: Remove some exceptions and flags + texture enhancement + new physics object~~
*	~~Version 0.12: Better error handling + image effect(negative, greyscale)~~
*	Version 0.13: ~~Texture rebuild~~ + ~~Multithreading implementation~~ + LX\_Physics rebuild 
*	Version 0.14: OpenGL Textures + SDL 2.0.4
*	Version ????: Full OpenGL integration? + Network?
