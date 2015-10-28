Init()
- Required to initialize SDL and figure out how many Monitors currently exist. 
- It also grabs each monitor's properties at this time using <a href = "https://wiki.libsdl.org/SDL_GetDisplayMode" target = "_blank"><font size= "2px">SDL_GetDisplayMode(...)</font></a><br>
- As long as no errors have occurred, the function returns 0
- Otherwise, the console will print the error and return 1 

