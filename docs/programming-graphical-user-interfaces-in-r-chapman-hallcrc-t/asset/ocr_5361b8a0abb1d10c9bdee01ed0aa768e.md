Fonts The size and font can be set globally for a text view using the modifyFont method. To set the font for specific regions, use text tags (see Section 9.7). The font is specified as a Pango font description, which may be generated from a string through pangoFontDescriptionFromString. These strings may contain up to three parts: the first is a comma-separated list of font families, the second a white-space separated list of style options, and the third a size in points or pixels if the unit “px” is included. A typical value might look like “serif, monospace bold italic condensed 16”. The various style options are enumerated in PangoStyle, PangoVariant, PangoWeight, PangoStretch, and PangoGravity. The help page for PangoFontDescription contains more information.

# 9.7 Text buffers

Text buffer properties include text for the stored text and has-selection to indicate whether text is currently selected in a view. The buffer also tracks whether it has been modified. This information is available through the buffer getModified method, which returns TRUE if the buffer has changed. To clear this state, such as when a buffer has been saved to disk, we can pass FALSE to setModified.

In order to do more with a text buffer, such as retrieve a selection, or modify text attributes, we need to become familiar with the two mechanisms for referencing text in a buffer: iterators and marks. A text iterator is an opaque, transient pointer to a region of text, whereas a text mark specifies a location that remains valid across buffer modifications.

# Iterators

In GTK+ a text iterator is the primary means of specifying a position in a buffer. As mentioned in Section 9.1, iterators are typically transient, in the sense that they are invalidated or updated by reference when their source is modified.

Several methods of the text buffer return iterators marking positions in the buffer. Iterators are returned as lists with two components: iter, which represents the actual C iterator object, and retval, a logical value indicating whether the iterator is valid. The beginning and end of the buffer are returned by the methods getStartIter and getEndIter. Both of these iterators are returned together in a list by the method getBounds. For example:

```
bounds <- buffer$getBounds()
bounds
```

```
$retval
NULL
```