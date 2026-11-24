
![](img/b954c997605e3b9e63bd4fa3699aae4a_258_0.png)

Figure 13.1: A mock GUI illustrating various layout managers provided by Qt.

```cpp
grid_layout$addWidget(fake_table, row=0, column=0,
                      rowspan=1, colspan=1)
grid_layout$addWidget(notebook, 0, 1)
grid_layout$addLayout(button_layout, 1, 1)
```

Next, we construct our buttons and add them to the box putting 12 pixels of space between the last two.

```cpp
b <- sapply(c("OK", "Cancel", "Help"),
            function(i) Qt$QPushButton(i))
button_layout$setDirection(Qt$QBoxLayout$RightToLeft)
button_layout$addStretch(1L)    # stretch
button_layout$addWidget(b$OK)
button_layout$addWidget(b$Cancel)
button_layout$addSpacing(12L)   # spacing
button_layout$addWidget(b$Help)
```

We added a stretch, which acts much like a spring, to pack our buttons against the right side of the box. A fixed space of 12 pixels is inserted between the “Cancel” and “Help” buttons.

The notebook widget is constructed next, with a single page:

```cpp
notebook_page <- Qt$QWidget()
notebook$addTab(notebook_page, "Tab label")
notebook$setTabToolTip(0, "A notebook page with a form")
```

The form layout allows us to create standardized forms where each row contains a label and a widget. Although this could be done with a grid layout, using the form layout is more convenient and allows Qt to style the page as appropriate for the underlying operating system. We place a form layout in the notebook page and populate it:

```cpp
form_layout <- Qt$QFormLayout()
notebook_page$setLayout(form_layout)
l <- apply(c("name", "rank", "snumber"), Qt$QLineEdit)
form_layout$addRow("Name", l$name)
form_layout$addRow("Rank", l$rank)
form_layout$addRow("Serial number", l$snumber)
```

Each addRow call adds a label and an adjacent input widget, in this case a text entry.

This concludes our cursory demonstration of layout in Qt. We have constructed a mock-up of a typical application layout using the box, grid, and form layout managers.

## 13.1 Layout basics

## Adding and manipulating child components

We will demonstrate the basics of layout in Qt with a horizontal box layout, QHBoxLayout:

```cpp
layout <- Qt$QHBoxLayout()
```

QHBoxLayout, like all other layouts, is derived from the QLayout base class. Details specific to box layouts are presented in Section 13.2.

A layout is not a widget. Instead, a layout is set on a widget, and the widget delegates the layout of its children to the layout object:

```cpp
widget <- Qt$QWidget()
widget$setLayout(layout)
```

Child widgets are added to a container through the addWidget method:

```cpp
layout$addWidget(Qt$QPushButton("Push Me"))
```

In addition to adding child widgets, we can nest child layouts by calling addLayout.

Internally, layouts store child components as items of class QLayoutItem. The item at a given index (0-based) is returned by the itemAt method. We get the first item in our layout:

```cpp
item <- layout$itemAt(0)
```

The actual child widget is retrieved by calling the widget method on the item:

```cpp
button <- item$widget()
```

Qt provides the methods removeItem and removeWidget to remove an item or widget from a layout:

```cpp
layout$removeWidget(button)
```

Although the widget is no longer managed by a layout, its parent widget is unchanged. The widget will not be destroyed (removed from memory) as long as it has a parent. Thus, to destroy a widget, we should set the parent of the widget NULL using setParent:

```cpp
button$setParent(NULL)
```

## Size and space negotiation

The allocation of space to child widgets depends on several factors. The Qt documentation for layouts spells out the steps well:1

- 1. All the widgets will initially be allocated an amount of space in accordance with their sizePolicy and sizeHint.
- 2. If any of the widgets have stretch factors set, with a value greater than zero, then they are allocated space in proportion to their stretch factor.
- 3. If any of the widgets have stretch factors set to zero they will get more space only if no other widgets want the space. Of these, space is allocated to widgets with an expanding size policy first.
- 4. Any widgets that are allocated less space than their minimum size (or minimum size hint if no minimum size is specified) are allocated this minimum size they require. (Widgets don't have to have a minimum size or minimum size hint, in which case the stretch factor is their determining factor.)
- 5. Any widgets that are allocated more space than their maximum size are allocated the maximum size space they require. (Widgets do not have to have a maximum size, in which case the stretch factor is their determining factor.)

Every widget returns a size hint to the layout from the sizeHint method/property. The interpretation of the size hint depends on the sizePolicy property. The size policy is an object of class QSizePolicy.

<http://doc.qt.nokia.com/4.7/layout.html>

Table 13.1: Possible size policies from QSizePolicy

| Policy | Meaning |
|---|---|
| Fixed | Require the size hint exactly |
| Minimum | Treat the size hint as the minimum, allowing expansion |
| Maximum | Treat the size hint as the maximum, allowing shrinkage |
| Preferred | Request the size hint, but allow for either expansion or shrinkage |
| Expanding | Treat like Preferred, except the widget desires as much space as possible |
| MinimumExpanding | Treat like Minimum, except the widget desires as much space as possible |
| Ignored | Ignore the size hint and request as much space as possible |

It contains a separate policy value, taken from the QSizePolicy enumeration, for the vertical and horizontal directions. If a layout is set on a widget, then the widget inherits its size policy from the layout. The possible size policies are listed in Table 13.1.

As an example, consider QPushButton. It is the convention that a button will allow horizontal, but not vertical, expansion. It also requires enough space to display its entire label. Thus, a QPushButton instance returns a size hint depending on the label dimensions and has the policies Fixed and Minimum as its vertical and horizontal policies respectively. We could prevent a button from expanding at all:

```cpp
button <- Qt$QPushButton("No expansion")
button$setSizePolicy(vertical = Qt$QSizePolicy$Fixed,
horizontal = Qt$QSizePolicy$Fixed)
```

Thus, the sizing behavior is largely inherent to the widget or its layout, if any, rather than any parent layout parameters. This is a major difference from GTK+, where a widget can request only a minimum size, and all else depends on the parent container widget. The Qt approach seems better at encouraging consistency in the layout behavior of widgets of a particular type.

Most widgets attempt to fill the allocated space; however, this is not always appropriate, as in the case of labels. In such cases, the widget will not expand and needs to be aligned within its space. By default, the widget is centered. We can control the alignment of a widget via the setAlignment method. For example, we align the label to the left side of the layout through:

```cpp
label <- Qt$QLabel("Label")
layout$addWidget(label)
layout$setAlignment(label, Qt$Qt$AlignLeft)
```

Alignment is also possible to the top, bottom, and right. The alignment values are flags and may be combined with | to specify both vertical and horizontal alignment.

The spacing between every cell of the layout is in the spacing property. The following requests five pixels of space:

```cpp
layout$spacing <- 5L
```

## 13.2 Box layouts

Box layouts arrange child widgets as if they were packed into a box in either the horizontal or vertical orientation. The QHBoxLayout class implements a horizontal layout, whereas QVBoxLayout provides a vertical one. Both of these classes extend the QBoxLayout class, where most of the functionality is documented. We create a horizontal layout and place it in a window:

```cpp
hbox <- Qt$QHBoxLayout()
widget <- Qt$QWidget()
widget$setLayout(hbox)
```

Child widgets are added to a box container through the addWidget method:

```cpp
buttons <- sapply(letters[1:3], Qt$QPushButton)
sapply(buttons, hbox$addWidget)
```

The direction property specifies the direction in which the widgets are added to the layout. By default, this is left to right (top to bottom for a vertical box).

The addWidget method for a box layout takes two optional parameters: the stretch factor and the alignment. Stretch factors proportionally allocate space to widgets when they expand.2 However, recall that the widget size policy and hint can alter the effect of a stretch factor. After the child has been added, the stretch factor can be modified with setStretchFactor:

```cpp
hbox$setStretchFactor(buttons[[1]], 2.0)
```

If the layout later grows horizontally, the first button will grow (stretch) at twice the rate of the other buttons.

2For those familiar with GTK+, the difference between a stretch factor of 0 and 1 is roughly equivalent to the difference between “FALSE” and “TRUE” for the value of the expand parameter to gtkBoxPackStart.
