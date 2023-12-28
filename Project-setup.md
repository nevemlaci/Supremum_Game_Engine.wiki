# How to setup a project?

* Download Visual Studio
* Add the 'include' folder to your include path.
* Link the libraries(both SDL and SGE). Move the dlls into your Project folder or add the SDL_Lib folder to path in your VS Environment settings.
* Make sure to `#undef main` before calling your own main function.
* If you have any problems check the example project, and if it's still unresolved, open an Issue.