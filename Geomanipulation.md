# How it works

While LeanHRPT doesn't have the ability to geomanipulate passes itself, it does has the ability to generate control points.

## What is a control point?

A control point is a point containing a pixel and its respective position on the earth, software like GDAL can read these control points and use them to project a pass.

# How to use it

## Installing GDAL

(if you already have GDAL installed you can obviously skip this part)

### Linux

```
sudo apt install gdal-bin
```

### Windows

Use the OSGeo4W network installer from [here](https://trac.osgeo.org/osgeo4w/) (NOTE: the default mirror is *very* slow).

## Projecting

After loading a file, click on `Tools -> Geoprojector` (if unsure about any options just leave them at their default values) and select an output file, then click start and wait for GDAL to finish.

## Adding a map overlay

After loading a file, click on `Tools -> Map Settings` and select a shapefile ([this](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/) is a good starting point). After that has completed, click on `Map -> Enable Overlay`
