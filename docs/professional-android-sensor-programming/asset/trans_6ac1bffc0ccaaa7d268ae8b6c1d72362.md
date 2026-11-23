

应用可以使用 `ACTION_CHECK_TTS_DATA` 操作来初始化 TTS，并收集 TTS 实现详情。如前所述，应用也可以仅使用一个 `Locale` 来初始化 TTS。前面章节中描述的代码可帮助你快速实现 TTS 初始化，从而专注于使用 TTS。下一节将说明如何操作。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_401_0.png)

## 语音播报

初始化完成后，应用即可使用 `TextToSpeech` 对象播放语音、预录制音频和静音。本节将介绍其各种方法，并演示它们在本书应用的 `TextToSpeechDemo` Activity 和“试用文本转语音”按钮中的用法。

进行语音播报时，`TextToSpeech` 对象会经历以下步骤：

- 1. 应用调用 `speak()`、`playSilence()` 或 `playEarcon()`。
- 2. 开始播报。
- 3. 如果应用调用 `stop()`，则中断播报；如果应用调用 `isSpeaking()`，则返回 true。
- 4. 播放结束。
- 5. `TextToSpeech` 可能会在其 `UtteranceProgressListener` 上调用 `onDone()`。

第一步涉及播放四种可能的音频类型之一。你可以使用各种“播报”或“播放”方法。表 16-2 描述了 `TextToSpeech` 可以播放的音频类型以及所需的方法。

| 类型 | 描述 | 如何配置 | TTS API |
|---|---|---|---|
| 语音 | 从任意文本输入合成的语音。 | 无 | speak(text) |
| 预录制语音 | 针对特定文本输入播放的音频文件。 | addSpeech(key, 音频文件) | speak(key) |
| 耳标音 | 通常在语句开始时用于引起注意的声音。在 Android 4.0 之前的版本中，不会触发 onDone()。 | addEarcon(name, 音频文件) | playEarcon(name) |
| 静音 | 一段静音时长。 | 无 | playSilence() |

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_401_1.png)

不过，TextToSpeech 可能不会立即播放音频。它管理一个播放队列，并在接收到每段音频时依次播放。“播报”和“播放”方法会将内容添加到队列中。应用可以通过传入 queueMode 参数来控制队列行为。如果应用传入 QUEUE_ADD，TextToSpeech 会将音频添加到其队列中。如果应用使用 QUEUE_FLUSH，TextToSpeech 会停止当前正在播放的任何内容，并立即开始播放音频。

图 16-6 显示了在本书配套应用中依次播放一个耳标音、两段静音，最后播放文本“Heart”的结果。

播报和播放方法还接受 Map<String, String> 作为输入。Map 中的值表示音频播放的其他参数。Android 为参数定义了四个可能的键，但特定的 TTS 引擎可能有其他参数。可能的参数如下：

- KEY_PARAM_STREAM：AudioManager 中的任意 STREAM 常量。TextToSpeech 会将任何音频输出发送到指定的流。
- KEY_PARAM_UTTERANCE_ID：TTS 完成播报时传递给 onDone() 的 ID。如果不存在此键，TextToSpeech 不会调用 onDone()。
- KEY_PARAM_VOLUME：0 到 1 之间的值，表示相对于当前流的语音文本相对音量。
- KEY_PARAM_PAN：-1 到 +1 之间的值，表示将语音文本发送到左侧还是右侧的程度。

关于流的一个说明：你还可以通过执行 Activity 的 setVolumeControlStream() 方法来设置 Activity 的全局音量流。例如，要使 Activity 将所有声音输出到“音乐”音频流，请执行此行：setVolumeControlStream(AudioManager.STREAM_MUSIC);

耳标音和预录制语音在应用使用前需要“添加”。要添加，必须调用 addSpeech() 和 addEarcon()。两者都需要一个文本名称，以便在后续调用 speak() 和 playEarcon() 时引用，以及对音频资源或音频文件路径的引用。音频格式必须是 Android 支持的格式，例如 .wav 和 .mp3。此外，所有音频资源应位于 res 目录中，最可能位于 res/raw 中。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_402_0.png)

图 16-6：本书应用的输出，展示了 TextToSpeech 如何排队、开始播放，然后完成播放各种音频的过程。

## 试试看

“试用文本转语音”屏幕已预设一个耳标音。点击耳标音按钮会播放一个听起来像提示音的 .wav 文件。

当 TextToSpeech 正在播放音频时，你的应用可以中断或监控播报过程。如果应用调用 stop()，TextToSpeech 会停止播报。如果你的应用调用 isSpeaking()，它会报告应用当前是否正在播报。

应用使用 TextToSpeech 的另一种方式是将文本合成到文件中。而不是立即播报传入的文本，你可以使用 TextToSpeech 引擎通过 synthesizeToFile() 方法将其写入 .wav 文件。

TextToSpeech 有一些其他参数，应用在播报前可能需要设置。这些参数是 speechRate 和 pitch，如下列表所示。应用可以在 TextToSpeech 调用 onInit() 后设置这些值。

- speechRate：播报速度。1 是正常值，2 是两倍速度。0.5 是一半速度。
- pitch：声音音调。1.0 是正常值。较低的值会降低音调；较高的值会提高音调。具体的 TextToSpeech 引擎决定这种变化的程度。

还有一个最后需要注意的事项。此事项仅适用于运行 Android 4.0 之前版本的设备。在这些版本中，用户最终控制其 TTS 设置。他们可以配置某些 TTS 设置，如果这样做，你的应用无法覆盖它们。图 16-7 显示了 Android 2.3 设备的“文本转语音设置”Activity。

如果用户选择“始终使用我的设置”，则配置的设置将覆盖你的应用所做的任何更改。在这种情况下，即使你的应用调用 setSpeechRate() 或 setLanguage()，TTS 也会使用用户的设置。你的应用能做的唯一操作是检查用户是否已替换默认值。如果是，TextToSpeech.areDefaultsEnforced() 将返回 true。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_403_0.png)

图 16-7：Android 4.0 之前设备的 TTS 设置屏幕。

## 试试看

“试用文本转语音”按钮允许你尝试所有 TTS 参数。以下是一些可以尝试的具体实验：

查看播报队列。Speak、Earcon 和 Silence 按钮各自会向队列中添加内容。要演示队列，首先选择一些要播报的文本。然后，多次点击这三个按钮，并聆听 TextToSpeech 逐个播报它们。你还可以通过查看底部的结果输出来了解各次点击何时被加入队列。

- 预录制语音：要听预录制语音，请从“要播报的文本”列表中选择“android”。当你点击 Speak 时，你会听到一个预录制的低音说“android”，而不是正常的合成语音。
- 停止播报：选择 (whatsandroid.txt) 来选择一些长文本进行播报。然后点击 Speak 按钮。在播报期间，停止播报按钮将被启用。如果你点击它，应用会在完成语句之前停止播报。
- 更改设置：通过点击 Parameters 菜单选项来更改 TextToSpeech 设置。测试更改音量、声像、speechRate、pitch 和文件合成。如果你勾选“文件合成”然后点击 Speak，应用会在 \sdcard\Android\data\root.gast.playground\tts 中输出一个 .wav 文件。

## 播放脚本

TextToSpeechDemo 将各种 TextToSpeech 方法调用组合在一起，以播报以下脚本：

- 1. 使用耳标音提醒用户。
- 2. 等待 1000 毫秒，让用户开始聆听。否则，信息会在没有停顿的情况下过早开始。
- 3. 播报信息。
- 4. 等待 500 毫秒。
- 5. 播报预录制语音，以使用作者的声音个性化播报。

播放此脚本的代码如清单 16-10 所示。所需的任何耳标音或预录制语音都是包含在应用资源中的 .wav 文件。

