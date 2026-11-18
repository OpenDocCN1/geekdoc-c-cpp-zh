```
// start our watch
watchId = navigator.geolocation.watchPosition(successCallback,
    errorCallback,
    posOptions);

// update our status
divWatchStatus.innerHTML = 'Watching Location ('+watchId+')';
})
```

```
} else {
// update status that geolocation is not available
divWatchStatus.innerHTML = 'Geolocation Not Supported';
}
```

```
// button stop watch handler
function stopWatch() {
// verify that we have a watch currently on
if (watchId !== null) {
// clear our watch
navigator.geolocation.clearWatch(watchId);

// set the watchId flag to null
watchId = null;

// update our status
document.getElementById('watchStatus').innerHTML = 'Off';
}
}
```

```
// Initialize the page
window.addEventListener('load',initMap,false);
```

```
</script>
</head>
<body>
<div id="container">
<div id="mapCanvas"></div>
<div id="btnMap">
<button id="startWatch">Watch>Start Watch</button>
<button id="stopWatch">Stop Watch</button>
</div>
<div id="location">
<table id="status">
<tr>
<td>Latitude:</td>
```