# Street specific queries


### Interested in time of arrival estimates or using speed in cost models?  Select the road segments that have maxspeed.

     
     SELECT * from planet_osm_roads where tags ? 'maxspeed';

### How much road length was edited in one month?

     SELECT sum(ST_Length(way))/1000 AS km_roads_07_2015 FROM planet_osm_roads where osm_timestamp >= '2015-07-01' and osm_timestamp < '2015-7-31'; 

### How much named road length was edited in one month?

     SELECT sum(ST_Length(way))/1000 AS km_roads_07_2015 FROM planet_osm_roads where name IS NOT Null AND (osm_timestamp >= '2015-07-01' and osm_timestamp < '2015-7-31'); 