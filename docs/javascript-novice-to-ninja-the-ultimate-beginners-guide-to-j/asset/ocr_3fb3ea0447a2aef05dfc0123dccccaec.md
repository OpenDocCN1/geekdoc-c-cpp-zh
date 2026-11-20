```
if(window.Notification) {
Notification.requestPermission()
.then(permission => {
if(Notification.permission === 'granted') {
new Notification('Hello JavaScript!');
}
});
}
```

This will produce a system notification with the title "Hello JavaScript!".

The constructor function's first parameter is the title of the notification, and is required. The function also accepts a second parameter, which is an object of options. These include body that specifies any text that you want to appear below the title, and icon where you can specify a link to an image that will be displayed as part of the notification:

```
const notification = new Notification('JavaScript: Novice to Ninja', {
body: 'The new book from SitePoint',
icon: 'sitepointlogo.png'
});
```

Depending on your browser and operating system, some notifications close automatically after a short period of time, and some will stay on the screen until the user clicks on them. You can close the notification programmatically using the close() method:

```
notification.close();
```

The notification instance has a number of events that it can react to, including click (when a user clicks on it), show (when the notification appears) and close (when the notification is closed).