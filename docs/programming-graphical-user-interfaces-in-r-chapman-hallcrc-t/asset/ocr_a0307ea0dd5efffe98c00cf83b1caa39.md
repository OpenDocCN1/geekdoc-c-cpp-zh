![](bbox=[0.21, 0.09, 0.82, 0.38])

Figure 4.3: A simple GUI for the EBImage package illustrating many selection widgets.

The svalue method returns a logical indicating whether the widget is in the checked state. Use svalue<- to set the state. The label's value is returned by the [method, and can be adjusted through [<-. (We take the abstract view that the user is selecting, or not, from the length-1 vector, so [ is used to set the data to select from).

The default handler would be when the state toggles. If it is desired that the handler be called only in the TRUE state, say, we need to check within the handler for this. For example:

```
```r
window <- gwindow("checkbox example")
check_button <- gcheckbox("label", cont = window,
 handler = function(h,...) {
 if(svalue(h$obj)) # it is checked
 print("define handler here")
 })
```
```

# Radio buttons

A radio-button group allows the user to choose one of a few items. A radio-button group object is returned by gradio. The items to choose from are specified as a vector of values to the items argument (two or more). These items may be displayed horizontally or vertically (the default) as specified by the horizontal argument, which expects a logical. The selected argu-