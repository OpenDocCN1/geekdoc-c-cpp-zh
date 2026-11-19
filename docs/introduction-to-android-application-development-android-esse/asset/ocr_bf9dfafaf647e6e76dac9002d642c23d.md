<activity> tag of your Android manifest file. To ensure proper support on older versions of Android, you should also define a <meta-data> tag with the name of android.support.PARENT_ACTIVITY. The complete manifest entry should look like this:

```
<activity
    android:name=".FirstChildActivity*"
    android:label="@string/title_activity_first_child*"
    android:parentActivityName=".SimpleParentChildSiblingActivity" >
    <meta-data
        android:name="android.support.PARENT_ACTIVITY*"
        android:value="com.introtoandroid.simpleparentchildsibling.
        SimpleParentChildSiblingActivity" />
</activity>
```

# Android Navigation Design Patterns

There are many design patterns commonly found within Android applications. Many of these patterns are highlighted within the Android documentation due to their effectiveness. We describe a few of these common navigation design patterns here.

# Targets

Use targets such as buttons when your application needs to replace the current screen entirely and none of the other patterns listed in this chapter apply. Figure 10.7 shows the SimpleParentChildSibling application launcher Activity (left) with three target navigational buttons and the FirstChildActivity (right) with two sibling target navigation buttons.

To implement, simply wire up a Button with an OnClickListener() and create an Intent with the application context and the Activity to navigate to, and launch the Intent with the startActivity() method as follows:

```
Button firstChild = (Button) findViewById(R.id.firstChild);
firstChild.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        Intent intent = new Intent(getApplicationContext(), FirstChildActivity.
                class);
        startActivity(intent);
    }
});
```