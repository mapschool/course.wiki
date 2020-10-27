# Mapbox Workshop

## Maps as a powerful storytelling medium [20min]

#### [The Two Americas Financing the Trump and Biden Campaigns - NYTimes](https://www.nytimes.com/interactive/2020/10/25/us/politics/trump-biden-campaign-donations.html)
The interactive map gives a comprehensive understanding of the geographical distribution of campaign funding


#### [Building electoral maps - Washington Post](https://blog.mapbox.com/washington-posts-electoral-maps-how-we-built-it-b311ccecfa75)
Technichal write up of how the team at Washington Post uses Mapbox to build their election maps


#### [Texas disenfranchises voters](https://blog.mapbox.com/texas-disenfranchises-voters-isochrone-analysis-shows-2million-votes-negatively-impacted-in-b9c015a0bef7)
Visualizing the story of how change in mail in ballot box locations in Texas negatively impacts  voters



#### [China Energy Map](https://www.bakerinstitute.org/chinas-energy-infrastructure/)
Detailed interactive map of China's energy infrastructure gives a good understanding of the economic centres and industry that power up one of the most powerful economies in the world.


#### [Snapchat Maps](https://map.snapchat.com)
Visualizing the life of everyday people


#### [Time to choose campaign - Conservation lands](https://www.conservationlands.org/time_to_choose#)
Raising awareness of threads to protected areas of USA


#### [Picture Book map style - Mapbox](https://blog.mapbox.com/the-story-of-picture-book-e0de74c107fa)
Crafting a fun base map style for a yound audience


#### [Map Quiz](https://planemad.github.io/map-quiz/)
A fun map quiz to identify countries of the world

## The art of maps: preparing a data source <> mapping data into a visual representation
Mapbox tools fits here -------------------------------------------^ when the data is ready to be visualized

- Mapbox spun off from Development Seed https://twitter.com/ericg/status/987381428877799424?s=20
- https://www.mapbox.com/


## Working with data [40min]

### 0. Basics of spatial data
- Coordinate reference system/measurement system: eg. WGS84 (EPSG:4326), Web Mercator (EPSG:5432)
- Coordinates: eg. longitude & latitude, x & y

### 1. Inspect and understand the data with https://kepler.gl/demo
- Upload geojson or csv
- Inspect data tables for available properties
- Add layer Choose a type of visualization bsed on data geometry: Polygon for area shapes, Point for point shapes
- Set the data source for the layer and map style


### 2. Edit the data with map https://mapshaper.org/
- See https://github.com/mbloch/mapshaper/wiki/Command-Reference

### 3. Style the data with [Mapbox Studio](https://studio.mapbox.com/)
- Create new map tileset from geojson, csv or shapefiles `tileset>new tileset`
- Create a new monochrome dark map style `styles>new style`
- Visualize the data based on a data field
  - Choropleths https://docs.mapbox.com/help/tutorials/choropleth-studio-gl-pt-1/
- https://docs.mapbox.com/help/tutorials/#map-design

### 4. Build a story 
- https://blog.mapbox.com/how-to-build-a-scrollytelling-map-ead6baf2cd1b

### 5. Customize with Mapbox GL JS
- https://docs.mapbox.com/mapbox-gl-js/example/
