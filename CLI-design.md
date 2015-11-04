# Arguments

# Options

See http://tldp.org/LDP/abs/html/standard-options.html and http://www.gnu.org/prep/standards/standards.html#Command_002dLine-Interfaces for precedent and guidance.

# Vectors and coordinates

Commands that write GeoJSON – whether collection objects, feature objects, geometry objects, or bbox arrays – shall write CRS84 geographic coordinates by default. This may be overridden by a command option to write coordinates in the source's native CRS. rio-shapes is the precedent.

Commands that operate on rasters provided coordinates shall expect that coordinates are in the input raster's CRS. rio-mask, rio-rasterize, and rio-sample are the precedents.

To be decided is whether transformation of input vectors from any CRS to the input raster's CRS is to be built in to commands or delegated to a separate filter.