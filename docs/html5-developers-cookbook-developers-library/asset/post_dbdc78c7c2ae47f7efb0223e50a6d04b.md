
```
<input min="1" max="10" step="0.5" type="range" id="excited" name="excited"
/>
<output onforminput="value=excited.value + ' / 10'"></output>
<input type="submit" value="Sign up" />
</div>
</form>
</body>
</html>
```

## Summary

In this chapter, you learned about all the new input types and, if they are fully supported, how they work in the browsers. These new input types, along with the new built-in native validation and new CSS features in good browsers, makes creating forms and providing feedback to the user much easier. Though there is a long way to go before all the browsers catch up, one day—ideally soon—you will not have to rely on JavaScript to create useful features such as date pickers, sliders, and validation. All the new input types, such as email, tel, and date, all “work” in browsers by, at the very least, showing a text field, so there is no excuse to not start using them.

This page intentionally left blank

## Drawing with Canvas

In 2004, Apple developed a pixel-based drawing element named *canvas* for the Mac OS X dashboard that was later employed in the Safari Browser. The HTML5 specification has adopted this element and its associated set of APIs to provide basic drawing functionality. Before the *canvas* element, browsers required a third-party plug-in to render these basic drawings. Since this is a pixel-based drawing mechanism rather than a vector and layer-based system, the underlying functionality is rudimentary; however, as you will learn in this chapter, it can still provide a means to provide rich displays.

### Canvas Overview

At the heart of implementing the canvas are two components: the canvas element in the HTML and the JavaScript to perform operations on the canvas. As with a painter, the canvas is blank until the painter uses brushes, tools, and medium to create the resulting work of art. In the same manner, you program into your JavaScript the motions using canvas shape tools, effects, and transformations. These are then drawn on the canvas, resulting in an updated view of new pixels.

The canvas element gives you a blank surface (thus the name *canvas*), which you can use to render graphics, images, and text dynamically. The canvas functionality is massive, so we will cover some basics such as drawing shapes and then cover some more complex effects and transformations. However, if you like this type of thing, then we encourage to do further research because we are really only scratching the surface here.

We will quickly run through the basics before getting into heavy canvas usage.

Table 6.1 shows the version of each browser that supports the canvas element.

**Note** For Internet Explorer 8 and older, you will need some third-party help, and that is where explorercanvas (http://code.google.com/p/explorercanvas) comes in. Because you need it for IE8 only, you can put it in conditional statements:

```
<!--[if lte IE 8]><script src="excanvas.js"></script><![endif]-->
```

| Browser | Version |
|---|---|
| Android | 2.1+ |
| Chrome | 10.0+ |
| Firefox | 3.6+ |
| Internet Explorer | 9.0+ |
| iOS Safari | 3.2+ |
| Opera | 10.6+ |
| Safari | 3.2+ |

### Getting Started

Listing 6.1 has the code needed to get started with the canvas element. If you try this code in a browser, you will not see anything since no JavaScript has been added to actually draw on the canvas. A quick way to verify that the canvas has been rendered by the browser is to add a border to the element using CSS.

Listing 6.1 Setting Up the canvas Element

```html
<!DOCTYPE html>
<html>
<head>
<style>
canvas {
    border: 1px solid #000;
}
</style>
</head>
<body>
<canvas id="myCanvas" width="640" height="480"></canvas>
</body>
</html>
```

The canvas element has the standard attributes of an HTML element. Minimally, you will need the id, width, and height attributes to be able to reference the canvas from your JavaScript and set the size of the canvas. In addition, the canvas element can be styled like any other element through CSS. In Listing 6.1, a border was applied to allow you to quickly verify that the canvas has been placed on the page and is sized correctly. You could also add a background color or other styles. These styles will appear by default in the canvas because by default the canvas is transparent and will render whatever is below the canvas element. This can be beneficial for overlaying the canvas on other HTML elements so that you can then draw on them.

You will notice in Listing 6.1 that we have included the end tag </canvas> in the HTML. The reason for including the end tag is to provide a fallback container and to be fully compliant with Mozilla because that browser expects fallback content. By having a fallback container, it can then display content between the tags should the canvas element not be supported by the browser. Like with other elements, you could provide an alt attribute to display text content, but if the canvas tag is not supported, then any content held within the opening and closing element tags will be displayed. This can be convenient to display anything from text to images since the canvas drawing will not be displayed.

To draw on the canvas from JavaScript, you first must grab the context of the canvas id you want to draw on. To do this, your script will get the canvas element by id and then use getContext() to grab a reference to the canvas element's two-dimensional context. This context reference provides the link for then changing pixels in the canvas, as shown here:

```
<canvas id="mycanvas" width="640" height="480"></canvas>
<script>
var canvas = document.getElementById('mycanvas').getContext('2d');
</script>
```

The getContext method can also be used to verify your JavaScript and determine whether the current browser supports the canvas drawing. A simple check using the canvas element will provide a true value if supported or a false value if not:

```
var canvas = document.getElementById('mycanvas');
if (mycanvas.getContext) {
// canvas is supported
}
```

The JavaScript could then take an appropriate path of programming based on whether the browser supports the canvas functionality.

### X and Y Coordinates

The last area we need to discuss before jumping into the basic canvas drawing tools is the coordinate system used for drawing on a canvas. Since the canvas is pixel based, an (X,Y) coordinate system is used to determine the particular location or pixel that is being updated. These coordinates are also used with the various tools to reference starting points, end points, and other locations. If you have used tools such as Adobe Photoshop, then using a coordinate-based drawing system will not be anything new to you. The key to the coordinate system is that the (0,0) point is located in the top-left corner of the canvas by default, with the X value increasing as you move left and the Y value increasing as you move down. As an introduction to some of the drawing tools and the canvas grid system, the first recipe in this chapter will lay this grid out for you to see on a canvas.

### BEGINNER RECIPE: Laying a Grid on the Canvas

The basis of all drawing using the canvas element is the grid system. However, for all intents and purposes, this grid system is invisible. The canvas element uses the grid system for the basic shape-drawing tools, effects, and transformations. In this recipe, you will use two of the basic shape methods, line and arc, to create a grid on the canvas with small points at the intersection of the vertical and horizontal lines. You will see how important the grid system is in using these basic drawing tools.

The canvas will be defined as being 600 pixels wide and 400 pixels high. At every 100 pixels, a vertical and horizontal line will be drawn creating the grid. To show the coordinates of the intersections, the recipe will use a canvas effect, fillText, that allows the JavaScript to apply text to the canvas element. In the end, you should have the result shown in Figure 6.1.

Let’s make the grid visible now by following these steps and using Listing 6.2:

- 1. Create a blank HTML page with the html body tags as shown in Listing 6.2, including the canvas opening and closing tags, and fallback text in between.
- 2. Add the style section with the canvas id style.

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_160_0.png)

Figure 6.1 The canvas grid coordinate system drawn by using the line, arc, and fillText methods
