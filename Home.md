Welcome to the Ouitoo TrackPlotter wiki!

This wiki provides more information about the framework of the project. The project aims to develop a standalone app -kept simple- to the off-trail amateur. Additionally, the hiker, runner, adventurer, might use the app to position him/her self on a map of his/her creation, eventually.

# 1. General Presentation

Roughly, the user loads a map, scale and geoposition known, as a background layer. An automatic tracking starts, or on request positioning (the app would provide a button to enforce a call to the geopositioning service).
The geopoints data of the user positioning will be plotted on a foreground layer. 

At this point, the map is "oriented" to Polaris. Meaning, the geographic (latitude/longitude) frame of reference of the map is aligned with the sides of the screen.

The basic specific functions would allow to lock the device screen, if used on a smartphone for instance. Such that the only way to orientate the map would be to orientate the device.

Even in lock mode, unlocking would be performed by a non-trivial robust operation (perhaps a touchscreen -?-), to avoid accidental unlocking. Two functions would be allowed, though. First, a "panning" (the action of moving the user view across a larger area on the screen) would be allowed. Second, "zooming" would be allowed.
As for the unlocking operation, panning and zooming would not be trivial, such that the user can grab the device and touch the screen without effect.

As an option, it might be possible to the user to define his/her own touch keys?
As another option, the user might choose to orientate the map to the magnetic north. Additionally, the magnetic and/or geographic north could be pointed by a needle in a region of the screen.

As said, the geo-positioning data (geo-coordinates) would be handled simply, as explained in the [Toolkit mapping](https://drive.google.com/file/d/1lqqeZAD7tDkPIErJcD1z9yXdINS2iBIn/view?usp=drive_link).
Paragraph 4.4.3 Frames of Reference on the Topographical Maps of this document can be considered for a first reading.
 **As an option**, more complex equations could be implemented (however, it will not be the prime path).

[Toolkit-omapping-12-29-2022.pdf](https://github.com/user-attachments/files/18113706/Toolkit-omapping-12-29-2022.pdf)

A windows app is a feasible milestone, but in this case the geopositioning does not make sense. Further complexity and embedding for android, if it is the technical term, has to be foreplanned.

This app would be for exploration and navigation activities, entertaining and nonprofit (open source, free).

Further complexity is also foreseen in the future, as pictured by the attached [conceptual view](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/Conceptual-View-Ouitoo's%20future%20main%20screen.png). For safety reasons of public access, events organization, and so on, this further part will not be nonprofit.

# 2. Examples of exploration and navigation activities maps (test cases) - What is uploaded as a background layer

In the previous paragraph, it is said "At this point, the map is "oriented" to Polaris".

Real situations are more diverse. Below, the picture from the folder (info/Test Cases -Adventures.png) showing three different orientations:

1. map PEACE CHANT: general case, blue lines show the direction of magnetic north (horizontal lines in this case);
2. map UNION PLAZA: case of a map drawn to the magnetic north, blue lines are parallel to the vertical direction;
3. map MEERGARTENWALD: case of a map not drawn to the magnetic north, but to the Polaris (direction of Polaris);

![some test cases](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/Test%20Cases%20-Adventures.png)

## Alignment to Magnetic North

* case 1: for this map (PEACE CHANT), the map has to be rotated by 90˚ (clockwise) to be aligned to the magnetic north -in this case, the choice of how the map is oriented is just a choice of the map maker, it is obvious that the map is drawn to the magnetic north, in the portrait layout situation, but presented as a landscape layout-;
* case 2: the map (UNION PLAZA) is drawn and aligned to the magnetic north;
* case 3: because the map (MEERGARTENWALD) is drawn to Polaris, the declination has to be set to rotate and get the map aligned to the magnetic north (rotation 5˚14' clockwise to have the map oriented to magnetic north)

## Alignment to Polaris

* case 1: for this map (PEACE CHANT), the map has to be rotated by 90˚+ 15.433˚(clockwise) to be aligned to Polaris;
* case 2: the map (UNION PLAZA) is drawn and aligned to the magnetic north and has rotated by 4˚(clockwise) to realign with the direction of Polaris;
* case 3: because the map (MEERGARTENWALD) is drawn to Polaris, there is no need to rotate this map.

## Summary about alignment of the maps in ouitoo trackplotter

The maps that users would like to load for his/her activities are **not** necessarily oriented in a specific direction (examples presented above). So, it's a good idea for ouitoo trackplotter to keep this freedom and assume that user would like to have this choice.

However, it's another good idea to keep the choice to use either a display with a map oriented to Polaris or/and (optionally with a button) oriented to magnetic north.

Either for correction or just user enjoyment, the user will have to set a parameter "rotation angle" to allow the app to rotate the loaded map. 

As a summary for a use of the maps above with an alignment to Polaris:
* case 1 (PEACE CHANT): rotation angle = 105.433˚ (clockwise);
* case 2 (UNION PLAZA): rotation angle = 4˚ (clockwise);
* case 3 (MEERGARTENWALD): rotation angle = 0˚ ();


Example of rotation systems:

![](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/angles-orientation.png)

In the examples of rotation referentials above:
* the "direct" rotation system and "POSITIVE (WEST)" rotation system have positive angles oriented in the same way;
* the "clockwise" rotation system and "counterclockwise" rotation system have positive angles oriented in the opposite way;
* the longitudes are coordinates counted positively from Greenwich to the east ("POSITIVE (EAST)" rotation system)

### Declinations Polaris to Magnetic North

* PEACE CHANT: 15˚26' clockwise (-15.433˚)
* UNION PLAZA: 3˚2'clockwise (-3.067˚) in 2021 [3˚9'clockwise (-3.15˚) in 3017]
* MEERGARTENWALD: 5˚14' direct -counterclockwise- (+5.233˚)

`Comment: in fact, the map UNION PLAZA is oriented to a direction that needs to be corrected to match either the magnetic north today (as per today's date) or Polaris. The map was drawn to -4˚ to Polaris. Thus, it is needed to rotate by 4˚ clockwise to realign to Polaris. Finally, it is necessary to orientate the map at today's magnetic declination, rotation by -2.55° (as proposed by the service https://www.magnetic-declination.com/, today's magnetic declination is +2°33' POSITIVE (EAST)).`

### How to re-actualize to today's current magnetic declinations

A user has not necessarily the information of what magnetic declination was used on his/her own material if the map is drawn to the magnetic north. In this case, he/she has to contact the map maker for more detail.

In the present test cases, it is possible to assume what values were used based on the dates of the maps, and provided that a topographic system exists with records of this information (in other words, give access to the topographic information used in the time of drawing the map). Or, the user has to find a service giving an historical value of the magnetic declination in the time of the map drawing.

Re-actualizing to today's current magnetic declination or realigning to Polaris is the same user job. So, the accuracy of the plotter in ouitoo depends on this aspect. As an ultimate possibility, there will be the possibility to iterate by trial and error on the value of the "rotation angle" parameter based on a "in situ" track to get the correct match between the map and the user tracks.

Let us come back to an ideal situation in which, at home, we have enough information about the map. 

Information with the test cases maps:
* PEACE CHANT:

name of the file: ["peace-chant-400-9-20-2019.png"](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/peace-chant-400-9-20-2019.png)

information from the map: South Park blocks

A web search allows to find the location of this map (it's also in wikipedia) and to find a reference point.
[45°30′55″N 122°40′59″W] -> latitude=45.51529746170863°, longitude=-122.68305170761518°

However, it is not clear what point exactly these coordinates point to. In this case it is always possible to take a better relevant (a point that we see on the aerial photography for instance) reference.

So, the better reference is the second bottom left lamp post on the map:

coordinates: latitude=45.51544123899559°, longitude=-122.6834007995527°

Scale: 1/400 (according to the name of the map; 1:397.7 on the map);

Date: 9-20-2019

* UNION PLAZA:

name of the file: ["union-plaza-ocad-4000-04-09-2021.png"](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/union-plaza-ocad-4000-04-09-2021.png)

We find the following information:

Reference point (the center tooth of the dam, south end): latitude=40.81147001400959°, longitude=-96.68791604213915°  

Scale: 1/4000 (version 1/4000 because the format is a tabloid format 11" x 17" -information on the map-)

Date: 04-09-2021

* MEERGARTENWALD:

name of the file: ["meergartenwald 7-19 - typical 5k.png"](https://github.com/Frederic-jyrg/ouitoo/blob/main/info/meergartenwald%207-19%20-%20typical%205k.png)

Reference point: latitude=33.7828276802268°, longitude=-84.37675237148515°

Scale: 1:4000

Date: 2023

### Current Day Magnetic Declinations

* PEACE CHANT: latitude=45.51544123899559°, longitude=-122.6834007995527°;
<html>
<body>
<!--StartFragment-->
2024-12-15 | 14.72° E
<!--EndFragment-->
</body>
</html>

* UNION PLAZA: latitude=40.81147001400959°, longitude=-96.68791604213915°;
<html>
<body>
<!--StartFragment-->
2024-12-15 | 2.56° E
<!--EndFragment-->
</body>
</html>

* MEERGARTENWALD: latitude=33.7828276802268, longitude=-84.37675237148515; <html>
<html>
<body>
<!--StartFragment-->
2024-12-15 | 5.57° W
-- | --


<!--EndFragment-->
</body>
</html>

Source: https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml