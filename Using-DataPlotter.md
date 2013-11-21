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

##### Copy
Copies the current plot image to the clipboard.  Using platform-dependent shortcut keys will achieve the same result.

##### Paste
Pastes text data as plot curves.  If valid data is contained in the clipboard text buffer, the [**Select Data** dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#select-data-dialog) will be displayed.  Using platform-dependent shortcut keys will achieve the same result.

##### Write Image Data File
Displays a **Save As** dialog, asking where and in what format the image file should be saved.

##### Export Data
Exports all of the current plot data to a text file in the specified format.

##### Toggle Gridlines
Toggles the gridlines associated with all axes.  These changes are not stored and so do not persist.

##### Auto Scale
Same as clicking [the Auto Scale button](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#buttons).

##### Set Background Color
Displays a color-selection dialog permitting the user to choose a different background color.  These changes are not stored and so do not persist.

##### Set Gridline Color
Displays a color-selection dialog permitting the user to choose a different gridline color.  These changes are not stored and so do not persist.

***

#### Plot Axes
Right-clicking on one of the plot axes will display a context menu with the following options:

##### Toggle Axis Gridlines
Toggles visibility of the gridlines corresponding only to the selected axis.

##### Auto Scale Axis
Sets the range of the selected axis such that all data lies between the lower and upper limits.

##### Set Range
Displays the **Set Range Dialog**, allowing the user to specify the minimum and maximum values for the selected axis.

##### Logarithmic Scale
If the plotted data contains only positive values on the selected axis, the axis scale may be set (or unset) to be logarithmic.

##### Edit Label
Displays an input box permitting the user to edit the text used to describe the selected axis.

***

#### Curve List Headings
Right-clicking on the headings of the curve list will display the following menu item, even if no data is currently plotted.

##### Create Signal
Displays the [Create Signal dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#create-signal-dialog).

***

#### Curve List (X-Axis Row)
Right-clicking on the entry for the x-axis in the curve list will display a menu with the following entries:

##### Add Math Channel
Displays an input box allowing the user to [define a math channel](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#math-channels).

##### Frequency Response
Displays the [Frequency Response dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#frequency-response-dialog).

##### Create Signal
Displays the [Create Signal dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#create-signal-dialog).

##### Set Time Units
Displays an input box allowing the user to [specify the time units](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#time-units).

***

#### Curve List (Curve Rows)
Right-clicking on an entry for a specific curve in the curve list will display a menu with the following entries:

##### Add Math Channel
Displays an input box allowing the user to [define a math channel](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#math-channels).

##### Frequency Response
Displays the [Frequency Response dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#frequency-response-dialog).

##### Create Signal
Displays the [Create Signal dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#create-signal-dialog).

##### Plot Derivative
Plots the [derivative of the selected curve](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#derivative).

##### Plot Integral
Plots the [integral of the selected curve](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#integral).

##### Plot RMS
Plots the [root-mean-square of the selected curve](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#rms).

##### Plot FFT
Displays the [Fast Fourier Transform dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#fast-fourier-transform-dialog).

##### Plot Time-Shifted
Prompts the user to enter the deisired time-shift, then plots the [selected curve shifted to the right or left, as specified](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#time-shift).

##### Plot Bit
[Extracts a specific bit](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#derivative) from the curve and plots its value.

##### Filter Curve
Displays the [Filter dialog](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#filter-dialog).

##### Fit Curve
Displays a dialog asking for the user to describe the model, then [generates a linear regression to fit the data](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#curve-fitting).

##### Remove Curve
Same as clicking [the Remove button](https://github.com/KerryL/DataPlotter/wiki/Using-DataPlotter#buttons).

***

### Mouse Plot Interactions
TODO

* Click-and-drag to pan
* Right-click-and-drag to zoom to box
* Middle-click to undo zoom
* CTRL + click-and-drag to zoom, left and bottom fixed?  (Buggy, also, zoom stack broken by this)
* SHIFT + click-and-drag is similar, and similarly broken (both right and left click work with CTRL and SHIFT, but right click still displays context menu, which isn't right)
* Double-click to create a cursor

## Select Data Dialog
TODO:  Insert image

The **Select Data** dialog gives the users the opportunity to specify which of the columns of data contained in a file should be plotted.  The **Select All** button can be used to toggle the selection of curves to plot between _all_ and _none_.  The **Remove Existing Curves** check box specifies whether or not the data currently plotted should be removed prior to importing new data, or if the new data should be plotted along side of the existing data.

## Create Signal Dialog
TODO:  Insert image

Note that some fields change name, depending on type selection
TODO

### Step
TODO

### Ramp
TODO

### Sinusoid
TODO

### Square
TODO

### Triangle
TODO

### Sawtooth
TODO

### Chirp
TODO

### White Noise
TODO

## Frequency Response Dialog
TODO:  Insert image

## Filter Dialog
TODO:  Insert image

## Fast Fourier Transform Dialog
TODO:  Insert image

## Channel Operations

### Plot Derivative <a name="derivative">
### Plot Integral <a name="integral">
### Plot Root-Mean-Square (RMS) <a name="rms">
### Plot Time-Shifted <a name="time-shift">
### Plot Bit <a name="bit">

## Math Channels

TODO:  Specify codes that work (log, int, ddt, etc.)

## Time Units
TODO

## Curve Fitting
TODO

## Custom File Formats
TODO