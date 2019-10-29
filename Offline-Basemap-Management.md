## General Infrastructure

Offline basemaps rely on existing mapping infrastructure to support a fully offline and configurable mapping environment.  The system is designed to work with free extracts from Open Street Map.  This has many benefits including a consistent free source of constantly updating global data.  

1.  Data extracts of .pbf format can be placed in a system directory allowing for the ability to distribute data without the need for internet (i.e. memory sticks). 
2.  Data (.pbf) is extracted from the system directory using osm2pgsql.
3.  Data is stored in a dedicated OSM [PostgreSQL](/wiki/show/MDSS/PostgreSQL) database on the local deployment system.  Since a system only supports one [GeoPrism](/wiki/show/MDSS/GeoPrism) instance there is also only one offline basemap instance for a system that is shared accross all applications on that system.
4.  The basemap is constructed of [GeoServer](/wiki/show/MDSS/GeoServer) services including multiple layers that are packaged into a layer group.  
5.  The basemap service utilizes a hybrid WMS / Tile Cache mechanism to optimize performance while minimizing disk usage and upfront computing times. This means that when the basemap is updated the tile cache is generated based off of usage by users. Tiles will be generated for areas users actually view.  The tile cache has a default disk usage limit of 250 mb.  [GeoServer](/wiki/show/MDSS/GeoServer) will remove cache tiles automatically by removing the least frequently used tiles first. 
6.  Styling of the basemap is handled by SLD's which can be updated by an administrator.
7.  The basemap is exposed as a new basemap option on Kaleidoscopes under the basemaps dropdown.

## Minimum Requirements

Basic [GeoServer](/wiki/show/MDSS/GeoServer) defaults are deployed to support moderate basemap rendering.  This is generally defined as 1 - 5 countries or around 100 mb of raw .pbf data.  With this in mind [GeoServer](/wiki/show/MDSS/GeoServer) will utilize the following resources for basemap purposes.

1.  Up to 250 mb of disk space for tile cache storage.
2.  Up to 750 mb of memory for WMS rendering.  This is TEMPORARY memory usage that is mainly used during cache creation when a basemap is updated.  This memory usage significantly decreases after the first couple users use the map. 

At this point we do not think a system deploying offline basemaps need to increase existing minimum memory requirements of 4 gb since this is temporary short term usage.  However, if a demand to upload large amounts of data come up the system will need further configuration.  See configuration guidelines below for more info.  

## Performance Considerations

-- See Minimum Requirement above for reference information.  

### Data Uploading

Uploading data is fairly resource intensive but will likely occur infrequently.  In general an administator should plan on uploads taking around 10 minutes however most will take much less.  Testing showed consistent results of around 4-5 minutes uploading about 50 mb of raw .pbf data.  

### Map Rendering

Map rendering should be very performant compared to online maps because data is being transmitted from a local system rather than over the internet.  The majority of rendering resources will be used immediately after a basemap update or server restart.  There are two times where rendering is most intensive.

1.  After the basemap data is updated. 
2.  On server restart.  The tile cache is removed on server restart to allow for easy updates of style files.  A server restart does not re-upload data but does remove the tile cache to ensure a fresh rendering of tiles if new style files are added.

### Basic Usage

Basic usage (users viewing the map) typically does not need much resources other than if a basemap cache has recently been removed and is being re-generated based on user activity.  That said, this tends to be relatively mild computation and so is less of a concern than rebuilding new basemap data.  See the Map Rendering section above for more relevant details.   

## Configuring The System For Large Offline Basemaps

The default configuration of [GeoServer](/wiki/show/MDSS/GeoServer) is considered adequate for data uploads for the basic requirements listed above.  However, if an administrator wants to try and push the system there are various ways to modify the system to support larger data sets.  

### [GeoServer](/wiki/show/MDSS/GeoServer) Memory

This is likely the largest factor in supporting larger basemap data sets (continental scale or larger).  Rendering and creating cached tiles for a huge amount of data requires a lot of computational power.  Luckily [GeoServer](/wiki/show/MDSS/GeoServer) is highly configurable with some caveats.   

Before updating [GeoServer](/wiki/show/MDSS/GeoServer) settings you must be aware that:

1.  [GeoServer](/wiki/show/MDSS/GeoServer) is redeployed during a software patch/update therefore returning [GeoServer](/wiki/show/MDSS/GeoServer) back to it's default state before any settings where ever manually modified by a DDMS admin. 
2.  [GeoServer](/wiki/show/MDSS/GeoServer) runs within the Tomcat container therefore resource utilization must be set with consideration with the configuration of Tomcat.  For example, you can't give [GeoServer](/wiki/show/MDSS/GeoServer) more memory than the Tomcat container has available for webapps.

With those caveats in mind, [GeoServer](/wiki/show/MDSS/GeoServer) has a web administration interface for managing [GeoServer](/wiki/show/MDSS/GeoServer).  There are many ways to modify [GeoServer](/wiki/show/MDSS/GeoServer) which collectively are beyond the scope of this documentation.  See the official [GeoServer](/wiki/show/MDSS/GeoServer) docs for more complete information.  However, the most important settings to consider are the memory settings for WMS rendering and the amount of disk space available for tile caches. 

1.  Login to the [GeoServer](/wiki/show/MDSS/GeoServer) admin GUI by navigating to http://<root url>/<app name>/<geoserver name> (i.e. http://localhost:8080/DDMS/geoserver-2.9.1). 
2.  Login with administrator credentials.  The same administrator login can be used that is used for the main DDMS system.
3.  Navigate to WMS settings and adjust the 'Max rendering memory' setting to a level suitable for the memory available within the Tomcat container.  Bear in mind large dedicated [GeoServer](/wiki/show/MDSS/GeoServer) deployments might utilze GB's of memory which may not be practical for a standard DDMS deployment.
4.  Navigate to 'Disk Quota' settings.  Adjust the maximum disk utilization allowed for the tile cache.  This doesn't have to be tremendously high because the cache will be kept the most fresh for geographic areas that are most visited.

### Data (.pbf) Upload Speed

Data upload performance is largely influenced by the configuration of the [PostgreSQL](/wiki/show/MDSS/PostgreSQL) system, the general server/computer environment, and the number of processes utilized for upload.  This documentation will not cover configuration of [PostgreSQL](/wiki/show/MDSS/PostgreSQL) or the server/computer environment as the considerations are large in scope.  However, the ability to utilize more processes for upload is possible by modifying [GeoServer](/wiki/show/MDSS/GeoServer).properties.  By default the system is configured to utilize 4 processors however this number could be increased or decreased by an administrator to take better advantage of computing resources.  

## Updating Basemap Data

Basic instructions for updating basemap data are outlined on the Offline Basemap Management page of the application so these instructions will strive to offer a more in depth description of what is going on behind the GUI.

1.  Extracting data from Open Street Map is easiest through Geofabrik ([http://download.geofabrik.de/](http://download.geofabrik.de/)). These extracts are provided with nightly updates for free in multiple formats.
    *   For this application you must download .pbf files which are a highly compressed protobuffer format.
    *   It's best to download smaller areas (countries) to ensure sufficient rendering and storage for the system.  
    *   Initial tests determined extracts of one or more files totalling around 100 mb in .pbf format to be uploaded and rendered with good performance when [GeoServer](/wiki/show/MDSS/GeoServer) is configured for 750 mb of max rendering memory.
2.  The 'basemaps' directory is where extract data (.pbf files) are placed and is located in the root directory of the deployment (i.e. C:\MDSS\basemaps).  All the files in this directory will be available to all applications on the system.  Administrators must place extract files (.pbf) in this directory in order to make them available for building basemaps through the Offline Basemap Management administration page.
3.  When administrators go to the Basemap Management administration page a list of extract files will render with associated checkboxes.  Admins can then select one or more of the checkboxes. Upon submitting the selection the entire contents of the basemap data tables in the basemap database will be removed and replaced with the new selection. This process may take several minutes to complete depending on the amount of data being uploaded.
4.  All basemap data is stored in a dedicated database separate from the main application data.  Table schemas are defined by to osm2pgsql utility used to extract the data from the extract files and are comprised of four main tables with a couple other supporting tables used by osm2pgsql for managing uploads.  Primary data is stored in [PostgreSQL](/wiki/show/MDSS/PostgreSQL) hstore data types which allow for fast retrieval no-sql like behavior.  
5.  After data is successfully loaded into the OSM database geoserver services are created for each of the primary tables with the associated styles (.sld) applied to each layer. All the layers are then grouped into a [GeoServer](/wiki/show/MDSS/GeoServer) layer group. This layer group is ultimately the basemap service being exposed to the system through standard map server endpoints.
6.  Request to the [GeoServer](/wiki/show/MDSS/GeoServer) basemap layer group service endpoint can be made in two ways.  One is a standard WMS and the other utilizes [GeoWebCache](/wiki/show/MDSS/GeoWebCache) which is a tile cache service embeded within [GeoServer](/wiki/show/MDSS/GeoServer).  This integration utilizes the [GeoWebCache](/wiki/show/MDSS/GeoWebCache) service to optimize performance of the basemap given that the data will not change very often.  As a result, when a new basemap is created the tile cache will be generated on the fly as users zoom around the map.  Once the cache is created consumption of the map service will be really fast and require minimal computational power compared to plain WMS which has to render data on the fly.
    *   The tile cache will be located in the default [GeoWebCache](/wiki/show/MDSS/GeoWebCache) directory (<tomcat root>/webapps/geoserver-2.9.1/data/gwc). You can view this cache manually by navigating to this directory where you should find a directory named as <osm workspace>_osm_basic (i.e. OSM_osm_basic).  [GeoServer](/wiki/show/MDSS/GeoServer) and [GeoWebCache](/wiki/show/MDSS/GeoWebCache) manage the size and life cycle of this cache. The default is set to allow a max cache size which can be configured.
    *   In some environments the setting for placing the [GeoWebCache](/wiki/show/MDSS/GeoWebCache) into the default gwc directory doesn't register correctly. As a result the cache directly will be placed in <tomcat root>/temp.  If you are trying to locate the cache directory visit the embeded [GeoWebCache](/wiki/show/MDSS/GeoWebCache) management page (a link on the top of the Caching Default page of the [GeoServer](/wiki/show/MDSS/GeoServer) Adminstration interface.

## Troubleshooting Issues

### Basemaps not rendering at lower zoom levels

Possible Reasons:

1.  [GeoServer](/wiki/show/MDSS/GeoServer) running out of memory trying to render larger data sets.
2.  The [GeoWebCache](/wiki/show/MDSS/GeoWebCache) directory not properly set to a writable location with sufficient disk space.

### Basemaps not rendering at all

Possible Reasons:

1.  [GeoServer](/wiki/show/MDSS/GeoServer) running out of memory trying to render larger data sets.
2.  OSM extract data not uploading correctly.