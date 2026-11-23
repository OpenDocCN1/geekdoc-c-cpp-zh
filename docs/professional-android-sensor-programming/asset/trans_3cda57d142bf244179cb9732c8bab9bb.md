

由高通滤波后的加速度计数据组成的传感器，并已针对运行您的应用的每个设备上的特定硬件传感器进行了优化。

## 反低通滤波器

执行高通滤波的最简单方法是先进行低通滤波，然后从传感器数据中减去结果。例如，要过滤加速度计数据，可以使用清单 6-3 中的代码分离和调整数据的各个分量。

```
LISTING 6-3: Applies low-pass-filter to sensor data

public void onSensorChanged(SensorEvent event) {
    final float alpha = 0.8;

    gravity[0] = alpha * gravity[0] + (1 - alpha) * event.values[0];
    gravity[1] = alpha * gravity[1] + (1 - alpha) * event.values[1];
    gravity[2] = alpha * gravity[2] + (1 - alpha) * event.values[2];

    linear_acceleration[0] = event.values[0] - gravity[0];
    linear_acceleration[1] = event.values[1] - gravity[1];
    linear_acceleration[2] = event.values[2] - gravity[2];
}
```

> 此代码片段源自 http://developer.android.com/reference/android/hardware/SensorEvent.html，该内容根据 Apache 2.0 许可证提供。

您可以按照“加权平滑”部分中所述选择参数 α。此外，您需要从初始测量值开始，或丢弃使用初始零值的任何初始测量值。一种方法是使用第一个测量值来初始化值。

清单 6-4 显示了高通滤波器的一个简单实现。

```
LISTING 6-4: Applies high-pass filter to sensor data

public void onSensorChanged(SensorEvent event) {
    x = event.values[0];
    y = event.values[1];
    z = event.values[2];

    mHighPassX = highPass(x, mLastX, mHighPassX);
    mHighPassY = highPass(y, mLastY, mHighPassY);
    mHighPassZ = highPass(z, mLastZ, mHighPassZ);

    mLastX = x;
    mLastY = y;
    mLastZ = z;
}

// simple high-pass filter
float highPass(float current, float last, float filtered)
{
    return a * (filtered + current - last);
}
```

要了解其工作原理，请注意，如果存在某些背景偏移量，它将同时出现在当前值和上一个值中，并会被滤除。如果存在缓慢的背景漂移，当前值仍将大约等于上一个值，并会被滤除。但是，如果值发生快速变化，当前值将不等于上一个值，波动将通过滤波器保留下来。

您需要与前一个值保持连接（因此需要 filtered 变量出现在返回语句中），但您也需要 filtered 的贡献随时间消散到零。为了使贡献随时间消散，并且数据在长时间尺度上最终围绕零中心（如高通滤波数据所应），您需要将 filtered 乘以 a，a 是 0 和 1 之间的某个数字。

图 6-3 显示了高通滤波的效果。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_148_0.png)

图 6-3：不同 a 值下模拟加速度计数据的高通滤波效果。请注意，(A) 中的高频震动会通过，但 (A) 和 (B) 中的低频漂移和偏移量不会通过。(C) 和 (D) 给出了 a 的两个极端值以供比较，并与 (A) 和 (B) 分别绘制在单独的图表中以便清晰展示。

## 带通滤波

带通滤波器（或其反向，即带阻滤波器或陷波滤波器）可用于强调（或弱化）某个频率信号，并弱化（或强化）更高和更低的频率。

在其最简单的形式中，并且在大多数 Android 传感器应用中最有用的形式中，它只是低通滤波器和高通滤波器的组合。数据首先被过滤以保留高频分量，然后使用低通平滑滤波器滤除非常高频的噪声。

## 介绍卡尔曼滤波器

卡尔曼滤波器可以提供出色的信号处理结果，但对于除最简单示例以外的所有情况，其实现都很复杂。要使用卡尔曼滤波器，需要事先了解数据源。该算法输入带噪声的测量值、关于测量真实值如何变化的一些预测、可能关于导致系统变化的力的一些知识，卡尔曼滤波器算法可以高效地找到某物真实值的准确估计。卡尔曼滤波器非常灵活，可用于平滑高频噪声或隔离周期信号（例如计步器信号）。

关于该主题已有整本教材编写，而且很容易在线性代数中迷失方向。本章包含一个简单的介绍，以便初步了解卡尔曼滤波器。在此示例中，将处理来自压力传感器（内部 Sensor.TYPE_PRESSURE 或通过 Android 开放配件的外部传感器）的信号。但是，卡尔曼滤波器可以应用于任何传感器的任何信号。

在此示例中，假设当前实际气压约为 1010.0 mbar，正负 0.5 mbar，而压力传感器在真实气压 ±1.5 mbar 的范围内给出均匀随机结果。卡尔曼滤波器选择猜测值和实际测量值的加权平均值。权重由以下公式计算：

```
weight = guess_variance / (guess_variance + sensor_variance);
```

在此示例中，权重计算结果为 0.5 / (0.5 + 1.5) = 0.25。接近 1 的权重意味着可以信任传感器的读数，而接近 0 的值意味着信任猜测值。0.25 的值是合理的，因为传感器方差大于猜测方差，因此应更信任猜测值。

假设压力传感器提供 1011.0 mbar 的测量值。首先计算加权平均值：

```
estimate = guess + weight * (measurement - guess);
```

或等价地：

```
estimate = (1-weight) * guess + weight * measurement;
```

您计算 1010 + 0.25 * (1011 - 1010) = 1010.25 mbar。请注意，此值从 1010 到 1011 mbar 的 25% 处，如预期。

其次，计算 1010.25 mbar 值的置信度：

```
estimate_variance = guess_variance*sensor_variance / (guess_variance+sensor_variance)
```

结果为 0.5 * 1.5 / (0.5 + 1.5) = 0.375 mbar。算法现在猜测气压为 1010.25 ± 0.375 mbar，而传感器指示气压为正负 1.5 mbar。算法现在基本回到了起点，可以再次运行。假设另一次读数为 1010.5 mbar。然后算法再次计算三个量：

```
weight = 0.375 / (0.375 + 1.5) = 0.2
```

```
estimate = 1010.25 + 0.2 * (1010.5 - 1010.25) = 1010.3
```

```
estimate_variance = 0.375 * 1.5 / (0.375 + 1.5) = 0.3
```

因此现在它猜测气压为 1010.3 ± 0.3 mbar。

在实践中，如此简单的示例相比于仅使用低通滤波器平滑数据，优势甚微，并且不包含任何会导致实际气压变化的外部“力”（例如气压漂移，或由于大气潮汐导致的每天两次的气压波动）。然而，它确实提供了关于卡尔曼滤波器如何将测量值与您使用估计值和权重定义的预期物理模型进行比较的见解。完整的解释将填满一本教科书，但如果需要超出简单平滑和简单高通滤波的功能，卡尔曼滤波器将提供最佳结果。

## 使用传感器融合更好地确定方向

多个应用需要知道设备的当前方向。设备的角速度也可能有用，因此问题是将传感器输出映射到这些所需量上（参见图 6-4）。传感器输出可以指示哪个方向是“北”和“下”（从而提供俯仰角、横滚角和偏航角）以及角速度，因此自然而然地认为问题已解决（参见图 6-5）。但是，加速度计和磁罗盘本身带有噪声，结果较差。请注意，如果设备在移动，可以使用 GPS 获取航向，而不是使用磁罗盘——移动汽车中的车载支架设备就是一个很好的例子。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_150_0.png)

## 传感器融合：简单 vs. 专有

自 API 级别 9 起，SensorManager 就有了 getOrientation() 方法，并且有一个“旋转传感器”（由 Sensor.TYPE_ROTATION 引用），允许开发者轻松找到设备的方向（参见第 5 章）。但是，这些合成传感器的实际实现可能因硬件传感器和设备制造商而异。例如，自 2010 年左右以来，包含 Invensense 品牌陀螺仪（以及可能的 Invensense 加速度计）的设备，如 Galaxy Nexus、Samsung Galaxy Tab 10.1 和 HTC EVO 3D，可能还会包含 Invensense 的传感器融合算法。简而言之，这意味着
