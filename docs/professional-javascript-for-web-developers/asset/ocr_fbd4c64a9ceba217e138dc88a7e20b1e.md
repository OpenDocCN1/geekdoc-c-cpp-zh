Both event handlers in this example pop up an alert indicating the type of event being fired by using the event.type property. This property always contains the type of event that was fired, such as “click” (it is the same value that you pass into addEventListener() and removeEventListener()).

When an event handler is assigned using HTML attributes, the event object is available as a variable called event. Here’s an example:

```
<input type="button" value="Click Me" onclick="alert(event.type)">
```

Providing the event object in this way allows HTML attribute event handlers to perform the same as JavaScript functions.

The event object contains properties and methods related to the specific event that caused its creation. The available properties and methods differ based on the type of event that was fired, but all events have the members listed in the following table.

| PROPERTY/METHOD | TYPE | READ/WRITE | DESCRIPTION |
|---|---|---|---|
| bubbles | Boolean | Read only | Indicates if the event bubbles. |
| cancelable | Boolean | Read only | Indicates if the default behavior of the event can be canceled. |
| currentTarget | Element | Read only | The element whose event handler is currently handling the event. |
| defaultPrevented | Boolean | Read only | When true, indicates that preventDefault() has been called (added in DOM Level 3 Events). |
| detail | Integer | Read only | Extra information related to the event. |
| eventPhase | Integer | Read only | The phase during which the event handler is being called: 1 for the capturing phase, 2 for “at target,” and 3 for bubbling. |
| preventDefault() | Function | Read only | Cancels the default behavior for the event. If cancelable is true, this method can be used. |
| stopImmediatePropagation() | Function | Read only | Cancels any further event capturing or event bubbling and prevents any other event handlers from being called. (Added in DOM Level 3 Events.) |