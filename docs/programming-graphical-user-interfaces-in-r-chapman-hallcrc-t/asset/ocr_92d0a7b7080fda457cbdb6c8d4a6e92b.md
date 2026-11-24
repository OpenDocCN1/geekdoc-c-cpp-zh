```
window <- gwindow("Example of gtree")
group <- ggroup(cont = window, horizontal = FALSE)
label <- glabel("Click on the tree to investigate the
partition", cont = group)
tree <- gtree(offspring, cont = group, expand = TRUE)
```

A single click is used to expand the tree. Here we create a binding to a double-click event to create a basic graphic. The party vignette shows how to make more complicated – and meaningful – graphics for this model fit.

```
addHandlerDoubleclick(tree, handler = function(h, ...) {
  node <- as.numeric(value(h$obj))
  if(nodes(gt, node)[[1]]$terminal) { # if terminal plot
    weights <- as.logical(nodes(gt,node)[[1]]$weights)
    plot(response(gt)[weights, ])
  }
})
```

# 4.7 Actions, menus, and toolbars

Actions are non-graphical objects representing an application command that is executable through one or more widgets. Actions in gWidgets are created through the gaction constructor. The arguments are label, tooltip, icon, key.accel, parent, and the standard handler and action.

The label appears as the text on a button, a menu item, or a toolbar button, whereas the icon will decorate the same, if possible. For some toolkits, the tooltip pops up when the mouse hovers. The parent argument is used to specify a widget whose top-level container will process the shortcut.

**Methods** The main methods for actions are svalue<- to set the label text and enabled<- to adjust whether the widget is sensitive to user input. All proxies of the action are set through one call. There is no method to invoke the action.

**Buttons** An action can be assigned to a button by setting it as the action argument of the gbutton constructor, in which case all other arguments for the constructor are ignored.

```
window <- gwindow("gaction example")
action <- gaction("click me", tooltip = "Click for a message",
icon = "ok",
handler = function(h, ...) {
```