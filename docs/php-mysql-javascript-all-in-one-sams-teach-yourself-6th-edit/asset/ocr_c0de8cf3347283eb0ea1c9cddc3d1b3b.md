+   - block—The element is displayed on a new line, as in a new paragraph.
+   - list-item—The element is displayed on a new line with a list-item mark (bullet) next to it.
+   - inline—The element is displayed inline with the current paragraph.
+   - none—The element is not displayed; it is hidden.

> **NOTE**
> 
> The display property relies on a concept known as *relative positioning*, which means that elements are positioned relative to the location of other elements on a page. CSS also supports *absolute positioning*, which enables you to place an element at an exact location on a page, independent of other elements. You’ll learn more about both of these types of positioning in Chapter 3, “Understanding the CSS Box Model and Positioning.”

Understanding the *display* property is easier if you visualize each element on a web page occupying a rectangular area when displayed—the *display* property controls the manner in which this rectangular area is displayed. For example, the *block* value results in the element being placed on a new line by itself, whereas the *inline* value places the element next to the content just before it. The *display* property is one of the few style properties that can be applied in most style rules. Following is an example of how to set the *display* property:

```
display: block;
```

You control the size of the rectangular area for an element with the *width* and *height* properties. As with many size-related CSS properties, *width* and *height* property values can be specified in several different units of measurement:

+   - in—Inches
+   - cm—Centimeters
+   - mm—Millimeters
+   - %—Percentage
+   - px—Pixels
+   - pt—Points

You can mix and match units however you choose within a style sheet, but it’s generally a good idea to be consistent across a set of similar style properties. For example, you might want to stick with points for font properties and pixels for dimensions. Following is an example of setting the width of an element using pixel units:

```
width: 200px;
```