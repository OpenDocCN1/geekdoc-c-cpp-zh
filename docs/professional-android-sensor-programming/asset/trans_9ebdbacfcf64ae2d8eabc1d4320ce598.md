

```java
/**
 * for saving (@link #wasListeningForActivation)
 * in the saved instance state
 */
private static final String WAS_LISTENING_STATE = "WAS_LISTENING";
```

```java
@Override
protected void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.speechactivationstart_stop);

    isListeningForActivation = false;
    speechActivator = new MovementActivator(this, this);

    // start and stop buttons
    Button start = (Button) findViewById(R.id.btn_start);
    start.setOnClickListener(new View.OnClickListener()
    {
        @Override
        public void onClick(View v)
        {
            startActivator();
        }
    });

    Button stop = (Button) findViewById(R.id.btn_stop);
    stop.setOnClickListener(new View.OnClickListener()
    {
        @Override
        public void onClick(View v)
        {
            stopActivator();
        }
    });
}
```

private void startActivator()
{
    if (isListeningForActivation)
    {
        Toast.makeText(this, "Not started: already started",
            Toast.LENGTH_SHORT).show();
        Log.d(TAG, "not started, already started");
        // only activate once
        return;
    }

    if (speechActivator != null)
    {
        isListeningForActivation = true;
        Toast.makeText(this, "Started movement activator",
            Toast.LENGTH_SHORT).show();
        Log.d(TAG, "started");
    }
}
```

## LISTING 19-3（续）

```java
speechActivator.detectActivation();
}

private void stopActivator() {
    if (speechActivator != null) {
        Toast.makeText(this, "Stopped", Toast.LENGTH_SHORT).show();
        Log.d(TAG, "stopped");
        speechActivator.stop();
    }
    isListeningForActivation = false;
}

@Override
public void activated(boolean success) {
    Log.d(TAG, "activated...");

    //don't allow multiple activations
    if (!isListeningForActivation) {
        Toast.makeText(this, "Not activated because stopped",
                Toast.LENGTH_SHORT).show();
        return;
    }

    if (success) {
        Toast.makeText(this, "*Activated, no longer listening",
                Toast.LENGTH_SHORT).show();
        //start speech recognition here
    }
    else {
        Toast.makeText(this, "* activation failed, no longer listening",
                Toast.LENGTH_SHORT).show();
    }

    isListeningForActivation = false;
}

@Override
protected void onPause() {
    super.onPause();
    Log.d(TAG, "ON PAUSE stop");
    // save before stopping
    wasListeningForActivation = isListeningForActivation;
    stopActivator();
}
```

```java
@Override
protected void onResume()
{
    super.onResume();
    Log.d(TAG, "ON RESUME was listening: " + wasListeningForActivation);
    if (wasListeningForActivation)
    {
        startActivator();
    }
}
```

```java
// Note: onDestroy not needed since the activator was
// stopped during onPause()

// if the activity was destroyed these two methods are needed
// to restore when listening
@Override
protected void onSaveInstanceState(Bundle outState)
{
    outState.putBoolean(WAS_LISTENING_STATE, isListeningForActivation);
    Log.d(TAG, "saved state: " + isListeningForActivation);
    super.onSaveInstanceState(outState);
}
```

```java
@Override
protected void onRestoreInstanceState(Bundle savedInstanceState)
{
    wasListeningForActivation =
        savedInstanceState.getBoolean(WAS_LISTENING_STATE);
    Log.d(TAG, "restored state: " + wasListeningForActivation);
    super.onRestoreInstanceState(savedInstanceState);
}
```

SpeechActivatorStartStop 展示了如何在 Activity 中运行 SpeechActivator。接下来的几个部分将讨论如何实现各种 SpeechActivators。

## 使用运动检测激活语音识别

要使用运动来激活语音识别，用户以足够的加速度移动其设备。运动需要用手操作，但用户不必触摸屏幕。因此，使用运动进行语音激活可能比使用按钮激活更快，因为它不需要用户的眼睛去屏幕上寻找按钮。用户只需拿起设备并移动它即可。

要实现运动检测，需要以下几个类：

- MovementActivator（LISTING 19-4）：实现 SpeechActivator。
- MovementDetectionListener（LISTING 19-5）：来自 AccelerationEventListener 的回调。
- MovementDetector（参见第 8 章）：启动和停止传感器，与第 8 章中的 DetermineMovementActivity 相同。
- AccelerationEventListener（参见第 8 章）：处理传感器数据以确定是否发生了运动。

执行这些类需要几个步骤：

1. 外部代码调用 MovementActivator.detectActivation()。
2. MovementActivator 启动 MovementDetector。
3. MovementDetector 启动一个 AccelerationEventListener。
4. 当 AccelerationEventListener 检测到运动时，它通过其 MovementDetectionListener 接口回调到 MovementActivator。
5. MovementActivator 停止检测运动，并回调到其 SpeechActivationListener。

## LISTING 19-4：基于运动检测语音激活

```java
public class MovementActivator implements SpeechActivator,
    MovementDetectionListener
{
    private MovementDetector detector;

    private SpeechActivationListener resultListener;

    public MovementActivator(Context context,
        SpeechActivationListener resultListener)
    {
        detector = new MovementDetector(context);
        this.resultListener = resultListener;
    }

    @Override
    public void detectActivation()
    {
        detector.startReadingAccelerationData(this);
    }

    @Override
    public void stop()
    {
        detector.stopReadingAccelerationData();
    }

    @Override
    public void movementDetected(boolean success)
    {
        stop();
        resultListener.activated(success);
    }
}
```

## LISTING 19-5：AccelerationEventListener 检测到运动时的回调

```java
public interface MovementDetectionListener
{
    public void movementDetected(boolean success);
}
```

## 使用麦克风激活语音识别

要使用麦克风激活语音识别，应用可以使用拍手检测器（如第 14 章所述）来检测用户何时发出单次拍手声或其他大声噪音。拍手检测器是激活语音的可靠方式，因为用户很容易激活它。但是，它可能容易发生误触发，因为其他非预期的大声噪音也可能触发它。

拍手检测器必须异步运行，以持续检查 MediaRecorder 是否发生了任何大声噪音。因此，你需要两个类：ClapperActivator 用于实现 SpeechActivator 接口，以及 ClapperSpeechActivationTask 用于使用 AsyncTask 异步执行拍手检测器。当任务完成时，它会调用 SpeechActivationListener 回调。LISTING 19-6 和 LISTING 19-7 展示了这两个实现。

## LISTING 19-6：通过启动 ClapperSpeechActivationTask 来检测语音激活

```java
public class ClapperActivator implements SpeechActivator
{
    private static final String TAG = "ClapperActivator";

    private ClapperSpeechActivationTask activeTask;
    private SpeechActivationListener listener;
    private Context context;

    public ClapperActivator(Context context, SpeechActivationListener listener)
    {
        this.context = context;
        this.listener = listener;
    }

    @Override
    public void detectActivation()
    {
        Log.d(TAG, "started clapper activation");
        activeTask = new ClapperSpeechActivationTask(context, listener);
        activeTask.execute();
    }

    @Override
    public void stop()
    {
        if (activeTask != null)
            activeTask.cancel(true);
    }
}
```

## LISTING 19-7：听到单次拍手时报告语音激活

```java
public class ClapperSpeechActivationTask extends AsyncTask<Void, Void, Boolean>
{
    private static final String TAG = "ClapperSpeechActivationTask";
```

