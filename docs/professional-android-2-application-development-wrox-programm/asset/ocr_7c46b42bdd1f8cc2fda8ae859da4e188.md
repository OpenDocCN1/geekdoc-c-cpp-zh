To display the expanded status bar view, click a status bar icon and drag it toward the bottom of the screen. To ‘lock’ it in place, ensure that you release your drag only after the window covers the entire screen. To hide it, simply drag it back upward.

# Introducing the Notification Manager

The Notification Manager is a system Service used to handle Notifications. Get a reference to it using the getSystemService method, as shown in Listing 9-18.

```
LISTING 9-18: Using the Notification Manager

String svcName = Context.NOTIFICATION_SERVICE;

NotificationManager notificationManager;
notificationManager = (NotificationManager)getSystemService(svcName);
```

Using the Notification Manager you can trigger new Notifications, modify existing ones, or remove those that are no longer required.

# Creating Notifications

Android offers a number of ways to convey information to users using Notifications.

+   1. The status bar icon
+   2. The extended notification status drawer
+   3. Additional phone effects such as sound and vibration

This section will examine the first two while later in this chapter you’ll learn how to enhance Notifications using various properties on the Notification object to flash the device LEDs, vibrate the phone, and play audio.

# Creating a Notification and Configuring the Status Bar Icon

Start by creating a new Notification object, passing in the icon to display in the status bar, along with the status bar ticker text and the time of this Notification, as shown in Listing 9-19.

```
LISTING 9-19: Creating a Notification

// Choose a drawable to display as the status bar icon
int icon = R.drawable.icon;
// Text to display in the status bar when the notification is launched
String tickerText = "Notification";
// The extended status bar orders notification in time order
long when = System.currentTimeMillis();

Notification notification = new Notification(icon, tickerText, when);
```