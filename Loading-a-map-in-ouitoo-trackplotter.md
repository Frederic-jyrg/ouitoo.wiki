Here's a step-by-step for the map loading as a background layer in ouitoo trackplotter

In page 2, it is mentioned that ouitoo primarily handles raster images in png format. So, first the user must be ensured to have a png version of his/her map, provided by the map maker, or the event organizer.

Loading the map should be a simple process. However, the app willing to be kept simple does not connect to a GIS service, at least in a simple version, to get geodata or geo information.
So, the most tricky point for the user is to set up correctly the map (it would be necessary **also** in a more complex version allowing a visual friendly method).

# 1. Prepare information

# 2. Set up the map

Here are the steps for the loading (assumed the same for laptop/desktop and mobile versions of ouitoo). 
The map is provided as a test case and introduced on page 1 of the wiki.
The snips are shown at scale 1 of a common mobile screen size. 

step1: the app opens and asks for a map to load (there is no storage of previous adventures in the prime path version)

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide1.PNG)

step2: the user enters the name of the file (or a browse widget opens to be able to find the map)
 -> Validation by clicking the smiley

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide2.PNG)

step3: a new pop-up opens in order to enter the latitude and longitude coordinates of a first reference point ->
The validation smileys are inactive at this point. They have to be activated when the user starts to move the map and adjust to the pointer positioned at the center of the screen (or window). The pointer does not move, the map has to be panned and zoomed.

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide3.PNG)

step4: example of user setting (i. the map has been adjusted to the pointer at a desired accuracy; ii. the coordinates have been entered in the pop-up)
-> Validation by clicking the smiley

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide4.PNG)

The next two steps repeat the process for a second point to set.

step5 (similar to step 3): a new pop-up opens in order to enter the latitude and longitude coordinates of a second point ->
The validation smileys are inactive at this point. They have to be activated when the user starts to move the map and adjust to the pointer positioned at the center of the screen (or window). The pointer does not move, the map has to be panned and zoomed.

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide5.PNG)

step6 (similar to step 4):  example of user setting for a second point (i. the map has been adjusted to the pointer at a desired accuracy; ii. the coordinates have been entered in the pop-up)
-> Validation by clicking the smiley

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide6.PNG)

At this point, two points have been set up on the map and their latitude and longitude are known.

step7: a new pop-up opens with new settings needed for the map (Distance in [m] meters-, between the two points set in the previous steps, the "Scale" of the map, in fact the divisor value, the "Rotation angle"  (clockwise), value of the desired rotation to fit the map in the desired direction (Polaris of Magnetic directions) and the desired direction Polaris -enter:"P"- or Magnetic North enter:"M") -> The validation smileys are inactive at this point.

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide7.PNG)

step8: All the values are entered
-> Validation by clicking the smiley

Back to step 7 while the values are not all filled in.

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide8.PNG)

step9: Set up completed! congratulations!
-> Start by clicking the north widget

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide9.PNG)

step10: Track started, the current position circles the current position, the widget points to the north, the map is oriented to the device in the direction of progression.

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/setup-peacechant-2/Slide10.png)

