First, define an element in the HTML document and specify an id attribute:

```
<a href="http://www.google.com/" id="link1">
```

Next, in the JavaScript code, find the object and apply the event handler:

```
var link1_obj = document.getElementById("link1");
link1_obj.onclick = myCustomFunction;
```

You can do this for any object as long as you've defined it and therefore can reference it by a unique id attribute in the HTML file. Using this technique, you can easily assign the same function to handle events for multiple objects without adding clutter to your HTML code.

# Supporting Multiple Event Handlers

What if you want more than one thing to happen when you click an element? For example, suppose you want two functions called update and display both to execute when a button is clicked? It's very easy to run into syntax errors or logic errors such that two functions assigned to the same event won't work as expected. One solution for clean separation and execution is to define a single function that calls both functions:

```
function updateThenDisplay() {
    update();
    display();
}
```

This isn't always the ideal way to do things. For example, if you're using two third-party scripts and both of them want to add a load event to the page, there should be a way to add both events. The W3C DOM standard defines a function, addEventListener, for this purpose. This function defines a listener for a particular event and object, and you can add as many listener functions as you need.

# Using the Event Object

When an event occurs, you might want or need to know more about the event in order for your script to perform different actions—for example, for a keyboard event, you might want to know which key was pressed, especially if your script performs different actions depending on whether the j key or the L key was pressed. The DOM includes an Event object that provides this type of granular information.

To use the Event object, you can pass it on to your event handler function. For example, this statement defines a keypress event that passes the Event object to a function:

```
<body onkeypress="getKey(event)">
```