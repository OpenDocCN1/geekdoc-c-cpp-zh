```
EventUtil.addHandler(document, "mousewheel", function(event) {
    event = EventUtil.getEvent(event);
    var delta = (client.engine.opera && client.engine.opera < 9.5 ?
        -event.wheelDelta : event.wheelDelta);
    alert(delta);
});
```

This code uses the client object created in Chapter 9 to see if the browser is an earlier version of Opera.

> The mousewheel event was added to HTML5 as a reflection of its popularity and availability in most browsers.

Firefox supports a similar event called DOMMouseScroll, which fires when the mouse wheel is turned. As with mousewheel, this event is considered a mouse event and has all of the usual mouse event properties. Information about the mouse wheel is given in the detail property, which is a negative multiple of three when the scroll wheel is rolled toward the front of the mouse and a positive multiple of three when it’s rolled toward the back of the mouse. See Figure 13-7.

![](bbox=[0.725, 0.375, 0.885, 0.585])

FIGURE 13-7

The DOMMouseScroll event can be attached to any element on the page and bubbles up to the window object. You can attach an event handler, as shown in the following example:

```
EventUtil.addHandler(window, "DOMMouseScroll", function(event) {
    event = EventUtil.getEvent(event);
    alert(event.detail);
});
```

This simple event handler outputs the value of the detail property each time the mouse wheel is scrolled.

For the cross-browser solution, the first step is to create a method that can retrieve a normalized value for the mouse wheel delta. This can be added to the EventUtil object as follows:

```
var EventUtil = {
    //more code here
    getWheelDelta: function(event){
        if (event.wheelDelta){
            return (client.engine.opera && client.engine.opera < 9.5 ?
                -event.wheelDelta : event.wheelDelta);
        }
    }
```