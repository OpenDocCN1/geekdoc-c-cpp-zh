# 9.2.2 Adjusting Styles

The DOM can be used to modify the styles and onscreen appearance of page elements. This is done through the DOM object's style property. This property represents the HTML element's style attribute and directly connects to the CSS for that element. The style property is not a string but instead an object that contains dozens of properties, one for each possible CSS property of that element. The syntax for accessing these properties is shown in Example 9.23.

```
element.style.property = value; // get value
element.style.property = value; // set value
```

# Example 9.23 DOM style property

For most of the CSS properties, there is a corresponding DOM style object property with the same name. For example, suppose you have the following HTML code in your page:

```
<p id="slogan">Eat at Joe's. You can't beat our prices!</p>
```

To set the preceding paragraph's text color to red, you would use the following JavaScript code:

```
var paragraph = document.getElementById("slogan");
paragraph.style.color = "red";
```

The names of the DOM style properties are as similar as possible to their CSS counterparts, but there are a few small differences. DOM style properties can't have dashes in them because - is the subtraction operator in JavaScript. Wherever there would have been a dash, the DOM property's name capitalizes the next letter. For example, the CSS background-color property is called backgroundColor in the DOM.

Table 9.10 lists several examples of the mapping between CSS property names and DOM property names. This is obviously an incomplete list, since there are too many style properties to list here. But this chapter's References section points to a page on the W3Schools web site that has a complete list of all style properties. All values for DOM style properties are stored as strings, with an empty string "" as the value if the property is not set.

| CSS Property Name | DOM Property Name | Example |
|---|---|---|
| background-color | backgroundColor | "#ff00dd" |
| border | border | "1em solid red" |
| border-top-width | borderTopWidth | "3px" |
| color | color | "red" |
| float | cssFloat | "left" |
| font-weight | fontWeight | "bold" |
| font-size | fontSize | "12pt" |
| z-index | zIndex | "456" |

# Table 9.10 DOM style property names

A DOM object's style property is useful for setting new styles but has some issues when trying to examine pre-existing element styles defined in CSS, which we'll explore in a later section. In the next chapter we will learn a workaround for this limitation.