
table$attach(size_label, left.attach = 0, 1, top.attach = 0, 1,
    xoptions = c("expand"), yoptions = "fill")
table$attach(size.combo, left.attach = 1, 2, top.attach = 0, 1,
    xoptions = "fill", yoptions = "")
##
table$attach(diag_label, left.attach = 0, 1, top.attach = 1, 2,
    xoptions = c("expand", "fill"),
    yoptions = c("expand", "fill"))
##
table$attach(diag.align, left.attach = 1, 2, top.attach = 1, 2,
    xoptions = c("expand", "fill"), yoptions = "")
##
table$attach(submit.vbox, left.attach = 1, 2, top.attach = 2, 3,
    xoptions = "", yoptions = c("expand", "fill"))

The labels are allowed to expand and fill in the x direction, because correct alignment, to the right, requires them to have the same size. The combo box is instructed to fill its space, as it would otherwise be undesirably small, due to its short menu items.

We can add spacing to the right of cells in a particular row or column.

```
table$setColSpacing(0, 5)
```

We complete the example by placing the table into a window:

```
window <- gtkWindow(show = FALSE)
window['border-width'] <- 14
window$setTitle("GtkTable Example")
window$add(table)
```

## RGtk2: Basic Components

### 8.1 Buttons

The button is the very essence of a GUI. It communicates its purpose to the user and executes a command in response to a simple click or key press. In GTK+, a basic button is usually constructed using gtkButton, as the following example demonstrates.

### Example 8.1. Button constructors

```
window <- gtkWindow(show = FALSE)
window$setTitle("Various buttons")
window$setDefaultSize(400, 25)
hbox <- gtkHBox(homogeneous = FALSE, spacing = 5)
window$add(hbox)
button <- gtkButtonNew()
button$setLabel("long way")
hbox$packStart(button)
hbox$packStart(gtkButton(label = "label only") )
hbox$packStart(gtkButton(stock.id = "gtk-ok") )
hbox$packStart(gtkButtonNewWithMnemonic("_Mnemonic") )
window$show()
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_147_0.png)

Figure 8.1: Various buttons.

A GtkButton is simply a clickable region on the screen that is rendered as a button. GtkButton is a subclass of GtkBin, so it will accept any widget as an indicator of its purpose. By far the most common button decoration is a label. The first argument of gtkButton, label, accepts the text for an automatically created GtkLabel. We have seen this usage in our “Hello World” example and others.

Passing the stock.id argument to gtkButton will use decorations associated with a so-called stock identifier (see Section 8.2). For example, “gtk-ok” would produce a button with a theme-dependent image (such as a check mark) and the “OK” label, with the appropriate mnemonic (see below) and language translation. The available stock identifiers are listed by gtkStockListIds.

The GtkButtonNewWithMnemonic constructor creates a button with a mnemonic. A mnemonic is a key press that will activate the button and is indicated by prefixing the character with an underscore. In our example, we pass the string “_Mnemonic”, so pressing Alt-M will effectively press the button.

### Signals

The clicked signal is emitted when the button is clicked with the mouse, when the associated mnemonic is pressed, or when the button has focus and the enter key is pressed. A callback can listen for this event to perform a command when the button is clicked.

### Example 8.2: Callback example for gtkButton

```
window <- gtkWindow(); button <- gtkButton("click me");
window$add(button)
gSignalConnect(button, "button-press-event", # just mouse
    f = function(widget, event, data) {
    print(event$getButton()) # which button
    return(FALSE) # propagate
    })
gSignalConnect(button, "clicked",
    f = function(widget, ...) { # keyboard too
    print("clicked")
    })
```

As buttons are intended to call an action immediately after being clicked, it is advisable to make them insensitive to user input when the action is not possible. For example, we set our button to be insensitive through:

```
button$setSensitive(FALSE)
```

Windows often have a default action. For example, if a window contains a form, the default action submits the form. If a button executes the

![](img/b954c997605e3b9e63bd4fa3699aae4a_149_0.png)

Figure 8.2: Example using stock buttons with extra spacing added between the delete and cancel buttons.

default action for the window, the button can be set so that it is activated when the user presses enter while the parent window has the focus. To implement this, the property can-default must be TRUE and the widget method grabDefault must be called. (This is not specific to buttons, but any widget that can be activatable.) The GtkDialog widget and its derivatives facilitate the use of buttons in this manner (see Section 7.3).

If the action that a button initiates is to be represented elsewhere in the GUI, say a menu bar, then a GtkAction object may be appropriate. Action objects are covered in Section 10.5.

### Example 8.3: Spacing between buttons

This example shows how to pack buttons into a box so that the spacing between the similar buttons is twelve pixels, while potentially dangerous buttons are separated from the rest by twenty-four pixels, as per the Apple human interface guidelines.

GTK+ provides the widget GtkButtonBox for organizing buttons in a manner consistent across an application. However, the default layout modes would not yield the desired spacing. As such, we will illustrate how to customize the spacing. We assume that our parent container, hbox, is a horizontal box container.

We include standard buttons, so we use the stock names and icons.

```
ok <- gtkButton(stock.id="gtk-ok")
cancel <- gtkButton(stock.id="gtk-cancel")
delete <- gtkButton(stock.id="gtk-delete")
```

We specify the padding as we pack the widgets into the box, from right to left, with padEnd:

```
hbox$packEnd(ok, padding = 0)
hbox$packEnd(cancel, padding = 12)
hbox$packEnd(delete, padding = 12)
hbox$packEnd(gtkLabel(""), expand = TRUE, fill = TRUE)
##
ok$grabFocus()
```

The padding occurs to the left and right of the child. The ok button is given no padding. The cancel button is packed with twelve pixels of spacing, which separates it from the ok button. Recognizing the delete button as potentially irreversible, we add twelve pixels of separation between it and the cancel button, for a total of twenty-four pixels. The blank label pushes

![](img/b954c997605e3b9e63bd4fa3699aae4a_150_0.png)

Figure 8.3: Various formatting for a label: wrapping, alignment, “ellipsizing,” and Pango markup.

the buttons against the right side of the box. In the last line, we instruct the ok button to grab focus, so that it becomes the default button:.

### 8.2 Static text and images

### Labels

The primary purpose of a label is to communicate the role of another widget, as we showed for the button. Labels are created by the gtkLabel constructor, which takes the label text as its first argument. This text can be set with either setLabel or setText and retrieved with either getLabel or getText(). The difference between the two is that the former respects formatting marks.

### Example 8.4: Label formatting

As most text in a GTK+ GUI is ultimately displayed by GtkLabel, there are many formatting options available. This example demonstrates a sample of these (Figure 8.3).

```
string <- "the quick brown fox jumped over the lazy dog"
## wrap by setting number of characters
basicLabel <- gtkLabel(string)
basicLabel$setLineWrap(TRUE)
basicLabel$setWrapChars(35)    # no. characters
## Set ellipsis to shorten long text
ellipsized <- gtkLabel(string)
ellipsized$setEllipsize("middle")
## Right justify text lines
## use xalign property for aligning entire block
rightJustified <- gtkLabel("right justify")
rightJustified$setJustify("right")
rightJustified["xalign"] <- 1

## PANGO markup
pangoLabel <- gtkLabel()
tmpl <- "<span foreground='blue' size='x-small'>%s</span>"
pangoLabel$setMarkup(sprintf(tmpl, string))
#
sapply(list(basicLabel, ellipsized,rightJustified), pangoLabel),
vbox$packStart(expand = TRUE, fill = TRUE)
window$showAll()
```

Many of the text formatting options are demonstrated in Example 8.4. Line wrapping is enabled with `setLineWrap`. Labels also support explicit line breaks, specified with "\n". The `setWidthChars` method is a convenience for instructing the label to request enough space to show a specified number of characters in a line. When space is at a premium, long labels can be ellipsized, i.e., have some of their text replaced with an ellipsis, "...". By default, this is turned off; to enable, call `setEllipsize`. The property `justify`, with values taken from `GtkJustification`, controls the alignment of multiple lines within a label. To align the entire block of text within the space allocated to the label, modify the `xalign` property, as described in Section 7.2.

**Pango markup** GTK+ allows markup of text elements using the `Pango` text attribute markup language, an XML-based format that resembles basic HTML. The method `setMarkup` accepts text in the format. Text is marked using tags to indicate the style. Some convenient tags are `<b>` for bold, `<i>` for italics, `<u>` for underline, and `<tt>` for monospace text. Hyperlinks are possible with `<a>`, as of version 2.18, and similar logic to `browseURL` is implemented for launching a web browser. Connect to the `activate_link` signal to override it. More complicated markup involves the `<span>` tag markup, such as `<span color='red'>some text</span>`. As with HTML, the text need to be escaped first so that designated entities replace reserved characters.

Although mostly meant for static text display, GtkLabel has some interactive features. If the `selectable` property is set to `TRUE`, the text can be selected and copied into the clipboard. Labels can hold mnemonics for other widgets; this is useful for navigating forms. The mnemonic is specified at construction time with `gtkLabelNewWithMnemonic`. The `setMnemonicWidget` method identifies the widget to which the mnemonic refers.

For efficiency reasons `GtkLabel` does not receive any input events. It lacks an underlying `GdkWindow`, meaning that there are no window-system resources allocated for receiving the events. Thus, to make a label inter-
