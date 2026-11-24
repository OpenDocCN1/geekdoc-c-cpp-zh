
```r
numVars <- get_numeric.vars(DF)
tkconfigure(x_combo, values = numVars)
if(! tclvalue(e$x) %in% numVars)
    tclvalue(e$x) <- " "
# bivariate
avail_factors <- get_two_level_factor(DF)
supply(list(factor_combo, var_equal_check),
    function(W) {
    val <- if(length(avail_factors)) "!" else " "
    tcl(W, "state", sprintf("%sdisabled", val))
    })
tkconfigure(factor_combo, values = avail_factors)
if(!tclvalue(e$f) %in% avail_factors)
    tclvalue(e$f) <- " "
}
    })
update_ui()
tkbind(data_combo, "<<ComboboxSelected>>", update_ui)
```

This function could be bound to a “refresh” button, or we could arrange to have it called in the background. Using the after command we could periodically check for new data frames, using a task callback. We can call this every time a new command is issued. As the call could potentially be costly, we call only if the available data frames have been changed. Here is one way to arrange that:

```r
require(digest)
create_function <- function() {
    .DFs <- digest(ProgGUIinR:::avail_dfs())
    f <- function(...) {
    if((val <- digest(ProgGUIinR:::avail_dfs())) != .DFs) {
    .DFs <- val
    update_ui()
    }
    return(TRUE)
    }
}
```

Then to create a task callback we have:

```r
id <- addTaskCallback(create_function())
```

## Tcl/Tk: Text, Tree, and Canvas Widgets

This chapter focuses on a few of the more complex widgets of Tk, primarily the text widget, the treeview widget, and the canvas widget.

### 20.1 Scroll bars

Tk has several scrollable widgets – those that use scroll bars. Widgets that accept a scroll bar (without too many extra steps) have the options xscrollcommand and yscrollcommand. For these, to use scroll bars in tcltk requires two steps: the scroll bars must be constructed and bound to some widget, and that widget must be told it has a scroll bar. This way changes to the widget can update the scroll bar and vice versa. Suppose purpose is a container widget and widget has these options, then the following will set up both horizontal and vertical scroll bars.

```r
xscr <- ttkscrollbar(parent, orient = "horizontal",
command = function(...) tkview(widget, ...))
yscr <- ttkscrollbar(parent, orient = "vertical",
command = function(...) tkyview(widget, ...))
```

The tkxview and tkyview functions set the part of the widget being shown. To link the widget back to the scroll bar, the set command is used in a callback to the scroll command. For this example we configure the options after the widget is constructed, but this can be done at the time of construction as well. Again, the command takes a standard form:

```r
tkconfigure(widget,
xscrollcommand = function(...) tkset(xscr, ...),
yscrollcommand = function(...) tkset(yscr, ...))
```

Although scroll bars can appear anywhere, the conventional place is on the right and lower side of the parent. The following adds scroll bars using the grid manager. The combination of weights and stickiness below will cause the scroll bars to expand as expected if the window is resized.

```r
tkgrid(widget, row = 0, column = 0, sticky = "news")
tkgrid(yscr, row = 0, column = 1, sticky = "ns")
tkgrid(xscr, row = 1, column = 0, sticky = "ew")
tkgrid.columnconfigure(parent, 0, weight = 1)
tkgrid.rowconfigure(parent, 0, weight = 1)
```

This is a bit tedious, but it does give the programmer some flexibility in arranging scroll bars. For subsequent usage, we turn the above into the function addScrollbars (not shown). In base Tk, there are no simple means to hide scroll bars when they are not needed, although the tcltk2 package has some code that may be employed for that.

### 20.2 Multiline text widgets

The tktext widget creates a multiline text-editing widget. If constructed with no options but a parent container, the widget can have text entered into it by the user:

```r
window <- tkToplevel()
tkwm.title(window, "Simple tktext example")
txt.widget <- tktext(window)
addScrollbars(window, txt.widget)
```

The text widget is not a themed widget; hence it has numerous arguments to adjust its appearance. We mention a few here and leave the rest to be discovered in the manual page (along with much else). The arguments width and height are there to set the initial size, with values specifying number of characters and number of lines (not pixels; to convert see Section 17.3). The actual size is font dependent, with the default for 80 by 24 characters. The wrap argument, with a value from "none", "char", or "word", indicates whether wrapping is to occur, and, if so, does it happen at any character or only a word boundary. The argument undo takes a logical value indicating whether the undo mechanism should be used. If so, the control-z keyboard shortcut or the subcommand tktext edit can be used to undo a change

### Inserting text

Inserting text can be done through the tktext insert subcommand. This shows how we can use \n to add new lines:

```r
tkinsert(txt.widget,
         "1.0",
         paste("Lorem ipsum dolor",
               "sit amet,", sep = "\n"))
```

Images and other windows can be added to a text buffer, but we do not discuss that here. The value "1.0" is an index (described below) marking the beginning of the buffer.

### Getting text

The `tktext get` subcommand is used to retrieve the text in the buffer. We specify what part of the text buffer should be returned using indices. The following shows how to retrieve the entire contents of the buffer:

```r
value <- tkget(txt_widget, "1.0", "end")
as.character(value)    # wrong way
```

```r
[1] "Lorem" "ipsum" "dolor" "sit"   "amet,"
```

```r
tclvalue(value)
```

```r
[1] "Lorem ipsum dolor\nsit amet,\n"
```

The return value is of class tclObj. The above example shows that coercion to character should be done with tclvalue and not as.character to preserve the distinction between spaces and line breaks.

### Indices

As with the entry widget, several commands take indices to specify position within the text buffer. Only, for the multiline widget are both a line and character needed in some instances. These indices can be specified in many ways. We can use row and character numbers separated by a period in the pattern line.char. The line is 1-based; the column 0-based (e.g. 1.0 says start on the first row and first character). In general, we can specify any line number and character on that line, with the keyword end to refer to the last character on the line.

Text buffers may carry transient marks. Predefined marks include end, to specify the end of the buffer, insert, to track the insertion point in the text buffer were the user to begin typing, and current, which follows the character closest to the mouse position.

The specification

```r
value <- tkget(txt_widget, "1.0", "end")
```

uses the index 1.0 to refer to the beginning of the buffer and the mark "end" to refer to the character after the end.

As well, pieces of text may be tagged. The format tag.first and tag.last index the range of the tag tag. Marks and tags are described further below. If the x-y position of the spot is known (through percent substitutions, say) the index can be specified by position, as x.y.

Indices can also be adjusted relative to the above specifications. This adjustment can be by a number of characters (chars), index positions (indices), or lines. For example, insert + 1 lines refers to one line under the point. The values linestart, lineend, wordstart, and wordend are also available. So, insert linestart refers to the beginning of the line from the insert point, end -1 wordstart refers to the beginning of the last word in the buffer and end - 1 chars wordend refers to the ending of the last word in the buffer. (The end index refers to the character just after the new line, so we go back two steps.)

### Deleting text

The text between two indices can be deleted using tkdelete, as with tkdelete(text_widget, "1.0", "end"), which would clear the entire buffer's contents.

### Panning the buffer: tksee

After text is inserted, the visible part of the buffer may not be what is desired. The tktext see subcommand is used to position the buffer on the specified index, its lone argument.

### Tags

Tags are a means to assign a name to characters within the text buffer. Tags can be used to adjust the foreground, background, and font properties of the tagged characters from those specified globally at the time of construction of the widget, or configured thereafter. Tags can be set when the text is inserted by appending to the argument list, as with:

```r
tkinsert(text_widget, "end", "last words", "lastWords",)
```

Tags can be set after the text is added through the tktext tag add subcommand, using indices to specify location. The following marks the first word with the first_word tag:

```r
tktag.add(text_widget, "first_word", "1.0 wordstart", "1.0 wordend")
```

The tktext tag configure can be used to configure properties of the tagged characters. For example:

```r
tktag.configure(text_widget, "first_word", foreground = "red", font = "helvetica 12 bold")
```

There are several other configuration options for a tag. From within an R session, a cryptic list can be produced by calling the subcommand tktext tag configure without a value for configuration.

### Selection

The current selection, if any, is indicated by the sel tag, with sel.first and sel.last providing indices to refer to the selection (assuming the option exportSelection was not modified). These tags can be used with tkget to retrieve the currently selected text. An error will be thrown if there is no current selection. To check whether there is a current selection, the following can be used:

```r
has_selection <- function(W) {
  ranges <- tclvalue(tcl(W, "tag", "ranges", "sel"))
  length(ranges) > 1 || ranges != ""
}
```
