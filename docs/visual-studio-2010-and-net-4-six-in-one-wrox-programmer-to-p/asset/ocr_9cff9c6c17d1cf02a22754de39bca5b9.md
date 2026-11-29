```
$("img").mouseleave(function (event) {
    event.currentTarget.className == "";
    if (event.currentTarget.id == "img6") {
        $("#img1").click();
    }
});
```

You can recognize the click(fn), mouseenter(fn), and mouseleave(fn) binding functions. As you can see from the code, there is a little twist in the mouseleave event. When the mouse leaves the sixth image, it triggers the click event of the first image.

In addition to the helper methods, you can bind handlers to the corresponding events in a more sophisticated way. Table 20-17 summarizes the jQuery functions you can use to bind and unbind event handlers to wrapped set items.

# TABLE 20-17: Functions Binding and Unbinding Event Handlers

| METHOD | DESCRIPTION |
|---|---|
| bind | Associates the given function to one or more events for each element contained in the wrapped set. |
| die | This function removes a live event handler from all current and future elements of the wrapped set. This means that if a new DOM element is added that matches the conditions of the wrapped set, the element will be automatically unbound from the handler. |
| live | This function binds the specified event handler to all current and future elements of the wrapped set. This means that if a new DOM element is added that matches the conditions of the wrapped set, the element will be automatically bound to the handler. |
| one | Works like bind, except that any event handler is automatically removed after it has been run once. |
| trigger | Triggers the given event for each element in the wrapped set. |
| triggerHandler | Triggers the given event on one element in the wrapped set and cancels the default browser actions. |
| unbind | Removes bound events from each element in the wrapped set. |

These methods have several parameters. For example, the bind method has three of them:

```
bind(eventName, eventData, eventHandler)
```