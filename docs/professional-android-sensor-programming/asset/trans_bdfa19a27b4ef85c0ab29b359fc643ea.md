
## 清单 7-10（续）

```
mGLSurfaceView.setRenderer(mRenderer);

tv = (TextView) findViewById(R.id.tv);

mSensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
mRotVectSensor =
    mSensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR);
}

@Override
protected void onResume()
{
    super.onResume();
    mSensorManager.registerListener(this, mRotVectSensor, 10000);
}

@Override
protected void onPause()
{
    super.onPause();
    mSensorManager.unregisterListener(this);
}

@Override
public void onSensorChanged(SensorEvent event)
{
    // It is good practice to check that we received the proper sensor event
    // (event.sensor.getType() == Sensor.TYPE_ROTATION_VECTOR)
    {
        // Convert the rotation-vector to a 4x4 matrix.
        SensorManager.getRotationMatrixFromVector(mRotationMatrix,
            event.values());

        SensorManager.remapCoordinateSystem(mRotationMatrix,
            SensorManager.AXIS_X,
            SensorManager.AXIS_Z,
            mRotationMatrix);

        SensorManager.getOrientation(mRotationMatrix, orientationVals);

        // Optionally convert the result from radians to degrees
        orientationVals[0] = (float) Math.toDegrees(orientationVals[0]);
        orientationVals[1] = (float) Math.toDegrees(orientationVals[1]);
        orientationVals[2] = (float) Math.toDegrees(orientationVals[2]);

        tv.setText("Yaw: " + orientationVals[0] + "°\n Pitch: " +
            orientationVals[1] + "°\n Roll (not used): " +
            orientationVals[2]);
    }
}
}
@Override
public void onAccuracyChanged(Sensor sensor, int accuracy)
{
    // no-op
}

class MyRenderer implements GLSurfaceView.Renderer
{
    public void onDrawFrame(GL10 gl)
    {
        // Clear screen
        gl.glClear(GL10.GL_COLOR_BUFFER_BIT);

        // Detect if the device is pointing within +/- ANGLE of north
        if ((orientationVals[0] < ANGLE && orientationVals[0] > -ANGLE
            && orientationVals[1] < ANGLE
            && orientationVals[1] > -ANGLE)
        {
            gl.glClearColor(0, 1, 0, 1); // Make background green
        }
        else
        {
            gl.glClearColor(1, 0, 0, 1); // Make background red
        }
    }

    @Override
    public void onSurfaceChanged(GL10 gl, int width, int height)
    {
        // no-op
    }

    @Override
    public void onSurfaceCreated(GL10 gl, EGLConfig config)
    {
        // no-op
    }
}
```

旋转矢量传感器可用于控制游戏或用于增强现实应用程序。OpenGL（Open Graphics Library，开放图形库）在两种情况下也可以使用。本示例包含了一个基本示例，展示了如何使用 OpenGL 执行将屏幕从红色更改为绿色的简单任务。

## 摘要

本章提供了一个如何进行简单方向判断（无论设备是面朝上还是面朝下）的示例。为此，本章中的示例使用了多个传感器，包括加速度计、磁力计、旋转矢量传感器和重力传感器。

除了在设备方向从面朝上变为面朝下时使用 TTS 通知用户之外，DetermineOrientationActivity 还会将用于做出判断的值显示到屏幕上。这还允许用户在移动手机时查看值的变化情况。在尝试使用传感器之前，花些时间运行应用并观察值的变化是很有价值的。熟悉移动设备时不同轴的旋转值如何变化，在实现过程中可以节省大量时间。

## 检测移动

### 本章内容？

- 解释加速度计和线性加速度传感器之间的区别
- 介绍在 Android 中使用加速度数据涉及的一些问题
- 提供一种平滑加速度数据的方法
- 提供一个收集和处理加速度数据以检测设备移动的功能示例

第 7 章讨论了使用重力传感器和 SensorManager.getOrientation() 确定设备当前方向的方法。本章讨论了使用加速度计和线性加速度传感器检测设备移动的方法。虽然两种传感器都提供加速度数据，但数据存在差异，在某些情况下可能使一种传感器优于另一种。本章说明了每种传感器的加速度数据表示方式的差异。

为了帮助说明这些传感器的用法，本章提供了一个运动检测器形式的示例，该检测器使用文本转语音（Text-To-Speech）来指示何时检测到设备移动。本章中的示例应用将以类似于在第 7 章中读取传感器数据的方式获取传感器信息。主要区别在于本章中使用的实际传感器——加速度计和线性加速度传感器。如在第 5 章中解释的，加速度计为 X、Y 和 Z 轴提供原始加速度数据，而线性加速度是一种合成传感器，在将数据提供给应用之前会对原始传感器数据进行处理。

本章提供的示例将检测线性移动，并与第 7 章中的示例类似，使用 Android TTS 功能宣布设备已检测到移动。除了设备移动的音频提示之外，示例应用还将实时在图表上绘制 X、Y 和 Z 轴的值以及净加速度值。用于绘图的数据还将存储在外部存储区域，以便在应用结束后可以对数据进行分析（应用之外）。

虽然绘制数据与移动检测无关，但它确实有助于讲述加速度计和线性加速度传感器提供的数据背后的故事。能够分析分量加速度值（X、Y 和 Z 轴）的变化以及它们如何影响净加速度，在尝试使用数据时非常有用。图 8-1 显示了示例应用收集和绘制加速度数据的屏幕截图。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_183_0.png)

虽然第 5 章对这两个传感器进行了广泛的概述，但本章深入探讨了使用传感器以及理解其提供的数据的细节。

### 加速度数据

加速度计和线性加速度传感器都为 X、Y 和 Z 轴提供加速度数据。加速度数据不仅提供加速度的大小（以 m/sec² 为单位），还提供加速度的方向。对于每个轴，正加速度表示一个方向的加速度，负值表示相反方向的加速度。请参阅图 5-4，了解设备轴的定义方式。

图 8-1：运行和绘制加速度数据

例如，如果设备平放在表面上并从左向右移动，将生成 X 轴的正加速度。相反，如果设备从右向左移动，将生成负加速度值。同样的逻辑也可应用于 Y 轴和 Z 轴。

虽然加速度计和线性加速度传感器都生成加速度数据，但两者之间的主要区别在于重力如何影响数据值。加速度计生成原始加速度数据并受重力影响，而线性加速度传感器会剔除由重力引起的加速度。

### 加速度计数据

图 8-2 显示了设备屏幕朝上平放在桌子上时从加速度计接收到的原始加速度数据图。请注意，Z 轴的值持续读取约为 9.8 m/sec²。这是因为即使设备静止不动，也受到重力的影响。

如果将设备向上旋转，使 Y 轴与地面形成 90° 角，则 Z 轴上的加速度值将降至 0，而 Y 轴上的加速度将跳升至 9.8 m/sec²。以这种方式，原始加速度计数据与第 7 章中重力传感器提供的数据相关。
