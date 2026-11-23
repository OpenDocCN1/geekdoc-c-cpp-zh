

## LISTING 14-6（续）

```
{
    Log.d(TAG, "heard a clap");
    clapDetected = true;
}
return clapDetected;
}
```

应用可以使用 MediaRecorder 随时间收集最大振幅值。此值非常有用且易于获取。然而，对于需要访问原始音频信号并对录制过程拥有更大控制权的更高级音频分析，应用必须使用 AudioRecord，下一节将对其进行描述。

## 分析原始音频

有时，MediaRecorder 的最大振幅值不足以完成某些任务。首先，MediaRecorder 没有直接检索原始音频数据的方法，这使得即时分析不太方便。其次，MediaRecorder 会压缩音频。如果应用分析的是最大振幅，这不是问题。然而，如果应用分析的是原始音频信号，可能会引入一些不需要的失真。因此，为了分析超出最大振幅之外的音频数据信息，应用应使用 AudioRecord 的数据，而不是 MediaRecorder。

使用 AudioRecord 可让应用收集原始、未压缩的音频字节。这些字节包含信号随时间变化的振幅采样。您可以将多种信号处理算法应用于此数据。本节展示如何实现两种拍手检测器，它们执行两种信号处理：一种用于确定音量，另一种用于估计频率。此外，本节利用多个类来帮助您使用 AudioRecord：

- AudioClipRecorder：执行 AudioRecord 以录制音频片段，并将生成的音频数据传递给 AudioClipListener。
- AudioClipListener：监听音频数据，并可能停止录制。
- RecordAudioTask：一个 AsyncTask，用于异步执行 AudioClipRecorder，并在执行前后更新用户界面。类似于 Listing 14-5 中的代码。

Listing 14-7 显示完整的 AudioClipRecorder，Listings 14-8 和 14-10 显示两种拍手检测器的 AudioClipListener 实现。

要了解这些类的工作原理，您需要了解如何设置输入参数、录制循环如何工作，以及如何分析生成的音频数据。

## 设置音频输入参数

AudioRecord 提供了应用可设置的多个参数，以实现特定效果：

- 通过设置采样率和编码来实现特定音频质量。
- 录制特定时长的音频片段。
- 避免缓冲区溢出。

## 表 14-2：AudioRecord 的输入参数

| 值 | 可能的值 | 描述 |
| :--- | :--- | :--- |
| 编码 | AudioFormat.ENCODING_PCM_16BIT 或 AudioFormat.ENCODING_PCM_8BIT | 指定每个音频数据字节的大小。16 位的范围比 8 位大。Android 文档将一个音频样本称为“帧”。 |
| 采样率 | 根据 Android 源代码，4000 到 48000 之间的任何值均有效。对于电话中使用的低质量声音，请使用 8000。对于 CD 录音质量，请使用 44100。44100 是唯一保证在所有设备上都能工作的值。 | 每秒要录制的样本数（Hz）。 |
| 缓冲区大小 | 大于 AudioRecord.getMinBufferSize() 返回的值 | 录制缓冲区中的字节数。如果缓冲区大小太小且应用读取速度不够快，则会发生缓冲区溢出，应用会丢失数据。应用通常会根据应用场景，将缓冲区设置为所需大小的 3 倍或 10 倍。此外，对于 16 位编码，每个样本占用两个字节，因此应用可能需要增加缓冲区大小以容纳足够的样本。 |
| 声道 | AudioFormat.CHANNEL_IN_MONO、AudioFormat.CHANNEL_IN_STEREO 或 AudioFormat 中其他更具体的单声道或立体声声道。 | 要录制的音频声道。单声道使用单个音频流，立体声使用两个。使用立体声会使收集的数据翻倍。除非您的音频分析需要，否则单声道对大多数用途来说已足够。 |

为了说明如何设置这些参数，请考虑如何设置它们以录制包含特定时长数据的音频片段。例如，如果您希望应用收集包含约 2 秒音频数据的音频片段，采样率为 8000Hz，编码为 AudioFormat.ENCODING_PCM_16BIT，且为单声道，则参数设置应为：

- 编码：AudioFormat.ENCODING_PCM_16BIT
- 采样率：8000
- 缓冲区大小：采样率 * 2 * 2 * 3 = 192000
- 将采样率乘以 2，因为 2 秒的样本将是 16000 个样本。
- 再乘以 2，因为每个样本大小为 2 字节，且缓冲区大小以字节为单位指定。
- 乘以 3 以提供额外缓冲区空间并避免缓冲区溢出。
- 声道：AudioFormat.CHANNEL_IN_MONO

如果应用需要尽快分析数据，可以使用最小大小的缓冲区。一些示例参数可能是：

- 编码：AudioFormat.ENCODING_PCM_16BIT
- 采样率：8000
- 缓冲区大小：AudioRecord.getMinBufferSize() * 3。使用最小缓冲区大小，但增加 3 倍以防止缓冲区溢出。
- 声道：AudioFormat.CHANNEL_IN_MONO

AudioClipRecorder 具有帮助计算录制缓冲区大小的方法。特别是，startRecordingForTime() 执行实现录制包含特定时长数据的片段所需的计算。

## 准备 AudioRecord

AudioClipRecorder 中的两个 startRecording() 方法确定录制缓冲区和读取缓冲区的大小，然后创建可供使用的 AudioRecord。这些方法执行以下步骤：

- 1. 确定最小录制缓冲区和读取缓冲区大小：
  - 使用最小值：startRecording() 将 AudioRecord.getMinBufferSize() 用作录制缓冲区大小，也用作读取缓冲区大小。
  - 计算值：startRecordingForTime() 计算创建读取缓冲区所需的样本数，以容纳所需时长的足够样本。它使用 determineCalculatedBufferSize() 调整录制缓冲区大小，使其能够容纳给定编码的足够样本，且大于最小大小。
- 2. 在 `doRecording()` 中创建 AudioRecord：
  - 检查录制缓冲区大小是否为错误值。如果是，则不继续。
  - 按比例增加录制缓冲区的大小。
  - 设置采样率、编码、声道、录制缓冲区。
- 3. 创建读取音频缓冲区：
  - 将读取缓冲区分配为 `short [readBufferSize]`。

## 录制音频

一旦 AudioClipRecorder 正确创建了可供使用的 AudioRecord，`doRecording()` 就会通过将 `continueRecording` 状态变量设置为 true 并执行 `AudioRecord.startRecording()` 来开始录制。然后它开始以下录制循环：

- 1. 读取音频数据：执行 `AudioRecord.read()`，它会阻塞，直到有足够数据填充读取缓冲区。
- 2. 可能停止录制：如果外部代码在代码阻塞期间指示应停止录制，则退出循环。外部代码可以通过调用 `stopRecording()` 或取消用于构建 `AudioClipRecorder` 的 `AsyncTask` 来指示这一点。
- 3. 检查错误：如果 `read()` 导致错误，则创建日志。
- 4. 执行处理：`AudioClipRecorder` 的 `clipListener` 根据接收到的数据进行一些处理。与此同时，`AudioRecord` 继续向录制缓冲区添加数据。如果 `clipListener` 耗时过长，`AudioRecord` 可能会填满缓冲区并记录缓冲区溢出错误，因此应尽快完成。
- 5. 可能停止录制：如果 `AudioClipListener` 返回 true，则停止循环。

## 使用 OnRecordPositionUpdateListener

作为替代方案，应用也可以使用 `OnRecordPositionUpdateListener` 来处理音频数据。要使用它，应用需指定要等待的样本数（Android 文档将其称为帧）。当 AudioRecord 录制了那么多样本时，它会调用监听器。录制循环仍必须调用 `read()`，但无需处理结果。

例如，应用可以指定 `AudioRecord` 每 8000 个样本通过调用 `setPositionNotificationPeriod(8000)` 更新一次 `OnRecordPositionUpdateListener`。如果采样率为 8000，这会导致 `AudioRecord` 大约每秒调用一次监听器。此外，应用必须确保录制缓冲区足够大，能够容纳 8000 个样本。为此，`AudioClipRecorder.startRecordingForTime()` 非常有用。

