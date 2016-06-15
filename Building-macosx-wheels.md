Macosx wheels for PyPI are made using the infrastructure in the https://github.com/sgillies/frs-wheel-builds project following the recipe described at https://github.com/MacPython/wiki/wiki/Spinning-wheels.

https://github.com/MacPython/numpy-wheels shows another way to do it, using Travis-CI OS X instances.

## How

The frs-wheel-builds infra downloads and builds C/C++ libraries (GEOS, GDAL, Jasper, JSON-C, PROJ.4), makes Fiona, Rasterio, and Shapely wheels linking against these builds, and then copies the shared libraries into the wheels and relinks the extension modules against the copied libraries.
 
```bash
$ git clone https://github.com/sgillies/frs-wheel-builds.git
$ cd frs-wheel-builds
$ make rasterio_dist rasterio_sdist
```
