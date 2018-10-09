Rasterio's CLI command ``rio`` supports plugins for adding subcommands.  See ``rasterio/rio/main.py`` and
the [CLI docs](https://github.com/mapbox/rasterio/blob/master/docs/cli.rst#rio-plugins) for more information.

## List of plugins

* [rio-plugin-example](https://github.com/sgillies/rio-plugin-example): basic subcommand recipe.
* [rio-alpha](https://github.com/mapbox/rio-alpha): Add alpha band to imagery based on nodata values
* [rio-block-features](https://github.com/mapbox/rio-block-features): geojson features from raster's internal tile blocks
* [rio-cloudmask](https://github.com/mapbox/rio-cloudmask): Rasterio plugin for identifying clouds in multi-spectral satellite imagery
* [rio-cogeo](https://github.com/mapbox/rio-cogeo): Cloud Optimized GeoTIFF (COG) creation plugin for rasterio
* [rio-color](https://github.com/mapbox/rio-color): Color correction plugin for rasterio
* [rio-ds-mask](https://github.com/geowurster/rio-ds-mask): extract a raster's dataset-level mask and write to a new file.
* [rio-eval-calc](https://github.com/geowurster/rio-eval-calc): alternative ```rio calc``` implementation.
* [rio-hist](https://github.com/mapbox/rio-hist): Histogram matching plugin for rasterio
* [rio-interpolate](https://github.com/mapbox/rio-interpolate): Interpolate raster values from GeoJSON geometry
* [rio-l8qa](https://github.com/mapbox/rio-l8qa): Landsat 8 QA band CLI tool and python lib
* [rio-mbtiles](https://github.com/mapbox/rio-mbtiles): exports a raster dataset to the MBTiles (version 1.1) format. 
* [rio-merge-rgba](https://github.com/mapbox/rio-merge-rgba): rio merge alternative optimized for large RGBA rasters
* [rio-mucho](https://github.com/mapbox/rio-mucho): Parallel processing wrapper for rasterio
* [rio-pansharpen](https://github.com/mapbox/rio-pansharpen): pansharpening landsat scenes
* [rio-polyencode](https://github.com/mapbox/rio-polyencode): Encode time-series data into a single polynomial raster
* [rio-random](https://github.com/mapbox/rio-random): generate random rasters
* [rio-rgbify](https://github.com/mapbox/rio-rgbify): Encoded arbitrary bit depth rasters in psuedo base-256
* [rio-tiler](https://github.com/mapbox/rio-tiler): Get mercator tile from landsat, sentinel or other AWS hosted raster
* [rio-toa](https://github.com/mapbox/rio-toa): Top Of Atmosphere (TOA) calculations for Landsat 8
* [rio-zonalstats](https://github.com/perrygeo/python-rasterstats/blob/master/docs/cli.rst): summary statistics of raster datasets based on GeoJSON features
