Quick start:

```
./LeanHRPT-Decode (-i composite_def.ini) MetOp-C.vcdu
```

By default LeanHRPT will generate a sane set of images (visible and thermal) but can be customised with a composite definition file.

## Composite Definitions

A composite definition file is an Ini file which contains a list of images to be created and how to create them. An example is as follows:

```ini
# Can be PNG, JPEG or WebP
[{sat}_{time}_221.png]
sensors=AVHRR # This image will only be generated for AVHRR
composite=2,2,1
```

A composite definition can have one of three sources: channel, preset or composite.

 - `preset`: the name of the preset
 - `channel`: the channel number (1-x)
 - `composite`: comma separated list of channels

Definitions can also have equalization enabled by setting `equalization` to either `stretch` or `histogram`, this can be further controlled with `brightnessonly`.

There are some sane default values in place to reduce the required length of the file, these are as follows:

 - `equalization`: set to `none` by default
 - `brightnessonly`: set to `true` by default
 - `correct`: set to `true` by default

A more complete example is as follows:

```ini
[{sat}_{time}_221.png]
sensors=AVHRR|VIRR|MSU-MR
composite=2,2,1
equalization=histogram

[{sat}_{time}_Thermal.png]
sensors=AVHRR|VIRR|MSU-MR
channel=4
equalization=histogram

[{sat}_{time}_RGB.png]
sensors=VIRR
composite=1,9,7
equalization=histogram

[{sat}_{time}_RGB2.png]
sensors=VIRR
composite=1,9,7
equalization=histogram
brightnessonly=false

[{sat}_{time}_NCSWIR.png]
sensors=VIRR
preset=NCSWIR
equalization=histogram

[{sat}_{time}_MHS_112.png]
sensors=MHS
composite=1,1,2
equalization=histogram

[{sat}_{time}_MHS_345.png]
sensors=MHS
composite=3,4,5
equalization=histogram
brightnessonly=false
```