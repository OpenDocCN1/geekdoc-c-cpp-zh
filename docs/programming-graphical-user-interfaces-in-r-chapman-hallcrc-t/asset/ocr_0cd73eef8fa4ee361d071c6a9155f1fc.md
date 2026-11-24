```
[1] FALSE
```

There is an S3 method for print on QWidget that invokes show. Whenever a widget is shown, all of its children are also made visible. The method raise will raise the window to the top of the stack of windows.

Similarly, the property enabled controls whether a widget is sensitive to user input, including mouse events.

```
```
button <- Qt$QPushButton("button")
button$enabled <- FALSE
```
```

Only one widget can have the keyboard focus at once. The user shifts focus by tab-key navigation or mouse clicks (although this behavior can be customized, cf. focusPolicy). When a widget has the focus, its focus property is TRUE. The property is read-only; the focus is shifted programmatically to a widget by calling its setFocus method.

Qt has a number of mechanisms for the user to query a widget for some description of its purpose and usage. Tooltips, stored as a string in the toolTip property, may be shown when the mouse hovers over the widget. Similarly, the statusTip property holds a string to be shown in the status bar instead of in a pop-up window. Finally, Qt provides a “What’s This?” tool that will show the text in the whatsThis property in response to a query, such as pressing SHIFT+F1 when the widget has focus.

Except for top-level windows, the position and size of a widget are determined automatically by a layout algorithm; see Chapter 13. To specify the size of a top-level window, manipulate the size property, which holds a QSize object:

```
```
widget$size <- qsize(400, 400)
# or
widget$resize(400, 400)
widget$show()
```
```

We create the QSize object with the qsize convenience function implemented by the qtbase package. The resize method is another convenient shortcut. We should generally configure the size of a window before showing it, as this helps the window manager place the window optimally.

# Fonts

Fonts in Qt are represented by the QFont class. The qtbase package defines a convenience constructor for QFont called qfont. The constructor accepts a family, such as helvetica; pointsize, an integer; weight, an enumerated value such as Qt$QFont$Light (or Normal, DemiBold, Bold, or Black); and whether the font should be italicized, as a logical. Defaults are obtained from the application font, returned by Qt$qApplication$font().

For example, we could create a 12-point, bold, italicized font from the Helvetica family with: