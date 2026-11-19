
![](img/931f28a06e14c31e8292242490ebd567_193_0.png)

Figure 7.6 Filtering choices with a Spinner control.

allows only a single item to be selected at a time, and when one is selected, the pop-up goes away.

There are a couple of things to notice here. First, the entries attribute is set to the value of a string array resource, referred to here as @array/colors. Second, the prompt attribute is defined as a string resource. Unlike some other string attributes, this one is required to be a string resource. The prompt displays when the Spinner control is opened and all selections are displayed. The prompt can be used to tell the user what kinds of values can be selected.

Because the Spinner control is not a TextView, but a list of TextView objects, you can't directly request the selected text from it. Instead, you have to retrieve the specific selected option (each of which is a TextView control) and extract the text directly from it:

```
final Spinner spin = (Spinner) findViewById(R.id.spinner1);
TextView textSel = (TextView) spin.getSelectedView();
String selectedText = textSel.getText().toString();
```

Alternatively, we could have called the getSelectedItem(), getSelectedItemIndex(), or getSelectedItemId() method to deal with other forms of selection.

## Allowing Simple User Selections with Buttons and Switches

Other common user interface elements are buttons and switches. In this section, you learn about different kinds of buttons and switches provided by the Android SDK. These include the basic Button, CheckBox, ToggleButton, and RadioButton.

- A basic Button is often used to perform some sort of action, such as submitting a form or confirming a selection. A basic Button control can contain a text or image label.
- A CheckBox is a button with two states—checked and unchecked. You often use CheckBox controls to turn a feature on or off, or to pick multiple items from a list.
- A ToggleButton is similar to a CheckBox, but you use it to show the state visually. The default behavior of a toggle is like that of a power on/off button.
- A Switch is similar to a CheckBox in that it is a two-state control. The default behavior of a control is like a slider switch that can be moved between the “on” and “off” positions.
- A RadioButton provides selection of an item. Grouping RadioButton controls together in a container called a RadioGroup enables the developer to enforce that only one RadioButton is selected at a time.

You can find examples of each type of control in Figure 7.7.

### Using Basic Buttons

The android.widget.Button class provides a basic Button implementation in the Android SDK. Within the XML layout resources, buttons are specified using the Button element. The primary attribute for a basic Button is the text field. This is the label that appears on the middle of the button’s face. You often use basic Button controls for buttons with text such as “OK,” “Cancel,” or “Submit.”

**Tip** You can find many common application string values in the Android system resource strings, exposed in android.R.string. There are strings for common button text such as “Yes,” “No,” “OK,” “Cancel,” and “Copy.” For more information on system resources, see Chapter 6, “Managing Application Resources.”

The following XML layout resource file shows a typical Button control definition:

```
<Button
    android:id="@+id/basic_button"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Basic Button"/>
```

![](img/931f28a06e14c31e8292242490ebd567_195_0.png)

Figure 7.7 Various types of Button controls.

**Tip** One popular styling method for buttons is the borderless button. To create a button without borders, all you need to do is set the style attribute of your Button in your layout file to style: “?android:attr/borderlessButtonStyle”. To learn more about styling your buttons, see http://d.android.com/guide/topics/ui/controls/button.html#Style.

A Button control won’t do anything, other than animate, without some code to handle the click event. Here is an example of some code that handles a click for a basic Button and displays a Toast message on the screen:

```
setContentView(R.layout.Buttons);
final Button basicButton = (Button) findViewById(R.id.basic_button);
basicButton.setOnClickListener(new View.OnClickListener() {
    public void onClick(View v) {
        Toast.makeText(ButtonsActivity.this,
                "Button clicked", Toast.LENGTH_SHORT).show();
    }
});
```

**Tip** A Toast (android.widget.Toast) is a simple dialog-like message that displays for a second or so and then disappears. Toast messages are useful for providing the user with nonessential confirmation messages; they are also quite handy for debugging. Figure 7.7 shows an example of a Toast message that displays the text "Image button clicked."

To handle the click event for when a Button control is pressed, we first get a reference to the Button by its resource identifier. Next, the setOnClickListener() method is called. It requires a valid instance of the class View.OnClickListener. A simple way to provide this is to define the instance right in the method call. This requires implementing the onClick() method. Within the onClick() method, you are free to carry out whatever actions you need. Here, we simply display a message to the users telling them that the button was, in fact, clicked.

A Button-like control whose primary label is an image is an ImageButton. An ImageButton is, for most purposes, almost exactly like a basic Button. Click actions are handled in the same way. The primary difference is that you can set its src attribute to be an image. Here is an example of an ImageButton definition in an XML layout resource file:

```
<ImageButton
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/image_button"
    android:src="@drawable/droid"
    android:contentDescription="@string/droidSketcher"/>
```

In this case, a small drawable resource is referenced. Refer to Figure 7.7 to see what this "Android" button looks like. (It’s to the right of the basic Button.)

**Tip** You can also use the onClick XML attribute to set the name of your click method within your Activity class and implement it that way. Simply specify the name of your Activity class’s click method using this attribute—android:onClick="myMethod"— and define a public void method that takes a single View parameter and implement your click handling.

### Using CheckBox and ToggleButton Controls

The CheckBox button is often used in lists of items where the user can select multiple items. The Android CheckBox contains a text attribute that appears to the side of the check box. Because the CheckBox class is derived from the TextView and Button classes, most of the attributes and methods behave in a similar fashion.

Here is an XML layout resource definition for a simple CheckBox control with some default text displayed:

```xml
<CheckBox
    android:id="@+id/checkbox"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Check me?"/>
```

The following example shows how to check for the state of the button programmatically and how to change the text label to reflect the change:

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

This is similar to the basic Button control. A CheckBox control automatically shows the state as checked or unchecked. This enables us to deal with behavior in our application rather than worrying about how the button should behave. The layout shows that the text starts out one way, but after the user clicks the button, the text changes to one of two different things, depending on the checked state. You can see how this CheckBox is displayed once it has been clicked (and the text has been updated) in Figure 7.7 (center).

A ToggleButton is similar to a CheckBox in behavior but is usually used to show or alter the “on” or “off” state of something. Like the CheckBox, it has a state (checked or not). Also like the CheckBox, the act of changing what displays on the ToggleButton is handled for you. Unlike the CheckBox, it does not show text next to it. Instead, it has two text fields. The first attribute is textOn, which is the text that displays on the ToggleButton when its checked state is on. The second attribute is textOff, which is the text that displays on the ToggleButton when its checked state is off. The default text for these is “ON” and “OFF”, respectively.

The following layout code shows a definition for a `ToggleButton` control that shows “Enabled” or “Disabled” based on the state of the button:

```xml
<ToggleButton
    android:id="@+id/toggle_button"
```
