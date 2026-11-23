You can detect if the hashchange event is supported using the following code:

```
var isSupported = ("onhashchange" in window); //buggy
```

Internet Explorer 8 has a quirk where this code returns true even when running in Internet Explorer 7 document mode, even though it doesn't work. To get around this, use the following as a more bulletproof detection:

```
var isSupported = ("onhashchange" in window) && (document.documentMode === undefined || document.documentMode > 7);
```

# Device Events

With the introduction of smartphones and tablet devices came a new set of ways for users to interact with a browser. As such, a new class of events was invented. Device events allow you to determine how a device is being used. A new draft for device events was started in 2011 at the W3C (http://dev.w3.org/geo/api/spec-source-orientation.html) to cover the growing number of devices looking to implement device-related events. This section covers both the API defined in the draft and vendor-specific events.

# The orientationchange Event

Apple created the orientationchange event on mobile Safari so that developers could determine when the user switched the device from landscape to portrait mode. There is a window.orientation property on mobile Safari that contains one of three values: 0 for portrait mode, 90 for landscape mode when rotated to the left (the Home button on the right), and –90 for landscape mode when rotated to the right (the Home button on the left). The documentation also mentions a value of 180 if the device is upside down, but that configuration is not supported to date. Figure 13-10 illustrates the various values for window.orientation.

![](bbox=[0.1, 0.63, 0.65, 0.93])