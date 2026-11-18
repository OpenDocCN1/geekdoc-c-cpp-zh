```
// error handler for geolocation watchposition
function errorCallback(error) {
    // initialize our error message
    var errMessage = 'ERROR : ';
    var divWatchStatus = document.getElementById('watchStatus');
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
    // update our status
    divWatchStatus.innerHTML = errMessage;
}
// button start watch handler
function startWatch() {
    var divWatchStatus = document.getElementById('watchStatus');
    // verify geolocation is available
    if (navigator.geolocation) {
        // make sure only one watch
        if (watchId == null) {
            // set our position options
            // maximum age 40 seconds
            // timeout of 20 seconds
            // enhanced accuracy on for mobile
            var posOptions = {maximumAge:40000,
                timeout:20000,
                enableHighAccuracy:true})
```