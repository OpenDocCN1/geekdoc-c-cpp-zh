# 9.6.1 Spacing, Stretching, and Struts

Without using Designer, you can use the API of QLayout directly to specify spacers, stretches, and struts between widgets. Box layouts, for example, offer the following functions:

+   - addSpacing(int size) adds a fixed number of pixels to the end of the layout.
+   - addStretch(int stretch = 0) adds a stretchable number of pixels. It starts at a minimum amount and stretches to use all available space. In the event of multiple stretches in the same layout, this can be used as a growth factor.
+   - addStrut(int size) imposes a minimum size to the perpendicular dimension (i.e., the width of a QVBoxLayout or the height of an QHBoxLayout).

Revisiting Example 9.7, you can see how to make the layout behave a little better during resizing. Figure 9.13 shows the results of adding some stretch and some spacing to this application.

![](bbox=[0.245, 0.47, 0.755, 0.665])

FIGURE 9.13 Improved Layout with Stretch and Spacing

Normally, layouts try to treat all widgets equally. When you want one widget to be off to a side or pushed away from another, you can use stretches and spacing to deviate from that norm. Example 9.9 demonstrates how to use stretches and spacing.

```
EXAMPLE 9.9 src/layouts/stretch/cardtable.cpp

[ ... ]
row = new QHBoxLayout();
row->addWidget(new Card("td"));
row->addWidget(new Card("js"));
```