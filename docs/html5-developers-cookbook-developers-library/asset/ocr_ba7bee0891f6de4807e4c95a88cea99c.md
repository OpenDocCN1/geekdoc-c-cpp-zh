```
```javascript
// create our object instances
var geocoder     = new google.maps.Geocoder();
var infowindow   = new google.maps.InfoWindow();

// perform our geocoding
geocoder.geocode({'latlng': geoLatLng}, function(results, status) {
  if (status == google.maps.GeocoderStatus.OK) {
    // check if we received an address
    if (results[0]) {
      // create marker on map
      var marker = new google.maps.Marker({
        position: geoLatLng,
        map: map
      });

      // set the content to the address and open the window
      infowindow.setContent(results[0].formatted_address);
      infowindow.open(map, marker);
    } else {
      alert("Geocoder failed due to: " + status);
    }
  }
});

// calculate distance function
function calculateDistance(disLatLng) {
  // set up variables and objects for distance
  var conEarth = 3963.19; // ave. miles circumference
  var gmapsSpherLib = google.maps.geometry.spherical;

  // points of interest
  var NYCLatLng = new google.maps.LatLng(40.7141667,-74.0063889);
  var LDNLatLng = new google.maps.LatLng(51.5001524,-0.1262362);
  var SFOlatLng = new google.maps.LatLng(37.615223,-122.389979);

  // distance calculations
  var milesFromNYC =
    gmapsSpherLib.computeDistanceBetween(disLatLng, NYCLatLng, conEarth).
    toFixed(2);
  var distFromNYC =
    gmapsSpherLib.computeDistanceBetween(disLatLng, NYCLatLng, conEarth).
    toFixed(2);
  var milesFromSFO =
    gmapsSpherLib.computeDistanceBetween(disLatLng, SFOlatLng, conEarth).
    toFixed(2);
  var distFromSFO =
    gmapsSpherLib.computeDistanceBetween(disLatLng, SFOlatLng, conEarth).
    toFixed(2);
}
```
```