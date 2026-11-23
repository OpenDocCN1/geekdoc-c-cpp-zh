
JavaScript files, and CSS files. You can define an `onload` event handler in two ways. The first is by using JavaScript, as shown here:

```
EventUtil.addHandler(window, "load", function(event) {
    alert("Loaded!");
});
```

LoadEventExample01.htm

This is the JavaScript-based way of assigning an event handler, using the cross-browser `EventUtil` object discussed earlier in this chapter. As with other events, the `event` object is passed into the event handler. The `event` object doesn't provide any extra information for this type of event, although it's interesting to note that DOM-compliant browsers have `event.target` set to `document`, whereas Internet Explorer prior to version 8 doesn't set the `srcElement` property for this event.

The second way to assign the `onload` event handler is to add an `onload` attribute to the `<body>` element, as in the following example:

```
<!DOCTYPE html>
<html>
<head>
    <title>Load Event Example</title>
</head>
<body onload="alert('Loaded!')">
</body>
</html>
```

LoadEventExample02.htm

Generally speaking, any events that occur on the `window` can be assigned via attributes on the `<body>` element, because there is no access to the `window` element in HTML. This really is a hack for backwards compatibility but is still well-supported in all browsers. It is recommended that you use the JavaScript approach whenever possible.

> According to DOM Level 2 Events, the `load` event is supposed to fire on `document`, not on `window`. However, `load` is implemented on `window` in all browsers for backwards compatibility.

The `load` event also fires on images, both those that are in the DOM and those that are not. You can assign an `onload` event handler directly using HTML on any images in the document, using code such as this:

```
<img src="smile.gif" onload="alert('Image loaded.')">
```

LoadEventExample03.htm

This example displays an alert when the given image has been loaded. This can also be done using JavaScript as follows:

```
var image = document.getElementById("myimage");
EventUtil.addHandler(image, "load", function(event){
    event = EventUtil.getEvent(event);
    alert(EventUtil.getTarget(event).src);
});
```

Here, the onload event handler is assigned using JavaScript. The event object is passed in, though it doesn't have much useful information. The target of the event is the img element, so its src property can be accessed and displayed.

When creating a new img element, an event handler can be assigned to indicate when the image has been loaded. In this case, it's important to assign the event before assigning the src property, as in the following example:

```
EventUtil.addHandler(window, "load", function(){
    var image = document.createElement("img");
    EventUtil.addHandler(image, "load", function(event){
        event = EventUtil.getEvent(event);
        alert(EventUtil.getTarget(event).src);
    });
    document.body.appendChild(image);
    image.src = "smile.gif";
});
```

The first part of this example is to assign an onload event handler for the window. Since the example involves adding a new element to the DOM, you must be certain that the page is loaded, because trying to manipulate document.body prior to its being fully loaded can cause errors. A new image element is created and its onload event handler is set. Then, the image is added to the page and its src is assigned. Note that the element need not be added to the document for the image download to begin; it begins as soon as the src property is set.

This same technique can be used with the DOM Level 0 Image object. Prior to the DOM, the Image object was used to preload images on the client. It can be used the same way as an img element with the exception that it cannot be added into the DOM tree. Consider the following example:

```
EventUtil.addHandler(window, "load", function(){
    var image = new Image();
    EventUtil.addHandler(image, "load", function(event){
        alert("Image loaded!");
    });
    image.src = "smile.gif";
});
```

Here, the Image constructor is used to create a new image and the event handler is assigned. Some browsers implement the Image object as an img element, but not all, so it's best to treat them as separate.

> Internet Explorer 8 and earlier versions don't generate an event object when the load event fires for an image that isn't part of the DOM document. This pertains both to img elements that are never added to the document and to the Image object. This was fixed in Internet Explorer 9.

There are other elements that also support the load event in nonstandard ways. The `<script>` element fires a load event in Internet Explorer 9+, Firefox, Opera, Chrome, and Safari 3+, allowing you to determine when dynamically loaded JavaScript files have been completely loaded. Unlike images, JavaScript files start downloading only after the src property has been assigned and the element has been added into the document, so the order in which the event handler and the src property are assigned is insignificant. The following illustrates how to assign an event handler for a `<script>` element:

```javascript
EventUtil.addHandler(window, "load", function() {
    var script = document.createElement("script");
    script.type = "text/javascript";
    EventUtil.addHandler(script, "load", function(event) {
        alert("Loaded");
    });
    script.src = "example.js";
    document.body.appendChild(script);
});
```

LoadEventExample07.htm

This example uses the cross-browser EventUtil object to assign the onload event handler to a newly created `<script>` element. The event object's target is the `<script>` node in most browsers. Internet Explorer 8 and earlier versions do not support the load event for `<script>` elements.

Internet Explorer and Opera support the load event for `<link>` elements, allowing you to determine when a style sheet has been loaded. For example:

```javascript
EventUtil.addHandler(window, "load", function() {
    var link = document.createElement("link");
    link.type = "text/css";
    link.rel = "stylesheet";
    EventUtil.addHandler(link, "load", function(event) {
        alert("css loaded");
    });
    link.href = "example.css";
    document.getElementsByTagName("head")[0].appendChild(link);
});
```

LoadEventExample07.htm

As with the `<script>` node, a style sheet does not begin downloading until the `href` property has been assigned and the `<link>` element has been added to the document.

## The unload Event

A companion to the `load` event, the `unload` event fires when a document has completely unloaded. The `unload` event typically fires when navigating from one page to another and is most often used to clean up references to avoid memory leaks. Similar to the `load` event, an `onunload` event handler can be assigned in two ways. The first is by using JavaScript as shown here:

```
EventUtil.addHandler(window, "unload", function(event) {
    alert("Unloaded!");
});
```

The event object is generated for this event but contains nothing more than the `target` (set to `document`) in DOM-compliant browsers. Internet Explorer 8 and earlier versions don’t provide the `srcElement` property for this event.

The second way to assign the event handler, similar to the `load` event, is to add an attribute to the `<body>` element, as in this example:

![](img/aa3758c8bb399783ef1ddf650540c2c3_497_0.png)

```
<!DOCTYPE html>
<html>
<head>
<title>Unload Event Example</title>
</head>
<body onunload="alert('Unloaded!');">
</body>
</html>
```

UnloadEventExample01.htm

Regardless of the approach you use, be careful with the code that executes inside of an `onunload` event handler. Since the `unload` event fires after everything is unloaded, not all objects that were available when the page was loaded are still available. Trying to manipulate the location of a DOM node or its appearance can result in errors.

> According to DOM Level 2 Events, the **unload** event is supposed to fire on `<body>`, not on `window`. However, **unload** is implemented on **window** in all browsers for backwards compatibility.

## The resize Event

When the browser window is resized to a new height or width, the `resize` event fires. This event fires on `window`, so an event handler can be assigned either via JavaScript or by using the `onresize`
