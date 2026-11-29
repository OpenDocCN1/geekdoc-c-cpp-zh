![](bbox=[0.365, 0.095, 0.635, 0.375])

FIGURE 3.24 Nested boxes.

we informally introduced the concept of block elements as those elements for which the browser essentially generates a new line before and after the element. Now we see what actually happens is that the browser stacks the boxes for these elements one on top of the next.

CSS defines a number of other possible values for the display property. Many of these values are associated with specific HTML elements. For example, there is a list-item value that is intended to be used as the display value for li elements, a table value for HTML table elements, and a table-row value for tr elements. In fact, nearly every element associated with the HTML table model has its own value for the display property (td and th share the table-cell value). We will not discuss these values further; see [W3C-CSS-2.0] for details.

In addition to these and other somewhat specialized values for display, there is another value that is shared by a number of HTML elements: inline. Again, recall from the previous chapter that inline HTML elements are those that do not interrupt the flow of a document by starting a new line as block elements do. Examples of inline elements were span and strong. In a typical browser, all of the HTML elements discussed in the last chapter except the block elements listed at the beginning of this subsection, the li element, and table-related elements will be treated as having the value inline, which is the initial value for the display property.

As you might expect, the rules for laying out the boxes for elements with a display value of inline (which I'll refer to as inline boxes) are different from those for laying out boxes for elements with a display value of block (block boxes). In fact, how content is laid out within inline and block boxes also differs. We'll cover some more details concerning block boxes in the next few sections and then look more closely at inline boxes.

Before leaving this section, let me mention that an author style sheet can override the default value of an element's display property just as any other default property value