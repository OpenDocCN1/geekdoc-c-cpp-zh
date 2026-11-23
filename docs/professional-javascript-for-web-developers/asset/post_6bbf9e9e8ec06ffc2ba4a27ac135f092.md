
You can detect if the hashchange event is supported using the following code:

```
var isSupported = ("onhashchange" in window); //buggy
```

Internet Explorer 8 has a quirk where this code returns true even when running in Internet Explorer 7 document mode, even though it doesn't work. To get around this, use the following as a more bulletproof detection:

```
var isSupported = ("onhashchange" in window) && (document.documentMode === undefined || document.documentMode > 7);
```

## Device Events

With the introduction of smartphones and tablet devices came a new set of ways for users to interact with a browser. As such, a new class of events was invented. Device events allow you to determine how a device is being used. A new draft for device events was started in 2011 at the W3C (http://dev.w3.org/geo/api/spec-source-orientation.html) to cover the growing number of devices looking to implement device-related events. This section covers both the API defined in the draft and vendor-specific events.

## The orientationchange Event

Apple created the orientationchange event on mobile Safari so that developers could determine when the user switched the device from landscape to portrait mode. There is a window.orientation property on mobile Safari that contains one of three values: 0 for portrait mode, 90 for landscape mode when rotated to the left (the Home button on the right), and -90 for landscape mode when rotated to the right (the Home button on the left). The documentation also mentions a value of 180 if the device is upside down, but that configuration is not supported to date. Figure 13-10 illustrates the various values for window.orientation.

![](img/aa3758c8bb399783ef1ddf650540c2c3_531_0.png)

Whenever the user changes from one mode to another, the orientationchange event fires. The event object doesn't contain any useful information, since the only relevant information is accessible via window.orientation. Typical usage of this event is as follows:

```
EventUtil.addHandler(window, "load", function(event){
    var div = document.getElementById("myDiv");
    div.innerHTML = "Current orientation is " + window.orientation;
});
EventUtil.addHandler(window, "orientationchange", function(event){
    div.innerHTML = "Current orientation is " + window.orientation;
});
```

OrientationChangeExample01.htm

In this example, the initial orientation is displayed when the load event fires. Then, the event handler for orientationchange is assigned. Whenever the event fires, the message on the page is updated to indicate the new orientation.

All iOS devices support both the orientationchange event and the window.orientation property.

> Since orientationchange is considered a window event, you can also assign an event handler by adding the onorientationchange attribute to the <body> element.

## The MozOrientation Event

Firefox 3.6 introduced a new event called MozOrientation to detect device orientation. (The prefix Moz indicates that it's a vendor-specific event instead of a standard event.) This event fires periodically as the device accelerometer detects changes in how the device is oriented. Note that this is different from orientationchange in iOS, which provides only one dimension of movement. The MozOrientation event fires on the window object and so can be handled with the following code:

```
EventUtil.addHandler(window, "MozOrientation", function(event){
    //respond to event
});
```

The event object has three properties with accelerometer data: x, y, and z. Each value is a number between 1 and -1 and represents a different axis. When at rest, x is 0, y is 0, and z is 1 (indicating the device is upright). Tilting to the right decreases the value of x, while tilting to the left increases the value. Likewise, tilting away from you decreases the value of y, while tilting toward you (as if to read a paper) increases it. The z value is the vertical acceleration, and so is 1 at rest, and decreases when the device is in motion. (It would be 0 with no gravity.) Here's a simple example that outputs the three values:

```
EventUtil.addHandler(window, "MozOrientation", function(event){
    var output = document.getElementById("output");
    output.innerHTML = "X=" + event.x + ", Y=" + event.y + ", Z=" + event.z +
        "<br>";
});
```

The MozOrientation event is supported only on devices with accelerometers, including Macbook laptops, Lenovo Thinkpad laptops, and both Windows Mobile and Android devices. It should be noted that this is an experimental API and may or may not change in the future. (It is likely that it may be superseded by another event.)

## The deviceorientation Event

The deviceorientation event is defined in the DeviceOrientation Event specification and is similar in nature to the MozOrientation event. The event is fired on window when accelerometer information is available and changes and, as such, has the same support limitations as MozOrientation. Keep in mind that the purpose of deviceorientation is to inform you of how the device is oriented in space and not of movement.

A device is said to exist in three-dimensional space along a x-axis, a y-axis, and a z-axis. These all start at zero when the device is at rest on a horizontal surface. The x-axis goes from the left of the device to the right, the y-axis goes from the bottom of the device to the top, and the z-axis goes from the back of the device to the front (see Figure 13-11).

![](img/aa3758c8bb399783ef1ddf650540c2c3_533_0.png)

FIGURE 13-11

When deviceorientation fires, it returns information about how the values of each axis have changed relative to the device at rest.

The event object has five properties:

- alpha — The difference in y-axis degrees as you rotate around the z-axis (side-to-side tilt); a floating point number between 0 and 360.
- beta — The difference in z-axis degrees as you rotate around the x-axis (front-to-back tilt); a floating point number between -180 and 180.
- gamma — The difference in the z-axis degrees as you rotate around the y-axis (twisting tilt); a floating point number between -90 and 90.
- absolute — A Boolean value indicating if the device is returning absolute values or not.
- compassCalibrated — A Boolean value indicating if the device’s compass is properly calibrated or not.

Figure 13-12 shows how the values of alpha, beta, and gamma are calculated.

![](img/aa3758c8bb399783ef1ddf650540c2c3_534_0.png)

FIGURE 13-12

Here's a simple example that outputs the values for alpha, beta, and gamma:

```
EventUtil.addHandler(window, "deviceorientation", function(event) {
    var output = document.getElementById("output");
    output.innerHTML = "Alpha=" + event.alpha +
        ", Beta=" + event.beta +
        ", Gamma=" + event.gamma + "<br>";
});
```

DeviceOrientationEventExample01.htm

You can use this information to rearrange or otherwise alter elements on the screen in reaction to the device changing its orientation. For example, this code rotates an element in reaction to the device orientation:

```
EventUtil.addHandler(window, "deviceorientation", function(event) {
    var arrow = document.getElementById("arrow");
    arrow.style.webkitTransform = "rotate(" + Math.round(event.alpha) + "deg)";
});
```

DeviceOrientationEventExample01.htm

This example works only on mobile WebKit browsers because of the use of the proprietary `webkitTransform` property (the temporary version of the CSS standard `transform` property). The element “arrow” is rotated along with the value of `event.alpha`, giving it a compass-like feel. The CSS3 rotation transformation is used with a rounded version of the value to ensure smoothness.

As of 2011, Safari for iOS 4.2+, Chrome, and WebKit for Android are the only implementations of the `deviceorientation` event.

## The devicemotion Event

The DeviceOrientation Event specification also includes a `devicemotion` event. This event is designed to inform you when the device is actually moving, not just when it has changed orientation. For instance, `devicemotion` is useful to determine that the device is falling or is being held by someone who is walking.

When the `devicemotion` event fires, the `event` object contains the following additional properties:

- `acceleration` — An object containing `x`, `y`, and `z` properties that tells you the acceleration in each dimension without considering gravity.
- `accelerationIncludingGravity` — An object containing `x`, `y`, and `z` properties that tells you the acceleration in each dimension, including the natural acceleration of gravity in the z-axis.
- `interval` — The amount of time, in milliseconds, that will pass before another `devicemotion` event is fired. This value should be constant from event to event.
- `rotationRate` — An object containing the `alpha`, `beta`, and `gamma` properties that indicate device orientation.

If `acceleration`, `accelerationIncludingGravity`, or `rotationRate` cannot be provided, then the property value is `null`. Because of that, you should always check that the value is not `null` before using any of these properties. For example:

![](img/aa3758c8bb399783ef1ddf650540c2c3_535_0.png)

```
EventUtil.addHandler(window, "devicemotion", function(event) {
    var output = document.getElementById("output");
    if (event.rotationRate != null) {
        output.innerHTML += "Alpha=" + event.rotationRate.alpha + ", Beta=" +
            event.rotationRate.beta + ", Gamma=" +
            event.rotationRate.gamma;
    }
});
```

DeviceMotionEventExample01.htm

As with `deviceorientation`, Safari for iOS 4.2+, Chrome, and WebKit for Android are the only implementations of the `devicemotion` event.

## Touch and Gesture Events

Safari for iOS introduced several proprietary events designed to inform developers when specific events occur. Since iOS devices are mouseless and keyboardless, the regular mouse and keyboard
