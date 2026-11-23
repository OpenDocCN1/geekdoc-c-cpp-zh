

## 使用麦克风

### 本章内容

- 记录最大振幅和原始音频数据
- 异步处理
- 实现拍手器
- 用于确定音量和频率的信号处理

许多 Android 设备也是手机，因此为用户提供麦克风。应用可以将麦克风作为传感器来录制音频，然后分析录制结果。

许多应用可能从分析音频录制中受益。例如，应用可以检测拍手声或某种声音，以帮助用户传达命令。乐器调音器和其他实用工具也是可能的。

本章描述了如何使用 `MediaRecorder` 和 `AudioRecord` API 来录制和分析音频以检测模式。它描述了一些实用类，以帮助你使用这些 API。为了演示，本章展示了如何创建几个版本的拍手器。

### 介绍 Android 拍手器

如图 14-1 所示，拍手器是一种于 1986 年发明的设备，它连接到电源插座，并根据人的拍手声打开和关闭插座。你可以在 Android 上实现类似的东西，以改进原始拍手器的功能。不过，你的应用可能会采取另一种操作，而不是激活电源插座。

表 14-1 显示了本章中拍手器的不同实现。拍手器和大声噪音拍手器的工作方式与原始拍手器类似：用户通过发出大声响来触发它们。歌唱拍手器通过仅在听到一致频率（例如用户唱歌时可能发出的频率）时触发，改进了大声噪音拍手器。通过仅响应一致频率，改进后的拍手器忽略来自狗吠、烟花爆炸和其他大声噪音等声音的不必要触发。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_339_0.png)

**图 14-1：** 拍手器插到墙上，控制电源插座的开启和关闭。

拍手器实现展示了如何使用 MediaRecorder 和 AudioRecord，并描述了用于估计信号音量和频率的信号处理技术。

## 表 14-1：拍手器的不同实现

| 名称 | 方式 | 触发条件 | 检测时机 |
| :--- | :--- | :--- | :--- |
| 拍手器 | MediaRecorder | 拍手 | 最大振幅较高 |
| 大声噪音 | AudioRecord | 拍手 | 持续的高振幅。 |
| 歌唱 | AudioRecord | 唱 "oooooo" | 一致的频率，例如人唱同一声调时可能产生的频率。不会被拍手、关门、狗吠或人说话触发。 |

## 尝试一下

你可以通过访问图书应用中的“拍手器”按钮来尝试三个拍手器。该应用使你可以尝试每个拍手器，查看日志输出，并使用一些提供的声音样本进行实验。

## 使用 MediaRecorder 分析最大振幅

在从 Android 收集音频信息的两种方式中，MediaRecorder 是最受限且最简单的，但也相当可靠。MediaRecorder 处理许多录制细节，例如获取音频数据和计算最大振幅，因此易于使用。

最大振幅对于检测音频录制中的模式非常有用。要访问它，应用调用 MediaRecorder.getMaxAmplitude()，该方法返回自上次调用以来的值。该值范围为 0 到 32767（short 类型可容纳的最大值），不代表特定单位。应用可以定期调用该方法来记录随时间变化的最大振幅值。此外，应用需要异步监控最大振幅，以便在录制的同时执行其他任务并保持对用户的响应。

你可以使用以下三个类和接口的集合来收集和分析最大振幅：

- MaxAmplitudeRecorder：执行 MediaRecorder，收集最大振幅，并将其传递给 AmplitudeClipListener。
- AmplitudeClipListener：监听新的最大振幅，并可能停止录制。
- RecordAmplitudeTask：一个 AsyncTask，异步执行 MaxAmplitudeRecorder，并在执行前后更新用户界面。

### 记录最大振幅

首先，应用需要正确的权限和硬件。然后，它可以准备 MediaRecorder 以供使用并开始录制。

要录制音频，应用需要以下权限：

```
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

可选地，应用可以使用清单 14-1 中的代码检查设备是否有麦克风。

## 清单 14-1：检查设备是否有麦克风

```
public static boolean hasMicrophone(Context context)
{
    return context.getPackageManager().hasSystemFeature(
            PackageManager.FEATURE_MICROPHONE);
}
```

在拥有正确权限和麦克风的情况下，应用可以安全地创建和准备 MediaRecorder 以供使用。创建 MediaRecorder 需要按特定顺序执行多个步骤。清单 14-2 显示了一个使用典型参数创建它的实用方法。

## 清单 14-2：创建并准备 MediaRecorder 以供使用

```
public static MediaRecorder prepareRecorder(String sdCardPath)
        throws IOException
{
    if (!isStorageReady())
    {
        throw new IOException("SD card is not available");
    }
    MediaRecorder recorder = new MediaRecorder();
    // set a custom listener that just logs any messages
    RecorderErrorLogger recorderLogger = new RecorderErrorLogger();
    recorder.setOnErrorListener(recorderLogger);
    recorder.setOnInfoListener(recorderLogger);
    recorder.setAudioSource(MediaRecorder.AudioSource.MIC);
    recorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
    Log.d(TAG, "recording to: " + sdCardPath);
    recorder.setOutputFile(sdCardPath);
    recorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);
    recorder.prepare();
    return recorder;
}
```

准备 MediaRecorder 经历以下步骤：

- 1. 检查 SD 卡是否可用。因为 MediaRecorder 需要一个文件来录制音频数据，且路径位于 SD 卡上，因此设备必须有可用的 SD 卡。如果不可用，则抛出 IOException。
- 2. 创建 MediaRecorder 对象。
- 3. 设置默认的 OnError 和 OnInfo 监听器以记录输出。
- 4. 将音频源设置为 MediaRecorder.AudioSource.MIC。
- 5. 将输出格式设置为 MediaRecorder.OutputFormat.THREE_GPP。Android 文档推荐此格式，但也可以使用其他格式。
- 6. 设置输出文件。MediaRecorder 使用此文件存储所有录制输出。即使你的应用不使用录制文件，MediaRecorder 仍然需要它来保存临时数据。
- 7. 将音频编码器设置为 MediaRecorder.AudioEncoder.AMR_NB。音频的输出格式。
- 8. 调用 prepare()。调用此方法后，录音机即可开始录制。

你可以在 http://developer.android.com/guide/appendix/media-formats.html#core 上找到有关音频格式的更多信息。

在准备 MediaRecorder 时，代码可能会生成多个异常。如果代码按错误顺序执行设置，可能会发生 IllegalStateException。除非调用代码滥用设置例程，否则此异常不应发生。如果 SD 卡不可用，也可能发生 IOException。

一旦应用获得正确初始化的 MediaRecorder，它就可以开始录制，在循环中检查最大振幅，并分析生成的振幅。你可以使用清单 14-3 中的 MaxAmplitudeRecorder 和清单 14-4 中的 AmplitudeClipListener 来实现此过程。MaxAmplitudeRecorder 具有一个包含录制循环的 startRecording()。在运行循环之前，代码会调用 getMaxAmplitude()。代码这样做是因为第一次 getMaxAmplitude() 调用返回零，而后续调用会报告自上次调用以来的值。因此，通过在循环开始前调用一次 getMaxAmplitude()，代码确保返回的第一个值是有用的。循环等待一段时间（如果外部代码在等待期间指示，则可能停止），记录 getMaxAmplitude() 值，将其传递给 AmplitudeClipListener 进行分析，如果 AmplitudeClipListener 返回 true，则停止录制。使用此过程，循环会定期收集和分析最大振幅，并在出现以下三种情况之一时结束：

- AmplitudeClipListener 返回 true。
- 外部代码调用 stopRecording()，该方法将 continueRecording 设置为 false。
- 外部代码取消 AsyncTask。

## 清单 14-3：定期记录最大振幅

```
public class MaxAmplitudeRecorder
{
    private static final String TAG = "MaxAmplitudeRecorder";

    private static final long DEFAULT_CLIP_TIME = 1000;
    private long clipTime = DEFAULT_CLIP_TIME;

    private AmplitudeClipListener cliplistener;

    private boolean continueRecording;

    private MediaRecorder recorder;

    private String tmpAudioFile;

    private AsyncTask task;

    /**
     * @param clipTime
     *            time to wait in between maxAmplitude checks
     * @param tmpAudioFile
     *            should be a file where the MediaRecorder can write
     *            temporary audio data
     * @param cliplistener
     *            called periodically to analyze the max amplitude
     * @param task
     *            stop recording if the task is canceled
     */
    public MaxAmplitudeRecorder(long clipTime, String tmpAudioFile,
            AmplitudeClipListener cliplistener, AsyncTask task)
    {
        this.clipTime = clipTime;
        this.clipListener = cliplistener;
    }
```

