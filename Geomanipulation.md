# Adding a map overlay

After loading a file, click on `Geo -> Map Shapefile` and select a shapefile ([this](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/) is a good starting point). After that just click `Geo -> Enable Map`, the same applies to landmarks.

## Landmarks

A landmark file is simply a CSV file in the format of `NAME,LAT,LON`.

# Projecting

LeanHRPT now contains a built in projector, to use it select go to `Geo -> Projector`. Map overlay settings are synced from the main window.

## Further processing

When outputting Equidistant images LeanHRPT will also write a .wld file, which allows the image to be futher manipulated in other GIS software such as GDAL or QGIS. This is only supported with the Equidistant projection.
