```
```javascript
// grab the icon, title and body from the worker message
nIcon = msg.data.icon;
nTitle = msg.data.title;
nBody = msg.data.body;

// create the notification
var notification = webkitNotifications.createNotification(nIcon, nTitle,
nBody);

// set the ondisplay event handler
notification.ondisplay = function(event) {
    // play notification audio
    var audio = new Audio('13_6_notify.mp3');
    audio.play();

    // set a time out to remove the notification after 15 seconds
    setTimeout(function() { event.currentTarget.cancel(); }, 15000);
}

// set the onclose event handler
notification.onclose = function() {
    // log that the notification was closed
    console.log('Notification closed.');
}

// set the onerror event handler
notification.onerror = function() {
    // log that the notification had an error
    console.log('Notification Error.');
}

// Display the notification
notification.show();

break;

// The web worker has finished
case 'END':

// If we have a last tweet then store for next search
if (msg.data.lastTweetId!=0) {
    lastTweetId = msg.data.lastTweetId;
}

// set a timeout to search again in 1 minute
setTimeout('grabTweets()',60000);
```
```