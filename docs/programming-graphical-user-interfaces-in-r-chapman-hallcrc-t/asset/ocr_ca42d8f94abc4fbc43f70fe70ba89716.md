```
layout <- Qt$QVBoxLayout()
window$setLayout(layout)
apply(radio_buttons, layout$addWidget)
radio_buttons[[1]]$setChecked(TRUE)
```

As with any other derivative of QAbstractButton, the checked state is stored in the checked property:

```
radio_buttons[[1]]$checked
```

```
[1] TRUE
```

The button's toggled signal is emitted when a button is checked or unchecked:

```
supply(radio_buttons, function(button) {
  qconnect(button, "toggled", function(checked) {
    if(checked) {
      message(sprintf("You checked %s.", button$text))
    }
  })
})
```

Managing the radio buttons in a list, as above, is often inconvenient and difficult to maintain. Instead, we can have a QButtonGroup instance manage the radio buttons:

```
btn_group <- Qt$QButtonGroup()
apply(radio_buttons, btn_group$addButton)
```

Since our button group is exclusive, we can query for the currently checked button through the checkedButton() method:

```
btn_group$checkedButton()$text
```

```
[1] "Weight < 3000"
```

As well, we can listen for events on the button group, rather than listen on each radio button, as was done above. This strategy makes it much easier to add (or remove) items, although we do need to add to (or remove from) both the layout and the button group.

# 14.6 Combo boxes

A combo box allows a single selection from a drop-down list of options. In this section, we describe the basic usage of QComboBox. This includes populating the menu with a list of strings and optionally allowing arbitrary input through an associated text entry. For the more complex approach of deriving the menu from a separate data model, see Section 15.3.