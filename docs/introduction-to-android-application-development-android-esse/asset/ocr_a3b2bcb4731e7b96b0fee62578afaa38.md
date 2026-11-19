```
<item@color/deep_purple/></item>
<item@color/light_green/></item>
<item@color/teal/></item>
<item@color/pink/></item>
<!-- more colors here -->
</integer-array>
</resources>
```

# String Resources

In your strings.xml file, you want to define a `<string-array>` with the name of `names_array` so that you can load the names into your application for each card. Here is a sample of the strings.xml file:

```
<resources>
    <string-array name="names_array">
        <item>Michael</item>
        <item>Jennifer</item>
        <item>Christopher</item>
        <item>Amy</item>
        <item>Jason</item>
        <item>Melissa</item>
        <item>David</item>
        <item>Michelle</item>
        <item>James</item>
        <item>Kimberly</item>
        <!-- more names here -->
    </string-array>
</resources>
```

# Layout Resources

First, you need to create the main layout for the application. This layout will be a RelativeLayout and have two children views, a RecyclerView and a FloatingActionButton. Here are the contents of the activity_sample_material.xml layout file:

```
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
```