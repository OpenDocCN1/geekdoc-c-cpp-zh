

用于保存录制音频的位置，一个包含录制设置的 NSDictionary，以及一个 NSError 对象。

首先，你构建两个 NSObject 数组。第一个对象数组包含表示设置值的 NSNumber 对象，第二个表示设置键。使用 NSDictionary 的静态方法 FromObjectsAndKeys，传入这两个数组，从而填充 settings NSDictionary。

设置字典后，你需要为要录制的音频文件设置位置。因为 iPhone 备份时会保存 Documents 文件夹，所以在此示例中将其保存在那里。你可以使用 Environment.GetFolderPath 方法获取 Documents 文件夹，然后使用 Path.Combine 方法将 Documents 文件夹与要保存的音频文件名称连接起来。

设置好 AVAudioRecorder 后，可以调用 Record 开始录制，再调用 Stop 停止录制；或者使用 RecordFor 方法并传入要录制的秒数。你可以使用 FinishedRecording 事件来得知录制何时结束，以便清理创建的 AVAudioRecorder。你还可以检查刚录制的音频文件是否存在，并创建一个按钮来播放录制的文件。清单 10-18 展示了如何录制 5 秒音频。

### 清单 10-18：在代码中录制音频

```
var values = new NSObject[]
{
    NSNumber.FromFloat(44100.0f),
    NSNumber.FromInt32((int)AudioFileType.WAVE),
    NSNumber.FromInt32(12),
    NSNumber.FromInt32((int)AVAudioQuality.Max)
};

var keys = new NSObject[]
{
    AVAudioSettings.AVSampleRateKey,
    AVAudioSettings.AVFormatKey,
    AVAudioSettings.AVNumberOfChannelsKey,
    AVAudioSettings.AVEncoderAudioQualityKey
};

var settings = NSDictionary.FromObjectsAndKeys(values, keys);

var documentsFolder =
    Environment.GetFolderPath(Environment.SpecialFolder.Personal);
var audioUrl =
    NSUrl.FromFilename(Path.Combine(documentsFolder, "audio.wav"));

var error = new NSError();
var recorder = AVAudioRecorder.ToUrl(audioUrl, settings, out error);
recorder.FinishedRecording += delegate
{
using (var alert = new UIAlertView("Success", "Finished recording!",
 null,"Ok", null))
{
 alert.Show();
}

if(File.Exists(audioUrl.Path))
{
 var button = UIButton.FromType(UIButtonType.RoundedRect);
 button.Frame = new RectangleF(0f, 30f, 320f, 32f);
 button.SetTitle("Play recorded audio", UIControlState.Normal);
 button.TouchUpInside += delegate(object s, EventArgs e) {
 var audioPlayer = AVAudioPlayer.FromUrl(audioUrl);
 audioPlayer.Play();
 audioPlayer.FinishedPlaying += delegate(object sender,
 AVStatusEventArgs e)
 {
 audioPlayer.Dispose();
 });
 this.View.AddSubview(button);
 }
 recorder.Dispose();
};
recorder.RecordFor(5f);
```

## 动画

iPhone 上的动画是一个庞大的主题，足以单独成书。本章介绍了动画的几个关键点，帮助你入门。以下示例展示了如何为单个控件制作动画，以及如何使用视图制作动画。

### 创建基本动画

作为一个简单的动画示例，你将创建一个新的文本标签，并将其从屏幕顶部动画移动到底部。

要执行此类基本动画，你需要熟悉一些重要概念：

- 键路径：映射到控件上某个图层属性的路径。你可以将其视为使用字符串路径而非强类型属性来访问属性。
- CALayer：图层包含对象上的通用属性，如位置、框架和不透明度。这允许你通过图层属性更改视图上的属性（例如设置不透明度）。
- CABasicAnimation：用于为对象上的属性制作动画的类，例如文本标签的不透明度或其 Y 位置。

开始之前，你需要从特定键路径创建一个 `CABasicAnimation` 对象。键路径是一个表示 `CALayer` 属性的字符串（创建动画时，你实际上是在为对象的 `Layer` 属性制作动画）。键路径的示例包括 `position.y`、`transform.translation.x` 和 `opacity`。以下是可从 `CALayer` 制作动画的可能属性列表。

- anchorPoint
- backgroundColor
- borderColor
- borderWidth
- bounds
- contents
- contentsRect
- cornerRadius
- doubleSided
- hidden
- masksToBounds
- opacity
- position
- sublayers
- sublayerTransform
- transform
- zPosition

为图层制作动画时，你使用键路径，并使用 `From`、`To` 和 `By` 属性来设置动画。

因为你想将标签从屏幕顶部动画移动到底部，所以首先应创建标签并将其放置在视图上。要将标签从视图顶部动画移动到底部，你需要将标签在 Y 轴上平移到 420（这接近 iPhone 的底部）。创建 `CABasicAnimation` 对象时，使用静态方法 `FromKeyPath` 并传入 `transform.translation.y` 作为要使用的键路径。将 `To` 属性设置为 420 允许你在 Y 轴上转换标签 420 像素（在设备上将标签向下移动 420 像素）。因为 `From` 属性期望一个 `NSNumber`，你可以使用 `float` 配合 `NSNumber.FromFloat` 方法来实现这一点。

所有动画都持续一个明确的时间，因此你需要设置 `Duration` 属性。在此示例中，将为 3 秒。你可能不希望标签留在屏幕底部，因此可以将 `AutoReverses` 属性设置为 `true`，以便动画结束后返回顶部。

动画创建完成后，你可以将其应用到先前创建的标签上。每个 `UIView` 对象都有一个 `Layer` 属性，允许你为任何想要的 `UIView` 对象制作动画。在此示例中，你将使用 `Layer` 属性上的 `AddAnimation` 方法，传入新创建的动画和动画的唯一键。将动画添加到图层后，动画会立即开始。

你可能希望在动画开始或结束时触发事件。可以通过创建自己的 `CAAnimationDelegate` 类，并将其用作所创建动画的代理来实现。你需要重写 `AnimationStarted` 和 `AnimationStopped` 两个方法，以更新标签文本以反映动画状态。

### 清单 10-19：简单动画

```
public override void ViewDidLoad ()
{
    base.ViewDidLoad ();

    var label = new UILabel (new RectangleF (0f, 20f, 320f, 40f));
    label.TextAlignment = UITextAlignment.Center;
    label.Text = "Example Label";
    this.View.AddSubview (label);

    var animation = CABasicAnimation.FromKeyPath ("transform.translation.y");
    animation.To = NSNumber.FromFloat (420f);
    animation.Duration = 3;
    animation.AutoReverses = true;
    animation.Delegate = new MyAnimationDelegate (label);
    label.Layer.AddAnimation (animation, "moveToBottomAndBack");
}

...

public class MyAnimationDelegate : CAAnimationDelegate
{
    public UILabel Label { get; set; }

    public MyAnimationDelegate (UILabel label)
    {
        Label = label;
    }

    public override void AnimationStarted (CAAnimation anim)
    {
        Console.WriteLine ("Animation Started");
        Label.Text = "Animation Started";
    }

    public override void AnimationStopped (CAAnimation anim, bool finished)
    {
        Console.WriteLine ("Animation stopped.");
        Label.Text = "Animation Stopped";
    }
}
```

### 使用 UIView 动画

使用基本动画类是为 UIView 上的属性提供简单动画的好方法。但是，为要修改的每个属性创建单独的动画可能会相当冗长。使用 UIView 类上的静态方法，你可以在一个动画中为一组控件和属性制作动画。

