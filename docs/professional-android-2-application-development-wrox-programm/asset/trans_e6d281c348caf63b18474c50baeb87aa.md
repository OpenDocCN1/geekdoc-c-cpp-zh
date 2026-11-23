

## 14
## 传感器

### 本章内容

- 使用传感器管理器
- 可用的传感器类型
- 监控传感器并解释传感器值
- 使用指南针、加速度计和方向传感器
- 重新映射您的方向参考框架
- 控制设备振动

现代手机远不止是具有互联网连接的简单通信设备。凭借麦克风、摄像头、加速度计、指南针、温度计和亮度探测器，智能手机已成为超感官设备，能够增强您自身的感知。

后续章节将探讨摄像头和麦克风的使用；在本章中，您将探索 Android 设备上可能可用的环境传感器。

检测物理和环境属性的传感器为增强移动应用程序的用户体验提供了令人兴奋的创新。现代设备中集成电子指南针、重力传感器、亮度计和近距离传感器，为与设备交互提供了大量新可能性，例如增强现实和基于物理运动的输入。

在本章中，您将了解 Android 中可用的传感器以及如何使用传感器管理器来监控它们。您将深入了解加速度计和方向传感器，并使用它们来确定设备方向和加速度的变化。这对于创建基于运动的用户界面特别有用，可让您为基于位置的应用程序增添新维度。

您还将学习如何控制设备振动，以便在应用程序中使用力反馈。

### 使用传感器和传感器管理器

传感器管理器用于管理 Android 设备上可用的传感器硬件。使用 getSystemService 返回对传感器管理器服务的引用，如以下代码片段所示：

```
String service_name = Context.SENSOR_SERVICE;
SensorManager sensorManager = (SensorManager)getSystemService(service_name);
```

### 传感器简介

与基于位置的服务一样，Android 抽象了每个设备的传感器实现。Sensor 类用于描述每个硬件传感器的属性，包括其类型、名称、制造商以及有关其精度和范围的详细信息。

Sensor 类包含一组常量，用于描述 Sensor 对象所代表的硬件传感器类型。这些常量采用 Sensor.TYPE_<TYPE> 的形式。以下部分将描述每种受支持的传感器类型，之后您将学习如何查找和使用这些传感器。

### 受支持的 Android 传感器

以下是当前可用的传感器类型列表；请注意，主机设备的硬件决定了哪些传感器实际上可供您的应用程序使用。

- Sensor.TYPE_ACCELEROMETER 三轴加速度计传感器，以 m/s² 为单位返回沿三个轴的当前加速度。本章后面将更详细地探讨加速度计。
- Sensor.TYPE_GYROSCOPE 陀螺仪传感器，以度为单位返回设备在三个轴上的当前方向。
- Sensor.TYPE_LIGHT 环境光传感器，返回一个描述环境照度（lux）的单一值。光传感器通常用于动态控制屏幕亮度。
- Sensor.TYPE_MAGNETIC_FIELD 磁场传感器，以微特斯拉为单位查找沿三个轴的当前磁场。
- Sensor.TYPE_ORIENTATION 方向传感器，以度为单位返回设备在三个轴上的方向。本章后面将更详细地探讨方向传感器。
- Sensor.TYPE_PRESSURE 压力传感器，返回一个单一值，即作用在设备上的当前压力（千帕斯卡）。
- Sensor.TYPE_PROXIMITY 近距离传感器，指示设备与目标对象之间的距离（米）。如何选择目标对象以及支持的距离将取决于近距离探测器的硬件实现。近距离传感器的典型用途是检测设备何时被举到用户耳边，并自动调整屏幕亮度或启动语音命令。
- Sensor.TYPE_TEMPERATURE 温度计，以摄氏度返回温度。返回的温度可能是环境室温、设备电池温度或远程传感器温度，具体取决于硬件实现。

### 查找传感器

Android 设备可以包含特定传感器类型的多个实现。要查找特定类型的默认 Sensor 实现，请使用传感器管理器的 getDefaultSensor 方法，传入前一节中描述的常量所需的传感器类型。

以下代码片段返回默认陀螺仪。如果给定类型不存在默认 Sensor，则该方法返回 null。

```
Sensor defaultGyroscope = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);
```

或者，使用 getSensorList 返回给定类型的所有可用 Sensor 列表，如以下代码所示，该代码返回所有可用的压力传感器对象：

```
List<Sensor> pressureSensors = sensorManager.getSensorList(Sensor.TYPE_PRESSURE);
```

要查找主机平台上可用的每个 Sensor，请使用 getSensorList，传入 Sensor.TYPE_ALL，如下所示：

```
List<Sensor> allSensors = sensorManager.getSensorList(Sensor.TYPE_ALL);
```

此技术可让您确定主机平台上可用哪些 Sensor 和传感器类型。

### 使用传感器

清单 14-1 显示了监控硬件传感器结果的标准模式。后续章节将更详细地探讨方向和加速度 Sensor 实现。

实现 SensorEventListener。使用 onSensorChanged 方法监控 Sensor 值，并使用 onAccuracyChanged 响应 Sensor 精度的变化。

清单 14-1：传感器事件监听器骨架代码

```
final SensorEventListener mySensorEventListener = new SensorEventListener() {
    public void onSensorChanged(SensorEvent sensorEvent) {
        // TODO Monitor Sensor changes.
    }

    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // TODO React to a change in Sensor accuracy.
    }
};
```

onSensorChanged 方法中的 SensorEvent 参数包含四个用于描述传感器事件的属性：

- sensor 触发事件的 Sensor 对象。
- accuracy 事件发生时 Sensor 的精度（低、中、高或不可靠，如下一节列表中所述）。
- values 包含检测到的新值的浮点数组。下一节将解释每种传感器类型返回的值。
- timestamp 传感器事件发生的时间（纳秒）。

您可以单独使用 onAccuracyChanged 方法监控 Sensor 精度的变化。在两个处理程序中，精度值都表示来自监控 Sensor 的精度反馈，使用以下常量之一：

- SensorManager.SENSOR_STATUS_ACCURACY_LOW 表示传感器正以低精度报告，需要进行校准
- SensorManager.SENSOR_STATUS_ACCURACY_MEDIUM 表示传感器数据精度平均，校准可能会改善读数
- SensorManager.SENSOR_STATUS_ACCURACY_HIGH 表示传感器正以最高可能精度报告
- SensorManager.SENSOR_STATUS_UNRELIABLE 表示传感器数据不可靠，意味着需要校准或当前无法进行读数

要接收传感器事件，请将您的传感器事件监听器注册到传感器管理器。指定要观察的 Sensor 对象以及您希望接收更新的速率。以下示例以正常更新速率为默认近距离传感器注册传感器事件监听器：

```
Sensor sensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
sensorManager.registerListener(mySensorEventListener,
        sensor,
        SensorManager.SENSOR_DELAY_NORMAL);
```

传感器管理器包含以下常量（按响应速度降序排列），以便您选择合适的更新速率：

- SensorManager.SENSOR_DELAY_FASTEST 指定最快的可能传感器更新速率
- SensorManager.SENSOR_DELAY_GAME 选择适用于控制游戏的更新速率
- SensorManager.SENSOR_DELAY_NORMAL 指定默认更新速率
- SensorManager.SENSOR_DELAY_UI 指定适用于更新 UI 功能的速率

您选择的速率不具约束力；传感器管理器可能会比您指定的速度更快或更慢地返回结果，但通常会更快。为了尽量减少在应用程序中使用传感器所关联的资源成本，您应尽量选择最慢的合适速率。

当您的应用程序不再需要接收更新时，注销传感器事件监听器也很重要：

```
sensorManager.unregisterListener(mySensorEventListener);
```

最佳做法是在 Activity 的 onResume 和 onPause 方法中注册和注销传感器事件监听器，以确保它们仅在 Activity 活动时使用。

