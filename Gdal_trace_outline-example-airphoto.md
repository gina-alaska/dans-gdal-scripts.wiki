# Tracing out valid region of an aerial photo

## Intro

Here is the image.  There are a number of issues with this image which prevent it from being used in a mosaic.  Around the photograph there is text, a stopwatch, perhaps some fiducial markers, and a sticker.  Around that is a thin white border.  This has been warped to correct for the shape of the terrain, and then a black border has been added.  For some reason, a white border has been added around that.  Who knows why.  The goal is to create a mask of just the pixels which represent Earth.

![the aerial photo](airphoto-rgb.jpg)

## First steps

First, specify that black (0) is a no-data value by running:

`gdal_trace_outline -ndv 0 -report report.ppm input.tif`

The `-report` option produces a preview image showing what the tracer found.
No other output options have been specified so far, so the report is the only
thing produced for now.
The cyan regions represent input points that are considered valid, and black represents
invalid points.  The yellow lines represent the outlines that the tracer has found.

![tracer report](airphoto-ndv0.png)

To remove the white border, specify a second no-data value of 255.

`gdal_trace_outline -ndv 0 -ndv 255 -report report.ppm input.tif`

![tracer report](airphoto-ndv0,255.png)
