## Prerequisites
DataPlotter depends on three different 3rd party libraries:
* wxWidgets (currently using v2.8.12, although anything after 2.8.10 should work OK)
* freetype2 (currently using v2.4.10, anything in the 2.4 series should be OK)
* ftgl (currently using 2.1.3 - I haven't tried other versions)

TODO:  List their web pages, too!

### Windows
### Linux
To install FTGL:

`$ sudo apt-get install ftgl-dev`

To install Freetype2 (might be installed with FTGL?  It was actually already installed for me with Ubuntu 13):

`$ sudo apt-get install libfreetype6 libfreetype6-dev`
### Mac
Currently not supported - but it might not take much to get it working!  If you're interested in porting to Mac, let me know.

## Getting the source
Unless you're new to GitHub, you probably know what to do here.  It's easy:
`$ git clone https://github.com/KerryL/DataPlotter.git`

## Building
### Windows
### Linux