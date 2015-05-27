# Working with OSM's hstore of key/values
The _tags_ field is an hstore containing key value pairs.  Need to extract information from this field?  Here are some queries:

### What keys are in the hstore?

     SELECT DISTINCT keys

     FROM (

	     select skeys(tags) as keys

	     FROM planet_osm_polygon order by keys

     ) as dt;


### How many keys does each record have in the hstore?

     SELECT tags,

	     array_length(akeys(tags),1) as num_keys

     FROM planet_osm_polygon order by num_keys;

### How many times is each key present?

     SELECT key, count(*) from (select (each(tags)) .key 
          
          FROM planet_osm_polygon) as stat group by key order by count desc, key;

### List all the values from a specific key

     SELECT DISTINCT

     svals(slice(tags,ARRAY['cuisine']))

     FROM planet_osm_polygon;
