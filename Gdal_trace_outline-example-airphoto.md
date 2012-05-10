# Tracing out valid region of an aerial photo

## Intro

Here is the image.  There are a number of issues with this image which prevent it from being used in a mosaic.  Around the photograph there is text, a stopwatch, perhaps some fiducial markers, and a sticker.  Around that is a thin white border.  This has been warped to correct for the shape of the terrain, and then a black border has been added.  For some reason, a white border has been added around that.  Who knows why.  The goal is to create a mask of just the pixels which represent Earth.

![the aerial photo](airphoto-rgb.jpg)