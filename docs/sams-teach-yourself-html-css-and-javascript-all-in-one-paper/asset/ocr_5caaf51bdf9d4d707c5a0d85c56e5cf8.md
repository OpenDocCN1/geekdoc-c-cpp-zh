# Creating Positionable Elements (Layers)

Now that you understand a little more about how the DOM is structured, you should be able to start thinking about how you can control any element in a web page, such as a paragraph or an image. For example, you can use the DOM to change the position, visibility, and other attributes of an element.

Before the W3C DOM and CSS2 standards, you could only reposition layers, special groups of elements defined with a proprietary tag. Although you can now position any element, it’s still useful to work with groups of elements in many cases.

You can effectively create a layer, or a group of HTML objects that can be controlled as a group, using the <div> or <span> tags, which you learned about early in this book.

To create a layer with <div>, enclose the content of the layer between the two division tags and specify the layer’s properties in the style attribute of the <div> tag. Here’s a simple example:

```
<div id="layer1" style="position:absolute; left:100px; top:100px">
<p>This is the content of the layer.</p>
</div>
```

This code defines a layer with the name layer1. This is a moveable layer positioned 100 pixels down and 100 pixels to the right of the upper-left corner of the browser window.

You’ve already learned about the positioning properties and seen them in action in Parts II and III of this book. This includes setting object size (such as height and width) and position (such as absolute or relative), object visibility, and object background and borders. The remaining examples in this chapter will use HTML and CSS much like what you’ve already seen in this book, but will show you JavaScript-based interactions with the DOM in action.

> NOTE
> 
> As you’ve learned in earlier chapters, you can specify CSS properties, such as the position property and other layer properties, in a <style> layer block, in an external style sheet, in an HTML style attribute associated with an HTML tag, or control these properties using JavaScript. The code snippets shown here use properties in the style attribute rather than a <style> block because it is a snippet of an example and not a full code listing.

# Controlling Positioning with JavaScript

Using the code snippet from the previous section, you’ll see an example of how you can control the positioning attributes of an object, using JavaScript.