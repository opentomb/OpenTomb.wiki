Required third-party libraries as of right now:

-   Boost (not in the `luastate` branch any more)
-   Bullet (included as a submodule for fall-back)
-   Freetype2 (included as a submodule for fall-back)
-   GLEW (only in the `luastate` branch)
-   Lua (5.2)
-   [LuaState](https://github.com/stohrendorf/LuaState) (only in `luastate` branch and included as submodule)
-   Ogg/Vorbis/Vorbisfile
-   OpenAL (Note: Default Mac OS X version won't work).
-   OpenGL (obviously)
-   SDL2
-   SDL2_image
-   libsndfile
-   zlib

Issue for proper handling of them is #115.