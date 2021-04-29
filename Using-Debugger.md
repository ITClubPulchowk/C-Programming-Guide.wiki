## Installing visual studio
* Download visual studio [here](https://visualstudio.microsoft.com/).
* Tick the following in the installer:
![VS Installer](VS-Installer.png)

## Setting up Debugger (using msbuild)
* Start Visual Studio
* Select `Create a new Project`
![New Project](Create-new-Project.png)
* Select `C++` for language, click on `Empty Project` and press `Next`
![Project Selection](Type-selection.png)
* Give location for your project and type project name, then press `Create`
![Type Selection](Project-path.png)
* To follow along you can clone the repo [here](https://github.com/IT-Club-Pulchowk/C-Programming-Guide), the debugging sample is present in `Samples/Debugging` directory

## Setting up Debugger (for other build process)
* Visual Studio uses PDB file for debug information
* Set `/Zi` flag in MSVC compiler to generate PDB file
* Set `-gcodeview` flag in Clang compiler to generate PDB file
* Run a developer command prompt (comes when you install Visual Studio)
* Execute the command: `devenv <path_to_your_exe>`

## Sample Project
In the following demostration, the [Michi](https://github.com/IT-Club-Pulchowk/C-Programming-Guide/tree/main/Samples/Michi) project that comes in the [C-Programming-Guide](https://github.com/IT-Club-Pulchowk/C-Programming-Guide).
You can use git to clone the project, or you can download the project from the link. You can either open `Michi.sln` using visual studio or build using CLANG (`build.bat` file generates PDB automatically if you have CLANG compiler in your path)

## Start Debugging and Stepping
*Note: The pictures how alternative way of doing the same thing using GUI
1. Press [F5] to run the program, then exit the program.
![Start Debugging](start_debugging.png)
2. Press [F10] or [F11] to start debugging the program
![Debug Stepping](debug_stepping.png)
3. Press [F10] to step over, and [F11] to step into each source code line
4. Notice the difference between Step Over and Step Into (try step over and into in a line with a function call)

## Breakpoints

## Watch Window

## Callstack

## Memory

## Conditional Breakpoints

## Data Breakpoints

