The event.pageX and event.pageY properties are based on the top-left corner of the element where the event occurred, not always the exact position of the mouse pointer.

+   event.button—The mouse button that was pressed. This works just like Internet Explorer except that the left button’s value is 0 and the right button’s value is 2.

+   event.target—The object where the element occurred.

# Using Mouse Events

The DOM includes a number of event handlers for detecting mouse actions. Your script can detect the movement of the mouse pointer and when a button is clicked, released, or both. Some of these will be familiar to you already because you have seen them in action in previous chapters.

One of the most common uses for the onmouseover and onmouseout event handlers is to create rollovers—images that change when the mouse moves over them. You’ll learn how to create these later in the chapter.

# Over and Out

You’ve already seen the first and most common event handler, onMouseOver. This handler is called when the mouse pointer moves over a link or other object.

The object in this case can be a link. It can also be a form element. You’ll learn more about forms in Chapter 26, “Working with Web-Based Forms.”

The onMouseOut handler is the opposite—it is called when the mouse pointer moves out of the object’s border. Unless something strange happens, this always happens sometime after the onMouseOver event is called.

This handler is particularly useful if your script has made a change when the pointer moved over the object—for example, displaying a message in the status line or changing an image. You can use an onMouseOut handler to undo the action when the pointer moves away.

# Ups and Downs (and Clicks)

You can also use events to detect when the mouse button is clicked. The basic event handler for this is onclick. This event handler is called when the mouse button is clicked when positioned over the appropriate object.

For example, you can use the following event handler to display an alert when a link is clicked:

```
<a href="http://www.google.com/"
onclick="alert('You are about to leave this site.');">
Go Away</a>
```

In this case, the onClick event handler runs before the linked page is loaded into the browser. This is useful for making links conditional or displaying a disclaimer before launching the linked page.