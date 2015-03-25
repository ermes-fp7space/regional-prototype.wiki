Welcome to the regional-prototype wiki!

# ChangeLog
An overview of new features and bugfixes of the project.

## Version [2015-03-25]
* Improvements in data services
    * Set Rice map's color to yellow
    * Set transparency to administrative areas (only boundaries are visible)
    * Added a new Image Service to serve high-resolution data (EP_L3_Seasonal_Patterns)
* Map option improvements:
    * Set default basemap to hybrid
    * Added zooming buttons to map
    * Added scale bar to map
* Changed labels:
    * Select Mosaic -> ERMES product
    * Select Raster -> Date 
    * settings -> Map Settings
    * Comparison -> Product Comparison
    * Monitoring -> Crop Monitoring
* Graphs improvements:
    * Set line visualization to risk map plot
    * Change colour of the selected point in the plot to distinguish it from the rest
    * Added axes titles 
    * Fixed: Graph disappears when data product changes
    * Added close button on the graph panel to let users explicitly close the graph
* Added info panels to show which selection (data product & date) is currently being visualized. When two products are compared, there are two info panels for each window.  
* When a data product is selected, the first item in the list is automatically visualized on the map 
* Added option to clear layers 
* Visualize high-resolution image at parcel scale for demonstration purpose

## Version [2015-03-20]
* [JSAPI version 3.12](http://js.arcgis.com/3.12) and [Dojo 1.10.2](https://github.com/dojo/dojo/tree/1.10.2).
* Load configuration file in JSON (user's profile) when application starts. this file specifies map options (base map, operational layers) list of services for delivering data products and vector data, list of widgets, etc.
* [Web service directory](http://ermes.dlsi.uji.es:6080/arcgis/rest/services). Follow *prototype* folder to find services being used by the current prototype
* Set up and deployment of a set of Image Services to deliver time series raster files grouped by data products and year: 
    * Italy NDVI 2014 (EI_R1)
    * Italy Rice Map 2014 (EP_R1)
    * Italy Phenology 2014 - all (EP_R2)
    * Italy LA 2013/2014 - VGT (EP_R3)
    * Italy Risk Biotic (EI_R3) 
* A Map Service with tow layers to deliver ancillary vector data:
    * Italy administrative units
    * Reference grid
* Support for map overlays
* Added main menu to cover key tasks for RRS as described in D4.3 (monitoring, forecasting, alerting). Focus on monitoring.
* Monitoring task allows regional users to explore data products which are relevant in crop monitoring activities. 
    * Select one data product; 
    * Select one date, i.e. one individual raster file from the time-series collection; 
    * Click on it to inspect raw value at pixel level; 
    * Build a temporal plot to show all values of the time-series collection for the selected pixel.
* Comparing task allows regional users to compare two raster images by splitting the screen in two panels. 
    * By default, the raster file being currently visualized is placed in the right pane;
    * A second raster file is selected (first data product, then a specific date) and placed in the left panel;
    * Both images, that cover the same area, are compared through a moveable vertical split.
* Settings task: Common settings such as change base map, printing, and add vector layers 
    * Select base maps layers (ESRI maps); 
    * Access to vector layers used in the regional case (grid reference, and municipalities). 
  
# Roadmap
This is pretty much a dump of an internal todo-list to where the project is heading. So just because a feature or bug isn't below doesn't mean it's not being worked on.

## Planned/prioritized features (in no particular order)

## Other features (in no particular order):

## Bugs (in no particular order)