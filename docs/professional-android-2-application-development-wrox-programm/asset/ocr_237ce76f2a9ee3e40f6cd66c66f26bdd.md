# LISTING 9-13 (continued)

```
private void updateGUI() {
    ... // Open a dialog or modify a GUI element ...
}
```

The Handler class also lets you delay posts or execute them at a specific time, using the postDelayed and postAtTime methods respectively.

# LET'S MAKE A TOAST

Toasts are transient Dialog boxes that remain visible for only a few seconds before fading out. Toasts don’t steal focus and are non-modal, so they don’t interrupt the active application.

Toasts are perfect for informing your users of events without forcing them to open an Activity or read a Notification. They provide an ideal mechanism for alerting users to events occurring in background Services without interrupting foreground applications.

The Toast class includes a static makeText method that creates a standard Toast display window. Pass the application Context, the text message to display, and the length of time to display it (LENGTH_SHORT or LENGTH_LONG) to the makeText method to construct a new Toast. Once a Toast has been created, display it by calling show(), as shown in Listing 9-14.

![](bbox=[0.58, 0.17, 0.88, 0.56])

FIGURE 9-1

# LISTING 9-14: Displaying a Toast

```
Context context = getApplicationContext();
String msg = "To health and happiness!";
int duration = Toast.LENGTH_SHORT;
Toast toast = Toast.makeText(context, msg, duration);
toast.show();
```

Figure 9-1 shows a Toast. It will remain on screen for around two seconds before fading out. The application behind it remains fully responsive and interactive while the Toast is visible.

# Customizing Toasts

The standard Toast text message window is often sufficient, but in many situations you’ll want to customize its appearance and screen position. You can modify a Toast by setting its display position and assigning it alternative Views or layouts.