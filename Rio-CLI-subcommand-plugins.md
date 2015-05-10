Rasterio's CLI command ``rio`` is now (since version 0.23) pluggable. As explained in https://github.com/mapbox/rasterio/blob/master/rasterio/rio/main.py#L8-L19, subcommands are found by looking for entry points in the setuptools group named "rasterio.rio_commands". Rasterio's own setup.py script registers 12 entry points: https://github.com/mapbox/rasterio/blob/master/setup.py#L207-L219. Other external projects may register entry points in the same way and Rasterio will load them, effectively adding to the ``rio`` toolbox.

See https://github.com/sgillies/rio-plugin-example for a basic subcommand recipe.

## List of plugins

* [rio-metasay](https://github.com/sgillies/rio-plugin-example): a funny/dumb example.
* [rio-mbtiles](https://github.com/mapbox/rio-mbtiles): exports a raster dataset to the MBTiles (version 1.1) format. 