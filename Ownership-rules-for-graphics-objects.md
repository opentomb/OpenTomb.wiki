As far as I remember them right now. 

-   Renderer: global state, owned by engine. 
-   Shader manager: global state, owned by renderer. Created, destroyed along with it. 
-   Shader descriptions: Owned exclusively by the shader manager. All created by the manager, released only when it is destroyed. 
-   Vertex Array: Has always one owner object, differing:
    -   Mesh.
    -   Room (for sprites). Todo: this is kind of ugly. 
    -   Global state (for GUI elements). Todo: This is extremely ugly, should be replaced by some Gui object owned by renderer. 

General rule: Objects come in two categories. Type one is global, with lifetime from initializion at app startup to app exit. There is no need for cleanup for them (though the code does it anyway; not sure why). The other is owned by currently loaded level. Lifetime either from level loading to level unload (for level transition or app end), or from specific gameplay event (lua) to another one of those. There is no need for any shared ownership. 