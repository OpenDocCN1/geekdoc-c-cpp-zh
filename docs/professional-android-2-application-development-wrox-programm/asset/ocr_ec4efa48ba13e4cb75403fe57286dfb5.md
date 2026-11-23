7.4. Complete the setupSearchButton stub to register the Broadcast Receiver from the previous step and initiate a discovery session.

```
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
});
```

8. The final step to completing the connection-handling code is to extend the setupListView method from Step 7b. Extend this method to include an onItemClickListener that will attempt to asynchronously initiate a client-side connection with the selected remote Bluetooth Device. If it is successful, keep a reference to the socket it creates and make a call to the switchUI method created in Step 5.

```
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
```