![](bbox=[0.31, 0.09, 0.71, 0.19])

Figure 19.3: The ttk::scale widget with labels added.

# Scale widgets

The ttkscale constructor to produce a themeable scale (slider) control is missing.1 We can define our own simply enough:

```
ttkscale <- function(parent, ...)
tkwidget(parent, "ttk::scale", ...)
```

The orientation is set through the option orient, taking values of "horizontal" (the default) or "vertical". For sizing the slider, the length option is available.

To set the range, the basic options are from and to. There is no by option as of Tk 8.5. The constructor ttkscale (non-themed), has the option resolution to specify such a step amount. Also, the themeable slider does not have any label or tooltip indicating its current value.

As a work-around, we show how to display a vector of values by sliding through the indices and place labels at the ends of the slider to indicate the range (Figure 19.3). We write this using an R reference class.

```
Slider <- setRefClass("TtkSlider",
    fields = c("frame", "widget", "var", "x", "Y"),
    methods = list(
        initialize = function(parent, x, ...) {
            initFields(x = x, var = tclVar(1)),
            FUN = NULL, frame = ttkframe(parent))
        widget <<- ttkscale(frame, from = 1, to = length(x),
            variable = var, orient = "horizontal")
        ## For this widget, the callback is passed a value
        ## which we ignore here
        tkconfigure(widget, command = function(...) {
            if (is.function(FUN)) FUN(.self)
        })
        layout_gui()
        callSuper(...)
    },
}
```

1 As of the version of tcltk accompanying R 2.13.1.