

```
getString(R.string.speech_activation_notification_listening)
String title = getString(R.string.speech_activation_notification_title);
PendingIntent pi =
        PendingIntent.getService(this, 0, makeServiceStopIntent(this),
                0);

Notification notification;
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) {
    Notification.Builder builder = new Notification.Builder(this);
    builder.setSmallIcon(R.drawable.icon)
            .setWhen(System.currentTimeMillis()).setTicker(message)
            .setContentTitle(title).setContentText(message)
            .setContentIntent(pi);
    notification = builder.getNotification();
} else {
    notification =
            new Notification(R.drawable.icon, message,
                    System.currentTimeMillis());
    notification.setLatestEventInfo(this, title, message, pi);
}
return notification;
}
```

```
@Override
public IBinder onBind(Intent intent)
{
    return null;
}
```

代码片段 SpeechActivationService.java

### LISTING 19-12：接收激活广播，如果成功则启动 SpeechRecognitionLauncher

```
public class ShowResultsSpeechActivationBroadcastReceiver extends
BroadcastReceiver
{
    private static final String TAG =
            "ShowResultsSpeechActivationBroadcastReceiver";
    @Override
    public void onReceive(Context context, Intent intent)
    {
        if (intent.getAction().equals(
                SpeechActivationService.ACTIVATION_RESULT_BROADCAST_NAME))
```

### LISTING 19-12（续）

```
{
    if (intent
        .getBooleanExtra(
        SpeechActivationService.ACTIVATION_RESULT_INTENT_KEY,
        false))
    {
        Log.d(TAG,
        "ShowResultsSpeechActivationBroadcastReceiver taking action");
        // launch something that prompts the user...
        Intent i = new Intent(context, SpeechRecognitionLauncher.class);
        i.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        context.startActivity(i);
    }
}
}
```

### 试试看

你可以为不同的激活方法使用“...”激活服务控制按钮来打开或关闭服务。

## 摘要

语音激活启动语音识别过程。要实现它，应用需要允许用户启动 SpeechActivator，检测语音激活何时发生，并在发生时启动语音识别器。

应用可以允许用户仅在 Activity 中激活语音，或允许用户随时使用服务激活语音。本章介绍了如何实现这两种场景。

应用可以通过多种方式检测语音激活。要实现某些语音操作，尤其是免手或免眼操作，应用必须允许用户使用按钮以外的其他方式激活语音。本章介绍了四种使用设备传感器的替代技术。

除了实现细节，启动语音识别还涉及在应用检测到语音激活与开始录制语音之间的时间延迟时进行智能处理。延迟可能会使语音激活使用起来很别扭。提示和用户培训是帮助用户在存在延迟的情况下取得成功的可能方法。

本章关于语音激活的讨论结束了本书中描述如何使用语音识别和文本转语音（Text-To-Speech）实现语音用户界面（VUI）的部分。本部分的章节表明，实现 VUI 远不止启动一个 RecognizerIntent。它需要适当的设计来创建可用的 VUI，需要匹配技术来可靠地解释识别器的响应，还需要支持代码来组织语音操作执行和处理语音激活。本部分描述了你在应用中明智且快速实现 VUI 所需的策略和代码库。使用它们，让你的用户享受与他们的 Android 交谈的好处。

## 索引

- 绝对高度
- DetermineAltitudeActivity, 170–177
- 公式, 87
- 绝对高程测量，压力传感器, 88
- AbstractVoiceAction, 448, 449
- 加速度数据。另请参阅 设备移动检测
- 加速度计数据, 148–149
- 设备背面朝下放置, 149
- 应用高通滤波器, 149
- 描述, 148
- 线性加速度传感器数据, 150
- 移动设备, 150–152
- 沿 X 轴, 151–152
- 沿 Y 和 Z 轴, 152
- 运行/绘图, 148
- 总加速度, 153
- AccelerationEventListener, 153–159, 479, 480。另请参阅 设备移动检测
- 加速度计, 92–93
- 设备移动检测（示例应用）, 148–149
- 设备方向确定（示例应用）, 123–124, 130–132
- getSensorList(), 69
- 数据上的高通滤波, 113
- 与线性加速度传感器相比, 150
- MEMs, 92–93
- 分辨率, 93
- 传感器单位, 93
- 标准传感器, 65
- 配件模式，AOA, 190
- accessory_filter.xml, 206–207
- 意外语音激活，VUI 设计, 343–344
- 准确性
- 电池寿命/准确性，位置提供程序, 17
- 传感器精度/准确性, 104
- 准确性，Criteria 类, 14
- 操作，语音执行步骤, 336, 443
- ACTION_CHECK_TTS_DATA, 360, 361–366
- ACTION_GET_LANGUAGE_DETAILS, 377, 378, 380, 381, 383, 392
- ACTION_INSTALL_TTS_DATA, 357
- ACTION_RECOGNIZE_SPEECH, 382, 383, 390, 404, 405
- ACTION_TTS_DATA_INSTALLED, 358
- ACTION_WEB_SEARCH, 383, 390, 391
- 激活，语音执行步骤, 336, 443
- 激活服务控制按钮, 494
- 有源 RFID 标签, 220
- Activity
- 相机, 256–261
- 语音激活实现, 472, 475–479, 494
- Activity 类，NFC 库存跟踪系统, 236–250
- Adafruit Industries, 227
- "add" 命令，WordMatcher, 410
- "add" 多部分语音命令, 432–433, 436
- addEarcon(), 366, 367
- addFood, 442, 445, 455–459, 461
- addProximityAlert(), 51, 52, 53, 56, 58
- Address 类, 48–49
- addSpeech(), 366, 367
- ADKs (Android 开发套件), 191–196
- AOA 支持, 189, 191
- 列表, 192–193
- advanceCamera(), 264
- 高级对焦，相机, 266
- A-GPS, 5–6
- AlertDialogs, 451–455
- 混叠，子采样图像, 295
- 混叠错误, 196
- 高度。另请参阅 DetermineAltitudeActivity
- 绝对高度
- DetermineAltitudeActivity, 170–177
- 公式, 87
- 基于 GPS, 169–170
- 相对高度
- DetermineAltitudeActivity, 177–180
- 公式, 87
- altitudeRequired。Criteria 类, 14
- 环境温度传感器, 89
- AmplitudeClipListener, 305, 306, 307, 310, 311, 312, 313
- analogRead(), 200
- Android 配件协议, 192, 193, 202, 205
- Android API
- 点对点, 252–253
- Android Beam 功能, 233, 252, 253
- Android 代码，AOA 温度传感器
- AndroidManifest.xml, 207–208
- BaseActivity.java, 209–215
- 概述, 205–206
- xml/accessory_filter.xml, 206–207
- Android 开发套件。另请参阅 ADKs
- Android 意图过滤器系统, 229–230
- Android 徽标检测程序, 291–299
- 调试工具, 291
- DetectLogo, 291–292
- DetectLogoActivity, 293
- DetectLogoBetter, 296–299
- DetectLogoFaster, 294–296
- 图像大小缩减, 293–296
- 提高图像处理的可靠性, 296–299
- onPreviewFrame(), 291
- 处理速度提升, 293–296
- ReadBarcode, 291
- 简单框架, 291–293
- Android 市场, 25, 191。另请参阅 Google Play
- Android 开放配件。另请参阅 AOA
- Android 传感器 API。另请参阅 传感器 API
- AndroidAccessory, 202, 203, 204, 206
- Android 硬件。GeomagneticField, 95
- AndroidManifest.xml
- AOA 温度传感器, 207–208
- 当前位置应用, 15
- NFC 库存跟踪系统（示例应用）, 233–236
- 传感器列表, 72–73
- TextToSpeech 对象初始化, 359
- android.nfc.NfcAdapter.CreateNdefMessageCallback, 252
- android.permission.ACCESS_COARSE_LOCATION, 15, 17
- android.permission.ACCESS_FINE_LOCATION, 15, 17, 56
- 角度，设备坐标系, 91–92
- 角三维向量, 91, 92
- 角速度, 94
- 天线，RFID 标签, 220
- AOA (Android 开放配件), 189–216
- 与原生设备传感器相比的 AOA 传感器, 196
- 开发障碍, 190
- 定义, 189
- 电源要求, 190
- 历史, 189–190
- 局限性, 196–197
- NFC 技术, 230
- 支持的 Android 设备, 190–191
- 面向消费市场, 215
- 与 USB 配件相比的 USB 主机, 190
- AOA 和温度传感器（示例）, 197–215
- Android 代码
- AndroidManifest.xml, 207–208
- BaseActivity.java, 209–215
- 概述, 205–206
- xml/accessory_filter.xml, 206–207
- Arduino 草图, 199–205
- Arduino 软件, 198–199
- Arduino 与 Android 之间的通信, 208–215
- 实现, 198–215
- Microchip MCP9700/9701A 温度传感器, 197, 198
- 要求, 198
- Apache 2.0 许可证, 192, 233
- Apache Commons Codec, 415
- Apache 语音匹配算法, 414
- Apple 的 MFi, 190
- 适当任务，语音操作, 339–340
- Arduinos, 191–196。另请参阅 AOA 和温度传感器
- AOA, 189

