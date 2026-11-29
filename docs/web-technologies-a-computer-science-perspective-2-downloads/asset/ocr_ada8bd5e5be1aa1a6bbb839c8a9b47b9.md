# TABLE 5.9 DOM2 Methods for Generating Common Events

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

# 5.7 Accommodating Noncompliant Browsers

Mozilla 1.4 and a number of the other browsers support all of the DOM2 features described in this chapter. However, IE6—the most widely used browser at the time this was written — deviates from DOM2 in a number of ways, although often the deviations are more syntactic than substantive. Of course, other browsers both now and in the future may also deviate from DOM2. This section provides some suggestions for dealing with browser noncompliance