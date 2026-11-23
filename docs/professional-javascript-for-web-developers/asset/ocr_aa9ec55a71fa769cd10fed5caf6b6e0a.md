and border, but nothing for width and height, which are applied through a style sheet rule. The following code retrieves the computed style for the element:

```
var myDiv = document.getElementById("myDiv");
var computedStyle = document.defaultView.getComputedStyle(myDiv, null);
alert(computedStyle.backgroundColor); //"red"
alert(computedStyle.width); //"100px*"
alert(computedStyle.height); //"200px"
alert(computedStyle.border); //"1px solid black" in some browsers
```

When retrieving the computed style of this element, the background color is reported as "red", the width as "100px", and the height as "200px". Note that the background color is not "blue", because that style is overridden on the element itself. The border property may or may not return the exact border rule from the style sheet (Opera returns it, but other browsers do not). This inconsistency is due to the way that browsers interpret rollup properties, such as border, that actually set a number of other properties. When you set border, you're actually setting rules for the border width, color, and style on all four borders (border-left-width, border-top-color, border-bottom-style, and so on). So even though computedStyle.border may not return a value in all browsers, computedStyle.borderLeftWidth does.

> Note that although some browsers support this functionality, the manner in which values are represented can differ. For example, Firefox and Safari translate all colors into RGB form (such as rgb(255, 0, 0) for red), whereas Opera translates all colors into their hexadecimal representations (#FF0000 for red). It's always best to test your functionality on a number of browsers when using getComputedStyle().

Internet Explorer doesn't support getComputedStyle(), though it has a similar concept. Every element that has a style property also has a currentStyle property. The currentStyle property is an instance of CSSStyleDeclaration and contains all of the final computed styles for the element. The styles can be retrieved in a similar fashion, as shown in this example:

```
var myDiv = document.getElementById("myDiv");
var computedStyle = myDiv.currentStyle;
alert(computedStyle.backgroundColor); //"red"
alert(computedStyle.width); //"100px*"
alert(computedStyle.height); //"200px"
alert(computedStyle.border); //undefined
```

As with the DOM version, the border style is not returned in Internet Explorer because it is considered a rollup property.