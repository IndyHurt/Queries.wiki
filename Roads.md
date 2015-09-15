# Street specific queries


### Interested in time of arrival estimates or using speed in cost models?  Select the road segments that have maxspeed.

     
     SELECT * from planet_osm_line where tags ? 'maxspeed';

### What is the total road length of new road edits in one year?

     SELECT sum(ST_Length(way))/1000 AS km_new_roads_2014 FROM planet_osm_line where highway in ('motorway', 'motorway_link', 'trunk', 'trunk_link', 'primary', 'primary_link', 'secondary', 'secondary_link', 'residential', 'residential_link', 'service', 'tertiary', 'tertiary_link', 'road', 'track', 'unclassified', 'living_street') and (osm_timestamp >= '2014-01-01' and osm_timestamp < '2014-12-31') and osm_version = '1';  

### What is the total road length of edits to existing roads in one year? 

     SELECT sum(ST_Length(way))/1000 AS km_new_roads_2014 FROM planet_osm_line where highway in ('motorway', 'motorway_link', 'trunk', 'trunk_link', 'primary', 'primary_link', 'secondary', 'secondary_link', 'residential', 'residential_link', 'service', 'tertiary', 'tertiary_link', 'road', 'track', 'unclassified', 'living_street') and (osm_timestamp >= '2014-01-01' and osm_timestamp < '2014-12-31') and osm_version > '1';  


* osm_version must be stored as an integer to use >.  This is accomplished with an edit to default.style 