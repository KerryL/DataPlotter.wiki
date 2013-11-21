### Table of Contents
* [Main Screen](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#main-screen)
* [Select Data Dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#select-data-dialog)
* [Create Signal Dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#create-signal-dialog)
* [Frequency Response Dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#frequency-response-dialog)
* [Filter Dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#filter-dialog)
* [Fast Fourier Transform Dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#fast-fourier-transform-dialog)
* [Channel Operations](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#channel-operations)
* [Math Channels](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#math-channels)
* [Time Units](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#time-units)
* [Curve Fitting](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#curve-fitting)
* [Custom File Formats](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#custom-file-formats)

## Main Screen
TODO:  Insert image

This is the main screen in DataPlotter.  Here, you can select categories using the tabs at the top of the window, then select the units to convert from on the left, and the units to convert to on the right.  As you enter a value in the input text box, the output value is updated to reflect that value converted into your specified units.

### Buttons

The **Open** displays a dialog that allows you to open a file.  Alternatively, files may be opened by dragging and dropping them onto the DataPlotter window.  After a file has been selected, the user will be presented with the [**Select Data** dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#select-data-dialog).

The **Auto Scale** button rescales the plot axes to fit all data.

If a curve is selected in the curve list at the bottom of the main window, the **Remove** button can be used to remove it.

The **Reload Data** button can be used to bypass the **Open** button and reload the data from the last file loaded.  The user will still be prompted with the [**Select Data** dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#select-data-dialog).

### Context Menus

Most of the functionality of DataPlotter is accessed by right-clicking to pop-up a context menu.  There are several areas where a different set of options is provided in the menu:

* [Plot Area](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#plot-area)
* [Plot Axes](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#plot-axes)
* [Curve List Headings](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#curve-list-headings)
* [Curve List (X-Axis Row)](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#curve-list-x-axis-row)
* [Curve List (Curve Rows)](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#curve-list-curve-rows)

#### Plot Area
Right-clicking on the plot area will display a context menu with the following options:

* Copy
* Paste
* Write Image Data File
* Export Data
* Toggle Gridlines
* Auto Scale
* Set Background Color
* Set Gridline Color

#### Plot Axes
Right-clicking on one of the plot axes will display a context menu with the following options:

##### Toggle Axis Gridlines
* Auto Scale Axis
* Set Range
* Logarithmic Scale
If the plotted data contains only positive values on the selected axis,
Checkable item
* Edit Label

#### Curve List Headings
* Create Signal

#### Curve List (X-Axis Row)
* Add Math Channel
* Frequency Response
* Create Signal
* Set Time Units

#### Curve List (Curve Rows)
* Add Math Channel
* Frequency Response
* Create Signal
* Plot Derivative
* Plot Integral
* Plot RMS
* Plot FFT
* Plot Time-Shifted
* Plot Bit
* Filter Curve
* Fit Curve
* Remove Curve

### Mouse Plot Interactions

* Click-and-drag to pan
* Right-click-and-drag to zoom to box
* Middle-click to undo zoom
* CTRL + click-and-drag to zoom, left and bottom fixed?  (Buggy, also, zoom stack broken by this)
* SHIFT + click-and-drag is similar, and similarly broken (both right and left click work with CTRL and SHIFT, but right click still displays context menu, which isn't right)

## Select Data Dialog
TODO:  Insert image

The **Select Data** dialog gives the users the opportunity to specify which of the columns of data contained in a file should be plotted.  The **Select All** button can be used to toggle the selection of curves to plot between _all_ and _none_.  The **Remove Existing Curves** check box specifies whether or not the data currently plotted should be removed prior to importing new data, or if the new data should be plotted along side of the existing data.

## Create Signal Dialog
TODO:  Insert image

Note that some fields change name, depending on type selection

### Step
### Ramp
### Sinusoid
### Square
### Triangle
### Sawtooth
### Chirp
### White Noise

## Frequency Response Dialog
TODO:  Insert image

## Filter Dialog
TODO:  Insert image

## Fast Fourier Transform Dialog
TODO:  Insert image

## Channel Operations

### Plot Derivative
### Plot Integral
### Plot Root-Mean-Square (RMS)
### Plot Time-Shifted
### Plot Bit

## Math Channels

## Time Units

## Curve Fitting

## Custom File Formats
