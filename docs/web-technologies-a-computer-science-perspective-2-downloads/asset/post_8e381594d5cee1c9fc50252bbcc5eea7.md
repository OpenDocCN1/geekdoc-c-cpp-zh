
```
// mouseover listener for a drop-down menu item
function highlight(event) {
    // If this menu item is not already highlighted, make it so
    if (event.currentTarget.style.backgroundColor != "silver") {
        event.currentTarget.style.backgroundColor = "silver";
    }

    // Drop-down is already showing, so no need for ancestor
    // menu bar item to see this event
    event.stopPropagation();
    return;
}
```

```
// mouseout listener for a drop-down menu item
function lowlight(event) {
    // If this menu item is not an ancestor of the node to which
    // the mouse is moving, then unhighlight this item
    if (!ancestorOf(event.currentTarget, event.relatedTarget)) {
        event.currentTarget.style.backgroundColor = "gray";
    }
    return;
}
```

FIGURE 5.24 Event listeners called for mouseover and mouseout related to dropdown menu items.

showDropDown() listener. But if highlight() is being called, then the dropdown menu must be visible, which means that showDropDown() does not need to be called.

## 5.6.6 Event Canceling and Form Validation

My earlier description of the browser's ordered list of event listeners was slightly incomplete. For certain events on certain HTML elements, the browser provides a default event listener that is called after all other listeners for all other events on the element have been called. An example default listener is the one that processes a click event on a hyperlink, causing the browser to load a document from a specified URL in place of the current document. Another default listener is the one called after a submit button is clicked on a form. This listener creates a query string representing the form data and submits it in an HTTP request to the URL specified for the form's action attribute.

Default event listeners are not placed in an ordered event list and therefore are not affected by calls to stopPropagation(). However, many event types, including click and submit, are cancelable, which means that the browser can be told not to perform any default action associated with the event. Calling the preventDefault() method (which takes no arguments and returns no value) on an Event instance cancels the browser's default event listener.

Canceling the browser's default action is often used in conjunction with form validation. For example, consider an HTML document FormValidation.html containing a text box named requiredField within which the user is supposed to enter data before clicking the submit button on a form named validatedForm. Then we could validate the user's data entry as follows. First, we would associate a listener with the submit event on the form:

```
// FormValidation.js
// ...
var form = window.document.getElementById("validatedForm");
form.addEventListener("submit", validateForm, false);
```

The code for the function called by the listener might then be something like

```
function validateForm(event) {
    var textfield = window.document.getElementById("requiredField");
    var fieldValue = textfield.value; // getAttribute doesn't work here!

    // If text box contains only white space, do not submit form.
    // This text uses a regular expression; it will be true if
    // the text box is empty or contains only white space.
    if (/^\s*$/.test(fieldValue)) {
        window.alert("A value is required in the field\n" +
            "before submitting the form");
        event.preventDefault();
    }

    return;
}
```

Notice that to obtain the current content of the text box control as displayed in the browser, I used the expression textfield.value rather than textfield.getAttribute("value"). The reason is that the value property of an Element corresponding to an HTML text field provides access to the data displayed for that field in the browser, while the value HTML attribute of the text fields acts as an initial value. So a call to getAttribute() in a DOM2-compliant browser should return the initial value rather than the value actually entered by the user (although IE6 and at least some versions of Firefox return the displayed value). The value displayed on the form can also be modified by a JavaScript statement such as

```
textfield.value = "CHANGE THIS";
```

Again, this will not change the attribute value, but only what is displayed in the text field.

## 5.6.7 Generating Events

Ideally, when data entered in a text box is invalid, we would like to not only tell the user that there is an error, but also select the contents of box (both to bring attention to the information and so that the contents will be replaced automatically when new information is entered). In effect, we'd like the browser to change its display as if the user had selected the contents of the text box using the mouse. Notice that this would also cause a select event to occur.

### TABLE 5.9 DOM2 Methods for Generating Common Events

| Method | Applicable Elements |
| :--- | :--- |
| blur | anchor, input, select, textarea |
| click | input (type button, checkbox, radio, reset, or submit) |
| focus | anchor, input, select, textarea |
| select | input (type text, file, or password), textarea |

DOM2 defines four methods that can be used to simulate such effects (Table 5.9). Each method, which takes no arguments and has no return value, generates an event of the type indicated by the name of the method; the object on which the method is called becomes the target value for the Event. In addition, any visual changes which would normally be associated with the event, such as selecting the text within a text box, are displayed by the browser. (A caution: I’ve had some trouble with these methods in Mozilla 1.4, particularly if called from within intrinsic event functions rather than from within event listeners registered via addEventListener().)

For example, returning to the example in Section 5.6.6, we might add the code

```
textfield.select();
```

following the call to window.alert(). When this statement is executed, it will generate a select event as if the user had selected text within the text box. Furthermore, the browser display will be modified as if this had happened, so that any text in the box will be highlighted and the text box will have the focus.

As another example, the click() method can be used to submit a form in response to a user input other than clicking the submit button. Let’s say that a form includes a menu (select element) of country names. If the user selects one of these, we may want to immediately submit the form to the server so that it can return a second form that looks much like the first but also adds a menu of city names appropriate for the selected country. We could do this by associating with the country menu a listener for the change event (the event corresponding to the onchange intrinsic event attribute). This listener, when called, would in turn call the click() method on the submit button of the form containing the menu.

The four methods described, while sufficient for many standard purposes, are actually special cases of a more general DOM mechanism that can be used to generate arbitrary events; see Section 1.5 of [W3C-DOM-2-EVENTS] for details.

## 5.7 Accommodating Noncompliant Browsers

Mozilla 1.4 and a number of the other browsers support all of the DOM2 features described in this chapter. However, IE6—the most widely used browser at the time this was written — deviates from DOM2 in a number of ways, although often the deviations are more syntactic than substantive. Of course, other browsers both now and in the future may also deviate from DOM2. This section provides some suggestions for dealing with browser noncompliance in general and for supporting IE6 in particular, since IE6 will likely be in use on many machines for several years to come.

### 5.7.1 Detecting Host Objects

In an earlier example, I used the code

```
var elementType = window.Node ? Node.ELEMENT_NODE : 1;
```

and said that the expression window.Node was in essence a test for the existence of the DOM2 Node object. This is a specific example of a general rule: before accessing DOM API features—particularly those that are known not to be supported by one or more browsers in widespread use—your JavaScript code should determine that the feature is provided by the browser in which your code is running. Failure to follow this rule may result in your code throwing unexpected exceptions in some browsers, causing the function containing the code to terminate prematurely.

Testing for existence of DOM features can be accomplished in a variety of ways. The first, as just illustrated, is to directly test for each feature before using it. Before moving on to other techniques, I’ll mention some fine points concerning such tests. Consider the following attempt at testing for the existence of the setProperty() method of a style object:

```
if (element.style.setProperty) {
```

This code could throw an exception for a number of reasons, for instance, if element is not defined, or if style has the value null. Possibilities such as these can be eliminated by writing the test more carefully:

```
if (element && element.style && element.style.setProperty) {
```

I’ll leave it as an exercise to work out why the condition in this case never throws an exception as long as element has been declared. For now, the general form of such tests should be clear from this example, and I encourage you to use tests of this form whenever you have any doubt about the existence or value of one or more of the components of a property accessor.

Another way to test for the existence of a feature is to use a feature of the DOM itself. A DOM2-compliant browser is supposed to provide an implementation host object that has, among other properties, a hasFeature() method. If you pass this method two String arguments representing the name of a DOM2 module (such as Core or Events) and a DOM version (such as 2.0), it returns true if the browser fully implements this module and false otherwise. There are some issues involved with using this method, however. First, you may want to use some other technique to ensure that the implementation object exists and has a hasFeature() method. A more critical issue is that it is not uncommon for browsers to implement a subset of the recommendations for a DOM module. In this case, the hasFeature() method returns false, providing no indication that some portions of the module are implemented. I therefore don’t recommend using this method.
