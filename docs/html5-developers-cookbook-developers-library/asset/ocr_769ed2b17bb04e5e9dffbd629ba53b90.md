```
// set display with values
document.getElementById('divDistFromLDN').innerHTML = distFromLDN + ' mi.';
document.getElementById('divDistFromNYC').innerHTML = distFromNYC + ' mi.';
document.getElementById('divDistFromSFO').innerHTML = distFromSFO + ' mi.';
)
```

```
// error handler for getCurrentPosition
function geoErrorHandler(error) {
// initialize our error message
var errMessage = 'ERROR: ';

// based on the error code parameter set the message
switch(error.code) {
case error.PERMISSION_DENIED:
errMessage += 'User did not share geolocation data.';
break;
case error.POSITION_UNAVAILABLE:
errMessage += 'Could not detect current position.';
break;
case error.TIMEOUT:
errMessage += 'Retrieving position timed out.';
break;
default:
errMessage += 'Unknown error.';
break;
}
}
```

```
// display the error to the user
document.getElementById('geoStatus').innerHTML = errMessage;
}
```

```
// function to initialize call for position
function setLocation() {
var divStatus = document.getElementById('geoStatus');

// check for geolocation support
if (navigator.geolocation) {

// oldest allowed is 1 minute and timeout as 30 sec.
var posOptions = (maximumAge:60000,
timeout:30000);

// make asynchronous getCurrentPosition call
navigator.geolocation.getCurrentPosition(geoSuccess, geoErrorHandler,
posOptions);
}
```