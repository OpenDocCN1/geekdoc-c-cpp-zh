There are a number of parameters controlling the sizing and spacing of the rows and columns. The concepts apply equally to both rows and columns, so we will limit our discussion to columns, without loss of generality. A minimum width is set through setColumnMinimumWidth. The actual minimum width will be increased, if necessary, to satisfy the minimal width requirements of the widgets in the column. If more space is available to a column than requested, the extra space is apportioned according to the stretch factor. A column stretch factor is set by calling the setColumnStretch method.

Since there are no stretch factors set in our example, the space allocated to each row and column would be identical when resized. To allocate extra space to the text area, we set a positive stretch factor for the third row and second column:

```
layout$setRowStretch(2, 1) # third row
layout$setColumnStretch(1,1) # second column
```

As it is the only item with a positive stretch factor, it will be the only widget to expand when the parent widget is resized.

The spacing between widgets can be set in both directions via the spacing property, or set for a particular direction with setHorizontalSpacing or setVerticalSpacing. The default values are derived from the style.

The method itemAtPosition returns the QLayoutItem instance corresponding to the specified row and column:

```
edit <- layout$itemAtPosition(0, 1)$widget()
```

The item method widget returns the corresponding widget. Removing a widget is similar to a box layout, using removeItem, or removeWidget. The methods rowCount and columnCount return the dimensions of the grid.

# 13.4 Form layouts

Forms can easily be arranged with the grid layout, but Qt provides a convenient high-level form layout (QFormLayout) that conforms to platform-specific conventions. A form consists of a number of rows, where each row has a label and an input widget. We create a form and add some rows for gathering parameters to the dnorm function:

```
window <- Qt$QWidget()
window$setWindowTitle("Wrapper for 'dnorm' function")
window$setLayout(layout <- Qt$QFormLayout())
apply(c("quantile", "mean", "sd"), function(statistic) {
layout$addRow(statistic, Qt$QLineEdit())
})
layout$addRow(Qt$QCheckBox("log"))
```