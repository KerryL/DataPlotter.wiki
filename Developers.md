## Prerequisites
DataPlotter depends on three different 3rd party libraries:
* [wxWidgets](http://www.wxwidgets.org/) (currently using v2.8.12, although anything after 2.8.10 should work OK - I haven't tried 3.0.0 yet, but I don't expect it to create any headaches)
* [FreeType2](http://sourceforge.net/projects/freetype/files/freetype2/) (currently using v2.4.10, anything in the 2.4 series should be OK)
* [FTGL](http://sourceforge.net/projects/ftgl/) (currently using 2.1.3 - I haven't tried other versions)

### Windows

Download from above links and build from source.  I used dynamic libraries for Debug configuration and static libraries for the Release configuration.  Also, I used static linking (/MT flag) to the MSVC++ runtime libraries, too, which is not the default setting for any of the 3rd part libraries.  You'll need to change this when building the libraries, or you can leave the libraries alone and change this within the DataPlotter project.  The advantage of static linking is that the users don't need to install MSVC++ redistributable packages (so you can run it off of a thumb drive, for example).

TODO:  Add step-by-step instructions

After getting these libraries built, you'll need to define three environment variables.  To do this, go to the _Property Manager_ tab (bottom of Solution Explorer, by default), expand the project and a configuration (either one works), then right-click on _Microsoft.Cpp.Win32.User_ and choose _Properties_.  Go to _User Macros_, click _Add Macro_, and define the following macros.  Be sure to check _Set this macro as an environment variable in the build environment_ before clicking OK for each macro.

* _WXWIN_, pointing to your root wxWidgets directory
* _FTGL_, pointing to your root FTGL directory
* _FREETYPE_, pointing to your root FreeType2 directory

### Linux

#### Beginners
If you're new to Linux development, the following steps will get your system set up to build Converter and the it's dependencies.
`$ sudo apt-get install git build-essential gnome-devel`

#### Building wxWidgets
With recent versions of Ubuntu, I haven't had much luck with the pre-built packages (or they don't exist), so I always end up building wxWidgets from source.  If starting from a fresh install of Ubuntu, the entire process took about 30 minutes on a modest machine.  Here are the required steps to accomplish this:

1.  Install FTGL (and by dependency, FreeType2 and OpenGL)

`$ sudo apt-get install ftgl-dev`

Freetype2 and OpenGL libraries and headers are installed with FTGL, so there is no need to specify them separately, even though they are required in order to build DataPlotter.  For reference, these are the additional packages that are installed with FTGL that are required by DataPlotter:
```
libfreetype6
libfreetype6-dev
mesa-common-dev
libglu1-mesa-dev
```

2. Download the [source tarball here](http://wxwidgets.org/downloads/)

wxWidgets 3.0.0 is preferred, since it handles strings properly out-of-the-box.  If you want to use 2.8.12, you'll need to add --disable-unicode to the configure flags in the next step.

3.  Extract the tarball to your location of choice, then build and install the libraries and development files:
```
$ tar -xjf wxWidgets-3.0.0.tar.bz2
$ cd wxWidgets-3.0.0
$ mkdir gtk-build
$ cd gtk-build
$ ../configure --with-opengl
$ make
$ sudo make install
```

### Mac
Currently not supported - but it might not take much to get it working!  If you're interested in porting to Mac, let me know.

## Getting the source
Unless you're new to GitHub, you probably know what to do here.  It's easy:
`$ git clone https://github.com/KerryL/DataPlotter.git`

## Building
### Windows

Building should be self explanatory for anyone familiar with MSVC++.  Two configurations are provided - Debug and Release.

### Linux

There is a _makefile_ and a _makfile.inc_ included in the repository.  These are set up to use the GNU toolchain.  Just type _make_ to build and _make clean_ to clean.  Compiling and liking should complete without any warnings.  By default, the object files will be put in _.obj/_ and the binary will be put in _bin/_.  You'll need to move the _customFormats.xml_ file into the same directory as the binary before running.

The source and makefiles are currently stored two-directories deep in the repository (in _DataPlotter/DataPlotter_).  This is expected to change in the future.

Also note that the output of `wx-config --libs` fails to include the wx_gtk2u_gl-x.x library.  This is manually included in _makefile.inc_, and if you're using wxWidgets 3.0, you can just build, but if you're using wxWidgets 2.8, you'll need to change the library in this file prior to linking.

In order to execute DataPlotter on my system, I had to edit my ~/.bashrc file to include the following:
`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib`