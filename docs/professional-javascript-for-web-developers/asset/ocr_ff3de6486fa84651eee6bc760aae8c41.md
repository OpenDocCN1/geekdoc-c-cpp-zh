# # Common Form-Field Events

All form fields support the following three events in addition to mouse, keyboard, mutation, and HTML events:

+   > blur — Fires when the field loses focus.
+   > change — Fires when the field loses focus and the value has changed for <input> and <textarea> elements; also fires when the selected option changes for <select> elements.
+   > focus — Fires when the field gets focus.

Both the blur and the focus events fire because of users manually changing the field's focus, as well as by calling the blur() and focus() methods, respectively. These two events work the same way for all form fields. The change event, however, fires at different times for different controls. For <input> and <textarea> elements, the change event fires when the field loses focus and the value has changed since the time the control got focus. For <select> elements, however, the change event fires whenever the user changes the selected option; the control need not lose focus for change to fire.

The focus and blur events are typically used to change the user interface in some way, to provide either visual cues or additional functionality (such as showing a drop-down menu of options for a text box). The change event is typically used to validate data that was entered into a field. For example, consider a text box that expects only numbers to be entered. The focus event may be used to change the background color to more clearly indicate that the field has focus, the blur event can be used to remove that background color, and the change event can change the background color to red if nonnumeric characters are entered. The following code accomplishes this:

![](bbox=[0.1, 0.53, 0.15, 0.58])

```
var textbox = document.forms[0].elements[0];
EventUtil.addHandler(textbox, "focus", function(event) {
    var event = EventUtil.getEvent(event);
    var target = EventUtil.getTarget(event);
    if (target.style.backgroundColor != "red") {
        target.style.backgroundColor = "yellow";
    }
});
EventUtil.addHandler(textbox, "blur", function(event) {
    var event = EventUtil.getEvent(event);
    var target = EventUtil.getTarget(event);
    if (/^\d+$/.test(target.value)) {
        target.style.backgroundColor = "red";
    } else {
        target.style.backgroundColor = "";
    }
});
EventUtil.addHandler(textbox, "change", function(event) {
    var event = EventUtil.getEvent(event);
    var target = EventUtil.getTarget(event);
    if (/^\d+$/.test(target.value)) {
```