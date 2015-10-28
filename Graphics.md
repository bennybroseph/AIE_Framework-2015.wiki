
**`Init()`**
- Required to initialize SDL and figure out how many Monitors currently exist. 
- It also grabs each monitor's properties at this time using <a href = "https://wiki.libsdl.org/SDL_GetDisplayMode" target = "_blank"><font size= "2px">SDL_GetDisplayMode(...)</font></a><br>
- As long as no errors have occurred, the function returns 0
- Otherwise, the console will print the error and return 1 

**`NewWindow(...)`**
- This will create an SDL window of the given width and height or make it full screen based on the desktop
- It also creates an OpenGL context and sets up a viewport which is equal to the size of the window created with an orthography equal to the given resolution

_I. Parameters_
- `System::Size2D<unsigned int>& ac_iResolution`
    - The window’s internal resolution
- `const bool ac_bFullscreen`
    - Whether the window is full screen or not
- `const char* ac_szTitle`
    - The title of the window
- `const unsigned int ac_uiMonitorIndex`
    - The monitor number the window exists on

**`DrawRect(...)`**
- Draws a rectangle on the screen at a given position, with a given width and height, and with a given Red/Blue/Green/Alpha color pattern

_I. Parameters_
- `System::Point2D<T>& ac_Pos`
    - A templated point in 2D space to draw the rectangle 
    - Can be passed as { X, Y } since it is a struct
- `System::Size2D<T>& ac_Size`
    - A templated size using 2 dimensions which will become the size of the rectangle
    - Can be passed as { W, H } since it is a struct
- `System::Color<T>& ac_Color`
    - A templated color range
    - Since the rectangle is a solid color, this will define it’s red, blue, green, and alpha values
    - Range starts at 0 and maxes at 255 for all 4 values. Can be passed as { R, G, B, A } since it is a struct