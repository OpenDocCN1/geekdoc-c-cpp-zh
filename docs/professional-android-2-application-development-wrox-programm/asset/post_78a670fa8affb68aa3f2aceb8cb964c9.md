
## Referring to Styles in the Current Theme

Using themes is an excellent way to ensure consistency for your application's UI. Rather than fully define each style, Android provides a shortcut to let you use styles from the currently applied theme.

To do this you use ?android: rather than @ as a prefix to the resource you want to use. The following example shows a snippet of the preceding code but uses the current theme's text color rather than an external resource.

```
<EditText
    android:id="@+id/editText"
    android:layout_width="fill_parent"
    android:layout_height="wrap_content"
    android:text="@string/stop_message"
    android:textColor="?android:textColor"
/>
```

This technique lets you create styles that will change if the current theme changes, without your having to modify each individual style resource.

## To-Do List Resources Example

In this example we'll create new external resources in preparation for adding functionality to the To-Do List example you started in Chapter 2. The string and image resources you create here will be used in Chapter 4 when you implement a menu system for the To-Do List application.

The following steps will show you how to create text and icon resources to use for the Add and Remove menu items, and how to create a theme to apply to the application:

- 1. Create two new PNG images, one to represent adding a to-do list item, and one to represent removing an item. Each image should have dimensions of approximately 16 pixels by 16 pixels, like those illustrated in Figure 3-5.

![](img/5eb9f29342b60beb1c2227e9ed685767_103_0.png)

- 2. Copy the images into your project's res/drawable-mdpi folder and refresh your project.

- 3. Open the strings.xml resource from the res/values folder and add values for the add_new, remove, and cancel menu items. (You can remove the default hello string value while you're there.)

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">To Do List</string>
    <string name="add_new">Add New Item</string>
    <string name="remove">Remove Item</string>
    <string name="cancel">Cancel</string>
</resources>
```

- 4. Create a new theme for the application by creating a new styles.xml resource in the res/values folder. Base your theme on the standard Android theme, but set values for a default text size.

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
<style name="ToDoTheme" parent="@android:style/Theme.Black">
<item name="android:textSize">12sp</item>
</style>
</resources>
```

- 5. Apply the theme to your project in the manifest.

```
<activity android:name=".ToDoList"
android:label="@string/app_name"
android:theme="@style/ToDoTheme">
```

## Creating Resources for Different Languages and Hardware

One of the most compelling reasons to externalize your resources is Android's dynamic resource-selection mechanism.

Using the directory structure described below, you can create different resource values for specific languages, locations, and hardware configurations. Android will choose from among these values dynamically at run time.

You can specify alternative resource values using a parallel directory structure within the res folder. A hyphen (-) is used to separate qualifiers that specify the conditions you're providing alternatives for.

The following example hierarchy shows a folder structure that features default string values, with French language and French Canadian location variations:

```
Project/
res/
values/
strings.xml
values-fr/
strings.xml
values-fr-rCA/
strings.xml
```

The following list gives the qualifiers you can use to customize your resource values:

- Mobile Country Code and Mobile Network Code (MCC/MNC) The country, and optionally the network, associated with the SIM currently used in the device. The MCC is specified by mcc followed by the three-digit country code. You can optionally add the MNC using mnc and the two- or three-digit network code (e.g., mcc234-mnc20 or mcc310). You can find a list of MCC and MNC codes on Wikipedia at http://en.wikipedia.org/wiki/Mobile_Network_Code

- Language and Region Language specified by the lowercase two-letter ISO 639-1 language code, followed optionally by a region specified by a lowercase r followed by the uppercase two-letter ISO 3166-1-alpha-2 language code (e.g., en, en-rUS, or en-rGB).

- Screen Size One of small (smaller than HVGA), medium (at least HVGA and smaller than VGA), or large (VGA or larger).

- Screen Width/Length Specify long or notlong for resources designed specifically for wide screen (e.g., WVGA is long, QVGA is notlong).

- Screen Orientation One of port (portrait), land (landscape), or square (square).

- Screen Pixel Density Pixel density in dots per inch (dpi). Best practice is to use ldpi, mdpi, or hdpi to specify low (120 dpi), medium (160 dpi), or high (240 dpi) pixel density respectively. You can use nodpi for bitmap resources you don't want scaled to support an exact screen density. Unlike other resource types Android does not require an exact match to select a resource. When selecting the appropriate folder it will choose the nearest match to the device's pixel density and scale the resulting Drawables accordingly.

- Touchscreen Type One of notouch, stylus, or finger.

- Keyboard Availability One of keysexposed, keyshidden, or keyssoft.

- Keyboard Input Type One of nokeys, qwerty, or 12key.

- UI Navigation Type One of nonav, dpad, trackball, or wheel.

You can specify multiple qualifiers for any resource type, separating each qualifier with a hyphen. Any combination is supported; however, they must be used in the order given in the preceding list, and no more than one value can be used per qualifier.

The following example shows valid and invalid directory names for alternative Drawable resources.

- Valid:
  - drawable-en-rUS
  - drawable-en-keyshidden
  - drawable-long-land-notouch-nokeys

- Invalid:
  - drawable-rUS-en (out of order)
  - drawable-rUS-rUK (multiple values for a single qualifier)

When Android retrieves a resource at run time, it will find the best match from the available alternatives. Starting with a list of all the folders in which the required value exists, it will select the one with the greatest number of matching qualifiers. If two folders are an equal match, the tiebreaker will be based on the order of the matched qualifiers in the preceding list.

> If no resource matches are found on a given device, your application will throw an exception when attempting to access that resource. To avoid this you should always include default values for each resource type in a folder that includes no qualifiers.

## Runtime Configuration Changes

Android handles runtime changes to the language, location, and hardware by terminating and restarting each application and reloading the resource values.

This default behavior isn't always convenient or desirable, particularly as some configuration changes (like those to screen orientation and keyboard availability) can occur as easily as a user can rotate the device or slide out the keyboard. You can customize your application's response to such changes by detecting and reacting to them yourself.

To have an Activity listen for runtime configuration changes, add an android:configChanges attribute to its manifest node, specifying the configuration changes you want to handle.

The following list describes the configuration changes you can specify:

- orientation The screen has been rotated between portrait and landscape.
- keyboardHidden The keyboard has been exposed or hidden.
- fontScale The user has changed the preferred font size.
- locale The user has chosen a different language setting.
- keyboard The type of keyboard has changed; for example, the phone may have a 12-key keypad that flips out to reveal a full keyboard.
- touchscreen or navigation The type of keyboard or navigation method has changed. Neither of these events should normally happen.

In certain circumstances multiple events will be triggered simultaneously. For example, when the user is sliding out a keyboard most devices will fire both the keyboardHidden and orientation events.

You can select multiple events you wish to handle yourself by separating the values with a pipe (|). Listing 3-5 shows an activity node declaring that it will handle changes in screen orientation and keyboard visibility.

```
LISTING 3-5: Activity definition for handling dynamic resource changes

<activity android:name=".TodoList"
    android:label="@string/app_name"
    android:theme="@style/TodoTheme"
    android:configChanges="orientation|keyboardHidden"/>
```

Adding an android:configChanges attribute suppresses the restart for the specified configuration changes, instead triggering the onConfigurationChanged method in the Activity. Override this method to handle the configuration changes, using the passed-in Configuration object to determine the new configuration values, as shown in Listing 3-6. Be sure to call back to the superclass and reload any resource values that the Activity uses, in case they've changed.

```
LISTING 3-6: Handling configuration changes in code

@Override
public void onConfigurationChanged(Configuration _newConfig) {
    super.onConfigurationChanged(_newConfig);
    [ ... Update any UI based on resource values ... ]
```
