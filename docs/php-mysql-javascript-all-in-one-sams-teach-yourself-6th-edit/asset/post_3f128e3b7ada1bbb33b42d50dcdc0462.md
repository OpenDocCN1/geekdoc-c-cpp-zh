
The html() method gets the HTML of any element or collection of elements, and as such is very similar to JavaScript's innerHTML that you've seen in earlier chapters. In the snippet that follows, the variable htmlContent will contain all the HTML and text inside an element with an ID of theElement:

```
var htmlContent = $("#theElement").html();
```

Using a similar syntax, you can set, and not just retrieve, the HTML content of a specified element or collection of elements:

```
$("#theElement").html("<p>Here is some new content for within
theElement ID.</p>");
```

However, if you want only the text content of an element or collection of elements, without the HTML that surrounds it, you can use the text() method:

```
var textContent = $("#theElement").text();
```

If the previous snippets were used in order in your script, the value of textContent would be "Here is some new content for within theElement ID." (note the lack of surrounding <p> and </p> tags).

You could again change the content—but now only the text content—of the specified elements using the following snippet:

```
$("#theElement").text("Here is some new content for that element.");
```

In the snippets given previously, you can see how the use of jQuery selectors makes the process of selecting or referencing specific DOM elements pretty easy. In all of those snippets, you could swap out $("#theElement") with any of the selectors in the preceding section (and then some), as appropriate to your needs. Want to change the text of all anchor elements within a list to "Click Me!"?

```
$("ul li a").text("Click Me!");
```

You can also append content rather than replacing it outright:

```
$("#theElement").append("<p>Here is even more new content.</p>");
```

In this snippet, the element with the ID theElement would now contain two paragraphs: the modified original from two previous snippets, and the new paragraph of content here.

Another useful trick is the capability to select specific attributes of particular elements. Using the attr() method, if you pass an argument containing the name of an attribute, jQuery will return the value of that attribute for the specified element.

For example, if you have an element such as

```
<a id="theElement" title="The Title Goes Here">The Title Goes Here</a>
```

then the following jQuery will return the value of the title attribute, or "The Title Goes Here":

```
var title = $("#theElement").attr("title");
```

You can also pass a second argument to the attr() method to set an attribute value:

```
$("#theElement").attr("title", "This is the new title.");
```

## Showing and Hiding Elements

With plain-old JavaScript, showing and hiding page elements usually means manipulating the value of the display or visibility property of the element's style object. Although that works just fine, it can lead to pretty long lines of code, such as this:

```
document.getElementById("theElement").style.visibility = 'visible';
```

You can use jQuery's show() and hide() methods to carry out these tasks with less code. The jQuery methods also offer some additional functionality that's quite useful, as you will see in the following code snippets. First, here is a simple way to make an element or a set of elements visible by calling the show() method:

```
$("#theElement").show(); // makes an element show if it has an ID of "theElement"
```

However, you can also add some additional parameters to spice up the transition. In the following example, the first parameter (fast) determines the speed of the transition. As an alternative to fast or slow, jQuery will happily accept a number of milliseconds for this argument as the required duration of the transition. If no value is set, the transition will occur instantly, with no animation.

### TIP

The value "slow" corresponds to 600ms, and "fast" is equivalent to 200ms.

The second argument to the show() method can be a function that operates as a callback; that is, the specified function executes after the transition is complete:

```
$("#theElement").show("fast", function() {
// do something once the specified element is shown
});
```

The hide() method is, as expected, the exact reverse of show(), enabling you to make page elements invisible with the same optional arguments as you saw for hide():

```
$("#theElement").hide("slow", function() {
// do something once the specified element is hidden
});
```

Additionally, the toggle() method changes the current state of an element or a collection of elements; it makes visible any element in the collection that is currently hidden and hides any that are currently being shown. The same optional duration and callback function parameters are also available to the toggle() method:

```
$("#theElement").toggle(1000, function() {
    // do something once the specified element is shown or hidden
});
```

### TIP

Remember that the show(), hide(), and toggle() methods can be applied to collections of elements, so the elements in that collection will appear or disappear all at once.

## Animating Elements

As part of its rich feature set, jQuery also has methods for fading elements in and out, as well as optionally setting the transition duration in milliseconds and adding a callback function to the process.

To fade out to invisibility, use the fadeOut() method:

```
$("#theElement").fadeOut("slow", function() {
    // do something after fadeOut() has finished executing
});
```

To fade in, use the fadeIn() method, here using the duration in milliseconds:

```
$("#theElement").fadeIn(500, function() {
    // do something after fadeIn() has finished executing
});
```

You can also fade an element only partially, either in or out, using the fadeTo() method, also using a duration in milliseconds:

```
$("#theElement").fadeTo(3000, 0.5, function() {
    // do something after fadeTo() has finished executing
});
```

The second parameter in the fadeIn() method (here set to 0.5) represents the target opacity. Its value works similarly to the way opacity values are set in CSS, in that whatever the value of opacity is before the method is called, the element will be animated until it reaches the value specified in the argument.

In addition to fading elements in or out, you can also slide elements upward or downward without a change in opacity. The jQuery methods for sliding an element are direct corollaries to the fading methods you’ve just seen, and their arguments follow exactly the same rules.

For example, use the slideDown() method to slide an element down:

```
$("#TheElement").slideDown(150, function() {
    // do something when slideDown() is finished executing
});
```

To slide an element up, use the slideUp() method:

```
$("#TheElement").slideUp("slow", function() {
    // do something when slideUp() is finished executing
});
```

To provide a visual change to the element in an animated way, you do so by using jQuery to specify the new CSS styles that you want to have applied to the element. jQuery will then impose the new styles but in a gradual manner (instead of applying them instantly as in plain CSS/JavaScript), thus creating an animation effect.

You can use the animate() method on a wide range of numerical CSS properties. In this example, the width and height of an element are animated to a size of 400×500 pixels; after the animation is complete, the callback function is used to fade the element to invisibility:

```
$("#TheElement").animate({
    width: "400px",
    height: "500px"
}, 1500, function() {
    $(this).fadeOut("slow");
});
```

### NOTE

Most jQuery methods return a jQuery object that can then be used in your call to another method. You could combine two of the methods in the previous examples, through what is called command chaining, like this:

```
$("#TheElement").fadeOut().fadeIn();
```

In this example, the selected element will fade out and then fade back in. The number of items you can chain is arbitrarily large, allowing for several commands to successively work on the same collection of elements:

```
$("#TheElement").text("Hello from jQuery").fadeOut().fadeIn();
```
