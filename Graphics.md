
**`Init()`**
- Required to initialize SDL and figure out how many Monitors currently exist. 
- It also grabs each monitor's properties at this time using <a href = "https://wiki.libsdl.org/SDL_GetDisplayMode" target = "_blank"><font size= "2px">SDL_GetDisplayMode(...)</font></a><br>
- As long as no errors have occurred, the function returns 0
- Otherwise, the console will print the error and return 1 

**`NewWindow(...)`**
- This will create an SDL window of the given width and height or make it full screen based on the desktop
- It also creates an OpenGL context and sets up a viewport which is equal to the size of the window created with an orthography equal to the given resolution

_1. Parameters_
- `System::Size2D<unsigned int>& ac_iResolution`
    - The window’s internal resolution
