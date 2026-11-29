

| EVENT | BINDING FUNCTION | TRIGGER METHOD | EVENT FIRED WHEN... |
| --- | --- | --- | --- |
| beforeunload | | | A browser window is unloaded or closed by the user. |
| blur | blur(fn) | blur() | An element loses focus because either the user clicked outside of it or tabbed away. |
| change | change(fn) | change() | The element loses focus and its value has been modified since it gained focus. |
| click | click(fn) | click() | The user clicks on the element. |
| dblclick | dblclick(fn) | dblclick() | The user double-clicks on the element. |
| error | error(fn) | error() | The window object signals that an error has occurred — usually a JavaScript error has been detected. |
| focus | focus(fn) | focus() | An element receives focus either via the mouse or tab navigation. |
| keydown | keydown(fn) | keydown() | A key is pressed. |
| keypress | keypress(fn) | keypress() | A key is pressed and released. A keypress is defined as a successive keydown and keyup events. |
| keyup | keyup(fn) | keyup() | A key is released. This event follows keypress. |
| load | | | The element and all of its content has finished loading. |
| mousedown | | | A mouse button is pressed. |
| mouseenter | | | The mouse enters in the area of an element. |
| mouseleave | | | The mouse leaves the area of an element. |
| mousemove | | | The mouse is moved while it is over an element. |
| mouseout | | | The mouse is moved out of an element. Unlike mouseleave, this event also fires when the mouse moves into or out of child elements. |
| mouseover | | | The mouse is moved onto an element. Unlike mouseenter, this event also fires when the mouse moves into or out from child elements. |
| mouseup | | | The mouse button is released. This event follows mousedown. |
| resize | | | An element is resized. |
| scroll | | | An element is scrolled. |
| select | select(fn) | select() | The user selects some text in a text field. |
| submit | submit(fn) | submit() | A form is submitted. |
| unload | | | A browser window is unloaded. |

As you see from Table 20-16, there are events you cannot programmatically trigger or bind an event handler method to.

The jQueryEventHandling.htm page in the jQuerySamples project demonstrates these concepts. The page contains six images. When you click them, they display a pop-up message telling you the name behind the image. When you move the mouse onto the images, their background is changed. Figure 20-31 shows this simple page in action when the mouse is moved onto the first image in the second row.

The code that causes this behavior is simple. It binds events with their handlers in the pageLoad method:

```
function pageLoad() {
    $("img").click(function (event) {
        alert("This is " + this.alt + ");
        event.preventDefault();
    });
}
$("img").mouseenter(function (event) {
    event.currentTarget.className = "faded";
});
$("img").mouseleave(function (event) {
    event.currentTarget.className = "";
    if (event.currentTarget.id == "img6") {
        $("#img1").click();
    }
});
```

![](img/82380937858cf194794c233587bd3c1e_1014_0.png)

FIGURE 20-31: jQueryEventHandling.htm in action

You can recognize the click(fn), mouseenter(fn), and mouseleave(fn) binding functions. As you can see from the code, there is a little twist in the mouseleave event. When the mouse leaves the sixth image, it triggers the click event of the first image.

In addition to the helper methods, you can bind handlers to the corresponding events in a more sophisticated way. Table 20-17 summarizes the jQuery functions you can use to bind and unbind event handlers to wrapped set items.

### TABLE 20-17: Functions Binding and Unbinding Event Handlers

| METHOD | DESCRIPTION |
| --- | --- |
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

The first argument of bind is a string that names the event to handle (for instance, “click”, “mouseenter”, and so on). The second argument represents any input data coming with the event. The third argument is the JavaScript function to bind the event to.

## Visual Effects and Animations

In most web applications, client-side scripting is used to improve the user experience by adding simple effects and animations. The jQuery library has a simple, but powerful, built-in engine for visual effects. The jQueryVisualEffects.htm page demonstrates how easy it is to use the jQuery visual effects. This page uses the same six images you saw in Figure 20-31, but this time, the pageLoad method sets up the event handlers to use the slideToggle effect:

```
function pageLoad() {
    $("img").mouseenter( function (event) {
        $("#" + event.currentTarget.id).slideToggle("slow");
    });
    $("img").mouseleave(function (event) {
        $("#" + event.currentTarget.id).slideToggle("slow");
    });
}
```

### TABLE 20-18: Visual Effects

| EFFECT | DESCRIPTION |
| --- | --- |
| animate | Performs a custom animation of a set of CSS properties. |
| fadeIn | Displays the matched elements by fading them to opaque. |
| fadeOut | Hides the matched elements by fading them to transparent. |
| fadeTo | Adjusts the opacity of the matched elements. |
| hide | Hides the matched elements. |
| show | Displays the matched elements. |
| slideDown | Displays the matched elements with a sliding motion. |
| slideToggle | Displays or hides the matched elements with a sliding motion. |
| slideUp | Hides the matched elements with a sliding motion. |
| stop | Stops the currently running animation on the matched elements. |
| toggle | Binds two or more handlers to the matched elements, to be executed on alternate clicks. |

Most effect methods take one or more arguments describing the effect. Generally, the first argument is the time of the animation specified in milliseconds or literally such as “slow” or “fast”. All effect methods take an optional callback argument invoked when the animation is completed.

For more detail on animations and visual effects, see the jQuery reference and tutorial at http://api.jquery.com/category/effects/. You will also find examples there to help you better understand how a specific effect works.

## jQuery Ajax Features

In jQuery, you can easily leverage the Ajax infrastructure and carry out asynchronous postbacks. The key of this behavior is the ajax function through which you can control all aspects of a web request. The jQueryAjax.htm page demonstrates how easy is to call a web service with this method. The page has a link, and when you click on it, it initiates the asynchronous postback. When the call is completed, the result is displayed, as shown in Figure 20-32.

The ajax method is called as the following code snippet shows:

```
function pageLoad() {
    $("a").click(callAjax)
}
```

```
function callAjax(event) {
    $.ajax({
        type: "POST",
        url: "/ExpertiseService.asmx/GetExpertises",
        data: "",
        success: function (response) {
            $("Result").innerText = response.xml;
        }
    });
    event.preventDefault();
}
```

![](img/82380937858cf194794c233587bd3c1e_1017_0.png)

FIGURE 20-32: Calling a Web service from jQuery

You can see that the success parameter defines the function to run when the web service call completed. This method simply copies the XML result into a literal text field in the page.

The web service at the back-end is also very simple, as Listing 20-28 shows.

