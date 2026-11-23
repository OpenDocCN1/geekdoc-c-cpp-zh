# LISTING 9-22: Applying a custom layout to the Notification status window

```
Notification notification = new Notification(R.drawable.icon,
    "Custom Content",
    System.currentTimeMillis());
notification.flags = notification.flags | Notification.FLAG_ONGOING_EVENT;
notification.contentView = new RemoteViews(this.getPackageName(),
    R.layout.my_status_window_layout);
Intent intent = new Intent(this, MyActivity.class);
PendingIntent.getActivity(this, 0, intent, 0));
notification.contentIntent = pendingIntent;
```

> Note that when you manually set the contentView property you must also set the contentIntent or an exception will be thrown when the notification is triggered.
> 
> Remote Views are a mechanism that enables you to embed and control a layout embedded within a separate application, most commonly when creating home screen widgets. There are strict limits on the Views you can use when creating a layout to be used for a Remote View. These are covered in some detail in the next chapter.

To modify the properties and appearance of the Views used in your status window layout, use the set* methods on the Remote View object, as shown in Listing 9-23, which modifies each of the Views used in the layout defined in Listing 9-21.

# LISTING 9-23: Customizing your extended notification window layout

```
notification.contentView.setImageViewResource(R.id.status_icon,
    R.drawable.icon);
notification.contentView.setTextViewText(R.id.status_text,
    "Current Progress");
notification.contentView.setProgressBar(R.id.status_progress,
    100, 50, false);
```

This technique is particularly useful when used with ongoing events (such as in progress downloads or playing media) to convey details on progress. You'll learn more about ongoing Notifications later in this chapter.

# Triggering Notifications

To fire a Notification, pass it in to the notify method on the NotificationManager along with an integer reference ID, as shown in Listing 9-24.