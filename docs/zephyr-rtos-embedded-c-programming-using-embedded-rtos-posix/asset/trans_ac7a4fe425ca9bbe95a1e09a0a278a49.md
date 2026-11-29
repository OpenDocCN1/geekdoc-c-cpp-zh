

```
Connected
[00:01:41.754,089] <wrn> bt_l2cap: Ignoring data for unknown channel ID 0x003a
[00:01:42.384,185] <inf> hrs: HRS notifications enabled
Disconnected (reason 0x13)
[00:02:31.973,510] <inf> hrs: HRS notifications disabled
```

nRF Toolbox 应用的相应 iPhone 截图显示在以下图像捕获序列中。

启动 nRF Toolbox 应用会显示一份可能感兴趣的服务列表。

点击心率服务 (HRS) 会显示一条消息，指出没有连接的设备，并显示一个连接按钮。

点击连接按钮会弹出一个对话框，显示扫描与心率服务对应 UUID 的服务的结果（参见图 7-30）。点击心率服务会启动连接过程，一旦连接成功，就会按固定间隔绘制发送的心率值。该应用程序（按其实现方式）还支持电池服务，并且也会显示电池电量。可以通过点击断开连接按钮来终止连接（图 7-31）。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_363_0.png)

图 7-30. Apple iPhone Connect 应用程序正在扫描服务

### 心率

心率 92 BPM

### 心率

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_364_0.png)

电池 98%

### 连接

断开连接

图 7-31. 心率数据显示

本项目的 prj.conf 文件列出了应用程序构建中要包含的各种 BLE 模块。

```
CONFIG_BT=y
CONFIG_BT_DEBUG_LOG=y
CONFIG_BT_SMP=y
CONFIG_BT_PERIPHERAL=y
CONFIG_BT_DIS=y
CONFIG_BT_DIS_PNP=n
CONFIG_BT_BAS=y
CONFIG_BT_HRS=y
CONFIG_BT_DEVICE_NAME="Zephyr Heartrate Sensor"
CONFIG_BT_DEVICE_APPEARANCE=833
```

该项目由单个 main.c 文件组成。

应用程序所需的包含文件已在 main.c 开头包含。

```
#include <zephyr/types.h>
#include <stddef.h>
#include <string.h>
#include <errno.h>
#include <zephyr/sys/printk.h>
#include <zephyr/sys/byteorder.h>
#include <zephyr/zephyr.h>

#include <zephyr/bluetooth/bluetooth.h>
#include <zephyr/bluetooth/hci.h>
#include <zephyr/bluetooth/conn.h>
#include <zephyr/bluetooth/uuid.h>
#include <zephyr/bluetooth/gatt.h>
#include <zephyr/bluetooth/services/bas.h>
#include <zephyr/bluetooth/services/hrs.h>
```

应用程序支持的服务数组定义为 struct bt_data 值的数组。

```
static const struct bt_data ad[] = {
    BT_DATA_BYTES(BT_DATA_FLAGS, (BT_LE_AD_GENERAL | BT_LE_AD_NO_BREDR)),
    BT_DATA_BYTES(BT_DATA_UUID16_ALL,
                  BT_UUID_16_ENCODE(BT_UUID_HRS_VAL),
                  BT_UUID_16_ENCODE(BT_UUID_BAS_VAL),
                  BT_UUID_16_ENCODE(BT_UUID_DIS_VAL))
};
```

已定义连接回调函数，并按以下代码片段所示初始化连接回调结构：

```
static void connected(struct bt_conn *conn, uint8_t err)
{
    if (err) {
        printk("Connection failed (err 0x%02x)\n", err);
    } else {
        printk("Connected\n");
    }
}
```

```
static void disconnected(struct bt_conn *conn, uint8_t reason)
{
    printk("Disconnected (reason 0x%02x)\n", reason);
}
```

```
BT_CONN_CB_DEFINE(conn_callbacks) = {
    .connected = connected,
    .disconnected = disconnected,
};
```

## 第 7 章 开发 Zephyr BLE 应用程序

发送模拟值的电池服务 (BAS) 和心率服务 (HRS) 通知函数非常简单，如以下代码所示：

```
static void bas_notify(void)
{
    uint8_t battery_level = bt_bas_get_battery_level();
    battery_level--;
    if (!battery_level) {
        battery_level = 100U;
    }
    bt_bas_set_battery_level(battery_level);
}
static void hrs_notify(void)
{
    static uint8_t heartrate = 90U;
    /* Heartrate measurements simulation */
    heartrate++;
    if (heartrate == 160U) {
        heartrate = 90U;
    }
    bt_hrs_notify(heartrate);
}
```

应用程序代码中的 bt_ready() 函数在蓝牙初始化后被调用，并调用 bt_le_adv_start() 函数开始广播，如果广播启动失败，则发送 printk 错误消息。

```
static void bt_ready(void)
{
    int err;
    printk("Bluetooth initialized\n");
    err = bt_le_adv_start(BT_LE_ADV_CONN_NAME, ad,
    ARRAY_SIZE(ad),
    NULL, 0);
    if (err) {
        printk("Advertising failed to start (err %d)\n", err);
        return;
    }
    printk("Advertising successfully started\n");
}
```

回调函数 auth_cancel 用于报告配对取消情况，并按以下代码所示用于初始化经过身份验证的配对回调结构 auth_cb_display：

```
static void auth_cancel(struct bt_conn *conn)
{
    char addr[BT_ADDR_LE_STR_LEN];
    bt_addr_le_to_str(bt_conn_get_dst(conn), addr,
    sizeof(addr));
    printk("Pairing cancelled: %s\n", addr);
}
```

```
static struct bt_conn_auth_cb auth_cb_display = {
    .cancel = auth_cancel,
};
```

应用程序本身在与 main() 函数关联的线程中运行，阅读起来相对简单。BLE 细节由 Zephyr 和 Nordic 提供的 BLE 库处理（在使用 Nordic BLE 固件的情况下）。

```
void main(void)
{
    int err;
    err = bt_enable(NULL);
    if (err) {
        printk("Bluetooth init failed (err %d)\n", err);
        return;
    }

    bt_ready();
    bt_conn_auth_cb_register(&auth_cb_display);
    while (1) {
        k_sleep(K_SECONDS(1));
        /* Heartrate measurements simulation */
        hrs_notify();
        /* Battery level simulation */
        bas_notify();
    }
}
```

在此，手机充当中心设备。Zephyr 源代码树包含许多在 BLE 支持的开发板（如 nRF52840 DK）上实现中心设备的示例。其中包括一个 central_hr 示例，将在下一节中进行回顾。

### 蓝牙：中心/心率监视器

此示例 samples/bluetooth/central_hr 专门查找心率监视器，并在连接后报告心率读数。

代码展示了一种典型方法：搜索特定外围设备，然后在找到时连接到所需的外围设备。

main() 函数非常简单：

```
void main(void)
{
  int err;
  err = bt_enable(NULL);
  if (err) {
      printk("Bluetooth init failed (err %d)\n", err);
      return;
  }
  printk("Bluetooth initialized\n");
  start_scan();
}
```

扫描由 start_scan() 函数发起，该函数定义并初始化一个 struct bt_le_scan_param 类型的变量，然后调用 API 函数 bt_le_scan_start()，其第一个参数是指向 struct bt_le_scan_param 变量的指针，第二个参数是指向回调函数的函数指针，用于在发现设备时处理设备详细信息的初始处理。详情如以下代码片段所示：

```
static void start_scan(void)
{
    int err;
    /* Use active scanning and disable duplicate filtering to handle any
    * devices that might update their advertising data at
    * runtime. */
    struct bt_le_scan_param scan_param = {
        .type       = BT_LE_SCAN_TYPE_ACTIVE,
        .options    = BT_LE_SCAN_OPT_NONE,
        .interval   = BT_GAP_SCAN_FAST_INTERVAL,
        .window     = BT_GAP_SCAN_FAST_WINDOW,
    };
    err = bt_le_scan_start(&scan_param, device_found);
    if (err) {
        printk("Scanning failed to start (err %d)\n", err);
        return;
    }
    printk("Scanning successfully started\n");
}
```

主动扫描 (BT_LE_SCAN_TYPE_ACTIVE) 涉及向所有广播者发送扫描请求，要求它们在广播数据包之外提供扫描响应数据包。在此示例中，扫描窗口（扫描持续时间）和扫描间隔（两次扫描之间的等待时间）均设置为快速，以便提供更快的响应。

用于报告 BLE 扫描结果的回调函数类型 (bt_le_scan_cb_t) 具有以下参数：

- addr - 广播者 LE 地址和类型
- rssi - 广播者信号强度
- adv_type - 来自广播者的广播响应类型
- buf - 包含广播者数据的缓冲区，类型为 struct net_buf_simple

struct net_buf_simple 在 buf.h 中定义，包含三个字段：

- uint8_t * data - 指向缓冲区中数据起始位置的指针
- uint16_t len - 所指向数据的长度
- uint16_t size - net_buf_simple::buf 可以存储的数据量

device_found 的代码如下所示：

```
static void device_found(const bt_addr_le_t *addr, int8_t rssi,
uint8_t type,
```

