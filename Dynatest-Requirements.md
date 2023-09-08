### Necessary Requirements
* Allow import/upload of sensor data with different data structures
* Interactive map with a base map (e.g., OpenStreetMap, ArcGIS, Google Maps Platform, MapBox, ...)
* Creation of map layers containing sensor data visualized as lines or points (depending on the nature of the sensor data)
* Georeferencing of the data displayed on the map
* Synchronous browsing of several data visualizations
     * E.g., if both the map and a graph is displayed then when click on a specific point on the graph the corresponding location on the map from where the observation was sampled should be highlighted
* Design and implementation of proper data loading techniques 
     * E.g., dynamic loading / lazy loading of imagery data or eager loading of metadata
* Configurable user interface
     * E.g., the user should be able to display a full-screen map or the map and a few graphs.
* Filtering of visualized data on multiple attributes (e.g., for a date range). 
* Navigation based on road names, road ID, address, etc. 
* User authentication based on Azure AD B2C

###  Possible additions (given in Dynatest pres.)
* Cloud storage integration with a per-customer separation of data. 
* Data-cleanup policies (automatic delete/archive data, avoid duplicate data, etc.) 
* Local data storage integration

