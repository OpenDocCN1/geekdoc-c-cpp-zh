![](bbox=[0.195, 0.092, 0.845, 0.365])

Figure 8.7: An implementation of RStudio's™ manipulate package in RGtk2.

```
label = checkbox(FALSE, label = "Draw Labels")
)
```

The first argument is an expression, possibly containing parameters, that produces a plot. The other arguments create widgets that control the parameter values in the plotting expression. There are three basic controls: a slider, a picker (combo box), and a checkbox. The constructors have a terse but simple set of arguments. A main task ahead will be mapping these controls to one of GTK+'s widgets.

For now, we begin by defining our Manipulate class to have two properties: one to hold the expression and the other to hold a list of controls.

```
Manipulate <- setRefClass("Manipulate",
fields=list(
.code="ANY",
.controls="list"
))
```

When one of the controls is changed, the entire plot will be redrawn. The following handler will be assigned to each control. Note that each control is expected to provide its own get_value method.

```
Manipulate$methods(
get_values = function() {
apply(.controls,
function(control) control$get_value(),
simplify=FALSE) # return a list
```