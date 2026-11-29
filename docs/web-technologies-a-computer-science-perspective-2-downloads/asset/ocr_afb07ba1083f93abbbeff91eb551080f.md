request to the server and display the results in the window containing the add-entry page. The call to focus() causes the new window to be placed on top of all other open windows, ensuring that it will be visible to the user.

We would also like to improve on the default functionality of the Clear (reset) button. By default, clicking on this button immediately clears the text from the form. It would be better to confirm that the user wants to do this before actually clearing the text. We can do this by adding a click event listener to this button. The listener function displays a confirmation window and prevents the browser from performing the clear action if the user does not confirm the clear.

Figure 5.32 illustrates this task. The init() function, which will be called in the onload intrinsic event attribute of the body element, adds the event handling function confirmClear() to the Clear button (which has id value clear). The confirmClear() function displays a confirm box and, if the user does not want to clear the form, instructs the browser not to perform its default processing, which in the case of the reset button is clearing the form. Much of the code deals with detecting and appropriately handling browsers that do not follow the DOM event model.

We will create a file named addentry.js containing the three functions just discussed and add to the head element of the addentry.html document the markup

```
/* Add event handlers to buttons. */
function init() {
    var clear = document.getElementById("clear");
    if (clear.onclick != null) {
        clear.addEventListener("click", confirmClear, false);
    }
    else { // non-DOM browser; assume IE6
        clear.onclick = confirmClear;
    }
    return;
}

/* Confirm that user wants to clear form. */
function confirmClear(event) {
    var OK = window.confirm("Clear the form?");
    if (!OK) {
        if ((arguments.length == 1) && window.Event &&
                (arguments[0] instanceof window.Event)) {
            event.preventDefault();
        }
        else { // non-DOM browser; assume IE6
            window.event.returnValue = false;
        }
    }
    return;
}
```

FIGURE 5.32 JavaScript functions for confirming that the add-entry form should be cleared.