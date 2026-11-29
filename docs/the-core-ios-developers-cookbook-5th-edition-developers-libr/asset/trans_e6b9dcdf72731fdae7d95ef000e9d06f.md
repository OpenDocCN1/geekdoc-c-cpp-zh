

```
// Force quit. Never do this in App Store code.
exit(0);
}
```

## 获取本配方的代码

要找到本配方的完整示例项目，请在浏览器中访问 https://github.com/erica/iOS-7-Cookbook，然后进入第 3 章对应的文件夹。

## 提示指示器

当应用程序在后台访问互联网时，礼貌的做法是让用户知道正在发生什么。你不必创建一个全屏提醒，因为 Cocoa Touch 提供了一个简单的应用程序属性，用于控制状态栏中转动的网络活动指示器。图 3-6 展示了该指示器的实际效果，它位于 Wi-Fi 指示器的右侧、当前时间显示的左侧。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_155_0.png)

图 3-6 网络活动指示器由一个 UIApplication 属性控制。

下面的代码片段演示了如何访问这个属性，你要做的无非是打开或关闭该指示器：

```
- (void)action:(id)sender
{
    // Toggle the network activity indicator
    UIApplication *app = [UIApplication sharedApplication];
    app.networkActivityIndicatorVisible = app.networkActivityIndicatorVisible;
}
```

在实际部署中，你通常在次级线程上执行网络活动。同时，所有 UI 更新都必须发生在主线程上。使用 GCD（如本代码片段所示）可以让你从其他线程请求 GUI 更新：

```
dispatch_async(dispatch_get_main_queue(), ^{
    // set activity indicator here
});
```

你可能想在应用中统计网络操作的数量，并且只在至少有一个操作处于活动状态时启用该指示器。

## 应用徽标

只要你用过一段时间的 iOS，就很可能见过主屏幕上应用图标上方出现的小红色徽标。它们可能表示用户上次打开“电话”或“邮件”后累积的未接来电或未读邮件数量。

要在程序内设置应用徽标，请将 applicationIconBadgeNumber 属性设置为一个正整数。要隐藏徽标，请将 applicationIconBadgeNumber 设为 0。

请以可预期的方式移除徽标，例如在打开应用时移除。用户期望打开应用会清除 SpringBoard 上的徽标。

## 配方：简单的音频提醒

音频提醒会直接向用户“说话”。它们能带来即时反馈——对于听力没有障碍的用户而言。幸运的是，Apple 通过 System Audio 服务将基本的音频播放功能内置到了 Cocoa Touch SDK 中。

其他选择包括使用 Audio Queue 调用或 AVAudioPlayer。Audio Queue 播放的编程耗时较长，其复杂度远超简单提醒音所需。相比之下，你只需几行代码就能加载并播放系统音频。AVAudioPlayer 也有缺点。它会干扰 iPod 音频。相比之下，System Audio 可以在不中断当前正在播放的任何音乐的情况下播放声音，不过必须承认，这可能并不是你想要的结果，因为提醒声可能会淹没在音乐中。

提醒音保持简短时效果最好——按照 Apple 的说法，最好为 30 秒或更短。System Audio 只播放 PCM 和 IMA 音频。这意味着要将你的声音限制在 AIFF、WAV 和 CAF 格式。

## 系统声音

要构建一个系统声音，请调用 AudioServicesCreateSystemSoundID，并传入一个指向声音文件的文件 URL。该调用会返回一个已初始化的系统声音对象，之后你可以随意播放它。只需调用 audioServicesPlaySystemSound 并传入该声音对象。这一个调用就完成了所有工作：

```
AudioServicesPlaySystemSound(mySound);
```

当 iPod 音频正在播放时，系统声音通常以相同音量播放，且不会淡入淡出；因此用户可能会漏掉你的提醒。你可以通过如下测试来检查当前的播放状态：

```
if ([MPMusicPlayerController iPodMusicPlayer].playbackState ==
MPMusicPlaybackStatePlaying)
```

如果音乐播放器正在播放，你可以选择暂停现有的音乐播放、改用视觉元素，或者考虑使用本章后面描述的提醒来为声音添加振动。要访问 MPMusicPlayerController，请确保导入了 MediaPlayer 模块。模块将在下一节中更详细地讨论。

可以添加一个可选的系统声音完成回调，通过调用 AudioServicesAddSystemSoundCompletion() 在声音播放完毕时通知你的程序。除非你使用一个接一个链接起来的短声音，否则这一步通常可以跳过。

通过调用 AudioServicesDisposeSystemSoundID() 并传入相应的声音来清理你的声音。这会释放该声音对象及其所有关联资源。

## 系统框架的模块

要使用这些系统声音服务，你必须包含 Audio Toolbox 框架和头文件。在 iOS 7 中，Apple 为 Xcode 引入了模块支持，简化了向代码中添加系统框架和头文件的过程。

过去，要引入对某个系统框架的支持，需要将该框架添加到你的应用程序 target 中，并使用 #include 宏在源代码中包含头文件。有了模块，只需在源文件顶部写一条 @import，就会包含头文件并自动将该框架链接到你的项目中：

```
@import AudioToolbox;
```

模块让向项目中添加 Apple 提供的框架变得更容易。不过，它们的主要目的是提升编译和代码索引的性能。模块包含一个框架中所有符号的数据库，以便快速查找。Apple 曾以传闻的方式展示过，模块可以将构建时间和代码索引速度提升 200% 或更多，具体取决于项目。

在使用 Xcode 5 创建的新项目中，模块默认启用。要在现有项目中使用模块，请在项目的 Build Settings 中选择 Enable Modules。

所有系统框架都作为模块提供。遗憾的是，目前没有办法将你自己的框架转换为模块。

## 振动

与音频声音一样，振动会立即引起用户的注意。更重要的是，振动几乎对所有用户都有效，包括听力或视力受损的用户。不过，振动目前仅在 iPhone 平台上可用。此外，它应当谨慎使用。它会大量消耗设备电池。

使用同样的 System Audio 服务，你既可以振动也可以播放声音。你只需下面这一行调用即可完成，正如配方 3-7 中所使用的那样：

```
AudioServicesPlaySystemSound(kSystemSoundID_Vibrate);
```

你无法改变振动参数。每次调用都会产生一次 1 到 2 秒的短促振动。在不支持振动的平台上（例如 iPod touch 和 iPad），该调用什么也不做——但也不会产生错误：

```
- (void)vibrate
{
    // Vibrate only works on iPhones
    AudioServicesPlaySystemSound (kSystemSoundID_Vibrate);
}
```

## 提醒

Audio Services 提供了一种振动/声音混合体，称为提醒音（alert sound），可以按如下方式调用：

```
AudioServicesPlayAlertSound(mySound);
```

该调用同样在配方 3-7 中有所演示，它会播放所请求的声音，并且可能会振动或播放额外的提醒。在 iPhone 上，当用户设置了 设置 > 声音 > 响铃时振动 后，它会振动手机。即使声音音量很低或被用户静音，从而掩盖了提醒的音频部分，这种振动仍能为用户提供触觉反馈。

iPad 设备以及第二代及后续机型的 iPod touch 会通过内置扬声器播放声音而不振动（因为这些设备不支持振动）。第一代 iPod touch（看看如今你还能不能找到一台！）会在设备扬声器上播放一段简短的提醒旋律来代替声音，同时将所请求的音频输出到耳机。

在播放提醒期间，iOS 会自动降低任何正在播放的音乐的音量。当检测到有音乐播放时，提醒的这一特性可以成为系统声音的有用替代方案。

## 延迟

在 iOS 上第一次播放系统声音时，你可能会遇到延迟。你可能想在应用初始化时播放一个无声的声音，以避免后续播放时出现延迟。

## 注意

在 iPhone 上测试时，请确保你没有打开设备左侧的静音响铃开关。该开关打开时，Audio Services 提醒不会播放。这个疏忽曾让许多 iPhone 开发者吃过亏。如果你的提醒音必须始终播放，可以考虑使用 AVAudioPlayer 类。

