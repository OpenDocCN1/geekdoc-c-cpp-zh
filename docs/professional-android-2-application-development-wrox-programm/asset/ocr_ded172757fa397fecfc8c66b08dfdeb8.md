Within your application components, Notifications and Intents are always received and handled on the GUI thread. In all other cases, operations that explicitly interact with objects created on the GUI thread (such as Views) or that display messages (like Toasts) must be invoked on the main thread.

If you are running within an Activity, you can also use the runOnUiThread method, which lets you force a method to execute on the same thread as the Activity UI, as shown in Listing 9-12.

```
LISTING 9-12: Synchronizing with the Activity's GUI thread

runOnUiThread(new Runnable() {
    public void run() {
        // TODO Update a View.
    }
});
```

In other circumstances (such as Toasts and Notifications) you can use the Handler class to post methods onto the thread in which the Handler was created.

Using the Handler class you can post updates to the user interface from a background thread using the Post method. Listing 9-13 shows the outline for using the Handler to update the GUI thread.

```
LISTING 9-13: Using a Handler to synchronize with the GUI thread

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

    Handler.post(doUpdateGUI);
}

// Runnable that executes the update GUI method.
private Runnable doUpdateGUI = new Runnable() {
    public void run() {
        updateGUI();
    }
};
```