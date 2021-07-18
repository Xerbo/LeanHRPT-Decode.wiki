![LeanHRPT logo](https://i.ibb.co/sFsw2v1/logo-main.png)

# Usage

## Getting LeanHRPT

You can get the latest version of LeanHRPT from the [releases tab](https://github.com/Xerbo/LeanHRPT-Decode/releases).

Linux releases are packaged as AppImages and can be run on most distributions by simply opening the file. Windows releases come as a zip archive which, after extraction, can be run like any other executable.

## Input file loading

The first step of using LeanHRPT-Decode is loading a supported file. This is done by clicking "Open" in the "File" drop-down menu. It can be a raw binary file demodulated from the satellite's radio signal, or an output file from another compatible software. Current supported file types include;

* Raw demodulated POES/Meteor-M HRPT data from the gnuradio flowcharts provided with LeanHRPT-Decode
* Viterbi decoded MetOp/FengYun-3 HRPT data from [LeanHRPT-Viterbi](https://github.com/Xerbo/LeanHRPT-Viterbi)
* [satdump](https://github.com/altillimity/SatDump) "cadu" files from the appropriate satellites

_Note that to get the full benefit of using LeanHRPT with raw radio signals, an appropriate demodulator has to be used as well. Currently the best option in this regard would be using the [gnuradio](https://wiki.gnuradio.org/index.php/InstallingGR) flowcharts provided with the LeanHRPT-Decode repository to demodulate the signal, followed by pre-processing using LeanHRPT-Viterbi in the cases of MetOp and FengYun-3 HRPT (demodulated NOAA POES and Meteor-M data can be loaded into LeanHRPT-Decode directly from the flowchart). While gnuradio is notoriously difficult to get working on Windows, the task is eased by the LeanHRPT flowcharts not having any other module dependencies._

Assuming that a supported file has been selected, LeanHRPT-Decode will begin the decoding process. The time required to do this will vary depending on the file type, and it may take a while when loading especially big files on machines with slower hardware.

## Image preview

### Move, zoom, rotate

Once a file has been loaded successfully, an image preview will appear in the right part of the GUI. This preview can be moved by dragging it with the mouse, using the arrow keys, or by scrolling and using the appropriate modifier keys.

The zoom level of the preview can be changed using the selector in the "Zoom" section, located in the bottom-left corner of the GUI.

The preview can be rotated by 180° by selecting "Flip" in the "Options" tab. This may be desired when the data has been disseminated by the satellite during a northbound pass.

### Equalisation

By default, no brightness equalisation is applied to the image. Depending on the satellite and band/composite currently being displayed, this can lead to the preview being very dim and/or lacking contrast.

The equalisation type being applied can be changed in the "Equalisation" box, located in the bottom-left corner of the GUI, above the "Zoom" selector. There are three types of equalisation currently available;

* **None** - No equalisation is applied to the image preview.
* **Stretch** - The contrast values of the preview are stretched to make full use of the available range (darkest pixel in image set to 0% brightness, brightest pixel set to 100%).
* **Histogram** - Performs histogram equalisation on the image, redistributing the different brightness intensities evenly. ([read more on wikipedia](https://en.wikipedia.org/wiki/Histogram_equalization))

## Image types

To actually change the image being displayed in the preview, a different type can be selected by clicking one of the three tabs on the left side of the preview. Each image type comes with its own settings that will be displayed in the top-left corner of the GUI.

### Single channel

Creates a black and white image by using a single channel from the satellite's imager. The channel being displayed can be changed using the "Channel selector" box. The number of channels available will depend on the file type loaded.

### Composite

Creates a color image by directly mapping the satellite's imager bands to the RGB color channels of the image. This is usually the standard way of creating false color images from HRPT data (e.g. "RGB221" referring to the imager band 2 being mapped to red and green and imager band 1 to blue). The band mapping can be changed using the "Composite Channel Selector" box.

### Presets

Presets are used to generate different products from the image data. LeanHRPT-Decode includes a default set of presets for each satellite, the preset being currently displayed can be selected using the "Select Preset" box. You can read more about the default presets on the [Presets](https://github.com/Xerbo/LeanHRPT-Decode/wiki/Presets) page, or see the [Custom presets](https://github.com/Xerbo/LeanHRPT-Decode/wiki/Custom_Presets) page to see how you can define or your own.

## Saving the image

LeanHRPT-Decode provides multiple ways of saving the decoded and processed image data into a file;

* **Save current image** saves the data currently being displayed in the preview into an image file on the hard drive. This includes its rotation and equalisation method being applied.
* **Save current image (corrected)** does the same as the method above, however before writing on the disk it adjusts the horizontal dimension of the image so that the Earth's curvature is compensated for. This removes the "squished" edges of the image at the expense of bigger file size and apparent detail loss in the affected areas.
* **Save all channels** saves each imager channel into and individual black and white image file into a selected directory, applying only equalisation and rotation settings. This can be useful when processing in a different software is desired.