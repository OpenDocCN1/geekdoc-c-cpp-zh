
Much as with string and integer arrays, you can create arrays of any type of resource by using the <array> tag with child <item> tags, defining one item for each resource in the array. You can then load the array of miscellaneous resources using the obtainTypedArray() method of the Resources class. The typed array resource is commonly used for grouping and loading a bunch of drawable resources with a single call. For more information, see the Android SDK documentation on typed array resources.

## Working with Layouts

Much as Web designers use HTML, user interface designers can use XML to define Android application screen elements and layout. A layout XML resource is where many different resources come together to form the definition of an Android application screen. Layout resource files are included in the res/layout/ directory and are compiled into the application package at build time. Layout files might include many user interface controls and define the layout for an entire screen or describe custom controls used in other layouts.

Following is a simple example of a layout file (res/layout/activity_simple_resource_view.xml) that sets the screen’s background color and displays text in the middle of the screen (see Figure 6.3).

The activity_simple_resource_view.xml layout file that displays this screen references a number of other resources, including colors, strings, and dimension values, all of which were defined in the strings.xml, styles.xml, colors.xml, and dims.xml resource files. The color resource for the screen background color and resources for a TextView control’s color, string, and text size follow:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/background_color">
    <TextView
        android:id="@+id/TextView01"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:text="@string/test_string"
        android:textColor="@color/text_color"
        android:gravity="center"
        android:textSize="@dimen/text_size" />
</LinearLayout>
```

![](img/931f28a06e14c31e8292242490ebd567_176_0.png)

Figure 6.3 How the activity_simple_resource_view.xml layout file displays in the emulator.

The preceding layout describes all the visual elements on a screen. In this example, a LinearLayout control is used as a container for other user interface controls—here, a single TextView that displays a line of text.

> **Tip**
> 
> You can encapsulate common layout definitions in their own XML files and then include those layouts within other layout files using the `<include>` tag. For example, you can use the following `<include>` tag to include another layout file called `res/layout/mygreenrect.xml` within the `activity_resource_roundup.xml` layout definition:

```
<include layout="@layout/mygreenrect"/>
```

## Designing Layouts in Android Studio

Layouts can be designed and previewed in Android Studio by using the resource editor functionality (see Figure 6.4). If you click the project file res/layout/activity_simple_resource_view.xml, you see the Design tab, which shows a preview of how the activity_simple_resource_view.xml will appear on a device, and the Text tab, which shows the raw XML of the layout file.

![](img/931f28a06e14c31e8292242490ebd567_177_0.png)

Figure 6.4 Designing a layout file using Android Studio.

As with most user interface editors, Android Studio works well for your basic needs, enables you to create user interface controls such as TextView and button controls easily, and enables you to set the controls' properties in the Properties pane.

Now is a great time to get to know the layout editor. Try creating a new Android project called parisView (available as a sample project). Navigate to the res/layout/activity_paris_view.xml layout file and double-click it to open it in the editor. It's quite simple by default.

To the right of the Design preview, you notice the Component Tree section. This outline is the XML hierarchy of this layout file. By default, you see a LinearLayout. If you expand it, you see it contains one TextView control. Click the textView control. You see that the Properties section of Android Studio now has all the properties available for that object. If you scroll down to the property called text, you see that it's set to the string resource variable @string/hello_world.

> **Tip** You can also select specific controls by clicking them in the layout editor preview area. The currently selected control is highlighted. We prefer to use the Component Tree, so we can be sure we are clicking what we expect.

You can use the layout editor to set and preview layout control properties. For example, you can modify the `TextView` property called `textSize` by typing `18pt` (a dimension). You see the results of your change to the property immediately in the preview area.

Take a moment to switch to the Text view. Notice that the properties you set are now in the XML. If you save and run your project in the emulator now, you will see similar results to what you see in the layout editor preview.

Now within the Palette, found under the Widgets section, drag and drop the `ImageView` object within the preview editor. Now you have a new control in your layout. Drag two PNG (or JPG) graphics files into your `res/drawable` project directory, naming them `flag.png` and `background.png`. Now go to the Component Tree to make sure the `ImageView` is selected, then browse the properties of your `ImageView` control, and then set the `src` property manually by typing `@drawable/flag`.

While we're at it, select the `LinearLayout` object and set its `background` property to the background drawable you added.

If you save the layout file and run the application in the emulator (as shown in Figure 6.5) or on the phone, you will see results much like those in the layout editor Design view.

![](img/931f28a06e14c31e8292242490ebd567_178_0.png)

Figure 6.5 A layout with a LinearLayout, TextView, and ImageView shown in the Android emulator.

## Using Layout Resources Programmatically

Objects within layouts, whether they are Button or ImageView controls, are all derived from the View class. Here is how you would retrieve a TextView object named TextView01, called in an Activity class after the call to setContentView():

```
TextView txt = (TextView) findViewById(R.id.TextView01);
```

You can also access the underlying XML of a layout resource much as you would any XML file. The following code retrieves the main.xml layout file for XML parsing:

```
XmlResourceParser myMainXml =
getResources().getLayout(R.layout.activity_paris_view);
```

Developers can also define custom layouts with unique attributes. We talk much more about layout files and designing Android user interfaces in Chapter 8, “Positioning with Layouts.”

## Warning

The Java code associated with your project is pretty much unaware of which version of a resource is loaded—whether it’s the default or some alternative version. Take special care when providing alternative layout resources. Layout resources tend to be more complicated; the child controls within them are often referred to in code by name. Therefore, if you begin to create alternative layout resources, make sure each named child control that is referenced in code exists in each alternative layout. For example, if you have a user interface with a Button control, make sure the Button control’s identifier (android:id) is the same in the landscape, portrait, and other alternative layout resources. You may include different controls and properties in each layout and rearrange them as you like, but those controls that are referred to and interacted with programmatically should exist in all layouts so that your code runs smoothly, regardless of the layout loaded. If they don’t, you’ll need to code conditionally, or you may even want to consider whether the screen is so different it should be represented by a different Activity class.

## Referencing System Resources

In addition to the resources included in your project, you can also take advantage of the generic resources provided as part of the Android SDK. You can access system resources much as you would your own resources. The Android package contains all kinds of resources, which you can browse by looking in the android.R subclasses. Here, you find system resources for

- Animation sequences for fading in and out
- Arrays of email/phone types (home, work, and such)
- Standard system colors
- Dimensions for application thumbnails and icons
