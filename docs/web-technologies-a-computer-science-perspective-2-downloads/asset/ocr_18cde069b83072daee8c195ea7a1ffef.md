will be increased to fit. Unlike other inline elements, the border, margin, and padding of an img element are considered part of the height of the image for purposes of determining the height of a line box containing the image.

The default vertical placement of an inline box within a line box can be overridden by specifying a value for the vertical-align property (not inherited) of the element generating the inline box. The initial value of vertical-align is baseline, which produces the default behavior described. Some other possible values are text-bottom, which aligns the bottom of the inline box with where the bottom of any character cell written into the line box would be located; text-top, which is similar except it aligns the top of the inline box with the top of the location of character cells; and middle, which aligns the vertical midpoint of the inline box with the character middle of the line box, a location that is one-half the ex height above the baseline of the line box. The CSS2 recommendation specifies several additional keyword values for vertical-align, but my copy of IE6 does not seem to handle them properly, so I will not cover them here.

In addition to these keywords, the value specified for vertical-align can be a length or a percentage (of the value of the height of an img element or the line-height of any other inline element). For both percentage and length specifications, a positive value indicates that the inline box should be raised by the specified distance relative to the default baseline position, and a negative value indicates that it should be lowered.

# 3.8.6 Nested Inline Boxes

How are text and boxes laid out within an inline element? We will consider the standard case for HTML, in which an inline element contains only text and other inline elements (see the CSS specification [W3C-CSS-2.0] for details on how a block box is handled within an inline box).

Actually, the layout of inline boxes and text within an inline box is essentially identical to the layout of inline boxes and text within a line box. In particular, the content area of the containing inline box is treated as a line box that initially has a height and baseline location defined by the font and line-height properties of the corresponding inline element. Characters and boxes are then added to this content area just as they would be to a line box, including having the vertical alignment of boxes determined by the vertical-align property. One difference is that the height of the content area is not adjusted to contain inline boxes whose top or bottom edges extend beyond the respective edges of the content area. However, when these boxes are eventually transferred from the content area to a line box, that line box's height will be adjusted. For example, changing the d3 element of the document of Figure 3.23 to

```
<div id="d3" class="shade">
Here are some lines of text.
This
<strong style="line-height:3"><b>bold</b></strong>
word has a line-height of 3.
</div>
```