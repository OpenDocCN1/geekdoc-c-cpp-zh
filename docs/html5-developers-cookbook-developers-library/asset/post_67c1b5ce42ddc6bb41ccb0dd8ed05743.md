
3. Add the geoSuccess function that will handle the successful callback from the getCurrentPosition request.

4. Add a second div (called myLocation) to the HTML in which you will display the returned position information from the getCurrentPosition.

## Listing 10.1 getCurrentPosition to Find Browser Location

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>10.1 Find Me</title>
<script>
// Initialize the page with other event listeners
function init() {
	var btnFindMe = document.getElementById('findMe');
	btnFindMe.addEventListener('click', findMe, false);
}

// success callback for getCurrentPosition
function geoSuccess(position) {
	// grab the position DOMTimeStamp for display
	var dateDisplay = new Date(position.timestamp);

	// get reference to result div
	var myLocationDiv = document.getElementById('myLocation');

	// display the coords and timestamp object fields
	myLocationDiv.innerHTML = 'Lat: ' + position.coords.latitude + '<br>' +
		'Lng: ' + position.coords.longitude + '<br>' +
		'Accuracy: ' + position.coords.accuracy + '<br>' +
		'Altitude (opt): ' + position.coords.altitude + '<br>' +
		'Alt. Accuracy (opt): ' + position.coords.altitudeAccuracy + '<br>' +
		'Heading (opt): ' + position.coords.heading + '<br>' +
		'Speed (opt): ' + position.coords.speed + '<br>' +
		'Position DOMTimeStamp: ' + position.timestamp + '<br>' +
		'Time Date Stamp: ' + dateDisplay.toLocaleString();
}

// function called from button click to find position
function findMe() {
	var myLocationDiv = document.getElementById('myLocation');

	// check for geolocation support
	if (navigator.geolocation) {
	  // make asynchronous getCurrentPosition call
	  navigator.geolocation.getCurrentPosition(geoSuccess);
	  myLocationDiv.innerHTML = 'Retrieving your location.';
	}
	else {
	  // geolocation not supported
	  myLocationDiv.innerHTML = 'Geolocation API Not Supported';
	}
}

// Initialize the page on load
window.addEventListener('load',init,false);
</script>
</head>
<body>
<div id="btmFindMe">
<button id="findMe">Find Me</button>
</div>
<div id="myLocation"></div>
</body>
</html>
```

When you click the Find Me button, the findMe() function will be called. The first step in this function is to check whether the browser you are using supports the Geolocation API. This check is done by using the following code:

```
if (navigator.geolocation) {
```

If the navigator geolocation object is available, then you can perform the getCurrentPosition; otherwise, you handle the lack of support of the API by displaying an appropriate message that the API is not supported. Upon successfully verifying the availability of the API, the getCurrentPosition method is called with the callback function name of geoSuccess. This will be the function performed when the getCurrentPosition completes.

When the getCurrentPosition method is called, the very first action that the browser will perform is to verify that the user has authorized the browser to provide this information to the page or prompt the user to do so. Depending on the browser being used, the message and options may be slightly different. For example, in Firefox, an authorization panel drops down from the top of the browser, allowing the user to share their location or not share and remember the selection for the site. In Safari, a dialog will appear that will confirm with the user to allow, disallow, and allow for the next 24 hours.

When the browser is authorized to retrieve your location, the browser will leverage WiFi and cellular network information if available to determine the location. This information will be passed to the success callback function as a position object. The position object holds properties of the location including the latitude and longitude (see Table 10.2).

| Object | Property | Type | Purpose |
| :--- | :--- | :--- | :--- |
| coords | latitude | double | Latitude coordinate of the position |
| | longitude | double | Longitude coordinate of the position |
| | accuracy | double | Accuracy of the latitude and longitude values in meters |
| | altitude | double | (Optional) Altitude value if available |
| | altitudeAccuracy | double | (Optional) Accuracy of the altitude value |
| | heading | double | (Optional) Heading direction from north in degrees if available |
| | speed | double | (Optional) Speed if available |
| timestamp | | DOMTimeStamp | The current and local time and date |

The position object data is divided into the coords object and a timestamp, in DOMTimeStamp format. Inside the geoSuccess function you can now display the various properties of the coords object, referencing each through the position root object. For example, to retrieve the latitude of the position, you use position.coords.latitude. Each browser will handle the optional fields differently; Figure 10.1 shows the output from Chrome 14.

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_266_0.png)

Figure 10.1 Your location revealed in Chrome 14.

## Location Privacy

Knowing the location of a browser, and thus the location of the person viewing the browser, can be considered to be private information. The method for allowing users to share their private location information is through an authorization action, as you saw in this first recipe. Until the user either allows or denies access to the location, the getCurrentPosition API call will be on hold. This is a key reason that this class is performed via an asynchronous method so that the rest of the page does not “block” waiting for the user authorization or reply.

You may be wondering at this point what happens if the user does not provide authorization for the information or the location information times out. This is where the error handler parameter of the getCurrentPosition comes into play and what you will look at in the next recipe.

## Tip

As you use the Geolocation API, you may find that in some instances your page produces no result or returns a timeout error (as you will see in the next recipe). This will typically result from an error being present in your code in one of your callback functions. Since the position methods are asynchronous, these errors may or may not bubble up to your browser window based on the browser you are viewing. It can be helpful to use console.log() debugging in your callback functions to identify the issue.

## INTERMEDIATE RECIPE: Mapping a Location with getCurrentPosition

In this recipe, you will use the getCurrentPosition method to retrieve the location of the browser and map it on a Google map on the page. You will include in the recipe an error handler in case an error is returned from the getCurrentPosition method (which will cause to happen as soon as you have the page working correctly).

Similar to the prior recipe, when the page loads, the user can click the Map Me button that will trigger the getCurrentPosition method. Once you receive the call, you will then use the latitude and longitude coordinates to create an instance of a Google map with a marker and an info window for the coordinates and city and state. The city and state comes from the Mozilla address object and will not be available in other browsers. If you want to show the corresponding physical address in other browsers, then you will need to use reverse geocoding, which you will see in another recipe in this chapter.

- 1. Leverage the previous recipe, and change the button to Map Me and the function called to mapMe.

- 2. Include the Google Maps JavaScript API V3 Overlay script tag (note that with V3 of the Google Maps kit, you no longer need a developer key):

```
<script src="http://maps.google.com/maps/api/js?sensor=false">
```

- 3. Modify the getCurrentPosition request to add the error handler function:
navigator.geolocation.getCurrentPosition(geoSuccess, geoErrorHandler);

- 4. Add the geoErrorHandler function geoErrorHandler(error), which will handle any errors that are returned by the getCurrentPosition request.

- 5. Update the HTML body div sections to mirror those in Listing 10.2 to have a container including a mapCanvas, the map button, and myLocation.

## Listing 10.2 Using getCurrentPosition to Map a Location

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>10.2 Map Me With Error Handling</title>
<style>
#container {
width:500px;
}

#mapCanvas {
width:500px;
height:300px;
border-style:solid;
border-width:2px;
margin: 22px 0;
}

#btnMapMe {
float:left;
}

#myLocation {
float:right;
}
</style>
<script src="http://maps.google.com/maps/api/js?sensor=false"></script>
<script>
// Initialize the page
function init() {
// Add the button click listener
var btnMapMe = document.getElementById('mapMe');
btnMapMe.addEventListener('click', mapMe, false);
}
```
