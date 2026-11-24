used to tighten up the appearance. The example also illustrates a useful strategy: storing the widgets using a list for subsequent manipulations.

The following sets up the layout of the display and buttons:

```
buttons <- rbind(c(7:9, "", "", ""),
                 c(4:6, "*^", "/", ""),
                 c(1:3, "+*", "-", ""))
#
# window <- gwindow("gayout for a calculator", visible = FALSE)
group <- ggroup(cont = window, expand = TRUE, horiz = FALSE)
lyt <- glayout(cont = group, spacing = 2)
lyt[1, 1, anchor = c(-1,0)] <- # span 5 columns
  (eqn_area <- gedit("", cont = lyt))
lyt[2, 1.5, anchor = c(1,0)] <-
  (output_area <- glabel("", cont = lyt))
#
button_list <- list()
for(i in 3:5) {
  for(j in 1:5) {
    val <- buttons[i-2, j]
    lyt[i,j] <- (button_list[[val]] <- gbutton(val, cont=lyt))
  }
}
lyt[6,2] <- (button_list[["0"]] <- gbutton("0", cont = lyt))
lyt[6,3] <- (button_list[[""]] <- gbutton("", cont = lyt))
lyt[6,4:5] <- (eq_button <- gbutton(" = ", cont = lyt))
#
visible(window) <- TRUE
```

This code defines the handler for each button except the equals button and then assigns the handler to each button. This is done efficiently, using the generic addHandlerChanged. The handler simply pastes the text for each button into the equation area.

```
add_button <- function(h, ...) {
  cur_expr <- svalue(eqn_area)
  new_char <- svalue(h$obj)
  svalue(eqn_area) <- paste(cur_expr, new_char, sep = "")
  svalue(output_area) <- "" # clear label
}
sapply(button_list, addHandlerChanged, handler = add_button)
```

When the equals sign is clicked, the expression is evaluated, and, if there are no errors, the output is displayed in the label.

```
require(evaluate)
addHandlerClicked(eq_button, handler = function(h,...) {
  curExpr <- svalue(eqn_area)
  out <- try(evaluate::evaluate(curExpr, silent = TRUE))
```