
ies 作为设置的一部分。这些语句放在草图的最顶部。Max3421e 和 Usb 库用于 USB 主机控制：

```
// the USB Host libraries
#include <Max3421e.h>
#include <Usb.h>
```

AndroidAccessory 是 Google 提供的 C++ 类，用于实例化 Android 配件协议：

```
// the AOA library
#include <AndroidAccessory.h>
```

现在你已准备好在 Arduino 代码中实现 AOA 功能！实例化一个名为 acc 的 AndroidAccessory 类新实例，并定义与开发板关联的元数据。

```
// create an instance of the AndroidAccessory class
AndroidAccessory acc("Manufacturer name",
    "Model",
    "Description",
    "Version",
    "URI",
    "http://www.example.com",
    "Serial number");
```

通过使用 Android 意图过滤器，Android 设备可以读取此元数据，以确定当手机或平板电脑通过 USB 插入 ADK 开发板时启动哪个应用。Android 应用仅使用制造商、型号和版本信息来确定配件何时连接；描述、URI 和序列号未被意图过滤器使用。

继续，如果你还记得本章前面提到的内容，Arduino 正在作为 Android 设备的 USB 主机，因此 Arduino 有义务向手机供电 5V。AndroidAccessory 类的 powerOn() 方法是一个便捷方法，它只是调用 Max3421e 库中的 powerOn() 方法。在你的 setup() 方法中调用 powerOn()：

```
void setup()
{
    // start serial debugging
    Serial.begin(115200);
    Serial.print("\n\rADK has run setup().");
    Serial.print("Ready to start reading the temp...");
    // Power up the USB host controller
    acc.powerOn();
}
```

要检查 Android 设备是否通过 USB 连接且 Android 应用已启动，请在 loop() 中使用 AndroidAccessory 类的 isConnected() 方法。对于我们的温度传感器示例代码，如果 AOA 设备已连接，则开始读取温度传感器。否则，不执行任何操作。

```
void loop()
{
    if (acc.isConnected())
    {
        // Read the voltage from the sensor
        uint16_t val;
        val = analogRead(TEMP_SENSOR);
        Serial.print("val=");
        Serial.println(val, HEX);
    }
    // Delay for 100 milliseconds.
    delay(100);
}
```

对于其他 Arduino 项目，你可能希望使用 else 条件来检测最近断开连接的设备，并将 Arduino 电路重置为默认状态。例如，如果你的 Android 应用上的按钮打开一个 LED，那么当设备从 Arduino 开发板断开连接时，关闭 LED 是合理的。

```
if (acc.isConnected())
{
    // turn on LED
}
else {
    // device may have been disconnected so turn off LED
}
```

最后，让 Arduino 和 Android 双向发送数据。AndroidAccessory 类中有两个方法，顾名思义：read() 和 write()。对于温度传感器，数据被打包为三个字节。这样做的原因是模拟输入引脚报告的值将是 0 到 1023 之间的数字，因此我们需要至少两个字节来容纳最大 1023 的值。（一个字节（8 位）最多可容纳 2^8 - 1 = 255 的值。）将两个较小的字节打包和解包为较大数字的方法分别在 Arduino 草图和 Android 代码中显示。第三个字节（实际上，我们发送的第一个字节）只是用于指定读数指的是哪个传感器或执行器。我们只有一个传感器，因此在这个简单示例中，我们将此字节设置为零，但很明显我们可以选择其他数字来指代其他传感器或执行器。

```
if (acc.isConnected())
{
    // Read the voltage from the sensor
    uint16_t val;
    val = analogRead(TEMP_SENSOR);
    Serial.print("val=");
    Serial.println(val, HEX);
}
// Declare a message to be sent to the Android device
byte msg[3];
// default to 0 for the first sensor
msg[0] = 0x0;

/* Repack val into two bytes. (This is unpackaged
by the composite method in the Android code.)
>> is a right-shift operator, so >> 8 moves all the
bits in val to the right by 8 places.
For more information, look up bitwise operations in
the C programming language. */
msg[1] = val >> 8;
msg[2] = val & 0xff;

// Finally, send the message to the Android device
acc.write(msg, 3);
}
```

温度传感器示例不使用 read()，但对于你的其他 Arduino 项目，你可以使用它来读取来自 Android 手机的输入，例如 UI 按钮上的开/关按压、UI 滑块中的一组数字，或者你的应用想要发送到 Arduino 的任何其他内容。

## LISTING 10-2: 用于在没有 AOA 设备的情况下读取温度数据的 Arduino 草图 Arduino_Temp_Sensor_with_AOA.pde

```
// the USB Host libraries
#include <Max3421e.h>
#include <Usb.h>

// the AOA library
#include <AndroidAccessory.h>

#define TEMP_SENSOR A3 // the temperature sensor pin

// create an instance of the AndroidAccessory class
AndroidAccessory acc("Manufacturer name",
    "Model",
    "Description",
    "1.0",
    "http://www.example.com",
    "Serial number");

/* The two essential methods for any Arduino sketch:
setup() and loop(). Run both of them once to ensure a
clear and functional board. */
void setup();
void loop();

// Now declare setup() for real. This method will run
once after the board has been powered on or reset. */
void setup()
{
    // start serial debugging
    Serial.begin(115200);
    Serial.println("\r\nADK has run setup().");
    Serial.println("Ready to start reading the temp...");

    // Power up the Android device.
    acc.powerOn();
}

/* Now declare loop() for real. This method will continue
to loop until Arduino is powered down or reset. */
void loop()
{
 if (acc.isConnected())
 {
 // Read the voltage from the sensor
 uint16_t val;
 val = analogRead(TEMP_SENSOR);
 Serial.print("val=");
 Serial.println(val, HEX);

 // Declare a message to be sent to the Android device
 byte msg[3];

 // default to 0 for the first sensor
 msg[0] = 0x0;

 /* Repackage val into two bytes. (This is unpackaged
 by the composeInt method in the Android code.)
 >> is a right-shift operator, so >> 8 moves all the
 bits in val to the right by 8 places.
 For more information, look up bitwise operations in
 the C programming language. */
 msg[1] = val >> 8;
 msg[2] = val & 0xff;

 // Finally, send the message to the Android device
 acc.write(msg, 3);
 }

 // Delay for 100 milliseconds.
 delay(100);
}
```

正如你在 LISTING 10-2 中加粗的代码区域所见，在 Arduino 固件中实现 Android 配件协议只需大约六行代码——其中三行是预存在库的导入。与 Android 设备通信只需使用 acc.write() 发送数据或 acc.read() 写入数据。在 Arduino 端入门就这么简单！

单击 Verify 按钮编译草图，并确认没有错误。当 Arduino IDE 的状态栏指示编译完成时，确保你的 Arduino 已插入计算机，并通过单击 Upload 按钮将草图上传到 Arduino。当状态栏指示上传完成时，就可以转到 Android 代码了。

## Android 代码

首先概述一下：Android 代码位于 BaseActivity 中。在 BaseActivity 访问任何 USB 配件之前，它必须获得这样做的权限。在获得用户许可后，BaseActivity 初始化 USBManager 并使用它连接到温度传感器。连接后，BaseActivity 从传感器读取数据并更新用户界面。

首先，创建一个名为 accessory_filter.xml 的 XML 文件，它提供制造商、型号和版本信息，以便在连接正确配件时启动应用。

将此文件保存到项目的 res/xml 文件夹中。这必须与你在 Arduino 草图中创建 AndroidAccessory 实例时提供的制造商、型号和版本信息元数据完全匹配。XML 文件的内容在 LISTING 10-3 中有示意。

## LISTING 10-3: xml/accessory_filter.xml

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
  <usb-accessory manufacturer="Manufacturer name" model="Model" version="1.0" />
</resources>
```

如果用户运行应用时未连接配件，应用会显示提示以连接配件。如果在应用未运行时连接了配件，Android 会运行该应用。

其次，确保应用的最低 SDK 设置为至少 API 级别 10。如果你仅针对 2.3.4+ Android 手机部署，请再次检查你是否定位到 2.3.3 Google API 库，如图 10-5 所示，因为 AOA 是通过库从 3.1 回移植的。（设置面板中不存在 2.3.4 的复选框！）

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_241_0.png)

### 图 10-5：部署到手机时，请确保已勾选 2.3.3 Google 库。

在清单文件中，检查设备是否支持 AOA。如果你使用的是 2.3.4+ Android 手机，请在清单中包含这两个元素：

```
<uses-sdk android:minSdkVersion="10" />
<uses-library android:name="com.android.future.usb.accessory" />
```
