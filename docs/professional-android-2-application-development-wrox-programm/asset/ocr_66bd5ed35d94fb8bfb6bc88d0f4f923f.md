The easiest way to make an Activity look like a dialog is to apply the android.style/Theme.Dialog theme when you add it to your manifest, as shown in the following XML snippet:

```
<activity android:name="MyDialogActivity"
    android:theme="@android:style/Theme.Dialog">
</activity>
```

This will cause your Activity to behave as a Dialog, floating on top of, and partially obscuring, the Activity beneath it.

# Managing and Displaying Dialogs

Rather than creating new instances of a dialog each time it 's required, Android provides the onCreateDialog and onPrepareDialog event handlers within the Activity class to persist and manage dialog-box instances.

By overriding the onCreateDialog handler you can specify dialogs that will be created on demand when showDialog is used to display a specific dialog. As shown in Listing 5-29, the overridden method includes a switch statement that lets you determine which dialog is required.

```
LISTING 5-29: Using the On Create Dialog event handler

static final private int TIME_DIALOG = 1;

@Override
public Dialog onCreateDialog(int id) {
    switch(id) {
    case (TIME_DIALOG) :
        AlertDialog.Builder timeDialog = new AlertDialog.Builder(this);
        timeDialog.setTitle("The Current Time Is...");
        timeDialog.setMessage("Now");
        return timeDialog.create();
    }
    return null;
}
```

After the initial creation, each time showDialog is called it will trigger the onPrepareDialog handler. By overriding this method you can modify a dialog each time it is displayed. This lets you contextualize any of the display values, as shown in Listing 5-30 that assigns the current time to the dialog created in Listing 5-29.

```
LISTING 5-30: Using the On Prepare Dialog event handler

@Override
public void onPrepareDialog(int id, Dialog dialog) {
    switch(id) {
    case (TIME_DIALOG) :
        SimpleDateFormat sdf = new SimpleDateFormat("HH:mm:ss");
```