```
#location {
    float:right;
}
.numDistance {
    text-align:right;
}
</style>
```

```
<script type="text/javascript">
<src="http://maps.google.com/maps/api/js?sensor=false&libraries=geometry">
</script>
</script>
```

```
// declare our variables
var watchID; // our watchposition process id
var map; // our map
var poly; // our polyline for marking our path
var lastLatLng; // the last lat and lng coordinate

// set constant for miles for computeDistanceBetween method
var comEarthMi = 3963.19;

// initialize our map
function initMap() {

// add the button listeners
var btnStartWatch = document.getElementById('startWatch');
var btnStopWatch = document.getElementById('stopWatch');
btnStartWatch.addEventListener('click', startWatch, false);
btnStopWatch.addEventListener('click', stopWatch, false);

// set initial position to new york and create map
lastLatLng = new google.maps.LatLng(40.7141667,-74.0063889); // new york
var myOptions = {
    zoom: 14,
    center: lastLatLng,
    mapTypeId: google.maps.MapTypeId.ROADMAP
}
map = new google.maps.Map(document.getElementById('mapCanvas'), myOptions);

// set our polyline for showing the path
var polyOptions = {
    strokeColor: '#00FF00',
    strokeOpacity: 1.0,
    strokeWeight: 3
}
}
```