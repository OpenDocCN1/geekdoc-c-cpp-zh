Here is an XML layout resource definition for a simple CheckBox control with some default text displayed:

```
```xml
<CheckBox
    android:id="@+id/checkbox"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Check me?"/>
```
```

The following example shows how to check for the state of the button programmatically and how to change the text label to reflect the change:

```
```java
final CheckBox checkButton = (CheckBox) findViewById(R.id.checkbox);
checkButton.setOnClickListener(new View.OnClickListener() {
    public void onClick(View v) {
        CheckBox cb = (CheckBox) findViewById(R.id.checkbox);
        cb.setText(cb.isChecked() ?
            "This option is checked" :
            "This option is not checked");
    }
});
```
```

This is similar to the basic Button control. A CheckBox control automatically shows the state as checked or unchecked. This enables us to deal with behavior in our application rather than worrying about how the button should behave. The layout shows that the text starts out one way, but after the user clicks the button, the text changes to one of two different things, depending on the checked state. You can see how this CheckBox is displayed once it has been clicked (and the text has been updated) in Figure 7.7 (center).

A ToggleButton is similar to a CheckBox in behavior but is usually used to show or alter the “on” or “off” state of something. Like the CheckBox, it has a state (checked or not). Also like the CheckBox, the act of changing what displays on the ToggleButton is handled for you. Unlike the CheckBox, it does not show text next to it. Instead, it has two text fields. The first attribute is textOn, which is the text that displays on the ToggleButton when its checked state is on. The second attribute is textOff, which is the text that displays on the ToggleButton when its checked state is off. The default text for these is “ON” and “OFF”, respectively.

The following layout code shows a definition for a `ToggleButton` control that shows “Enabled” or “Disabled” based on the state of the button:

```
```xml
<ToggleButton
    android:id="@+id/toggle_button"
```
```