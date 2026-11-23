

## 清单 14-3（续）

```
this.tmpAudioFile = tmpAudioFile;
this.task = task;
}
/**
 * start recording maximum amplitude and passing it to the
 * {@link #clipListener} <br>
 * @throws {@link IllegalStateException} if there is trouble creating
 * the recorder
 * @throws {@link IOException} if the SD card is not available
 * @throws {@link RuntimeException} if audio recording channel is occupied
 * @return true if {@link #clipListener} succeeded in detecting something
 * false if it failed or the recording stopped for some other reason
 */
public boolean startRecording() throws IOException
{
    Log.d(TAG, "recording maxAmplitude");
    recorder = AudioUtil.prepareRecorder(tmpAudioFile);
    // when an error occurs just stop recording
    recorder.setOnErrorListener(new MediaRecorder.OnErrorListener()
    {
        @Override
        public void onError(MediaRecorder mr, int what, int extra)
        {
            // Log it
            new RecorderErrorLoggerListener().onError(mr, what, extra);
            // stop recording
            stopRecording();
        }
    });
    //possible RuntimeException if Audio recording channel is occupied
    recorder.start();
    continueRecording = true;
    boolean heard = false;
    recorder.getMaxAmplitude();
    while (continueRecording)
    {
        Log.d(TAG, "waiting while recording...");
        waitClipTime();
        //in case external code stopped this while read was happening
        if ((!continueRecording) || ((task != null) && task.isCancelled()))
        {
            break;
        }
    }
    int maxAmplitude = recorder.getMaxAmplitude();
    Log.d(TAG, "current max amplitude: " + maxAmplitude);
    heard = clipListener.heard(maxAmplitude);
    if (heard)
    {
        stopRecording();
    }
    Log.d(TAG, "stopped recording max amplitude");
    done();
    return heard;
}

private void waitClipTime()
{
    try
    {
        Thread.sleep(clipTime);
    } catch (InterruptedException e)
    {
        Log.d(TAG, "interrupted");
    }
}

/**
 * stop recorder and clean up resources
 */
public void done()
{
    Log.d(TAG, "stop recording on done");
    if (recorder != null)
    {
        try
        {
            recorder.stop();
        } catch (Exception e)
        {
            Log.d(TAG, "failed to stop");
            return;
        }
        recorder.release();
    }
}

public boolean isRecording()
{
    return continueRecording;
}

public void stopRecording()
{
    continueRecording = false;
}
}
```

## 清单 14-4：监听最大振幅

```
public interface AmplitudeClipListener
{
    /**
     * return true if recording should stop
     */
    public boolean heard(int maxAmplitude);
}
```

可以使用 MaxAmplitudeRecorder 和 AmplitudeClipListener 来分析随时间变化的最大振幅。一个重要的实现细节是，MaxAmplitudeRecorder 中的录音循环应异步运行，否则应用在等待录制另一个最大振幅值期间将无响应。下一节将介绍如何使用 AsyncTask 异步运行 MaxAmplitudeRecorder。

## 异步音频录制

在录制音频时，应用很可能需要做其他事情。例如，它可能需要保持 UI 响应。要实现这一点，应用需要异步录制音频。此外，应用在录音完成后需要处理录音结果。对于这两个功能，应用可以使用诸如 RecordAmplitudeTask 之类的 AsyncTask。

清单 14-5 显示了 RecordAmplitudeTask 的代码。当外部代码调用 execute() 时，Android 会调用 doInBackground()。在该方法中，RecordAmplitudeTask 调用 MaxAmplitudeRecorder 并运行它，直到 startRecording() 方法返回。其 onPostExecute() 方法接收录音结果，并通过设置 status 和 log TextViews 的文本来更新 UI。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_345_0.png)

## 清单 14-5：执行 MaxAmplitudeRecorder，将结果传递给 AmplitudeClipListener，并在录音前后更新用户界面

```
public class RecordAmplitudeTask extends
    AsyncTask<AmplitudeClipListener, Void, Boolean>
{
    private static final String TAG = "RecordAmplitudeTask";

    private TextView status;
    private TextView log;
    private Context context;
    private String taskName;

    private static final String TEMP_AUDIO_DIR_NAME = "temp_audio";

    /**
     * time between amplitude checks
     */
    private static final int CLIP_TIME = 1000;

    public RecordAmplitudeTask(Context context, TextView status, TextView log,
        String taskName)
    {
        this.context = context;
        this.status = status;
        this.log = log;
        this.taskName = taskName;
    }

    @Override
    protected void onPreExecute() {
        // tell UI recording is starting
        status.setText(context.getResources().getString(
            R.string.audio_status_recording)
            + " for " + taskName);
        AudioTaskUtil.appendToStartOfLog(log, "*started * " + taskName);
        super.onPreExecute();
    }

    */
    /* note: only uses the first listener passed in */

    @Override
    protected Boolean doInBackground(AmplitudeClipListener... listeners) {
        if (listeners.length == 0)
            return false;

        Log.d(TAG, "recording amplitude");
        // construct recorder, using only the first listener passed in
        AmplitudeClipListener listener = listeners[0];
        String appStorageLocation =
            context.getExternalFilesDir(Environment.AUDIO_DIR_NAME).getAbsolutePath()
            + File.separator + "audio.3gp";
        MaxAmplitudeRecorder recorder =
            new MaxAmplitudeRecorder(CLIP_TIME, appStorageLocation,
                listener, this);

        //set to true if the recorder successfully detected something
        //false if it was canceled or otherwise stopped
        Boolean heard = false;
        try {
            // start recording
            heard = recorder.startRecording();
        } catch (IOException io) {
            Log.e(TAG, "failed to record", io);
            heard = false;
        } catch (IllegalStateException se) {
            Log.e(TAG, "failed to record, recorder not setup properly", se);
            heard = false;
        } catch (RuntimeException se)
        {
            Log.e(TAG, "failed to record, recorder already being used", se);
            heard = false;
        }
        return heard;
    }

    @Override
    protected void onPostExecute(Boolean result)
    {
        // update UI
        if (result)
        {
            AudioTaskUtil.appendToStartOfLog(log, "heard clap at "
            + AudioTaskUtil.getNow());
        }
        else
        {
            AudioTaskUtil.appendToStartOfLog(log, "heard no claps");
            setDoneMessage();
            super.onPostExecute(result);
        }
    }

    @Override
    protected void onCancelled()
    {
        AudioTaskUtil.appendToStartOfLog(log, "cancelled " + taskName);
        setDoneMessage();
        super.onCancelled();
    }

    private void setDoneMessage()
    {
        status.setText(context.getResources().getString(
        R.string.audio_status_stopped));
    }
}
```

现在你已了解如何录制最大振幅，下一节将展示如何分析最大振幅以实现拍手检测器。

## 实现拍手检测器

前面几节介绍了如何录制最大振幅。要使用所述代码，应用需要提供一个 AmplitudeClipListener。清单 14-6 显示了监听单次拍声的实现。heard() 方法将 maxAmplitude 值与阈值进行比较，以确定是否检测到拍声。

选择阈值取决于多个因素。较低的值会使应用非常灵敏，使用户容易触发，但也会增加误触发的可能性。较高的值会使应用不那么灵敏，但可能要求用户发出非常大的声音才能激活它。

环境也有助于确定合适的阈值。如果用户在嘈杂的地方，阈值应设置较高，以最大限度地减少误触发。另一方面，如果用户在安静的地方且无法发出太大噪音，较低的值可能是允许用户文雅地触发它的唯一方式。有经验的用户可根据自身情况调整灵敏度。根据我的经验，18000 的值（略高于最大值的 50%）是在过于敏感和使用户容易触发拍声之间取得的良好折中。

## 清单 14-6：报告最大振幅是否超过某个阈值

```
public class SingleClapDetector implements AmplitudeClipListener
{
    private static final String TAG = "SingleClapDetector";

    /**
     * required loudness to determine it is a clap
     */
    private int amplitudeThreshold;

    /**
     * requires a little of noise by the user to trigger, background noise may
     * trigger it
     */
    public static final int AMPLITUDE_DIFF_LOW = 10000;
    public static final int AMPLITUDE_DIFF_MED = 18000;

    /**
     * requires a lot of noise by the user to trigger, background noise isn't
     * likely to be this loud
     */
    public static final int AMPLITUDE_DIFF_HIGH = 25000;

    private static final int DEFAULT_AMPLITUDE_DIFF = AMPLITUDE_DIFF_MED;

    public SingleClapDetector()
    {
        this(DEFAULT_AMPLITUDE_DIFF);
    }

    public SingleClapDetector(int amplitudeThreshold)
    {
        this.amplitudeThreshold = amplitudeThreshold;
    }

    @Override
    public boolean heard(int maxAmplitude)
    {
        boolean clapDetected = false;

        if (maxAmplitude >= amplitudeThreshold)
```

