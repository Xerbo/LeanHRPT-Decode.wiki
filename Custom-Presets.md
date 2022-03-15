The main component of a preset is its "expression" - a mathematical formula used to calculate RGB values from individual channels. These are evaluated by muParser for every pixel.

LeanHRPT provides the expression with the following variables
 - `chX`: the value of channel X, 0.0-1.0
 - `SWIR`: ch6 on VIRR, ch3 on all other imagers  
 - `NIR`: ch2
 - `RED`: ch1
 - `sunz`: sun zenith (in radians)

The return value of the expression(s) should be within 0.0 (black) to 1.0 (white) although values outside this range will be clamped.  
RGB presets can be specified by using 3 expressions separated by commas (i.e. `R, G, B`). It is also possible to override the preset on certain imagers by putting a colon after expression, for example `expression:VIRR`;

A list of functions supported by muParser can be found [here](http://www.circuitmason.com/getting-started-with-circuit-mason/muparser).

## Format

```ini
[Preset Name]
description = A description of what it does
category = Basic Composites # Can be left blank
author = Your Name Here
imagers = AVHRR|MSU-MR|VIRR # Imagers that the preset will work with, AVHRR/MSU-MR/VIRR/MHS/MTVZA
expression = ch2, ch2, ch1
```