# How it works

While LeanHRPT doesn't have the ability to project passes itself, it does has the ability to generate control points.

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

Use the OSGeo4W network installer from [here](https://trac.osgeo.org/osgeo4w/).

## Preparing the pass

While in LeanHRPT save the current image **without correction or flipping** and then click "Save GCP file"

## Projecting

Included in releases is a small shell (or PS) script to make projecting easier.

```
./project.XXX PATH_TO_IMAGE.png PATH_TO_POINTS.gcp OUTPUT.tif
```

(replace XXX with either `sh` or `ps1` depending on if you are on Linux or Windows)