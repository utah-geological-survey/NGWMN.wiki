
USGS NGWMN

Contacts for this project: Hopkins, Candice <chopkins@usgs.gov>   Paul Inkenbrandt <paulinkenbrandt@utah.gov>

USGS NGWMN requires Web Feature Services (WFS) so that they can return XML for their application.  
To host WFS on ArcGIS Server, the tables must be converted to point features (x,y data)
Our server is ArcGIS 10.9.1.  We may upgrade in the future, but for now, this server installation
has a bug.
The bug is that the server can't host WFS that are over 300,000 points. 

New waterlevel data requirements:
USGS NGWMN requires a daily average of the  water level data, they do not want hourly readings.
The daily average water level readings need to be a measure of depth below ground surface. Paul calculates this.
USGS NGWMN requires a quality field.  Paul calculated this field. It is a measure of the difference from the manual measurement (i.e. field measurement)
USGS NGWMN requires a USGS ID field or at least a cross-walk from Location ID to USGS ID.
USGS NGWMN requires a time zone field

USGS NGWMN requires a query by site id.  Our query was: 
https://webmaps.geology.utah.gov/arcgis/services/Groundwater/NGWMN_USGS_V2/MapServer/WFSServer?request=GetFeature&service=WFS&version=2.0.0&TypeName=Groundwater_NGWMN_USGS_V2:Snake_Valley_Water_Levels&FILTER=<Filter xmlns="http://www.opengis.net/ogc"><PropertyIsEqualTo><PropertyName>usgsid</PropertyName><Literal>385628114025703</Literal></PropertyIsEqualTo></Filter>

It is equivalent to:
https://webmaps.geology.utah.gov/arcgis/services/Groundwater/NGWMN_USGS_V2/MapServer/WFSServer?request=GetFeature&service=WFS&version=2.0.0&TypeName=Groundwater_NGWMN_USGS_V2:Snake_Valley_Water_Levels&FILTER= %3D%3CFilter%20xmlns%3D%22http%3A%2F%2Fwww.opengis.net%2Fogc%22%3E%3CPropertyIsEqualTo%3E%3CPropertyName%3Eusgsid%3C%2FPropertyName%3E%3CLiteral%3E385628114025703%3C%2FLiteral%3E%3C%2FPropertyIsEqualTo%3E%3C%2FFilter%3E

To publish the service
1. Take Paul's CSV of the data and display x,y (long, lat) values in NAD 1983
2. Project the x,y event data to NAD 1983 UTM 12 N (data management-project)
3. Import the new water level data into the groundwater SDE (postgres.geology.utah.gov 5432) 
4. Examine if the new water level points line up with the monitoring location points. Edit and move
the water level points to line up with the matching monitoring location (based on locationid or usgsid).  The points differ
in distance by 0.1-1m.  This may be an old measured gps problem or something else. Paul is going to look
into the geometry and figure out if the monitoring locations are in the right place, or if the newer lat,longs are
actually correct.
5. Navigate to the map at "\\168.180.168.181\geology\html\apps\ngwmn_usgs\NGWMN USGS Live 2019.mxd".
6. Add the new feature class from the SDE to the map - rename it Snake Valley Water Levels
7. Either create a new ArcGIS Server service or overwrite the Groundwater-USGS_NGWMN_V2 service (that service was published Dec2019)
8. Share as service on webmaps.geology.utah.gov. Make sure WFS is checked under Capabilities
9. Once the service is published, 
write a new query based on usgsid for the new service.  Make sure the query works. If querying a point
with a lot of data, the querying process can take upwards of 60 seconds.