
# 1. Making its own test case

For testing purpose of the app, a user or a developper can generate his/her own test case. It is enough to process any aerial photography, or an aerial photography itself, found on the web. Any browser and maps database can be used, provided it is related to the GIS, and that latitude and longitude coordinates can be found out.

Example:

Here is a snip of an arbitrary user interest area.

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/user%20test%20case/user%20case%20example.PNG)

# 2. Preparing and gathering information

The previous step-by-step has to be followed:

1. picking a reference point
2. picking a second point
3. measuring distance between the two points

Now, since the case is a personal case, the scale and the orientation have to be determined:

4. calculate the scale
5. determine the north (Polaris or Geographic or Magnetic; usually the aerial imagery on the web is oriented to Polaris)

Step 1: Get latitude and longitude coordinates of the first reference point (right click, click on coordinates -Google -, or copy -bing-)

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/user%20test%20case/Slide2.PNG)

Step 2: Get latitude and longitude coordinates of the second reference point (right click, click on coordinates -Google -, or copy -bing-)

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/user%20test%20case/Slide4.PNG)

Step 3: Measure the distance between the two points (right click, Measure distance)

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/user%20test%20case/Slide3.PNG)

Step 4:

For example, just crop the image to the two points picked up in steps 1  and 2. This allows to determine the height and width of the image corresponding to the distance in real.

Cropped to the two points, the [zone of interest](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/user%20test%20case/user%20case%20example.PNG) has an height of 862 px and a width of 816 px for 25.88 km (25,880,000 mm).

The distance between the two points is therefore:

in Python: My_Hypotenuse = (862 * 862 + 816 * 816) ** 0.5

in javascript: double My_Hypotenuse = Math.sqrt(862 * 862 + 816 * 816);

In a 96 dpi framework, My_Hypotenuse has therefore a value of 314 mm.

This gives a scale of 1:82,406 for this user test case: [user test case example](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/user%20test%20case/user%20case%20example.PNG)

# 3. Loading map in ouitoo trackplotter

