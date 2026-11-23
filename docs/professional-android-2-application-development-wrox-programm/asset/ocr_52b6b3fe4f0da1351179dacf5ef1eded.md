+   10. Now return to the Earthquake Activity, and add support for the new Shared Preferences file and a Menu Item to display the Preferences Activity. Start by adding the new Menu Item. Extend the `onCreateOptionsMenu` method to include a new item that opens the Preferences Activity:

```
static final private int MENU_PREFERENCES = Menu.FIRST+1;

@Override
public boolean onCreateOptionsMenu(Menu menu) {
    super.onCreateOptionsMenu(menu);

    menu.add(0, MENU_UPDATE, Menu.NONE, R.string.menu_update);
    menu.add(0, MENU_PREFERENCES, Menu.NONE, R.string.menu_preferences);

    return true;
}
```

+   11. Modify the `onOptionsItemSelected` method to display the Preferences Activity when the new Menu Item is selected. Create an explicit Intent and pass it in to the `startActivityForResult` method. This will launch the Preferences screen and alert the Earthquake class when the preferences are saved through the `onActivityResult` handler:

```
private static final int SHOW_PREFERENCES = 1;

public boolean onOptionsItemSelected(MenuItem item) {
    super.onOptionsItemSelected(item);

    switch (item.getItemId()) {
    case (MENU_UPDATE): {
        refreshEarthquakes();
        return true;
    }
    case (MENU_PREFERENCES): {
        Intent i = new Intent(this, Preferences.class);
        startActivityForResult(i, SHOW_PREFERENCES);
        return true;
    }
    }

    return false;
}
```

![](bbox=[0.66, 0.355, 0.93, 0.665])

+   12. Launch your application and select Preferences from the Activity menu. The Preferences Activity should be displayed as shown in Figure 6-1.

+   13. All that's left is to apply the preferences to the earthquake functionality. Implementing the automatic updates will be left until Chapter 9, when you'll learn to use Services and background threads. For now you can put the framework in place and apply the magnitude filter.