In this page, typical conceptual screenshots of ouitoo trackplotter capability and basic panning and zooming image processing.

# Loading the maps

Primarily, ouitoo trackplotter is able to load a map of user interest in a raster image format, typically png (portable network graphic).

A common mobile device of 360x800 screen resolution is typically considered to have a screen size around 4-5 inches.

Both the initial version for desktop and the version for mobile device (later) will be compatible with the common screen resolution above.

## Test cases maps

Below is an example of requirement (how ouitoo trackplotter should behave) of map loading for the three test cases described in [page 1](https://github.com/Frederic-jyrg/ouitoo/wiki#:~:text=Security-,Home,-Edit).

This is for example, a state after setting the dimensional features of the images and how they relate to the geographical coordinates reference system and before a user validation (it's why at this step the North needle is set, by default, toward the top of the screen).

## Polaris direction use

This view is expected for the mobile device version because it is not expected to have a service on desktop to get a directional information -of the screen, and/or the device-.

These views correspond to a setting with the maps oriented to Polaris, shown at scale 1/2. An example of directional pointer widget is also shown in the case of a use with a Polaris "compass".
![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/typical%20views.png)

For example, the map is positioned with the reference point (see [page 1](https://github.com/Frederic-jyrg/ouitoo/wiki#:~:text=Security-,Home,-Edit) at the center of the screen.

## Format and size of the test cases maps 

In the views above, at scale 1/2, the raster images have been previously issued in their original format (in inches):
* Case 1: PEACE CHANT: 13.33333333 x 7.5
* Case 2: UNION PLAZA: 11 x 17
* Case 3: MEERGARTENWALD: 17 x 22

In which 96 pixels are used to produce the raster image in png format for both vertical and horizontal directions. In such a way that it is clear that, at 96 dpi, these images show the maps at their corresponding drawing scale (viewed at zoom 100% at this point).

In pixels (96 dpi):
* Case 1: PEACE CHANT: 1280 x 720, scale 1:400
* Case 2: UNION PLAZA: 1056 x 1632, scale 1:4000
* Case 3: MEERGARTENWALD: 1632 x 2112, scale 1:4000

## Example of views (requirements/specs)

ouitoo trackplotter will be able to allow panning and zooming for both Polaris or Magnetic compasses for the mobile device versions.

In the example views below, for case 2 map UNION PLAZA, the track of a user is shown in the Polaris mode (left) and the Magnetic mode (right). The snips are centered on post number 7 and the track shows a progression from post #6 to post #7 (achieved). The map is oriented in the progression direction from post #7 to post #8 relative to the device position, but relative to Polaris (left) and relative to Magnetic North (right).
According to [page 1](https://github.com/Frederic-jyrg/ouitoo/wiki#:~:text=Security-,Home,-Edit), the difference in orientation is 4˚ clockwise, as the map was drawn initially.

The functions of getting the Polaris or Magnetic norths are possible by using the relevant services.

The views are shown at 100% (left) and zoomed to 300% (right). So, the right view is shown at 3x96dpi, but was issued at 96dpi (see above). This explains the raster aspect.
![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/typical%20views%20-union%20plaza.png)

As said in page 1 ouitoo trackplotter will able to set the map at any user rotation angle such that the map can be aligned with the today's magnetic direction.

So, below here's an example of view in the magnetic mode with a declination corrected to a today's value. A possible capability in ouitoo trackplotter would be to plot the today's magnetic direction lines. For example in the snip below, we see a difference between the north lines of the drawing and the today's north lines (this in magnetic mode).

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/typical%20views%20-union%20plaza%20corrected.png)

### zoom function

desktop/laptop: mouse scrolling

mobiles/smartphones: touchscreen key

### pan function

desktop/laptop:  mouse click and drag

mobiles/smartphones: touchscreen key

### rotate function

desktop/laptop: inactive

mobiles/smartphones: inactive

`the maps just rotate automatically with respect to the device orientation to keep alignment with north directions (either Polaris or Magnetic)`