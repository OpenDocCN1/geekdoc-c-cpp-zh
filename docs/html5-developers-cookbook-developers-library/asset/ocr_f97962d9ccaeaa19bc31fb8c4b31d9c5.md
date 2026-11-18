```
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
```

```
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

When the browser is authorized to retrieve your location, the browser will leverage WiFi and cellular network information if available to determine the location. This