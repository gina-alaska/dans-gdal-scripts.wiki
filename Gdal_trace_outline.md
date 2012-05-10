# gdal_trace_outline

## Synopsis

`
Usage:
  gdal_trace_outline [options] [image_name]

Geocoding:
  -s_srs 'proj4 def'              Set or override source SRS
  -geo_srs 'proj4 def'            Set or override geographic SRS (datum, etc.) used for output
  -ll_en left_east lower_north    Set or override lower-left coordinate
  -ul_en left_east lower_north    Set or override upper-left coordinate
                                  (don't use both ll_en and ul_en)
  -wh width height                Set or override image size
  -res res_x res_y                Set or override resolution

No-data values:
  -ndv val                           Set a no-data value
  -ndv 'val val ...'                 Set a no-data value using all input bands
  -ndv 'min..max min..max ...'       Set a range of no-data values
                                     (-Inf and Inf are allowed)
  -valid-range 'min..max min..max ...'  Set a range of valid data values

Behavior:
  -classify                    Output a polygon for each value of an 8-bit band
                               (default is to generate a single polygon that
                               surrounds all pixels that don't match
                               the no-data-value)
  -b band_id -b band_id ...    Bands to inspect (default is all bands)
  -invert                      Trace no-data pixels rather than data pixels
  -erosion                     Erode pixels that don't have two consecutive
                               neighbors
  -major-ring                  Take only the biggest outer ring
  -no-donuts                   Take only top-level rings
  -min-ring-area val           Drop rings with less than this area
                               (in square pixels)
  -containing [xy | en | ll | percent] xval yval
                               Take only rings that contain the given point.
                               This option can be specified more than once.
                               'percent' means interpret coordinate as percent
                               of image width/height.
  -not-containing [xy | en | ll | percent] xval yval
                               Take rings that don't contain the given point.
                               This option can be specified more than once.
                               'percent' means interpret coordinate as percent
                               of image width/height.
  -dp-toler val                Tolerance for polygon simplification
                               (in pixels, default is 2.0)
  -bevel-size                  How much to shave off corners at
                               self-intersection points
                               (in pixels, default is 0.1)
                               (this is done to make geometries that
                               PostGIS/GEOS/Jump can handle)
  -pinch-excursions            Remove all the complicated 'mouse bites' that
                               occur in the outline when lossy compression
                               has been used (experimental)

Output:
  -report fn.ppm               Output graphical report of polygons found
  -mask-out fn.pbm             Output mask of bounding polygon in PBM format
  -out-cs [xy | en | ll]       Set coordinate system for following outputs
                               (pixel coords, easting/northing, or lon/lat)
                               Must be specified before -{wkt,wkb,ogr}-out options
  -llproj-toler val            Error tolerance for curved lines when
                               using '-out-cs ll' (in pixels, default is 1.0)
  -wkt-out fn.wkt              Output polygons in WKT format
  -wkb-out fn.wkb              Output polygons in WKB format
  -ogr-out fn.shp              Output polygons using an OGR format
  -ogr-fmt                     OGR format to use (default is 'ESRI Shapefile')
                               Must be specified before -ogr-out option
  -split-polys                 Output several polygons rather than one
                               multipolygon

Misc:
  -v                           Verbose

Examples:

Inspect image and output contour of data region:
gdal_trace_outline raster.tif -nodataval 0 -erosion -out-cs ll -wkt-out outline.wkt

Same as above but polygon actually follows border pixel-by-pixel:
gdal_trace_outline raster.tif -nodataval 0 -dp-toler 0 -out-cs ll -wkt-out outline.wkt

Output ESRI Shapefile in projection of input image:
gdal_trace_outline raster.tif -nodataval 0 -erosion -out-cs en -ogr-out outline.shp

Generate one shape for each value in input image:
gdal_trace_outline raster.tif -classify -out-cs en -ogr-out outline.shp
`
