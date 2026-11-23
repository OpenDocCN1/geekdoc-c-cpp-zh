To create a new Broadcast Receiver, extend the `BroadcastReceiver` class and override the `onReceive` event handler as shown in Listing 5-18.

# LISTING 5-18: Broadcast Receiver skeleton implementation

```
import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;

public class MyBroadcastReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        //TODO: React to the Intent received.
    }
}
```

The `onReceive` method will be executed when a broadcast Intent is received that matches the Intent Filter used to register the Receiver. The `onReceive` handler must complete within five seconds or the Force Close dialog will be displayed.

Applications with Broadcast Receivers registered in the manifest don’t have to be running when the Intent is broadcast for the receivers to execute. They will be started automatically when a matching Intent is broadcast. This is excellent for resource management as it lets you create event-driven applications that will still respond to broadcast events even after they’ve been closed or killed.

Typically Broadcast Receivers will update content, launch Services, update Activity UI, or notify the user using the Notification Manager. The five-second launch limit ensures that major processing cannot, and should not, be done within the Broadcast Receiver itself.

Listing 5-19 shows how to implement a Broadcast Receiver. In the following sections you will learn how to register it in code or in your application manifest.

# LISTING 5-19: Implementing a Broadcast Receiver

```
public class LifeformDetectedBroadcastReceiver extends BroadcastReceiver {
    public static final String BURN = "com.paad.alien.action.BURN_IT_WITH_FIRE";

    @Override
    public void onReceive(Context context, Intent intent) {
        // Get the lifeform details from the Intent.
        Uri data = intent.getData();
        String type = intent.getStringExtra("type");
        double lat = intent.getDoubleExtra("latitude", 0);
        double lng = intent.getDoubleExtra("longitude", 0);
        Location location = new Location("gps");
        loc.setLatitude(lat);
        loc.setLongitude(lng);
    }
}
```