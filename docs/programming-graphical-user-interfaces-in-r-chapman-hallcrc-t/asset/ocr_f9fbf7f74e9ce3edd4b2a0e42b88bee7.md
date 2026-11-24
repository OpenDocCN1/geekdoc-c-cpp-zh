```
font <- qfont(family = "helvetica", pointsize = 12,
weight = Qt$QFont$Bold, italic = TRUE)
```

The font for a widget is stored in the font property. For example, we change the font for a label:

```
label <- Qt$QLabel("Text for the label")
label$setFont( < - font
```

The QFont class has several methods to query the font and to adjust properties. For example, there are the methods setFamily, setUnderline, setStrikeout, and setBold among others.

To discover which fonts are available from the windowing system, construct a QFontDatabase and call its methods, like families, pointSizes, styles, etc.

# Styles

# Palette

Every platform has its own distinct look and feel, and an application should generally conform to platform conventions. Qt hides these details from the application. Every widget has a palette, stored in its palette property and represented by a QPalette object. A QPalette maps the state of a widget to a group of colors that is used for painting the widget. The possible states are active, inactive, and disabled. Each color within a group has a specific role, as enumerated in QPalette::ColorRole. Examples include the color for the background (Window), the foreground (WindowText), and the selected state (Highlight). Qt chooses the correct default palette depending on the platform and the type of widget. We can change the colors used in rendering a widget by manipulating the palette.

# Style sheets

Cascading style sheets (CSS) are used by web designers to decouple the layout and look and feel of a web page from the content of the page. In Qt it is also possible to customize the rendering of a widget using CSS syntax. The supported syntax is described in the overview on style sheets provided with Qt documentation and is not summarized here, as it is quite readable.

The style sheet for a widget is stored in its styleSheet property, as a string. For example, for a button, we could set the background to white and the foreground to red (see Figure 12.2):

```
button <- Qt$QPushButton("Style sheet example")
button$show()
button$styleSheet <- -
"QPushButton {color: red; background: white}"
```

The CSS syntax may be unfamiliar to R programmers, so the qtbase package provides an alternative interface that is reminiscent of the par function. We specify the above style sheet in this syntax: