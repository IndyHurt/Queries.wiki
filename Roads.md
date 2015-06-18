# Street specific queries
### Interested in time of arrival estimates or using speed in cost models?  Select the road segments that have maxspeed

     SELECT * from planet_osm_line where tags ? 'maxspeed' order by tags;
     SELECT * from planet_osm_roads where tags ? 'maxspeed' order by tags;