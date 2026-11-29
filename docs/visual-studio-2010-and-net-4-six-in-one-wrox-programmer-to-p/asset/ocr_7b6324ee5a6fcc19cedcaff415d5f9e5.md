The first argument of bind is a string that names the event to handle (for instance, “click”, “mouseenter”, and so on). The second argument represents any input data coming with the event. The third argument is the JavaScript function to bind the event to.

# Visual Effects and Animations

In most web applications, client-side scripting is used to improve the user experience by adding simple effects and animations. The jQuery library has a simple, but powerful, built-in engine for visual effects. The jQueryVisualEffects.htm page demonstrates how easy it is to use the jQuery visual effects. This page uses the same six images you saw in Figure 20-31, but this time, the pageLoad method sets up the event handlers to use the slideToggle effect:

```
function pageLoad() {
    $("*img*").mouseenter( function (event) {
        $("*#" + event.currentTarget.id).slideToggle("*slow*");
    });
    $("*img*").mouseleave(function (event) {
        $("*#" + event.currentTarget.id).slideToggle("*slow*");
    });
}
```

Table 20-18 summarizes the visual effects supported by jQuery.

# TABLE 20-18: Visual Effects

| EFFECT | DESCRIPTION |
| :--- | :--- |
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