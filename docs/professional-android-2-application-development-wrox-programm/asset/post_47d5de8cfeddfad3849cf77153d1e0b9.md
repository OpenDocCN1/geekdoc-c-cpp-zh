
### LISTING 9-9 (continued)

```
// [...] Perform background processing task, update myProgress ...]
publishProgress(myProgress)
// [...] Continue performing background processing task ...]
// Return the value to be passed to onPostExecute
return result;
}
```

As shown in Listing 9-9, your subclass should implement the following event handlers:

- doInBackground Takes a set of parameters of the type defined in your class implementation. This method will be executed on the background thread, so it must not attempt to interact with UI objects.

Place your long-running code here, using the publishProgress method to allow onProgressUpdate to post progress updates to the UI.

When your background task is complete, return the final result for the onPostExecute handler to report it to the UI.

- onProgressUpdate Override this handler to post interim updates to the UI thread. This handler receives the set of parameters passed to publishProgress from within doInBackground.

This handler is synchronized with the GUI thread when executed, so you can safely modify UI elements.

- onPostExecute When doInBackground has completed, the return value from that method is passed in to this event handler.

Use this handler to update the UI once your asynchronous task has completed. This handler is synchronized with the GUI thread when executed, so you can safely modify UI elements.

## Running an Asynchronous Task

Once you've implemented your asynchronous task, execute it by creating a new instance and calling execute, as shown in Listing 9-10. You can pass in a number of parameters, each of the type specified in your implementation.

### LISTING 9-10: Executing an asynchronous task

```
new MyAsyncTask().execute("inputString1", "inputString2");
```

> Each AsyncTask instance can be executed only once. If you attempt to call execute a second time an exception will be thrown.

## Moving the Earthquake Service to a Background Thread Using AsyncTask

The following example shows how to move the network lookup and XML processing done in the EarthquakeService onto a background thread using an AsyncTask.

- 1. Create a new AsyncTask implementation, EarthquakeLookupTask, specifying Void for the input parameters and result variable types, and quake for the progress reporting. Include stubs that override doInBackground, onProgressUpdate, and onPostExecute.

```
private class EarthquakeLookupTask extends AsyncTask<Void, Quake, Void> {
    @Override
    protected Void doInBackground(Void... params) {
        return null;
    }

    @Override
    protected void onProgressUpdate(Quake... values) {
        super.onProgressUpdate(values);
    }

    @Override
    protected void onPostExecute(Void result) {
        super.onPostExecute(result);
    }
}
```

- 2. Move all the existing code from the refreshEarthquakes method into the new doInBackground handler. Add a new call to publishProgress, passing in the most recently parsed Quake, each time a new quake is processed. When the parsing is complete, return null.

```
@Override
protected Void doInBackground(Void... params) {
    // ... existing XML parsing ...

    // Process a newly found earthquake
    addNewQuake(quake);
    publishProgress(quake);

    [ ... existing exception handling ... ]

    return null;
}
```

- 3. Update the now-empty refreshEarthquakes method. It should create and execute a new EarthquakeLookupTask. First check to see if another asynchronous task has already begun. To avoid stacking refresh requests you should begin an update only if one is not already in progress.

```
EarthquakeLookupTask lastLookup = null;

private void refreshEarthquakes() {
    if (lastLookup == null ||
        lastLookup.getStatus().equals(AsyncTask.Status.FINISHED)) {
        lastLookup = new EarthquakeLookupTask();
        lastLookup.execute((Void[])null);
    }
}
```

All code snippets in this example are part of the Chapter 9 Earthquake 2 project, available for download at Wrox.com.

## Manual Thread Creation and GUI Thread Synchronization

While using AsyncTask is a useful shortcut, there are times when you will want to create and manage your own threads to perform background processing.

In this section you will learn how to create and start new Thread objects, and how to synchronize with the GUI thread before updating the UI.

### Creating a New Thread

You can create and manage child threads using Android's Handler class and the threading classes available within java.lang.Thread. Listing 9-11 shows the simple skeleton code for moving processing onto a child thread.

### LISTING 9-11: Moving processing to a background Thread

```
// This method is called on the main GUI thread.
private void mainProcessing() {
    // This moves the time consuming operation to a child thread.
    Thread thread = new Thread(null, doBackgroundThreadProcessing,
            "Background");
    thread.start();
}

// Runnable that executes the background processing method.
private Runnable doBackgroundThreadProcessing = new Runnable() {
    public void run() {
        backgroundThreadProcessing();
    }
};

// Method which does some processing in the background.
private void backgroundThreadProcessing() {
    [ ... Time consuming operations ... ]
}
```

### Using the Handler for Performing GUI Operations

Whenever you're using background threads in a GUI Environment it's important to synchronize child threads with the main application (GUI) thread before creating or modifying graphical elements.

Within your application components, Notifications and Intents are always received and handled on the GUI thread. In all other cases, operations that explicitly interact with objects created on the GUI thread (such as Views) or that display messages (like Toasts) must be invoked on the main thread.

If you are running within an Activity, you can also use the runOnUiThread method, which lets you force a method to execute on the same thread as the Activity UI, as shown in Listing 9-12.

### LISTING 9-12: Synchronizing with the Activity's GUI thread

```
runOnUiThread(new Runnable() {
    public void run() {
        // TODO Update a View.
    }
});
```

In other circumstances (such as Toasts and Notifications) you can use the Handler class to post methods onto the thread in which the Handler was created.

Using the Handler class you can post updates to the user interface from a background thread using the Post method. Listing 9-13 shows the outline for using the Handler to update the GUI thread.

### LISTING 9-13: Using a Handler to synchronize with the GUI thread

```
// Initialize a handler on the main thread.
private Handler handler = new Handler();

private void mainProcessing() {
    Thread thread = new Thread(null, doBackgroundThreadProcessing,
            "Background");
    thread.start();
}

private Runnable doBackgroundThreadProcessing = new Runnable() {
    public void run() {
        backgroundThreadProcessing();
    }
};

// Method which does some processing in the background.
private void backgroundThreadProcessing() {
    // ... Time consuming operations ...

    handler.post(doUpdateGUI);
}

// Runnable that executes the update GUI method.
private Runnable doUpdateGUI = new Runnable() {
    public void run() {
        updateGUI();
    }
};

private void updateGUI() {
    ... // Open a dialog or modify a GUI element ...
}
```

The Handler class also lets you delay posts or execute them at a specific time, using the postDelayed and postAtTime methods respectively.

## LET'S MAKE A TOAST

Toasts are transient Dialog boxes that remain visible for only a few seconds before fading out. Toasts don’t steal focus and are non-modal, so they don’t interrupt the active application.

Toasts are perfect for informing your users of events without forcing them to open an Activity or read a Notification. They provide an ideal mechanism for alerting users to events occurring in background Services without interrupting foreground applications.

The Toast class includes a static makeText method that creates a standard Toast display window. Pass the application Context, the text message to display, and the length of time to display it (LENGTH_SHORT or LENGTH_LONG) to the makeText method to construct a new Toast. Once a Toast has been created, display it by calling show(), as shown in Listing 9-14.

![](img/5eb9f29342b60beb1c2227e9ed685767_339_0.png)

FIGURE 9-1

### LISTING 9-14: Displaying a Toast

```
Context context = getApplicationContext();
String msg = "To health and happiness!";
int duration = Toast.LENGTH_SHORT;
Toast toast = Toast.makeText(context, msg, duration);
toast.show();
```

Figure 9-1 shows a Toast. It will remain on screen for around two seconds before fading out. The application behind it remains fully responsive and interactive while the Toast is visible.

## Customizing Toasts

The standard Toast text message window is often sufficient, but in many situations you’ll want to customize its appearance and screen position. You can modify a Toast by setting its display position and assigning it alternative Views or layouts.
