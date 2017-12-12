Rasterio's CLI command ``rio`` supports plugins for adding subcommands.  See ``rasterio/rio/main.py`` and
the [CLI docs](https://github.com/mapbox/rasterio/blob/master/docs/cli.rst#rio-plugins) for more information.

## List of plugins

* [rio-plugin-example](https://github.com/sgillies/rio-plugin-example): basic subcommand recipe.
* [rio-mbtiles](https://github.com/mapbox/rio-mbtiles): exports a raster dataset to the MBTiles (version 1.1) format. 
* [rio-eval-calc](https://github.com/geowurster/rio-eval-calc): alternative ```rio calc``` implementation.
* [rio-zonalstats](https://github.com/perrygeo/python-rasterstats/blob/master/docs/cli.rst): summary statistics of raster datasets based on GeoJSON features
* [rio-ds-mask](https://github.com/geowurster/rio-ds-mask): extract a raster's dataset-level mask and write to a new file.