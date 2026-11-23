
- 5. Create a new switchUI method. It will be called once a connection is established to enable the Views used for reading and writing messages.

```java
private void switchUI() {
    final TextView messageText = (TextView) findViewById(R.id.text_messages);
    final EditText textEntry = (EditText) findViewById(R.id.text_message);

    messageText.setVisibility(View.VISIBLE);
    list.setVisibility(View.GONE);
    textEntry.setEnabled(true);
}
```

- 6. Create the server listener by filling in the setupListenButton stub. The Listen button should prompt the user to enable discovery. When the discovery window returns, open a Bluetooth Server Socket to listen for connection requests for the discovery duration. Once a connection has been made, make a call to the switchUI method you created in Step 5.

```java
private static int DISCOVERY_REQUEST = 1;

private void setupListenButton() {
    Button listenButton = (Button) findViewById(R.id.button_listen);
    listenButton.setOnClickListener(new OnClickListener() {
        public void onClick(View view) {
            Intent disc = new Intent(BluetoothAdapter.ACTION_REQUEST_DISCOVERABLE);
            startActivityForResult(disc, DISCOVERY_REQUEST);
        }
    });
}

@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (requestCode == DISCOVERY_REQUEST) {
        boolean isDiscoverable = resultCode > 0;
        if (isDiscoverable) {
            String name = "Bluetoothserver";
            try {
                final BluetoothSocket btServer = bluetooth.listenUsingRfcommWithServiceRecord(name, uuid);
                AsyncTask<Integer, Void, BluetoothSocket> acceptThread = new AsyncTask<Integer, Void, BluetoothSocket>() {
                    @Override
                    protected BluetoothSocket doInBackground(Integer ... params) {
                        try {
                            socket = btServer.accept(params[0] * 1000);
                            return socket;
                        } catch (IOException e) {
                            Log.d("BLUETOOTH", e.getMessage());
                        }
                        return null;
                    }

                    @Override
                    protected void onPostExecute(BluetoothSocket result) {
                        if (result != null)
                            switchUI();
                    }
                };
                acceptThread.execute(resultCode);
            } catch (IOException e) {
                Log.d("BLUETOOTH", e.getMessage());
            }
        }
    }
}
```

- 7. Now create the client-side connection code. By performing discovery and displaying each of the possible devices, this code will provide a means for the client device to search for the listening server.

- 7.1. Start by creating a field variable to store an ArrayList of discovered Bluetooth Devices.

```java
private ArrayList<BluetoothDevice> foundDevices;
```

- 7.2. Fill in the setupListView stub. Create a new Array Adapter that binds the List View to the found devices array.

```java
private ArrayAdapter<BluetoothDevice> aa;
private ListView list;

private void setupListView() {
    aa = new ArrayAdapter<BluetoothDevice>(this,
        android.R.layout.simple_list_item_1,
        foundDevices);
    list = (ListView) findViewById(R.id.list_discovered);
    list.setAdapter(aa);
}
```

- 7.3. Create a new Broadcast Receiver that listens for Bluetooth Device discovery broadcasts, adds each discovered device to the array of found devices created in Step 7-1, and notifies the Array Adapter created in Step 7-2.

```java
BroadcastReceiver discoveryResult = new BroadcastReceiver() {
    public void onReceive(Context context, Intent intent) {
        BluetoothDevice remoteDevice = intent.getParcelableExtra(BluetoothDevice.EXTRA_DEVICE);
        if (bluetooth.getBondedDevices().contains(remoteDevice)) {
            foundDevices.add(remoteDevice);
            aa.notifyDataSetChanged();
        }
    }
};
```

- 7.4. Complete the setupSearchButton stub to register the Broadcast Receiver from the previous step and initiate a discovery session.

```java
private void setupSearchButton() {
    Button searchButton = (Button) findViewById(R.id.button_search);
    searchButton.setOnClickListener(new OnClickListener() {
        public void onClick(View view) {
            registerReceiver(discoveryResult,
                new IntentFilter(BluetoothDevice.ACTION_FOUND));
        }
    });

    if (!bluetooth.isDiscovering()) {
        foundDevices.clear();
        bluetooth.startDiscovery();
    }
}
```

- 8. The final step to completing the connection-handling code is to extend the setupListView method from Step 7.2. Extend this method to include an onItemClickListener that will attempt to asynchronously initiate a client-side connection with the selected remote Bluetooth Device. If it is successful, keep a reference to the socket it creates and make a call to the switchUI method created in Step 5.

```java
private void setupListView() {
    aa = new ArrayAdapter<BluetoothDevice>(this,
        android.R.layout.simple_list_item_1,
        foundDevices);
    list = (ListView) findViewById(R.id.list_discovered);
    list.setAdapter(aa);
    list.setOnItemClickListener(new OnItemClickListener() {
        public void onItemClick(AdapterView<?> arg0, View view,
            int index, long arg3) {
            AsyncTask<Integer, Void, Void> connectTask =
                new AsyncTask<Integer, Void, Void>() {
                    @Override
                    protected Void doInBackground(Integer ... params) {
                        try {
                            BluetoothDevice device = foundDevices.get(params[0]);
                            socket = device.createRfcommSocketToServiceRecord(uuid);
                            socket.connect();
                            Log.d(TAG, "connected");
                        } catch (IOException e) {
                            Log.d("BLUETOOTH_CLIENT", e.getMessage());
                        }
                        return null;
                    }

                    @Override
                    protected void onPostExecute(Void result) {
                        switchUI();
                    }
                };
                connectTask.execute(index);
            }
        });
    }
}
```

![](img/5eb9f29342b60beb1c2227e9ed685767_478_0.png)

- 9. If you run the application on two devices, you can click the “Listen for connection” button on one device, and the “Search for listener” button on the other. The List View should then be populated with all the bonded devices within range, as shown in Figure 13-5.

FIGURE 13-5

- 10. Start by extending the switchUI method. Add a new key listener to the text-entry EditText to listen for a D-pad click. When one is detected, read its contents and send them across the Bluetooth communications socket.

```java
private void switchUI() {
    final TextView messageText = (TextView) findViewById(R.id.text_messages);
    final EditText textEntry = (EditText) findViewById(R.id.text_message);

    messageText.setVisibility(View.VISIBLE);
    list.setVisibility(View.GONE);
    textEntry.setEnabled(true);

    textEntry.setOnKeyListener(new OnKeyListener() {
        public boolean onKey(View view, int keyCode, KeyEvent event) {
            if ((KeyEvent.getAction() == KeyEvent.ACTION_DOWN) &&
                (keyCode == KeyEvent.KEYCODE_DPAD_CENTER)) {
                sendMessage(socket, textEntry.getText().toString());
                textEntry.setText("");
                return true;
            }
            return false;
        }
    });
}

private void sendMessage(BluetoothSocket socket, String msg) {
    OutputStream outStream;
    try {
        outStream = socket.getOutputStream();
        byte[] bytesString = (msg + "").getBytes();
        bytesString[bytesString.length - 1] = 0;
        outStream.write(bytesString);
    } catch (IOException e) {
        Log.d("BLUETOOTH_COMMS", e.getMessage());
    }
}
```

- 11. In order to receive messages you will need to create an asynchronous listener that monitors the BluetoothSocket for incoming messages.

- 11.1. Start by creating a new MessagePoster class that implements Runnable. It should accept two parameters, a TextView and a message string. The received message should be inserted into the TextView parameter. This class will be used to post incoming messages to the UI from a background thread.

```java
private class MessagePoster implements Runnable {
    private TextView textView;
    private String message;

    public MessagePoster(TextView textView, String message) {
        this.textView = textView;
        this.message = message;
    }

    public void run() {
        textView.setText(message);
    }
}
```

- 11.2. Now create a new BluetoothSocketListener that implements Runnable. It should take a BluetoothSocket to listen to, a TextView to post incoming messages to, and a Handler to synchronize when posting updates.

When a new message is received, use the MessagePoster Runnable you created in the previous step to post the new message in the Text View.

```java
private class BluetoothSocketListener implements Runnable {
    private BluetoothSocket socket;
    private TextView textView;
    private Handler handler;

    public BluetoothSocketListener(BluetoothSocket socket,
                                   Handler handler, TextView textView) {
        this.socket = socket;
        this.textView = textView;
        this.handler = handler;
    }
}
```
