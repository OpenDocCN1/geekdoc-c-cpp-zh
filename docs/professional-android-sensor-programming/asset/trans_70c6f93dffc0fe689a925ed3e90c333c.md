

onFaceUp();
}
else if (event.values[2] < (GRAVITY_THRESHOLD * -1))
{
    onFaceDown();
}
}
else
{
    accelerationValues = event.values.clone();
    rotationMatrix = generateRotationMatrix();

    if (rotationMatrix != null)
    {
        determineOrientation(rotationMatrix);
    }
}

break;
case Sensor.TYPE_ACCELEROMETER:
    accelerationValues = event.values.clone();
    rotationMatrix = generateRotationMatrix();

    if (rotationMatrix != null)
    {
        determineOrientation(rotationMatrix);
    }

    break;
case Sensor.TYPE_MAGNETIC_FIELD:
    magneticValues = event.values.clone();
    rotationMatrix = generateRotationMatrix();

    if (rotationMatrix != null)
    {
        determineOrientation(rotationMatrix);
    }

    break;
case Sensor.TYPE_ROTATION_VECTOR:

    rotationMatrix = new float[16];
    SensorManager.getRotationMatrixFromVector(rotationMatrix,
            event.values);
    determineOrientation(rotationMatrix);
    break;
}
```

代码片段 DetermineOrientationActivity.java

当用户切换加速度计和磁力计或旋转矢量传感器时，会调用 determineOrientation() 来从给定的旋转矩阵计算方向。清单 7-7 显示了 determineOrientation() 的实现。

### 清单 7-7: DetermineOrientationActivity.determineOrientation()

```
private void determineOrientation(float[] rotationMatrix)
{
    float[] orientationValues = new float[3];
    SensorManager.getOrientation(rotationMatrix, orientationValues);

    double azimuth = Math.toDegrees(orientationValues[0]);
    double pitch = Math.toDegrees(orientationValues[1]);
    double roll = Math.toDegrees(orientationValues[2]);

    sensorXLabel.setText(R.string.azimuthLabel);
    sensorXValue.setText(String.valueOf(azimuth));

    sensorYLabel.setText(R.string.pitchLabel);
    sensorYValue.setText(String.valueOf(pitch));

    sensorZLabel.setText(R.string.rollLabel);
    sensorZValue.setText(String.valueOf(roll));

    sensorYLabel.setVisibility(View.VISIBLE);
    sensorValue.setVisibility(View.VISIBLE);
    sensorZLabel.setVisibility(View.VISIBLE);
    sensorZValue.setVisibility(View.VISIBLE);

    if (pitch <= 10)
    {
        if (Math.abs(roll) >= 170)
        {
            onFaceDown();
        }
        else if (Math.abs(roll) <= 10)
        {
            onFaceUp();
        }
    }
}
```

代码片段 DetermineOrientationActivity.java

SensorManager.getOrientation() 接受两个参数：一个包含旋转矩阵的 float[]，以及一个第二个 float[]，该数组在方法返回时将包含计算出的值。调用返回后，应用便拥有确定设备方向所需的值。

由 SensorManager.getOrientation() 调用填充的 float[] 在数组的槽位 0、1 和 2 中分别包含方位角、俯仰角和滚转角。这些值全部以弧度表示。主要为了显示目的，应用会通过调用 Math.toDegrees() 将值转换为角度。转换后的值将写入 UI 视图，以便用户在更改设备方向时可以看到值的变化。转换后的值还将用于确定设备是面朝上还是面朝下。

如前所述，确定设备是面朝上还是面朝下所需的唯一值是俯仰角和滚转角。如果设备垂直于地面，俯仰角应为零。然而，与重力传感器一样，传感器的噪声必须纳入算法中。此外，扩大面朝上处理程序和面朝下处理程序被调用的窗口可能是可取的，以便用户可以轻松触发处理程序。因此，在处理俯仰角值时使用 10 度的俯仰角阈值。另外，由于此应用不关心设备向哪个方向倾斜，因此使用俯仰角的绝对值。

出于类似原因，滚转角的阈值也是 10 度。这意味着当滚转角的绝对值小于或等于 10 度时，设备可以被视为面朝上。当滚转角的绝对值大于或等于 170 度时，设备可以被视为面朝下。

前面的部分解释了如何接收用于确定设备方向的传感器数据，以及如何对其进行处理以确定设备是面朝上还是面朝下。剩下的唯一事情是在方向发生变化时通知用户。`DetermineOrientationActivity` 包含两个方法，`onFaceDown()` 和 `onFaceUp()`，当设备方向改变时会调用它们。

## 通知用户方向变化

一旦应用确定设备是面朝上还是面朝下，它就会使用文本转语音（TTS）来提醒用户。这使用户无需查看屏幕即可轻松收到方向变化的提醒。其他更常见的用例可能会让处理程序禁用铃声或启用/禁用其他设备功能。朗读方向只是让用户更轻松地操作应用。清单 7-8 显示了 `onFaceUp()` 和 `onFaceDown()` 的实现。

### 清单 7-8: onFaceUp() 和 onFaceDown()

```
/**
 * Handler for device being face up.
 */
private void onFaceUp()
{
    if (isFaceUp)
    {
        if (tts != null && ttsNotificationsToggleButton.isChecked())
        {
            tts.speak(getString(R.string.faceUpText),
                    TextToSpeech.QUEUE_FLUSH,
                    ttsParams);
        }

        orientationValue.setText(R.string.faceUpText);
        isFaceUp = true;
    }
}

/**
 * Handler for device being face down.
 */
```

### 清单 7-8（续）

```
private void onFaceDown()
{
    if (isFaceUp)
    {
        if (tts != null && ttsNotificationsToggleButton.isChecked())
        {
            tts.speak(getString(R.string.faceDownText),
            TextToSpeech.QUEUE_FLUSH,
            ttsParams);
        }

        orientationValue.setText(R.string.faceDownText);
        isFaceUp = false;
    }
}
```

代码片段 DetermineOrientationActivity.java

迄今为止，仅讨论了 DetermineOrientationActivity 中涉及 Android 传感器数据初始化的部分。该活动还有一些其他技巧，用于保持屏幕常亮并允许音量按钮控制 TTS 输出流的音量。由于这些内容超出了 Android 传感器讨论的范围，本章未解释该代码。

为了支持 TTS 的使用，DetermineOrientationActivity 继承自 SpeechRecognizingAndSpeakingActivity，这使得 DetermineOrientationActivity 可以轻松支持多种语言。SpeechRecognitionAndSpeechActivity 在第 18 章中讨论。

清单 7-9 显示了 DetermineOrientationActivity 的完整实现。

### 清单 7-9: DetermineOrientationActivity 的完整实现

```
public class DetermineOrientationActivity
        extends SpeechRecognizingAndSpeakingActivity implements
        SensorEventListener
{
    private static final String TAG = "DetermineOrientationActivity";
    private static final int RATES = SensorManager.SENSOR_DELAY_NORMAL;
    private static final int TTS_STREAM = AudioManager.STREAM_NOTIFICATION;
    private static final String TTS_NOTIFICATION_PREFERENCES_KEY =
            "TTS_NOTIFICATION_PREFERENCES_KEY";
    private static final double GRAVITY_THRESHOLD =
            SensorManager.STANDARD_GRAVITY / 2;

    private SensorManager sensorManager;
    private float[] accelerationValues;
    private float[] magneticValues;
    private TextToSpeech tts;
    private Boolean isSpeaking;
    private Boolean isFaceUp;
    private RadioGroup sensorSelector;
    private TextView selectedSensorValue;
    private TextView orientationValue;
    private TextView sensorXLabel;
    private TextView sensorXValue;
    private TextView sensorYLabel;
    private TextView sensorYValue;
    private TextView sensorZLabel;
    private TextView sensorZValue;
    private TextView sensor2Label;
    private TextView sensor2Value;
    ToggleButton ttsNotificationsToggleButton;
    private SharedPreferences preferences;
    private boolean ttsNotifications;
    private int selectedSensorId;

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
        super.setContentView(R.layout.determine_orientation);

        // Keep the screen on so that changes in orientation can be easily
        // observed
        getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);

        // Set up stream to use for Text-To-Speech
        ttsParams = new HashMap<String, String>();
        ttsParams.put(Engine.KEY_PARAM_STREAM,
        String.valueOf(TTS_STREAM));

        // Set the volume control to use the same stream as TTS which allows
        // the user to easily adjust the TTS volume
        this.setVolumeControlStream(TTS_STREAM);

        // Get a reference to the sensor service
        sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);

        // Initialize references to the UI views that will be updated in the
        // code
        sensorSelector = (RadioGroup) findViewById(R.id.sensorSelector);
        selectedSensorValue = (TextView) findViewById(R.id.selectedSensorValue);
        orientationValue = (TextView) findViewById(R.id.orientationValue);
        sensorXLabel = (TextView) findViewById(R.id.sensorXLabel);
        sensorXValue = (TextView) findViewById(R.id.sensorXValue);
        sensorYLabel = (TextView) findViewById(R.id.sensorYLabel);
        sensorYValue = (TextView) findViewById(R.id.sensorYValue);
        sensorZLabel = (TextView) findViewById(R.id.sensorZLabel);
        sensorZValue = (TextView) findViewById(R.id.sensorZValue);
        sensor2Value = (TextView) findViewById(R.id.sensor2Value);
        ttsNotificationsToggleButton =
        (ToggleButton) findViewById(R.id.ttsNotificationsToggleButton);

        // Retrieve stored preferences
        preferences = getPreferences(MODE_PRIVATE);
        ttsNotifications =
        preferences.getBoolean(TTS_NOTIFICATION_PREFERENCES_KEY, true);
    }
}

