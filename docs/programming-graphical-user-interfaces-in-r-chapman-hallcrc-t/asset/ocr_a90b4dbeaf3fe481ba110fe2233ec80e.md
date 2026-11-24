To respond to a drop event, we get the variable name, set the text of the label, and emit the variableNameDroppedVariableLabel signal:

```
qsetMethod("dropEvent", VariableLabel, function(event) {
    setForegroundRole(Qts$Palette$WindowText)
    mime_data <- event$mimeData()
    this$variable_name <- variableNameFromMimeData(mime_data)
    if(!is.null(variable_name)) {
        this$text <- variable_name
        variableNameDropped()
        setBackgroundRole(Qts$Palette$Window)
        event$acceptProposedAction()
    }
})
```

To complete the VariableLabel class, we override the paintEvent event to respect the rotation property. Drawing low-level graphics is beyond our scope. In short, we translate the origin to the center of the label rectangle, rotate the coordinate system by the angle, then draw the text:

```
qsetMethod("paintEvent", VariableLabel, function(event) {
    painter <- Qt$QPainter()
    painter$begin(this)
    painter$save()
    painter$translate(width / 2, height / 2)
    painter$rotate(-(rotation))
    rect <- painter$boundingRect(0, 0, 0, 0,
    Qt$Qt$AlignCenter, text)
    painter$drawText(rect, Qt$Qt$AlignCenter, text)
    painter$restore()
})
```

An XTabsWidget class Our main widget consists of three child widgets: two drop labels for the formula and a table widget to show the output. This could be extended to include a third variable for three-way tables, but we leave that exercise for the interested reader. The constructor simply calls two methods:

```
qsetClass("XTabsWidget", Qt$QWidget, function(parent = NULL) {
    super(parent)
    initWidgets()
    initLayout()
})
```

We do not list the initLayout method, as it simply adds the widgets to a grid layout. The initWidgets method initializes three widgets: