# Adding, Updating, and Deleting Preferences

To change preferences, you need to open the preference Editor, make your changes, and commit them. Table 14.2 describes some helpful methods in the SharedPreferences.Editor interface.

The following block of code retrieves an Activity class’s private preferences, opens the preference Editor, adds a Long-type preference called SomeLong, and saves the change:

```
import android.content.SharedPreferences;
...
SharedPreferences settingsActivity = getPreferences(MODE_PRIVATE);
SharedPreferences.Editor prefEditor = settingsActivity.edit();
prefEditor.putLong("SomeLong", java.lang.Long.MIN_VALUE);
prefEditor.apply();
```

Table 14.2 Important android.content.SharedPreferences.Editor Methods

| Method | Purpose |
| :--- | :--- |
| SharedPreferences.Editor.clear() | Removes all preferences. This operation happens before any put operation, regardless of when it is called within an editing session; then, all other changes are made and committed. |
| SharedPreferences.Editor.remove() | Removes a specific preference by name. This operation happens before any put operation, regardless of when it is called within an editing session; then, all other changes are made and committed. |
| SharedPreferences.Editor.putBoolean() | Sets a specific Boolean-type preference by name. |
| SharedPreferences.Editor.putFloat() | Sets a specific Float-type preference by name. |
| SharedPreferences.Editor.putInt() | Sets a specific Integer-type preference by name. |
| SharedPreferences.Editor.putLong() | Sets a specific Long-type preference by name. |
| SharedPreferences.Editor.putString() | Sets a specific String-type preference by name. |
| SharedPreferences.Editor.putStringSet() | Sets a specific Set of String-type preferences by name. |
| SharedPreferences.Editor.commit() | Commits all changes from this editing session. |
| SharedPreferences.Editor.apply() | Much like the commit() method, this method commits all preference changes from this editing session. However, this method commits the changes to in-memory SharedPreferences immediately, but commits the changes to disk asynchronously within the application lifecycle. |