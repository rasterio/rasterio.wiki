## Docstrings
We are migrating to ```numpy``` style docstring format.  Please review the [guide](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt#docstring-standard).  See [```warp.py```](https://github.com/mapbox/rasterio/blob/master/rasterio/warp.py) for an example of this docstring style.

Please make sure that all input parameters are adequately documented within Python files.  

Docstrings within Cython files can be more brief, and oriented more toward rasterio developers. 


### Wrapped GDAL functions
When wrapping GDAL functions, please include the following in the docstring:
* brief but sufficiently detailed description of the GDAL algorithm.  This can often be adapted from the description in the GDAL source code.
* memory or performance implications.  In particular, draw attention to GDAL functions that perform significant IO, especially with temporary files on disk.
* example ideal and non-ideal uses.  For example: ```This function is ideal for a converting relatively homogeneous regions in the raster to features, but is not ideal for highly variable rasters because each pixel could generate a unique feature.```