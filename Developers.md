## Prerequisites
DataPlotter depends on three different 3rd party libraries:
* [wxWidgets](http://www.wxwidgets.org/) (currently using v2.8.12, although anything after 2.8.10 should work OK - I haven't tried 3.0.0 yet, but I don't expect it to create any headaches)
* [FreeType2](http://sourceforge.net/projects/freetype/files/freetype2/) (currently using v2.4.10, anything in the 2.4 series should be OK)
* [FTGL](http://sourceforge.net/projects/ftgl/) (currently using 2.1.3 - I haven't tried other versions)

### Windows

Download from above links and build from source.  I used dynamic libraries for Debug configuration and static libraries for the Release configuration.  Also, I used static linking (/MT flag) to the MSVC++ runtime libraries, too, which is not the default setting for any of the 3rd part libraries.  You'll need to change this when building the libraries, or you can leave the libraries alone and change this within the DataPlotter project.  The advantage of static linking is that the users don't need to install MSVC++ redistributable packages (so you can run it off of a thumb drive, for example).

TODO:  Add step-by-step instructions

You'll need to define environment variables within MSVC++ for WXWIN (pointing to root of wxWidgets directory), FTGL (pointing to root of FTGL directory) and FREETYPE (pointing to root of FreeType2 directory)

### Linux
For wxWidgets, currently only ANSI libraries will work.  I'm hoping that wxWidgets 3.0.0 fixes these issues, so out-of-the box wxWidgets will work, but if you want to use 2.8.x, you'll need to build the libraries from source and turn unicode off.

TODO:  Add step-by-step instructions

To install FTGL (this will also install FreeType2):

`$ sudo apt-get install ftgl-dev`

To install FreeType2 only (included for reference only - if you installed FTGL, doing this is not required):

`$ sudo apt-get install libfreetype6 libfreetype6-dev`

OpenGL:
`$sudo apt-get install mesa-common-dev libglu1-mesa-dev` (might be installed with FTGL, etc.?)

### Mac
Currently not supported - but it might not take much to get it working!  If you're interested in porting to Mac, let me know.

## Getting the source
Unless you're new to GitHub, you probably know what to do here.  It's easy:
`$ git clone https://github.com/KerryL/DataPlotter.git`

## Building
### Windows

Building should be self explanatory for anyone familiar with MSVC++.  Two configurations are provided - Debug and Release.

### Linux

The included makefiles have targets for _make_ and _make clean_.  Currently, they are in the _DataPlotter/DataPlotter_ directory, instead of the project root.  I plan on changing this in the future.