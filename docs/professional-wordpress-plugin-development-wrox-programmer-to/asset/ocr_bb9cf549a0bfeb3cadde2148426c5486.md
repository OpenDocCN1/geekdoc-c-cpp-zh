```
```php
// Make sure the request was successful or return false
if( empty( $json ) )
	return false;

// Decode the JSON object
$json = json_decode( $json );

// Get coordinates
$lat = $json->results[0]->geometry->location->lat; //latitude
$long = $json->results[0]->geometry->location->lng; //longitude

// Return array of latitude & longitude
return compact( 'lat', 'long' );
?>
```
```

This function sends a request to the Google Maps Geocoding API, and receives a JSON response which, when decoded, contains latitude and longitude. Test it to check the return value format:

```
```php
<?php
$coords = boj_gmap_geocode( '108 Ocean Ave. Amityville, NY' );
var_dump( $coords );

/* Result:
array(2) {
  ["lat"]=> float(40.666506)
  ["long"]=> float(-73.414775)
}
*/
?>
```
```

For more details and explanation on the functions used in this function, refer to Chapter 9.

# ## Storing API Results

One important aspect of shortcodes is that they generate content dynamically each time. But that would not be efficient to issue an HTTP request to the Google Maps Geolocation API each time a post is displayed because it would slow down each page load.

As an alternative, when an address has been geolocated, you can store its coordinates in metadata attached to the post. This way, next time the same post displays, the latitude and longitude will be automatically fetched from the database with all other post metadata, thus saving one HTTP request.

> Post metadata, accessible in the WordPress write interface as “Custom Post Fields,” is fetched at the same time as the post data itself, so reading information stored there does not issue an extra SQL query. You learn more about post metadata in Chapter 11, “Extending Posts.”