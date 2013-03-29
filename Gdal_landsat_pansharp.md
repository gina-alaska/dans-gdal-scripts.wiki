# gdal_landsat_pansharp

## About

This program combines the color from low resolution bands with the texture from a high resolution banchromatic band.  It works well with Landsat 7, hence the name, however it can be applied to other sensors as well.  The algorithm is primitive, but judging from a few experiments it seems to work as well or better than competitors (and it is very fast).

## Synopsis

    Usage:
     gdal_landsat_pansharp
          -rgb <src_rgb.tif> [ -rgb <src.tif> ... ]
          [ -lum <lum.tif> <weight> ... ] -pan <pan.tif>
          [ -ndv <nodataval> ] -o <out-rgb.tif>
    Where:
        rgb.tif    Source bands that are to be enhanced
        lum.tif    Bands used to simulate lo-res pan band
        pan.tif    Hi-res panchromatic band
    Examples:
        gdal_landsat_pansharp -rgb lansat321.tif -lum landsat234.tif 0.25 0.23 0.52 \
          -pan landsat8.tif -ndv 0 -o out.tif

        gdal_landsat_pansharp -rgb landsat3.tif -rgb landsat2.tif -rgb landsat1.tif \
          -lum landsat2.tif 0.25 -lum landsat3.tif 0.23 -lum landsat4.tif 0.52 \
          -pan landsat8.tif -ndv 0 -o out.tif

        gdal_landsat_pansharp -rgb quickbird_rgb.tif -pan quickbird_pan.tif -o out.tif

## The algorithm

I don't remember where this algorithm came from.
If you know the name for this or have a paper I can cite let me know!
The inputs consist of low resolution color bands, a high resolution panchromatic band,
and low resolution bands for building a simulated panchromatic band.
Suppose the program is invoked like

        gdal_landsat_pansharp -rgb landsat3.tif -rgb landsat2.tif -rgb landsat1.tif \
          -lum landsat2.tif 0.25 -lum landsat3.tif 0.23 -lum landsat4.tif 0.52 \
          -pan landsat8.tif -ndv 0 -o out.tif

Or equivalently, if you have three bands per file,

        gdal_landsat_pansharp -rgb lansat321.tif -lum landsat234.tif 0.25 0.23 0.52 \
          -pan landsat8.tif -ndv 0 -o out.tif

In this example bands 3, 2, and 1 are used for red, green, and blue.  Bands 2, 3, and 4 are
used to make the simulated panchromatic band, with weighting factors 0.25, 0.23, and 0.52.
These numbers work well for Landsat 7.
They came from [this paper](http://www.dpi.inpe.br/~leila/publications/boggione2003spb.pdf).

All of the low resolution bands are scaled up to match the resolution of the panchromatic band,
using cubic interpolation.  Let P be the panchromatic band, let B be the other input bands, and
let O be the output bands.  With the parameters from the example above, the output is

![an equation](pansharp_eq.svg)
