
To enable the Bluetooth Adapter you can start a system sub-Activity using the ACTION_REQUEST_ENABLE Bluetooth Adapter static constant as a startActivityForResult action string:

```
String enableBt = BluetoothAdapter.ACTION_REQUEST_ENABLE;
startActivityForResult(new Intent(enableBt), 0);
```

The sub-Activity is shown in Figure 13-1. It prompts the user to turn on Bluetooth and asks for confirmation. If the user agrees, the sub-Activity will close and return to the calling Activity once the Bluetooth Adapter has turned on (or has encountered an error). If the user selects no, the sub-Activity will close and return immediately. Use the result code parameter returned in the onActivityResult handler to determine the success of this operation.

![](img/5eb9f29342b60beb1c2227e9ed685767_461_0.png)

FIGURE 13-1

> It is also possible to turn the Bluetooth Adapter on and off directly, using the enable and disable methods, if you include the BLUETOOTH_ADMIN permission in your manifest.
>
> Note that this should be done only when absolutely necessary and that the user should always be notified if you are manually changing the Bluetooth Adapter status on the user's behalf. In most cases you should use the Intent mechanism described earlier.

Enabling and disabling the Bluetooth Adapter are somewhat time-consuming, asynchronous operations. Rather than polling the Bluetooth Adapter, your application should register a Broadcast Receiver that listens for ACTION_STATE_CHANGED. The broadcast Intent will include two extras, EXTRA_STATE and EXTRA_PREVIOUS_STATE, which indicate the current and previous Bluetooth Adapter states, respectively.

Listing 13-3 shows how to use an Intent to prompt the user to enable Bluetooth and a Broadcast Receiver to track changes in the Bluetooth Adapter status.

## LISTING 13-3: Enabling Bluetooth and tracking the adapter state

![](img/5eb9f29342b60beb1c2227e9ed685767_462_0.png)

```
BluetoothAdapter bluetooth = BluetoothAdapter.getDefaultAdapter();
BroadcastReceiver bluetoothState = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        String prevStateExtra = BluetoothAdapter.EXTRA_PREVIOUS_STATE;
        String stateExtra = BluetoothAdapter.EXTRA_STATE;
        int state = intent.getIntExtra(stateExtra, -1);
        int previous = intent.getIntExtra(prevStateExtra, -1);

        String tt = "";
        switch (state) {
            case (BluetoothAdapter.STATE_TURNING_ON): {
                tt = "Bluetooth turning on"; break;
            }
            case (BluetoothAdapter.STATE_ON): {
                tt = "Bluetooth on";
                unregisterReceiver(this);
                break;
            }
            case (BluetoothAdapter.STATE_TURNING_OFF): {
                tt = "Bluetooth turning off"; break;
            }
            case (BluetoothAdapter.STATE_OFF): {
                tt = "Bluetooth off"; break;
            }
            default: break;
        }

        Toast.makeText(this, tt, Toast.LENGTH_LONG).show();
    }
};

if (!bluetooth.isEnabled()) {
    String actionStateChanged = BluetoothAdapter.ACTION_STATE_CHANGED;
    String actionRequestEnable = BluetoothAdapter.ACTION_REQUEST_ENABLE;
    registerReceiver(bluetoothState,
        new IntentFilter(actionStateChanged));
    startActivityForResult(new Intent(actionRequestEnable), 0);
}
```

## Being Discoverable and Remote Device Discovery

The process of two devices finding each other in order to connect is called discovery. Before you can establish a Bluetooth Socket for communications, the local Bluetooth Adapter must bond with the remote device. Before two devices can bond and connect, they first need to discover each other.

> While the Bluetooth protocol supports ad-hoc connections for data transfer, this mechanism is not currently available in Android. Android Bluetooth communication is currently supported only between bonded devices.

## Managing Device Discoverability

In order for remote Android Devices to find your local Bluetooth Adapter during a discovery scan, you need to ensure that it is discoverable.

The Bluetooth Adapter's discoverability is indicated by its scan mode. You can find the adapter's scan mode by calling getScanMode on the BluetoothAdapter object. It will return one of the following BluetoothAdapter constants:

- SCAN_MODE_CONNECTABLE_DISCOVERABLE Inquiry scan and page scan are both enabled, meaning that the device is discoverable from any Bluetooth device performing a discovery scan.
- SCAN_MODE_CONNECTABLE Page Scan is enabled but inquiry scan is not. This means that devices that have previously connected and bonded to the local device can find it during discovery, but new devices can't.
- SCAN_MODE_NONE Discoverability is turned off. No remote devices can find the local adapter during discovery.

For privacy reasons, Android devices will default to having discoverability disabled. To turn on discovery you need to request explicit permission from the user; you do this by starting a new Activity using the ACTION_REQUEST_DISCOVERABLE action:

```
String abdiscoverable = BluetoothAdapter.ACTION_REQUEST_DISCOVERABLE;
startActivityForResult(new Intent(abdiscoverable),
DISCOVERY_REQUEST);
```

By default discoverability will be enabled for two minutes. You can modify this setting by adding an EXTRA_DISCOVERABLE_DURATION extra to the launch Intent, specifying the number of seconds you want discoverability to last.

When the Intent is broadcast the user will be prompted by the dialog shown in Figure 13-2 to turn discoverability on for the specified duration.

![](img/5eb9f29342b60beb1c2227e9ed685767_463_0.png)

To learn if the user has allowed or rejected your discovery request, override the onActivityResult handler, as shown in Listing 13-4. The returned resultCode parameter indicates the duration of discoverability, or a negative number if the user has rejected your request.

## LISTING 13-4: Monitoring discoverability modes

```
@Override
protected void onActivityResult(int requestCode,
int resultCode, Intent data) {
if (requestCode == DISCOVERY_REQUEST) {
boolean isDiscoverable = resultCode > 0;
int discoverableDuration = resultCode;
}
}
```

Alternatively you can monitor changes in discoverability by receiving the ACTION_SCAN_MODE_CHANGED broadcast action, as shown in Listing 13-5. The broadcast Intent includes the current and previous scan modes as extras.

## LISTING 13-5: Monitoring discoverability modes

```
registerReceiver(new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        String prevScanMode = BluetoothAdapter.EXTRA_PREVIOUS_SCAN_MODE;
        String scanMode = BluetoothAdapter.EXTRA_SCAN_MODE;
        int scanMode = intent.getIntExtra(scanMode, -1);
        int prevMode = intent.getIntExtra(prevScanMode, -1);
    }
}, new IntentFilter(BluetoothAdapter.ACTION_SCAN_MODE_CHANGED));
```

## Discovering Remote Devices

In this section you'll now learn how to initiate discovery from your local adapter to find discoverable devices nearby.

> The discovery process can take some time to complete (up to 12 seconds). During this time, performance of your Bluetooth Adapter communications will be seriously degraded. Use the techniques in this section to check and monitor the discovery status of the Bluetooth Adapter, and avoid doing high-bandwidth operations (including connecting to a new remote Bluetooth Device) while discovery is in progress.

You can check to see if the local Bluetooth Adapter is already performing a discovery scan using the isDiscovering method.

To initiate the discovery process call startDiscovery on the Bluetooth Adapter. To cancel a discovery in progress call cancelDiscovery.

```
bluetooth.startDiscovery();
bluetooth.cancelDiscovery();
```

The discovery process is asynchronous. Android uses broadcast Intents to notify you of the start and end of discovery as well as remote devices discovered during the scan.

You can monitor changes in the discovery process by creating Broadcast Receivers to listen for the ACTION_DISCOVERY_STARTED and ACTION_DISCOVERY_FINISHED broadcast Intents, as shown in Listing 13-6.

## LISTING 13-6: Monitoring discovery

![](img/5eb9f29342b60beb1c2227e9ed685767_465_0.png)

```
BroadcastReceiver discoveryMonitor = new BroadcastReceiver() {
    String dStarted = BluetoothAdapter.ACTION_DISCOVERY_STARTED;
    String dFinished = BluetoothAdapter.ACTION_DISCOVERY_FINISHED;

    @Override
    public void onReceive(Context context, Intent intent) {
        if (dStarted.equals(intent.getAction())) {
            // Discovery has started.
            Toast.makeText(getApplicationContext(),
                "Discovery Started ... ", Toast.LENGTH_SHORT).show();
        }
        else if (dFinished.equals(intent.getAction())) {
            // Discovery has completed.
            Toast.makeText(getApplicationContext(),
                "Discovery Completed ... ", Toast.LENGTH_SHORT).show();
        }
    }
};
registerReceiver(discoveryMonitor,
    new IntentFilter(dStarted));
registerReceiver(discoveryMonitor,
    new IntentFilter(dFinished));
```

Discovered Bluetooth devices are returned via broadcast Intents by means of the ACTION_FOUND broadcast action.

As shown in Listing 13-7, each broadcast Intent includes the name of the remote device in an extra indexed as BluetoothDevice.EXTRA_NAME, and an immutable representation of the remote Bluetooth device as a BluetoothDevice parcelable object stored under the BluetoothDevice.EXTRA_DEVICE extra.

## LISTING 13-7: Discovering remote Bluetooth Devices

![](img/5eb9f29342b60beb1c2227e9ed685767_465_1.png)

```
BroadcastReceiver discoveryResult = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        String remoteDeviceName =
            intent.getStringExtra(BluetoothDevice.EXTRA_NAME);
```
