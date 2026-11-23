# LISTING 12-8 (continued)

```
PhoneStateListener.LISTEN_CALL_STATE |
PhoneStateListener.LISTEN_CELL_LOCATION |
PhoneStateListener.LISTEN_DATA_ACTIVITY |
PhoneStateListener.LISTEN_DATA_CONNECTION_STATE |
PhoneStateListener.LISTEN_MESSAGE_WAITING_INDICATOR |
PhoneStateListener.LISTEN_SERVICE_STATE |
PhoneStateListener.LISTEN_SIGNAL_STRENGTHS);
```

To unregister a listener, call listen and pass in PhoneStateListener.LISTEN_NONE as the bit field parameter, as shown below:

```
telephonyManager.listen(phoneStateListener,
PhoneStateListener.LISTEN_NONE);
```

# Monitoring Incoming Phone Calls

One of the most popular reasons for monitoring phone state is to detect, and react to, incoming phone calls.

To do so, override the onCallStateChanged method in a Phone State Listener implementation, and register it as shown in Listing 12-9 to receive notifications when the call state changes.

# LISTING 12-9: Monitoring phone calls

```
PhoneStateListener callStateListener = new PhoneStateListener() {
    public void onCallStateChanged(int state, String incomingNumber) {
        // TODO React to incoming call.
    }
};

telephonyManager.listen(callStateListener,
    PhoneStateListener.LISTEN_CALL_STATE);
```

The onCallStateChanged handler receives the phone number associated with incoming calls, and the state parameter represents the current call state as one of the following three values:

+   - TelephonyManager.CALL_STATE_IDLE When the phone is neither ringing nor in a call
+   - TelephonyManager.CALL_STATE_RINGING When the phone is ringing
+   - TelephonyManager.CALL_STATE_OFFHOOK When the phone is currently in a call

# Tracking Cell Location Changes

You can get notifications whenever the current cell location changes by overriding onCellLocationChanged on a Phone State Listener implementation. Before you can register to listen for cell location changes, you need to add the ACCESS_COARSE_LOCATION permission to your application manifest.

```
<uses-permission android:name="*android.permission.ACCESS_COARSE_LOCATION*"/>
```

The onCellLocationChanged handler receives a CellLocation object that includes methods for extracting the cell ID (getCid) and the current LAC (getLac).