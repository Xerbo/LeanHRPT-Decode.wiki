LeanHRPT uses 2 configuration files, `presets.ini` and `calibration.ini` for [presets](https://github.com/Xerbo/LeanHRPT-Decode/wiki/Presets) and [calibration](https://github.com/Xerbo/LeanHRPT-Decode/wiki/Calibration) respectively.

Under linux configuration files will be installed into `$HOME/.config/leanhrpt/` on the first launch of the AppImage; however if a configuration file exists in the same directory as the executable, it will used instead.
Under windows it's the same except the configuration directory is `%APPDATA%/LeanHRPT/` and configuration files aren't installed automatically.

Internally, LeanHRPT uses [inipp](https://github.com/mcmtroffaes/inipp) to parse the configuration files, which allows for features such as variables, although the stock configuration files do not take use of this.