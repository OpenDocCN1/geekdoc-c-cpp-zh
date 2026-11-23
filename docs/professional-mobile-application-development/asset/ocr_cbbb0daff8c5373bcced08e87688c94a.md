# Windows Phone 7 Isolated Storage Explorer

Available on CodePlex, the Isolated Storage Explorer includes a WPF desktop application and a Visual Studio plug-in to allow developers to manage data held in isolated storage on the device. By adding a reference to the Isolated Storage Explorer Assembly and adding a command in your application launching event you get a per-app instance treating your isolated storage like a folder in Windows.

# Notifications

Setting up notifications for Windows Phone 7 is a multistage process. First you must build up a push channel to receive communications within your app. Creating that push channel provides you with a Service URI to post data to. Posting data in specific formats determines what type of message will be displayed to the client app.

```
private void EnablePushNotifications()
{
    HttpNotificationChannel pushChannel =
HttpNotificationChannel.Find(channelName);
    if (pushChannel == null)
    {
        pushChannel = new HttpNotificationChannel(channelName);

        pushChannel.ChannelUriUpdated += PushChannel_ChannelUriUpdated;
        pushChannel.ErrorOccurred += PushChannel_ErrorOccurred;
        pushChannel.ShellToastNotificationReceived +
PushChannel_ShellToastNotificationReceived;
PushChannel_HttpNotificationReceived +
PushChannel_HttpNotificationReceived +
pushChannel.Open();

        pushChannel.BindToShellToast();
        pushChannel.BindToShellTile();
    }
    else
    {
        pushChannel.ChannelUriUpdated += PushChannel_ChannelUriUpdated;
        pushChannel.ErrorOccurred += PushChannel_ErrorOccurred;
        pushChannel.ShellToastNotificationReceived +
PushChannel_HttpNotificationReceived +
PushChannel_HttpNotificationReceived +
System.Diagnostics.Debug.WriteLine(pushChannel.ChannelUri.ToString());
    }
}
```

You can use three types of notifications. The first and simplest is the toast notification. With a toast notification you can pass a title, a string of content, and a parameter. The title will be boldfaced when displayed, the content will follow nonboldfaced, and the parameter will not be shown, but it is what is sent to your application when the user taps on the toast message. This can contain