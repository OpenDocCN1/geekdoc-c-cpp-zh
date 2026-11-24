
We wish for the text search to match against any part of a string, not only the beginning, so we define our own match function:

```
matchAnywhere <- function(completion, key, iter, user.data) {
  model <- completion$getModel()
  row.value <- model$getValue(iter, 0)$value
  key <- completion$getEntry()$getText() # case sensitivity
  grepl(key, row.value)
}
completion$setMatchFunc(matchAnywhere)
```

We get the string from the entry widget, not the passed value, as the latter has been standardized to lowercase.

## 9.5 Sharing buffers between text entries

As of GTK+ version 2.18, multiple instances of GtkEntry can synchronize their text through a shared buffer. Each entry obtains its text from the same underlying model, a GtkEntryBuffer. Here, we construct two entries, with a shared buffer:

```
buffer <- gtkEntryBuffer()
entry1 <- gtkEntry(buffer = buffer)
entry2 <- gtkEntry(buffer = buffer)
entry1$setText("echo")
entry2$getText()
```

[1] "echo"

The change of text in "entry1" has been reflected in "entry2".

## 9.6 Text views

Multiline text areas are displayed through GtkTextView instances. These provide a view of an accompanying GtkTextBuffer, which is the model that stores the text and other objects to be rendered. The view is responsible for the display of the text in the buffer and has methods for adjusting tabs, margins, indenting, etc. The text buffer stores the actual text, and its methods are for adding and manipulating the text.

A text view is created with GtkTextView. The underlying text buffer can be passed to the constructor. Otherwise, a buffer is automatically created. This buffer is returned by the method getBuffer and can be set with the setBuffer method. Text views provide native scrolling support and thus are easily added to a scrolled window (Section 7.4).

### Example 9.10: Basic gtkTextView usage

The steps to construct a text view consist of:

```
view <- gtkTextView()
scrolled_window <- gtkScrolledWindow()
scrolled_window$add(view)
scrolled_window$setPolicy("automatic", "automatic")
##
window <- gtkWindow()
window['border-width'] <- 15
window$add(scrolled_window)
```

To set all the text in the buffer requires accessing the underlying buffer:

```
buffer <- view$getBuffer()
buffer$setText("Lorem ipsum dolor sit amet ...")
```

Manipulating the text requires an understanding of how positions are referred to within the buffer (iterators or marks). As an indicator, to get the contents of the buffer can be done as follows:

```
start <- buffer$getStartIter()$iter
end <- buffer$getEndIter()$iter
buffer$getText(start, end)
```

[1] "Lorem ipsum dolor sit amet ..."

### Adding text

Text can be added programmatically through various methods of the text buffer. The most basic setText, which simply replaces the current text, is shown in the example above. The method insertAtCursor will add the text to the buffer at the current position of the cursor. Other means are described in the following sections.

### Properties

By default, the text in a view is editable. This can be disabled through the editable property. Typically, we then set the cursor-visible property to "FALSE" so that the cursor is hidden:

```
view['editable'] <- FALSE
view['cursor-visible'] <- FALSE
```

### Formatting

The text view supports several general formatting options. Automatic line wrapping is enabled through setWrapMode, which takes a value from GtkWrapMode: one of "none", "char", "word", and "word-char". The justification for the entire buffer is controlled by the justification property, which takes a GtkJustification value from "left", "right", "center", and "fill". The global value may be overridden for parts of the text buffer through the use of text tags (see Section 9.7). The left and right margins are adjusted through the left-margin and right-margin properties.

### Fonts

The size and font can be set globally for a text view using the modifyFont method. To set the font for specific regions, use text tags (see Section 9.7). The font is specified as a Pango font description, which may be generated from a string through pangoFontDescriptionFromString. These strings may contain up to three parts: the first is a comma-separated list of font families, the second a white-space separated list of style options, and the third a size in points or pixels if the unit "px" is included. A typical value might look like "serif, monospace bold italic condensed 16". The various style options are enumerated in PangoStyle, PangoVariant, PangoWeight, PangoStretch, and PangoGravity. The help page for PangoFontDescription contains more information.

## 9.7 Text buffers

Text buffer properties include text for the stored text and has-selection to indicate whether text is currently selected in a view. The buffer also tracks whether it has been modified. This information is available through the buffer getModified method, which returns TRUE if the buffer has changed. To clear this state, such as when a buffer has been saved to disk, we can pass FALSE to setModified.

In order to do more with a text buffer, such as retrieve a selection, or modify text attributes, we need to become familiar with the two mechanisms for referencing text in a buffer: iterators and marks. A text iterator is an opaque, transient pointer to a region of text, whereas a text mark specifies a location that remains valid across buffer modifications.

### Iterators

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

```
$start
<pointer: 0x116458ec0>
attr(,"interfaces")
character(0)
attr(,"class")
[1] "GtkTextIter" "GBoxed"      "RGtkObject"
```

```
$end
<pointer: 0x116458ec0>
attr(,"interfaces")
character(0)
attr(,"class")
[1] "GtkTextIter" "GBoxed"      "RGtkObject"
```

The current selection is returned by the method getSelectionBounds, as a list of the same structure. If there is no selection, then retval=FALSE.

We can also obtain an iterator for a specific position in a document. The method getIterAtLine will return an iterator pointing to the start of the line, which is specified by a 0-based line number. The method getIterAtLineOffset has an additional argument to specify the offset for a given line. An offset counts the number of individual characters and keeps track of the fact that the text encoding, UTF-8, may use more than one byte per character. For example, we might request the seventh character of the first line:

```
iter <- buffer$getIterAtLineOffset(0, 6)
iter$iter$getChar()   # unicode , not text
```

[1] 105

In addition to the text buffer, a text view also has the method getIterAtLocation to return the iterator indicating the between-word space in the buffer closest to the point specified in x-y coordinates.

Once we obtain an iterator, we typically enter a loop that performs some operation on the text at the iterator position and updates the iterator with each iteration. This requires retrieving the text to which an iterator refers. The character at the iterator position is returned by getChar. We obtain the first character in the buffer:

```
bounds$start$getChar()   # unicode
```

[1] 76

To obtain the text between two text iterators, call the getText method on the left iterator, passing the right iterator as an argument:

```
bounds$start$getText(bounds$end)
```
