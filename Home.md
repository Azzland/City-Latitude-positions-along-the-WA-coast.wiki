![](https://github.com/Azzland/City-Latitude-positions-along-the-WA-coast/blob/main/1622202707865_Cities_Lat_WA.png)

This is a map I created on QGIS. It compares the latitudinal locations for a selection of places in the Southern Hemisphere to positions on the Western Australian coast. 

I looked up the latitude/longitude coordinates for the places and stored them in a CSV file. 

I downloaded a geojson file for the borders of all Australian states from www.data.gov.au. This file is in my repository but I must stress it's not mine and may need to be removed!

I built and compiled a python code from scratch which takes both the CSV and geojson as input files. The latitude positions of each place from the CSV file are matched with the approximate longitude location where it is on the western coast of Australia by comparing latitudes with the geojson latitudes. Mathematical calculations (Pythagoras) to find an approx longitude are used when no direct match is found from the geojson latitudes. 

An arbitrary longitude position west of all the WA coast was chosen and this along with the approximate longitude position on the coast for the latitude is used to create a linestring to represent that place. These linestrings are written and saved into a linestring geojson.

This linestring geojson and Australian states geojson were added to the QGIS GUI and mapped. Only the WA state is visible and linestring geojson was edited to remove  any places below or above all the WA coast and a few other places due to overlap. The resulting map was exported into an image. 
