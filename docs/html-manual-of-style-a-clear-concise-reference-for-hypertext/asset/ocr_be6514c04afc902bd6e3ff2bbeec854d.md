![](bbox=[0.352, 0.231, 0.646, 0.492])

Figure 3.12: Images and text vertically aligned in a table

In addition to the three values top, middle, and bottom that are applicable to table elements, the vertical-align property can have an offset value specified in fixed or relative units. For example:

```
span.upper { vertical-align: 10px; }
p.under { vertical-align: -1em; }
div.topper { vertical-align: 50%; }
```

The vertical-align property can also take one of the following keyword values: super, sub, text-top, or text-bottom. super and sub move the text to positions appropriate for superscripts and subscripts. They should be equivalent to the effects of using the <sup> and <sub> HTML elements. text-top and text-bottom instruct the browser to align the top or bottom, respectively, of the text's inline box with the top or bottom of the parent element's content area.

# BOX PROPERTIES

Every HTML block element has a set of box properties that define the characteristics of the rectangular area that element occupies on the web page.