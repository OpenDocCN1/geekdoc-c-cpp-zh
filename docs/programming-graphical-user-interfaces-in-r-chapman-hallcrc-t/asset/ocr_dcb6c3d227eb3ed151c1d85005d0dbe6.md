# Radio-button groups

GTK+ provides two widgets for discrete, state variables that accept more than two possible values: combo boxes, discussed in the next section, and radio buttons. The gtkRadioButton constructor creates an instance of GtkRadioButton, an extension of GtkCheckButton. Each radio button belongs to a group, and only one button in a group may be active at once.

# Example 8.6: Basic radio-button usage

When we construct a radio button, we need to add it to a group. There is no explicit group object; rather, the buttons are chained together as a linked list. By default, a newly constructed button is added to its own group. If the group list is passed to the constructor, the newly created button is added to the group.

```
labels <- c("two.sided", "less", "greater")
radiogp <- list()    # list for group
radiogp[[labels[1]]] <- gtkRadioButton(label=labels[1])
for(label in labels[-1])
    radiogp[[label]] <- gtkRadioButton(radiogp, label=label)
```

As a convenience, there are constructor functions ending with FromWidget that determine the group from a radio button belonging to the group. As we will see in our second example, this allows for a more natural supply idiom that avoids the need to allocate a list and populate it in a for loop.

We add each button to a vertical box:

```
window <- gtkWindow(); window$setTitle("Radio group example")
vbox <- gtkVBox(FALSE, 5); window$add(vbox)
sapply(radiogp, gtkBoxPackStart, object = vbox)
```

We can set and query which button is active:

```
vbox[[3]]$setActive(TRUE)
sapply(radiogp, '', 'active')
```

two.sided    less   greater
FALSE    FALSE    TRUE

The toggle signal is emitted when a button is toggled. We need to connect a handler to each button:

```
sapply(radiogp, gSignalConnect, "toggled", # connect each
       f = function(button, data) {
           if(button$active()) # set before callback
               message("clicked", button$getLabel(),"\n")
       })
```