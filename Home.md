![LeanHRPT logo](https://i.ibb.co/sFsw2v1/logo-main.png)

LeanHRPT Decode is an easy to use tool for decoding and processing image data from remote sensing satellites. See the [Usage](https://github.com/Xerbo/LeanHRPT-Decode/wiki/Usage) page for quick start instructions.

In addition to decoding and basic false color compositing, LeanHRPT provides a suite of additional features enabling users to better utilize the satellite data. This includes features such as calibration of visible channels for more consistent results, geomanipulation (projection and map overlays), a flexible preset system, and a higher sensitivity in comparison with other software.

Presets are evaluated with [muparser](https://github.com/beltoforion/muparser), allowing for custom composites and processing during runtime without the need to (re)compile the program. Combined with a real-time preview, it enables fast and easy experimentation with different advanced compositing methods and gives the user a unique opportunity to tweak the image to their own preference. You can read more about this feature on the [Presets](https://github.com/Xerbo/LeanHRPT-Decode/wiki/Presets) page.

## FAQ

### Why hasn't it made my old passes longer?

LeanHRPT Decode isn't magic, it can't pull data from where it doesn't exist. The image length improvements come mostly from the demodulator, and is needed to get (the full/any) benefits.

### Why don't map overlays/projection work

See [Geomanipulation](https://github.com/Xerbo/LeanHRPT-Decode/wiki/Geomanipulation#installing-gdal)