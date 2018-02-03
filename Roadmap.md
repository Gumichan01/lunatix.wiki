# Roadmap #

*   This is the TODO list of LunatiX.

### Overall ###

*   **Mac OS support**

### LX\_Graphics ###

*	OpenGL texture (it will implements bind() and unbind())

### LX_Time ###

*   Define a class that handle time in second/millisecond
*   Define a class that can manipulate the time (a kind of clock)

### Miscellaneous ###

*   Rebuild LX_Log. It must be generic (types of log) and use templates.

### Possible updates ###

*   LX_Mixer:
    * audio effect with [OpenAL Soft](https://github.com/kcat/openal-soft)
    * audio recording with SDL2 or OpenAL Soft
*   LX_Graphics:
    * video playing with [TheoraPlay](https://icculus.org/theoraplay/)

## Notes ##

*	Version 0.13: ~~Texture rebuild~~ + ~~Multithreading implementation~~ + LX\_Physics rebuild ...
*	Version 0.14: LX_Time/Log improvement + OpenGL Textures + SDL 2.0.4
*	Version 0.15: LX_Mixer improvement + SDL 2.0.5
