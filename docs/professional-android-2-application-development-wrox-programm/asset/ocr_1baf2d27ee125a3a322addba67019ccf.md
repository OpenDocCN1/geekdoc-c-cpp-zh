# LISTING 3-1: Simple values XML

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">To Do List</string>
    <color name="app_background">#FF0000FF</color>
    <dimen name="default_border">5px/dimen>
    <array name="string_array">
        <item>Item 1</item>
        <item>Item 2</item>
        <item>Item 3</item>
    </array>
    <array name="integer_array">
        <item>3</item>
        <item>2</item>
        <item>1</item>
    </array>
</resources>
```

This example includes all the simple value types. By convention, resources are separated into different files for each type; for example, res/values/strings.xml would contain only string resources.

The following sections detail the options for defining simple resources.

# Strings

Externalizing your strings helps maintain consistency within your application and makes it much easier to create localized versions.

String resources are specified with the `<string>` tag, as shown in the following XML snippet.

```
<string name="stop_message">Stop.</string>
```

Android supports simple text styling, so you can use the HTML tags `<b>`, `<i>`, and `<u>` to apply bold, italics, or underlining respectively to parts of your text strings, as shown in the following example:

```
<string name="stop_message"><b>Stop</b></string>
```

You can use resource strings as input parameters for the `String.format` method. However, `String.format` does not support the text styling described above. To apply styling to a format string you have to escape the HTML tags when creating your resource, as shown in the following.

```
<string name="stop_message"><b>Stop</b>%1$s</string>
```

Within your code, use the `Html.fromHtml` method to convert this back into a styled character sequence.

```
String rString = getString(R.string.stop_message);
String fString = String.format(rString, "Collaborate and listen.");
CharSequence styledString = Html.fromHtml(fString);
```

# Colors

Use the `<color>` tag to define a new color resource. Specify the color value using a # symbol followed by the (optional) alpha channel, then the red, green, and blue values using one or two hexadecimal numbers with any of the following notations: