

- 5. 创建一个新的 switchUI 方法。一旦建立连接，就会调用该方法，以启用用于读写消息的视图。

```java
private void switchUI() {
    final TextView messageText = (TextView) findViewById(R.id.text_messages);
    final EditText textEntry = (EditText) findViewById(R.id.text_message);

    messageText.setVisibility(View.VISIBLE);
    list.setVisibility(View.GONE);
    textEntry.setEnabled(true);
}
```

- 6. 通过填充 setupListenButton 存根来创建服务器监听器。Listen 按钮应提示用户启用可发现性。当可发现性窗口返回时，打开一个 Bluetooth Server Socket 以在可发现性持续时间内监听连接请求。一旦建立连接，就调用在第 5 步中创建的 switchUI 方法。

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

- 7. 现在创建客户端连接代码。通过执行发现并显示每个可能的设备，此代码将为客户端设备提供搜索监听服务器的方法。

- 7.1. 首先创建一个字段变量来存储已发现 Bluetooth 设备的 ArrayList。

```java
private ArrayList<BluetoothDevice> foundDevices;
```

- 7.2. 填充 setupListView 存根。创建一个新的 Array Adapter，将 List View 绑定到已发现设备数组。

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

- 7.3. 创建一个新的 Broadcast Receiver，用于监听 Bluetooth 设备发现广播，将每个已发现的设备添加到第 7-1 步中创建的已发现设备数组，并通知第 7-2 步中创建的 Array Adapter。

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

- 7.4. 完成 setupSearchButton 存根，以注册上一步中的 Broadcast Receiver 并启动发现会话。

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

- 8. 完成连接处理代码的最后一步是扩展第 7.2 步中的 setupListView 方法。扩展此方法以包含一个 onItemClickListener，它将尝试异步启动与所选远程 Bluetooth 设备的客户端连接。如果成功，请保留其创建的 socket 引用，并调用在第 5 步中创建的 switchUI 方法。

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

- 9. 如果在两台设备上运行应用程序，可以在一台设备上点击“Listen for connection”按钮，在另一台设备上点击“Search for listener”按钮。List View 将随后填充范围内的所有已配对设备，如图 13-5 所示。

图 13-5

- 10. 首先扩展 switchUI 方法。向文本输入 EditText 添加一个新的键监听器，以监听 D-pad 点击。当检测到点击时，读取其内容并通过 Bluetooth 通信 socket 发送。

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

- 11. 为了接收消息，需要创建一个异步监听器来监控 BluetoothSocket 的传入消息。

- 11.1. 首先创建一个实现 Runnable 的新 MessagePoster 类。它应接受两个参数：一个 TextView 和一个消息字符串。接收到的消息应插入到 TextView 参数中。此类将用于从后台线程将传入消息发布到 UI。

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

- 11.2. 现在创建一个实现 Runnable 的新 BluetoothSocketListener。它应接受一个要监听的 BluetoothSocket、一个用于发布传入消息的 TextView，以及一个用于在发布更新时同步的 Handler。

当接收到新消息时，使用上一步中创建的 MessagePoster Runnable 将新消息发布到 Text View 中。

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

