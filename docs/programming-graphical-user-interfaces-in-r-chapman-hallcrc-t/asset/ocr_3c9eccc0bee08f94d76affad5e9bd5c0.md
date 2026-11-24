```
do_play ()
}
```

The use of <<- in the handler illustrates a typical issue in GUI design in R. User input changes the state of the application through callback functions. These callbacks need to modify variables in some shared scope, which may be application-wide or specific to a component. The lexical scoping rules of R, i.e., nesting of closures, has proven to be a useful strategy for managing GUI state. In the above case, we simply modify the global environment, which encloses `click_handler`. When this is inconvenient, direct manipulation of environment objects is sometimes a feasible option. If the scale of the GUI demands more formal mechanisms, we recommend the reference class framework from the methods package.

Validation of user input is an important task for a GUI. In the above example, the `click_handler` function checks to see if the user terminated the game early and issues a message.

At this point, we have a data model, a view of the model, and the logic that connects the two, but we still need to implement some of the functions to tie it together.

This next function draws either an “x” or an “o.” It does so using the lines function. The z argument contains the coordinates of the square to draw.

```
draw.move <- function(z,type="x*") {
i <- max(1,min(3,z[1])); j <- max(1,min(3,z[2]))
if(type == "x*") {
lines(i + c(.1,.9),j + c(.1,.9))
lines(i + c(.1,.9),j + c(.9,.1))
} else {
theta <- seq(0,2*pi,length=100)
lines(i + 1/2 + .4*cos(theta), j + 1/2 + .4*sin(theta))
}
}
```

We could use text to place a text “x” or “o,” but this may not scale well if the GUI is resized. Most GUI layouts allow for dynamic resizing. This is necessary to handle the variety of data a GUI will display. Even the labels, which one generally considers static, will display different text depending on the language (as long as translations are available).

This function is used to test whether a game is finished:

```
is.finished <- function() {
(any(abs(rowSums(board)) == 3) ||
any (abs(colSums(board)) == 3) ||
abs (sum(diag(board))) == 3 ||
abs(sum(diag(apply(board, 2, rev)))) == 3)
```