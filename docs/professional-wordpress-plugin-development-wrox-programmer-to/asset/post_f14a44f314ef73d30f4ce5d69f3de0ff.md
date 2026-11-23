
In this section, you code a plugin to convert a plain text address (such as “111 River Street Hoboken, NJ 07030”) into a dynamically generated interactive Google map.

## Accessing the Google Geocoding API

The first step to convert an address into a map is to “geocode” this address. Geocoding is defined as the process of converting a standard address like “108 Ocean Ave. Amityville, NY 11701”) to geographic longitude and latitude coordinates (“40.6665060, -73.4147750”). These coordinates are used by the Google Maps API to locate specific positions on a map and to plot markers on a map based on the coordinates specified.

Currently the Google Geocoding API can return results in two formats: JSON or XML. In this example you use the JSON format and work with the techniques discussed in Chapter 9, “HTTP API,” about HTTP requests.

Google has made the process of interacting with its API simple. To retrieve coordinates you can request the following URL: http://maps.google.com/maps/api/geocode/$output?parameters where $output will be the format output (for instance “json”) and $parameter will be a query string of additional parameters to geocode.

You need to pass only two required parameters to this API: address or latlng and sensor:

- Because you don’t know the latitude and longitude coordinates, you use the address parameter. This parameter is the full, plain text address you want to geocode, in its URL encoded form.
- The sensor parameter indicates whether the request comes from a device with a location sensor (such as a smartphone). You set this variable to false.

You can easily test this by loading the geocoding API URL in any browser and populating the required parameters: http://maps.google.com/maps/api/geocode/json?address=1600+PennsylvaniaAve.+Washington,+DC&sensor=false.

As you can see, the JSON results returned contain the longitude and latitude coordinates of the address and additional data such as the ZIP code (which we didn’t send in the request).

Now write the function `boj_gmap_geocode()` that will geocode an address:

```php
<?php

// Geocode an address: return array of latitude & longitude
function boj_gmap_geocode( $address ) {
    // Make Google Geocoding URL
    $map_url = 'http://maps.google.com/maps/api/geocode/json?address=';
    $map_url .= urlencode( $address ).'&sensor=false';

    // Send GET request
    $request = wp_remote_get( $map_url );

    // Get the JSON object
    $json = wp_remote_retrieve_body( $request );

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
}
?>
```

This function sends a request to the Google Maps Geocoding API, and receives a JSON response which, when decoded, contains latitude and longitude. Test it to check the return value format:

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

For more details and explanation on the functions used in this function, refer to Chapter 9.

### Storing API Results

One important aspect of shortcodes is that they generate content dynamically each time. But that would not be efficient to issue an HTTP request to the Google Maps Geolocation API each time a post is displayed because it would slow down each page load.

As an alternative, when an address has been geolocated, you can store its coordinates in metadata attached to the post. This way, next time the same post displays, the latitude and longitude will be automatically fetched from the database with all other post metadata, thus saving one HTTP request.

> Post metadata, accessible in the WordPress write interface as “Custom Post Fields,” is fetched at the same time as the post data itself, so reading information stored there does not issue an extra SQL query. You learn more about post metadata in Chapter 11, “Extending Posts.”

Instead of getting coordinates from Google's API using the function `boj_gmap_geocode()`, you can use the proxy function `boj_gmap_get_coords()` that first checks for the information in the post metadata. If the information is missing, it will be fetched fresh from Google and then stored in the metadata for faster later reuse.

Following is your proxy function:

```php
<?php

// Convert a plain text address into latitude & longitude coordinates
// Retrieved from meta data if possible, or get fresh then cached otherwise
function boj_gmap_get_coords( $address = '111 River Street Hoboken, NJ' ) {

    // Current post id
    global $id;

    // Check if we already have this coordinates in the database
    $saved = get_post_meta( $id, 'boj_gmap_addresses' );
    foreach( (array)$saved as $saved ) {
        if( isset( $saved['address'] ) && $saved['address'] == $address ) {
            extract( $saved );
            return compact( 'lat', 'long' );
        }
    }

    // Coordinates not cached: let's fetch them from Google
    $coords = boj_gmap_geocode( $address );
    if( !$coords ) {
        return false;
    }

    // Cache result in a post meta data
    add_post_meta( $id, 'boj_gmap_addresses', array(
        'address' => $address,
        'lat' => $coords['lat'],
        'long' => $coords['long']
    ) );

    extract( $coords );
    return compact( 'lat', 'long' );
}
?>
```

Each time an address is geolocated for the first time, the `add_post_meta()` call inserts into the post metadata named 'boj_gmap_addresses' an array like the following:

```php
array(
    'address' => '108 Ocean Ave. Amityville, NY',
    'lat' => 40.666506,
    'long' => -73.414775
)
```

On the next page load, the coordinates should be found and retrieved from the post metadata.

## Accessing the Google Maps API

Now that you know how to convert an address into longitude and latitude coordinates using the Google Geocoding API, you can plot those coordinates on a Google Map using the Google Maps API.

### API Concepts

Interactive Google Maps are created using JavaScript that must be inserted in the page where you want the map to display. Before integrating it straight into your plugin, you learn how to embed such a map in an HTML page:

First, you need to insert the main script:

```html
<script type="text/javascript"
src="http://maps.google.com/maps/api/js?sensor=false">
```

Then, insert the map-specific JavaScript part, enclosed in its own function:

```javascript
function initialize_map() {
```

An object holds a new instance of a Google Map, with specific latitude and longitude parameters:

```javascript
var myLatlng = new google.maps.LatLng(45.124099, -123.113634);
```

Another object can define the map options: its zoom level, where it should be centered, and the map type (terrain, road, satellite, or hybrid):

```javascript
var myOptions = {
    zoom: 4,
    center: myLatlng,
    mapTypeId: google.maps.MapTypeId.SATELLITE
}
```

Now, you attach the map to an HTML object such as a <div>: here with attribute id "map_canvas":

```javascript
var map = new google.maps.Map( document.getElementById("map_canvas"), myOptions );
```

The following string holds a custom text that displays in the information window showing when clicking the marker on the map:

```javascript
var contentString = '<div id="content">'+'
    '<p><b>Firefox Crop Circle</b>: Somewhere in a field in Oregon'+'
    ', this 67 metre wide icon was created by the Oregon State University'+'
    'Linux Users Group to celebrate the launch of Firefox version 2</p>'+'
    '</div>';
```

This string is now attached to a new instance of the InfoWindow object:

```javascript
var infowindow = new google.maps.InfoWindow({
    content: contentString
});
```
