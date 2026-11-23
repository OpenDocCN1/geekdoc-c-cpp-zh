

要启用 Bluetooth 适配器，可以使用 ACTION_REQUEST_ENABLE Bluetooth 适配器静态常量作为 startActivityForResult 操作字符串，启动一个系统子 Activity：

```
String enableBt = BluetoothAdapter.ACTION_REQUEST_ENABLE;
startActivityForResult(new Intent(enableBt), 0);
```

子 Activity 如图 13-1 所示。它会提示用户打开 Bluetooth 并请求确认。如果用户同意，子 Activity 会在 Bluetooth 适配器打开后（或遇到错误）关闭并返回到调用 Activity。如果用户选择否，子 Activity 会立即关闭并返回。使用 onActivityResult 处理程序中返回的结果代码参数来确定此操作是否成功。

![](img/5eb9f29342b60beb1c2227e9ed685767_461_0.png)

图 13-1

> 如果在清单中包含 BLUETOOTH_ADMIN 权限，也可以直接使用 enable 和 disable 方法打开和关闭 Bluetooth 适配器。
>
> 注意，只有在绝对必要时才应这样做，并且如果你代表用户手动更改 Bluetooth 适配器状态，应始终通知用户。在大多数情况下，你应该使用前面描述的 Intent 机制。

启用和禁用 Bluetooth 适配器是一些耗时的异步操作。与其轮询 Bluetooth 适配器，不如让你的应用程序注册一个监听 ACTION_STATE_CHANGED 的广播接收器。广播 Intent 将包含两个额外数据，EXTRA_STATE 和 EXTRA_PREVIOUS_STATE，分别指示当前和之前的 Bluetooth 适配器状态。

清单 13-3 展示了如何使用 Intent 提示用户启用 Bluetooth，并使用广播接收器跟踪 Bluetooth 适配器状态的变化。

## LISTING 13-3: 启用蓝牙并跟踪适配器状态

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

## 可被发现和远程设备发现

两台设备为了连接而相互发现的过程称为发现。在建立用于通信的 Bluetooth Socket 之前，本地 Bluetooth 适配器必须先与远程设备配对。在两台设备能够配对和连接之前，它们首先需要相互发现。

> 虽然 Bluetooth 协议支持用于数据传输的临时连接，但此机制在 Android 中目前不可用。Android Bluetooth 通信目前仅支持已配对设备之间。

## 管理设备可发现性

为了让远程 Android 设备在发现扫描期间找到你的本地 Bluetooth 适配器，你需要确保它是可被发现的。

Bluetooth 适配器的可发现性由其扫描模式指示。你可以通过在 BluetoothAdapter 对象上调用 getScanMode 来查找适配器的扫描模式。它将返回以下 BluetoothAdapter 常量之一：

- SCAN_MODE_CONNECTABLE_DISCOVERABLE 询问扫描和页面扫描均已启用，这意味着设备可被任何正在执行发现扫描的 Bluetooth 设备发现。
- SCAN_MODE_CONNECTABLE 页面扫描已启用，但询问扫描未启用。这意味着之前已连接并配对到本地设备的设备可以在发现期间找到它，但新设备不能。
- SCAN_MODE_NONE 可发现性已关闭。在发现期间，没有远程设备可以找到本地适配器。

出于隐私原因，Android 设备默认会禁用可发现性。要开启发现，你需要从用户那里请求明确权限；你可以通过使用 ACTION_REQUEST_DISCOVERABLE 操作启动一个新 Activity 来实现：

```
String abdiscoverable = BluetoothAdapter.ACTION_REQUEST_DISCOVERABLE;
startActivityForResult(new Intent(abdiscoverable),
DISCOVERY_REQUEST);
```

默认情况下，可发现性将启用两分钟。你可以通过向启动 Intent 添加 EXTRA_DISCOVERABLE_DURATION 额外数据来修改此设置，指定你希望可发现性持续的秒数。

当 Intent 广播时，用户将看到图 13-2 所示的对话框，以便在指定持续时间内打开可发现性。

![](img/5eb9f29342b60beb1c2227e9ed685767_463_0.png)

要了解用户是否允许或拒绝了你的发现请求，请重写 onActivityResult 处理程序，如清单 13-4 所示。返回的 resultCode 参数指示可发现性的持续时间，如果用户拒绝了你的请求，则为负数。

## LISTING 13-4: 监控可发现性模式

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

或者，你可以通过接收 ACTION_SCAN_MODE_CHANGED 广播操作来监控可发现性的变化，如清单 13-5 所示。广播 Intent 包含当前和之前的扫描模式作为额外数据。

## LISTING 13-5: 监控可发现性模式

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

## 发现远程设备

在本节中，你将学习如何从本地适配器启动发现，以查找附近可被发现的设备。

> 发现过程可能需要一些时间才能完成（最多 12 秒）。在此期间，你的 Bluetooth 适配器通信性能将严重下降。使用本节中的技术来检查和监控 Bluetooth 适配器的发现状态，并在发现进行期间避免执行高带宽操作（包括连接到新的远程 Bluetooth 设备）。

你可以使用 isDiscovering 方法来检查本地 Bluetooth 适配器是否正在执行发现扫描。

要启动发现过程，请在 Bluetooth 适配器上调用 startDiscovery。要取消正在进行的发现，请调用 cancelDiscovery。

```
bluetooth.startDiscovery();
bluetooth.cancelDiscovery();
```

发现过程是异步的。Android 使用广播 Intent 来通知你发现的开始和结束，以及扫描期间发现的远程设备。

你可以通过创建广播接收器来监听 ACTION_DISCOVERY_STARTED 和 ACTION_DISCOVERY_FINISHED 广播 Intent，从而监控发现过程的变化，如清单 13-6 所示。

## LISTING 13-6: 监控发现过程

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

已发现的 Bluetooth 设备通过 ACTION_FOUND 广播操作以广播 Intent 的形式返回。

如清单 13-7 所示，每个广播 Intent 都包括远程设备的名称，作为索引为 BluetoothDevice.EXTRA_NAME 的额外数据，以及作为 BluetoothDevice.EXTRA_DEVICE 额外数据下存储的 BluetoothDevice 可分割对象形式的远程 Bluetooth 设备不可变表示。

## LISTING 13-7: 发现远程蓝牙设备

![](img/5eb9f29342b60beb1c2227e9ed685767_465_1.png)

```
BroadcastReceiver discoveryResult = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        String remoteDeviceName =
            intent.getStringExtra(BluetoothDevice.EXTRA_NAME);
```

