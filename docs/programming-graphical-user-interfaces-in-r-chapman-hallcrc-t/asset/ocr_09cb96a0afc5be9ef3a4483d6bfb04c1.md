```
label <- ttkLabel(parent, text = days[i])
tkgrid(label, row = 0, column = i-1, sticky = "")
})
## add days
sapply(seq_len(ProgGUIinR:::days.in.month(year, month)),
       function(day) {
         label <- ttkLabel(parent, text = day)
         row <- ProgGUIinR:::week.of.month(year, month, day)
         col <- ProgGUIinR:::day.of.week(year, month, day)
         tkgrid(label, row = 1 + row, column = col,
                sticky = "e")
       })
}
```

Next, we would like to incorporate the calendar widget into an interface that allows the user to scroll through month-by-month beginning with:

```
year <- 2000; month <- 1
```

Our basic layout will use a box layout with a nested layout for the step-through controls and another holding the calendar widget.

```
window <- tktoplevel()
frame <- ttkFrame(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both", side = "top")
c_frame <- ttkFrame(frame)
cal_frame <- ttkFrame(frame)
tkpack(c_frame, fill = "x", side = "top")
tkpack(cal_frame, expand = TRUE, anchor = "n")
```

Our step-through controls are packed in through a horizontal layout. We use anchoring and expand=TRUE to keep the arrows on the edge and the label with the current month centered, should the container be resized.

```
previous_button <- ttkLabel(c_frame, text = "<")
next_button <- ttkLabel(c_frame, text = ">")
current_month <- ttkLabel(c_frame)
##
tkpack(previous_button, side = "left", anchor = "w")
tkpack(current_month, side = "left", anchor = "center",
       expand = TRUE)
tkpack(next_button, side = "left", anchor = "e")
```

The set_month function first removes the previous calendar container and then redefines one to hold the monthly calendar. Then it adds in a new monthly calendar to match the year and month. The call to make_month creates the calendar. Packing in the frame after adding its child components makes the GUI seem much more responsive.

```
set_month <- function() {
```