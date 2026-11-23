# Enforcing Permissions for Broadcast Intents

As well as requiring permissions for Intents to be received by your Broadcast Receivers, you can also attach a permission requirement to each Intent you broadcast.

When calling sendIntent, you can supply a permission string required by Broadcast Receivers before they can receive the Intent. This process is shown here:

```
sendBroadcast(myIntent, REQUIRED_PERMISSION);
```

# USING WAKE LOCKS

In order to prolong battery life, over time Android devices will first dim, then turn off the screen, before turning off the CPU. WakeLocks are a Power Manager system Service feature, available to your applications to control the power state of the host device.

Wake Locks can be used to keep the CPU running, prevent the screen from dimming, prevent the screen from turning off, and prevent the keyboard backlight from turning off.

![](bbox=[0.07, 0.435, 0.82, 0.535])

Screen Wake Locks are typically used to prevent the screen from dimming during applications that are likely to involve little user interaction while users observe the screen (e.g., playing videos).

CPU Wake Locks are used to prevent the device from going to sleep until an action is performed. This is most commonly the case for Services started within Intent Receivers, which may receive Intents while the device is asleep. It’s worth noting that in this case the system will hold a CPU Wake Lock throughout the onReceive handler of the Broadcast Receiver.

![](bbox=[0.07, 0.695, 0.82, 0.785])

To create a Wake Lock, call newWakeLock on the Power Manager, specifying one of the following Wake Lock types:

+   FULL_WAKE_LOCK Keeps the screen at full brightness, the keyboard backlight illuminated, and the CPU running.

+   SCREEN_BRIGHT_WAKE_LOCK Keeps the screen at full brightness, and the CPU running.