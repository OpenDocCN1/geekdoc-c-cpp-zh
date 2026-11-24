![](bbox=[0.17, 0.1, 0.87, 0.27])

Figure 14.1: Message dialog boxes. The left one was made with the convenient static method, the right – with more detail – using QMessageBox methods.

of button corresponds to a fixed type of response. The standard button/response codes are listed in the QMessageBox::StandardButton enumeration. In this case, there is only a single button, "QMessageBox$Ok". The dialog is modal, meaning that the user cannot interact with the "parent" window until he or she responds. If the parent is NULL, as in this case, input to all windows is blocked. Specifying the parent will automatically position the dialog near its parent, and if the parent is destroyed, the dialog is destroyed, as well. Additional arguments specify the available buttons/responses and the default response. We have relied on the default values for these.

For more control over the appearance and behavior of the dialog, we may take a more gradual path. Here, we construct an instance of QMessageBox. It is possible to specify several properties at construction. The following is how we might construct a warning dialog:

```
```
dialog <- Qt$QMessageBox(title = Qt$QMessageBox$Warning,
         title = "Warning",
         text = "Warning text...",
         buttons = Qt$QMessageBox$Ok,
         parent = NULL)
```
```

This call introduces the icon property, which is a code from the QMessageBox::Icon enumeration and identifies a standard, themeable icon. The icon also implies the message type, just as a button implies a response type. We also need to specify the possible responses with the "buttons" argument.

Our dialog is already sufficiently complete to be displayed. However, we have the opportunity to specify further properties. Two of the most useful are informativeText and detailedText:

```
```
dialog$informativeText <- "Less important warning information"
```
```