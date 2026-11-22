The html() method gets the HTML of any element or collection of elements, and as such is very similar to JavaScript's innerHTML that you've seen in earlier chapters. In the snippet that follows, the variable htmlContent will contain all the HTML and text inside an element with an ID of theElement:

```
var htmlContent = $("theElement").html();
```

Using a similar syntax, you can set, and not just retrieve, the HTML content of a specified element or collection of elements:

```
$("theElement").html("<p>Here is some new content for within
theElement ID.</p>");
```

However, if you want only the text content of an element or collection of elements, without the HTML that surrounds it, you can use the text() method:

```
var textContent = $("theElement").text();
```

If the previous snippets were used in order in your script, the value of textContent would be "Here is some new content for within theElement ID." (note the lack of surrounding <p> and </p> tags.

You could again change the content—but now only the text content—of the specified elements using the following snippet:

```
$("theElement").text("Here is some new content for that element.");
```

In the snippets given previously, you can see how the use of jQuery selectors makes the process of selecting or referencing specific DOM elements pretty easy. In all of those snippets, you could swap out $("theElement") with any of the selectors in the preceding section (and then some), as appropriate to your needs. Want to change the text of all anchor elements within a list to "Click Me!)?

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