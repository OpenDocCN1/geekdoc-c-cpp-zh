```
mapTypeId: google.maps.MapTypeId.ROADMAP
});
var map = new google.maps.Map(document.getElementById("geoForm"),
myOptions);
var initialLocation = new google.maps.LatLng(latitude, longitude);
var marker = new google.maps.Marker({
position: initialLocation,
map: map,
title: "Hello World!"
});
```

The final step is to center our map at the initial point, and we do this by calling map.setCenter with the LatLng object:

```
map.setCenter(initialLocation);
```

You can find a plethora of documentation about Google Maps' JavaScript API, version 3 in the online documentation.9

# A Final Word on Older Mobile Devices

While the W3C Geolocation API is well supported in current mobile device browsers, you may need to allow for older mobile devices and support all the Geolocation APIs available. If this is the case, you should take a look at the open-source library geo-location-javascript.10

# Offline Web Applications

The visitors to our websites are increasingly on the go. With many using mobile devices all the time, it's unwise to assume that our visitors will always have a live internet connection. Wouldn't it be nice for our visitors to browse our site or use our web application even if they're offline? Thankfully, we can cater for this with Offline Web Applications.