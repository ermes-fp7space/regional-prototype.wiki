Welcome to the regional-prototype wiki!

# ChangeLog
An overview of new features and bugfixes of the project.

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
* Added menu to cover main RRS tasks as described in D4.3: monitoring, forecasting, alerting
* Monitoring task allows regional users to explore data products which are relevant in crop monitoring activities. 
* [Monitoring] Select one data product; Select one date, i.e. one individual raster file from the time-series collection; click on it to inspect raw value at pixel level; a temporal plot to show all values of the time-series collection at the selected pixel.
* Comparing task allows regional users to compare two raster images by splitting the screen in two panels. 
* [Comparing]: the raster file being visualize in the left pane, while a user can select a second raster file (first data product, then a specific date) to compare both images over the same area through a moveable vertical split
* Settings task: Common settings such as change base map, printing, and add vector layers 
* [Settings]: it allows users to select base maps layers (ESRI maps), and access to vector layers used in the regional case (grid reference, and municipalities). 
  
# Roadmap
This is pretty much a dump of an internal todo-list to where the project is heading. So just because a feature or bug isn't below doesn't mean it's not being worked on.

## Planned/prioritized features (in no particular order)

## Other features (in no particular order):

## Bugs (in no particular order)