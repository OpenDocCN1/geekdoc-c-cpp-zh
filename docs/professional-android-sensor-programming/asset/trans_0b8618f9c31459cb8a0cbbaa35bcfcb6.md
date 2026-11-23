

清单 14-7 包含一个 setOnPositionUpdate() 方法，演示了如何创建和设置 OnRecordPositionUpdateListener。它还包含 AudioClipRecorder 的完整源代码。

## 清单 14-7：使用 AudioRecord 录制音频

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_353_0.png)

```java
public class AudioClipRecorder
{
    private static final String TAG = "AudioClipRecorder";

    private AudioRecord recorder;
    private AudioClipListener clipListener;

    /**
     * state variable to control starting and stopping recording
     */
    private boolean continueRecording;

    public static final int RECORDER_SAMPLERATE_CD = 44100;
    public static final int RECORDER_SAMPLERATE_8000 = 8000;

    private static final int DEFAULT_BUFFER_INCREASE_FACTOR = 3;

    private AsyncTask task;

    private boolean heard;

    public AudioClipRecorder(AudioClipListener clipListener)
    {
        this.clipListener = clipListener;
        heard = false;
        task = null;
    }

    public AudioClipRecorder(AudioClipListener clipListener, AsyncTask task)
    {
        this(clipListener);
        this.task = task;
    }

    /**
     * records with some default parameters
     */
    public boolean startRecording()
    {
        return startRecording(RECORDER_SAMPLERATE_8000,
                AudioFormat.ENCODING_PCM_16BIT);
    }

    /**
     * start recording: set the parameters that correspond to a buffer that
     * contains millisecondsPerAudioClip milliseconds of samples
     */
    public boolean startRecordingForTime(int millisecondsPerAudioClip,
        int sampleRate, int encoding)
    {
        float percentOfASecond = (float) millisecondsPerAudioClip / 1000.0f;
        int numSamplesRequired = (int) ((float) sampleRate * percentOfASecond);
        int bufferSize =
            determineCalculatedBufferSize(sampleRate, encoding,
                numSamplesRequired);

        return doRecording(sampleRate, encoding, bufferSize,
            numSamplesRequired, DEFAULT_BUFFER_INCREASE_FACTOR);
    }

    /**
     * start recording: Use a minimum audio buffer and a read buffer of the same
     * size.
     *
     */
    public boolean startRecording(final int sampleRate, int encoding)
    {
        int bufferSize = determineMinimumBufferSize(sampleRate, encoding);
        return doRecording(sampleRate, encoding, bufferSize, bufferSize,
            DEFAULT_BUFFER_INCREASE_FACTOR);
    }

    private int determineMinimumBufferSize(final int sampleRate, int encoding)
    {
        int minBufferSize =
            AudioRecord.getMinBufferSize(sampleRate,
                AudioFormat.CHANNEL_IN_MONO, encoding);

        return minBufferSize;
    }

    /**
     * Calculate audio buffer size such that it holds numSamplesInBuffer and is
     * bigger than the minimum size<br>
     * @param numSamplesInBuffer
     * Make the audio buffer size big enough to hold this many
     * samples
     */
    private int determineCalculatedBufferSize(final int sampleRate,
        int encoding, int numSamplesInBuffer)
    {
        int minBufferSize = determineMinimumBufferSize(sampleRate, encoding);

        int bufferSize;
        // each sample takes two bytes, need a bigger buffer
        if (encoding == AudioFormat.ENCODING_PCM_16BIT)
            bufferSize = numSamplesInBuffer * 2;
        else
        {
            bufferSize = numSamplesInBuffer;
        }

        if (bufferSize < minBufferSize)
        {
            Log.w(TAG, "Increasing buffer to hold enough samples "
                + minBufferSize + " was: " + bufferSize);
            bufferSize = minBufferSize;
        }

        return bufferSize;
    }

    /**
     * Records audio until stopped the {@link #task} is canceled,
     * {@link #continueRecording} is false, or {@link #clipListener} returns
     * true <br>
     * records audio to a short [readBufferSize] and passes it to
     * {@link #clipListener} <br>
     * uses an audio buffer of size bufferSize * bufferIncreaseFactor
     *
     * @param recordingBufferSize
     * minimum audio buffer size
     * @param readBufferSize
     * reads a buffer of this size
     * @param bufferIncreaseFactor
     * to increase recording buffer size beyond the minimum needed
     */
    private boolean doRecording(final int sampleRate, int encoding,
        int recordingBufferSize, int readBufferSize,
        int bufferIncreaseFactor)
    {
        if (recordingBufferSize == AudioRecord.ERROR_BAD_VALUE)
        {
            Log.e(TAG, "Bad encoding value, see logcat:");
            return false;
        }
        else if (recordingBufferSize == AudioRecord.ERROR)
        {
            Log.e(TAG, "Error creating buffer size");
            return false;
        }

        // give it extra space to prevent overflow
        int recordingBufferSize =
            recordingBufferSize * bufferIncreaseFactor;

        recorder =
            new AudioRecord(AudioSource.MIC, sampleRate,
                AudioFormat.CHANNEL_IN_MONO, encoding,
                recordingBufferSize);

        final short[] readBuffer = new short[readBufferSize];

        continueRecording = true;
        Log.d(TAG, "start recording, recording bufferSize: "
                + "increasedRecordingBufferSize: "
                + " read buffer size: " + readBufferSize);

        //Note: possible IllegalStateException
        //if audio recording is already started or otherwise not available
        //AudioRecord.getState() will be AudioRecord.STATE_UNINITIALIZED
        recorder.startRecording();

        while (continueRecording)
        {
            int bufferResult = recorder.read(readBuffer, 0, readBufferSize);
            //in case external code stopped this while read was happening
            if (((!continueRecording) || ((task == null) && task.isCancelled())))
            {
                break;
            }

            // check for error conditions
            // if (bufferResult == AudioRecord.ERROR_INVALID_OPERATION)
            {
                Log.e(TAG, "error reading: ERROR_INVALID_OPERATION");
            }
            else if (bufferResult == AudioRecord.ERROR_BAD_VALUE)
            {
                Log.e(TAG, "error reading: ERROR_BAD_VALUE");
            }
            else // no errors, do processing
            {
                heard = clipListener.heard(readBuffer, sampleRate);

                if (heard)
                {
                    stopRecording();
                }
            }
        }
        return heard;
    }

    public boolean isRecording()
    {
        return continueRecording;
    }

    public void stopRecording()
    {
        continueRecording = false;
    }

    /***
     * need to call this when completely done with recording
     */
    public void done()
    {
        Log.d(TAG, "shut down recorder");
        if (recorder != null)
        {
            recorder.stop();
            recorder.release();
            recorder = null;
        }
    }

    /***
     * @param audioData
     * will be filled when reading the audio data
     */
    private void setOnPositionUpdateData(final short[] audioData,
        final int sampleRate, int numSamplesInBuffer)
    {
        OnRecordPositionUpdateListener positionUpdater =
            new OnRecordPositionUpdateListener()
            {
                @Override
                public void onPeriodicNotification(AudioRecord recorder)
                {
                    // no need to read the audioData again since it was just
                    // read
                    heard = clipListener.heard(audioData, sampleRate);
                    if (heard)
                    {
                        Log.d(TAG, "heard audio");
                        stopRecording();
                    }
                }

                @Override
                public void onMarkerReached(AudioRecord recorder)
                {
                    Log.d(TAG, "marker reached");
                }
            };

        // get notified after so many samples collected
        recorder.setPositionNotificationPeriod(numSamplesInBuffer);
        recorder.setRecordPositionUpdateListener(positionUpdater);
    }
}
```

现在你已经知道如何录制原始音频数据了，接下来的两个部分将展示如何分析数据以实现不同版本的拍手器。

## 使用大声噪声检测

实现拍手器的一种方法是判断应用是否听到了大声噪声。LoudNoiseDetector 是实现所需处理的 AudioClipRecorder。清单 14-8 显示了其实现。

具体来说，LoudNoiseDetector 执行两项任务：

- 计算当前音量：LoudNoiseDetector 计算录制信号的均方根。均方根计算一个“二次平均”值。与查找最大值相比，使用均方根的优势在于均方根会考虑所有数据点。这使得计算对单次或短暂的高振幅时间段具有鲁棒性，并允许只有有意义的高振幅信号产生影响。

- 判断录制的声音是否足够大：LoudNoiseDetector 将当前音量与固定阈值（例如 2000）进行比较。音量可能在 0 到 32767 之间。然而，由于录制中的所有值都被考虑在内，要达到最大范围要困难得多。因此，根据我的经验，2000 这个值似乎效果不错。

## 清单 14-8：确定音频数据是否包含大声噪声

```java
public class LoudNoiseDetector implements AudioClipListener
{
    private static final String TAG = "LoudNoiseDetector";
    private static double volumeThreshold;
    public static final int DEFAULT_LOUDNESS_THRESHOLD = 2000;
    public LoudNoiseDetector()
    {
        volumeThreshold = DEFAULT_LOUDNESS_THRESHOLD;
    }
    public LoudNoiseDetector(double volumeThreshold)
    {
        this.volumeThreshold = volumeThreshold;
    }
```

