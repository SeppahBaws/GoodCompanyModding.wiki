Before you can start writing mods for Good Company, you need to know a bit more about the structure of how the game is structured.

Good Company is split up into two parts: a frontend and a backend. The frontend runs Unity 5.3 while the backend is a custom-written C++ DLL.

The backend basically runs the game simulation, while the frontend is basically just a visual representation of what the backend says is going on.

When starting on your mod, it is important to know what part of the game you want to mod.

Here are some examples:
- If you want to create custom scenarios or so, you will have to mod the backend part of the game.
- If you want to edit or enhance the UI of the game, you will have to mod the frontend.


### Modding the backend

Backend modding is already kind of supported in Good Company. The backend uses lua to read in the configuration on the different milestones and such, and it can also run some custom behaviours.

The base directory for the backend mods is `Good Company Beta\mods`.

### Modding the frontend

Modding the frontend is a bit more complicated than modding the backend, since you have to write a C# .dll which will then get injected into the application by BepInEx and Harmony.

To get started with BepInEx, I recommend the official BepInEx docs: https://bepinex.github.io/bepinex_docs/v5.0/articles/user_guide/index.html

You will also need a decompiler, to take a look at what classes and functions there are in Good Company. Personally I've used ILSpy (https://github.com/icsharpcode/ILSpy) and JetBrains' DotPeek (https://www.jetbrains.com/decompiler/)


> I will extend this page once I have more time. However if you have some experience modding other games, modding Good Company shouldn't be too difficult.
