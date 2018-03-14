These notes are pretty rough but illustrate the basics of making a 3D, extruded map using Mapbox Studio and Mapbox GL JS. 

The map we're going to make is very simple and doesn't necessarily represent actual data. It's just for demonstration purposes. 

The final product will look something like this: 

[[https://github.com/alastairotter/data-journalism-beginners/blob/master/Screen%20Shot%202018-03-14%20at%206.25.10%20PM.png]]

To make this map we need a couple of things: 
* A shapefile with the geographic information we want to visualise (in this case it's a shapefile with South Africa's provinces)
* A set of data. In this case the date is made up (more later)
* A basemap for our image

1. Open Mapbox.com/studio and in the Tilesets section, create a new tileset
2. Upload your shapefile/dataset
3. Then go into the Styles section and select/create a style for your map. 
4.  