

视频编辑器仅可在竖屏模式下使用。

使用视频编辑器，您可以通过分别设置 VideoQuality 和 VideoMaximumDuration 来将编辑后的视频设置为较低质量，并强制编辑后的视频达到设定的最大时长。

创建视频编辑屏幕非常简单。您需实例化一个新的 UIVideoEditorController，将 VideoPath 属性设置为要编辑的视频路径，然后以模态视图的形式呈现视频编辑器。由于您无法确定运行该应用程序的 iPhone 是否支持视频编辑，因此需要使用视频编辑器的静态方法 CanEditVideoAtPath。传入视频路径后，如果视频可编辑，则返回 true。清单 10-14 展示了创建专用视频编辑屏幕的示例，图 10-20 展示了 UIVideoEditorController 屏幕的外观。

![](img/8b5a616556444d23bb432b7d662a9d57_251_0.png)

```
LISTING 10-14: Using a dedicated video editor screen

if (UIVideoEditorController.CanEditVideoAtPath(ChosenVideoPath))
{
    var videoEditor = new UIVideoEditorController();
    videoEditor.VideoPath = ChosenVideoPath;
    videoEditor.Saved += delegate(object sender, UIPathEventArgs e) {
        this.DismissModalViewControllerAnimated(true);
    }; // Handle edited video with e.Path
    videoEditor.Failed += delegate(object sender, NSErrorEventArgs e) {
        this.DismissModalViewControllerAnimated(true);
        // Handle error here with e.Error
    };
    videoEditor.UserCancelled += delegate(object sender, EventArgs e) {
        this.DismissModalViewControllerAnimated(true);
        // Handle cancel
    };
    this.PresentModalViewController(videoEditor, true);
}
```

## 将视频保存到已保存照片相册

将图像保存到已保存照片相册时，您会使用 UIImage 类上的静态方法来保存文件。由于对视频文件的所有引用都使用路径而非内存中的对象，`UIVideo` 静态类提供了将视频保存到照片相册所需的方法。如您所知，视频功能仅限于特定设备，因此在将视频保存到照片相册之前，您需要检查设备是否确实可以将视频保存到其照片相册中。静态方法 `IsCompatibleWithSavedPhotosAlbum` 提供了此功能，如果传入可保存到照片相册的视频路径，则返回 `true`。

要将视频保存到照片相册，在确认设备确实可以保存视频后，请使用 `UIVideo` 类上的 `SaveToPhotosAlbum` 静态方法。传入要保存的视频路径以及视频保存完成时触发的回调。清单 10-15 展示了实现此功能的代码。

### 清单 10-15：将视频保存到照片相册

```
var videoPath = videoSavePath;
if (UIVideo.IsCompatibleWithSavedPhotosAlbum(videoPath))
{
    UIVideo.SaveToPhotosAlbum(videoPath, delegate (string path,
        NSError errors)
    {
        using (var alert = new UIAlertView("Success", "video saved!",
            null, "Ok*", null))
        {
            alert.Show();
        }
    });
}
```

## 音频

iPhone 提供了多种在设备上播放音频的方式，无论是短音频片段还是完整的播客节目。本节将讨论通过 iPhone 播放音频的不同方式、如何处理音频监听，以及如何录制音频。

### 播放音频

在应用程序中使用音频，您可以播放简短的系统声音（提供快速且有限的音频体验），也可以利用 `AVAudioPlayer` 类播放更长的声音。接下来的几个小节将介绍这两种方式的音频使用方法。

### 短音频

使用 `AudioToolbox` 中的 `SystemSound` 功能是播放短音频片段的最佳方式。`SystemSound` 方法仅可用于播放时长短于 30 秒的音频。这是因为 `SystemSound` 类使用低级 C 接口来播放简短的系统声音。本章后面将讨论播放更长时长音频的方法。

要使用 SystemSound，您需要实例化一个新的 SystemSound 对象，向构造函数传入包含要播放音频文件路径的 NSUrl。SystemSound 对象随后会暴露两个方法来播放声音。

- 您可以使用 PlayAlertSound 方法播放提醒声音。提醒声音的行为取决于设备上的用户设置（例如播放声音时震动）以及设备类型（例如 iPod Touch 与 iPhone 的区别）。

- 暴露给您的另一个方法是 PlaySystemSound，这很可能是您用于播放短音频片段时最常用的方法。

清单 10-16 展示了如何创建 SystemSound 对象并播放音频文件。PlaySystemSound 和 PlayAlertSound 方法是异步的，因此不会阻塞线程，也不会阻塞 UI 线程。

> 请记住，音频文件需要包含在您的项目中，并且生成操作需设置为 Content 才能正常工作。不支持 MP3 等压缩音频文件，因此您需要使用 AVAudioPlayer 类（本章后面将讨论）来播放压缩音频文件，或使用未压缩的文件类型，例如 CAF（Core Audio Format）。

### 清单 10-16：播放未压缩音频

```
using MonoTouch.AudioToolbox;

...

var audioFile = NSUrl.FromFilename("audio.caf");
SystemSound sound = SystemSound.FromFile(audioFile);
sound.PlaySystemSound();
```

### 震动

您可能会认为这里位置不对；震动既不是声音也不是音频。不过，要使设备震动，您需要在名为 Vibrate 的特殊字段上使用 PlaySystemSound 方法。您可以直接在此字段上调用播放方法来使设备震动。请注意，震动仅在真机上有效，在模拟器中不会有任何反应。

```
SystemSound.Vibrate.PlaySystemSound();
```

### 长音频

很可能您希望在应用程序中播放压缩音频，或播放时长超过 30 秒的音频。AVAudioPlayer 类提供了播放不同类型文件和更长音频文件的功能。

AVAudioPlayer 上可用的方法如表 10-1 所示。

### 表 10-4：AVAudioPlayer 方法

| 方法 | 说明 |
| :--- | :--- |
| AveragePower(uint channel) | 传入通道的平均功率（以分贝为单位）。调用此方法前必须先运行 UpdateMeters()。 |
| Pause() | 暂停音频播放。 |
| PeakPower(uint channel) | 传入通道的峰值功率（以分贝为单位）。调用此方法前必须先运行 UpdateMeters()。 |
| Play() | 开始音频播放。如果之前已暂停，则从暂停位置继续播放。 |
| PrepareToPlay() | 准备播放音频。如果未显式调用此方法，Play() 方法会调用它。 |
| Stop() | 停止音频播放，并需要再次调用 PrepareToPlay()。 |
| UpdateMeters() | 更新 AveragePower 和 PeakPower 的值。需要将 MeteringEnabled 设置为 true。 |

要播放一段简单的音轨，您可以从静态方法 FromUrl 实例化一个新的 AVAudioPlayer。使用此方法时，传入要播放的音频文件位置，方式与使用 SystemSound 类类似。您也可以选择使用 FromData 方法传入音频数据的 NSData 对象。实例化类后，只需调用 Play 方法，该方法会先调用 PrepareToPlay 方法来开始播放音频。使用 FinishedPlaying 委托在音频文件播放完成后清理音频播放器。清单 10-17 展示了播放长音频文件的方法。

### 清单 10-17：播放更长音频

```
var audioFile = NSUrl.FromFilename("audio.caf");
var audioPlayer = AVAudioPlayer.FromUrl(audioFile);
audioPlayer.Play();
audioPlayer.FinishedPlaying += delegate(object sender, AVStatusEventArgs e)
{
    audioPlayer.Dispose();
};
```

### 录制音频

要在应用程序中启用录制功能，您需要使用 AVAudioRecorder 类。要创建新的音频录制器，请使用静态方法 ToUrl，它需要路径

