the function elsewhere in the document or in a referenced document and then call the function as the event handler, like this:

```
<a href="#Bottom" onmouseover="doIt();">Move the mouse over this link.</a>
```

This example calls a function called doIt when the user moves the mouse over the link. Using a function in this type of situation is convenient because you can use longer, more readable JavaScript routines as event handlers—not to mention you can reuse the function elsewhere without duplicating all of its code.

# TIP

For simple event handlers, you can use two statements if you separate them with a semicolon. However, in most cases, it's just easier and more maintainable to use a function to perform these multiple statements.

# Defining Event Handlers with JavaScript

Rather than specifying an event-handling script each time you want to invoke it, best practices call for assigning a specific function as the default event handler for an event. This enables you to set event handlers conditionally, turn them on and off, and dynamically change the function that handles an event.

# TIP

Setting up event handlers this way enables you to use an external JavaScript file to define the function and set up the event, keeping the JavaScript code completely separate from the HTML file.

To define an event handler in this way, first define a function and then assign the function as an event handler. Event handlers are stored as properties of the document object or another object that can receive an event. For example, these statements define a function called mousealert and then assign it as the event handler for all instances of mousedown in the current document:

```
function mousealert() {
    alert("You clicked the mouse!");
}
document.onmousedown = mousealert;
```

You can use this technique to set up an event handler for only a specific HTML element, but an additional step is required to achieve that goal: You must first find the object corresponding to the element. To do this, use the document.getElementById function.