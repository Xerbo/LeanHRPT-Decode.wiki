# Adding a map overlay

After loading a file, click on `Geo -> Map Shapefile` and select a shapefile ([this](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/) is a good starting point). After that just click `Geo -> Enable Map`

# Projecting

While LeanHRPT doesn't have the ability to project passes passes itself, it can through GDAL. To use this simply go to `Geo -> Projector` select an output file and click `Start`

## Installing GDAL

(if you already have GDAL installed you can obviously skip this part)

### Linux

```
sudo apt install gdal-bin
```

### Windows

Use the OSGeo4W network installer from [here](https://trac.osgeo.org/osgeo4w/) (NOTE: the default mirror is *very* slow).