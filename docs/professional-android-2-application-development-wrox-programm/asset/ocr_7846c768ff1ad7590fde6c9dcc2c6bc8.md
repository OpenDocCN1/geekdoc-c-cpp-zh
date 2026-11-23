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

# Manual Thread Creation and GUI Thread Synchronization

While using AsyncTask is a useful shortcut, there are times when you will want to create and manage your own threads to perform background processing.

In this section you will learn how to create and start new Thread objects, and how to synchronize with the GUI thread before updating the UI.

# Creating a New Thread

You can create and manage child threads using Android's Handler class and the threading classes available within java.lang.Thread. Listing 9-11 shows the simple skeleton code for moving processing onto a child thread.

# LISTING 9-11: Moving processing to a background Thread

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

# Using the Handler for Performing GUI Operations

Whenever you're using background threads in a GEnvironment it's important to synchronize child threads with the main application (GUI) thread before creating or modifying graphical elements.