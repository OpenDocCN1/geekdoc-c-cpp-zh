Some developers have used this relaunching capability to add features to the notification center, with varied success. The idea works like this: If you add a local notification, a tap will launch the app to perform some task such as tweeting. Thus, you are essentially offering features “through” the notification center. Apple doesn’t always respond well to those who use its center in nonstandard ways; your success will most certainly vary as Apple adjusts its policies to these clever but unsanctioned uses.

# Best Practices

Don’t spam your users. Just because local notifications don’t require opt-in doesn’t mean that you should abuse them for marketing. Here’s a rule of thumb: If a notification doesn’t deliver information that your user specifically requested, don’t send it. (This goes for push notifications as well. When users opt in, they’re not opting in for spam.)

An unsolicited notification is not the user experience you should be aiming for. When your notification arrives in the middle of dinner or at 3 in the morning, you fail to win hearts, reviews, and customers.

Excess notifications are wrong, regardless of whether users can switch on “do not disturb” features. Apple regularly rejects applications that send ads through push notifications; you should note this for local notifications as well. Notification abuse is the easiest way to find your app, and your personal reputation, dragged through the mud.

And, as a final point, make sure to spell-check your notifications.

# Recipe 3-6 Scheduling Local Notifications

```
-(void)action:(id)sender
{
    UIApplication *app = [UIApplication sharedApplication];

    // Remove all prior notifications
    NSArray *scheduled = [app scheduledLocalNotifications];
    if (scheduled.count)
        [app cancelAllLocalNotifications];

    // Create a new notification
    UILocalNotification* alarm = [[UILocalNotification alloc] init];

    if (alarm)
    {
        alarm.fireDate = [NSDate dateWithTimeIntervalSinceNow:5.0f];
        alarm.timeZone = [NSTimeZone defaultTimeZone];
        alarm.repeatInterval = 0;
        alarm.alertBody = @"Five Seconds Have Passed";
        [app scheduleLocalNotification:alarm];
    }
}
```