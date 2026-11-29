

```
base.ViewDidLoad ();

var videoUrl = NSUrl.FromString("http://example.com/video.mp4");
moviePlayer = new MPMoviePlayerController(videoUrl);

activityIndicator.StartAnimating();

var centre = NSNotificationCenter.DefaultCenter;
var preloadFinish = "MPMoviePlayerContentPreloadDidFinishNotification";
didFinishPreload = centre.AddObserver(preloadFinish,
(notify) => {
    Console.WriteLine ("Start playing movie");
    activityIndicator.StopAnimating();
    moviePlayer.Play();
});

var playbackFinished = "MPMoviePlayerPlaybackDidFinishNotification";
didFinishPlayback = centre.AddObserver(playbackFinished,
(notify) => {
    Console.WriteLine ("Movie finished, Clean up");
    centre.RemoveObserver(didFinishPreload);
    centre.RemoveObserver(didFinishPlayback);

    activityIndicator.Hidden = true;

    moviePlayer.Dispose();
    moviePlayer = null;
}); }
}
```

## 自定义视频播放器

视频播放器提供的功能相当有限，只允许根据你的需求调整两个属性。这些属性是 ScalingMode 和 MovieControlMode。

缩放模式设置视频播放的宽高比。可用的选项有 Fill、AspectFill、AspectFit 和 None。

- Fill 顾名思义，用视频填满屏幕，使视频的两个边缘都适应屏幕，但宽高比可能不会保持不变。
- AspectFill 在填满屏幕的同时不会拉伸视频，但会裁剪视频，使视频完全适应屏幕且没有空隙。
- AspectFit 保持视频的相同宽高比，并尽可能使视频的一个边缘适应屏幕，但如果视频不能完全适应，可能会暴露背景视图。
- None 根本不尝试适配视频，而是以原生大小播放。

使用 MPMovieScalingMode 枚举，你可以将 ScalingMode 设置为列表中的任何选项。有关每种缩放模式的示例，请参见图 10-10 至 10-13。播放器的背景设置为蓝色（在你查看的图表的打印版本中显示为较浅的灰色），以便你可以看到视频大小和播放器大小之间的区别。请注意，在此示例中，AspectFit 和 Fill 视频是相同的。这是因为视频的比例允许视频边缘适应屏幕，而无需更改宽高比。

![](img/8f0825854326e68f873b72966000c7ec_245_0.png)

![](img/8f0825854326e68f873b72966000c7ec_245_1.png)

![](img/8f0825854326e68f873b72966000c7ec_245_2.png)

![](img/8f0825854326e68f873b72966000c7ec_245_3.png)

你可以修改视频播放器的另一个属性是 MovieControlMode 属性。使用 MPMovieControlMode 枚举，你可以将控制模式设置为 Default、Hidden 或 VolumeOnly。图 10-14 和 10-15 显示了 Default 和 VolumeOnly 控制模式。Hidden 隐藏屏幕上的所有默认操作；如果你想在视频上方提供自己的用户界面，这很有用。

视频播放器以键窗口的形式呈现在屏幕上。要在视频播放器的键窗口上方添加自定义界面，可以从应用程序的窗口列表中获取其引用。（键窗口本质上是窗口框架内可用的最顶层可见视图。）然后，你可以简单地向视频播放器键窗口添加子视图。由于视频播放器以横向模式呈现，你需要转换覆盖视图以使其匹配。清单 10-11 展示了如何在代码中实现本段提到的所有内容。

![](img/8f0825854326e68f873b72966000c7ec_246_0.png)

### 图 10-14

![](img/8f0825854326e68f873b72966000c7ec_246_1.png)

### 图 10-15

### 清单 10-11：在视频播放器上覆盖视图

```
public MPMoviePlayerController mplayer;
public override void ViewDidLoad ()
{
    base.ViewDidLoad ();
    var button = UIButton.FromType(UIButtonType.RoundedRect);
    button.Frame = new RectangleF(0f, 20f, 320f, 40f);
    button.SetTitle("Play Video", UIControlState.Normal);
    button.TouchUpInside += delegate(object sender, EventArgs e)
    {
        PlayMovie ();
    };
    var windows = UIApplication.SharedApplication.Windows;
    if (windows.Count() > 1)
    {
        var moviePlayerWindow = UIApplication.SharedApplication.KeyWindow;
        var customView = new MyOverlayView(this);
        moviePlayerWindow.AddSubview(customView);
    }
    this.View.AddSubview(button);
}
void PlayMovie ()
{
    var url = NSUrl.FromFilename("video.mp4");
    mplayer = new MPMoviePlayerController(url);
    mplayer.Play();
}
...
public class MyOverlayView : UIView
{
    public MyOverlayView (MainViewController mvc)
    {
        this.Frame = new RectangleF(0f, 0f, 320f, 480f);
        this.Transform = CGAffineTransform.MakeRotation((float)(Math.PI / 2));

        UIButton button = UIButton.FromType(UIButtonType.RoundedRect);
        button.SetTitle("Pause", UIControlState.Normal);
        button.Frame = new RectangleF(65f, 360f, 190f, 32f);
        button.TouchUpInside += delegate(object sender, EventArgs e) {
            Console.WriteLine ("Paused the video");
            mvc.mplayer.Pause();
        });

        this.AddSubview(button);
    }
}
```

图 10-16 显示了在清单 10-11 中创建的覆盖视图。

## 选择视频

要允许用户从设备上存储的视频列表中选择，你可以使用之前在本章中熟悉的 UIImagePickerController。由于 iPhone 的视频功能与相机功能非常相似，因此视频功能是 UIImagePickerController 类的一部分，这并不令人惊讶。

![](img/8f0825854326e68f873b72966000c7ec_247_0.png)

### 图 10-16

在清单 10-6 中，你使用了 IsSourceTypeAvailable 方法来确定设备是否有相机。由于视频功能仅限于 iPhone 3GS 型号，仅仅发现是否有相机是不够的。这时，UIImagePickerController 类上的静态方法 AvailableMediaTypes 就派上用场了。

AvailableMediaTypes 方法接受一个源类型，并返回设备可用的媒体类型数组。图像的媒体类型是 public.image，视频的类型是 public.movie。如果该方法返回 public.movie 类型，你可以将 UIImagePickerController 实例的 MediaTypes 属性设置为仅包含 public.movie 媒体类型。清单 10-12 显示了以这种方式设置选择器。

### 清单 10-12：使用图像选择器选择视频

```
if (HasVideoSupport())
{
    UIImagePickerController picker = new UIImagePickerController();
    picker.SourceType = UIImagePickerControllerSourceType.PhotoLibrary;
    picker.MediaTypes = new []{"public.movie"};
    picker.Delegate = new MyImagePickerDelegate(this);
    this.PresentModalViewController(picker, true);
}
else
{
    using (var alert = new UIAlertView("Whoops", "No video support found",
        null, "Ok!", null))
    {
        alert.Show();
    }
}
...
bool HasVideoSupport()
{
    var cameraType = UIImagePickerControllerSourceType.Camera;
    var cameraSupport =
        UIImagePickerController.IsSourceTypeAvailable(cameraType);
    return (!cameraSupport) ? false :
        UIImagePickerController.AvailableMediaTypes(cameraType)
        .Contains("public.movie");
}
```

显示选择器时，请注意你只能看到视频，因为它们是你可以选择的唯一媒体类型。图 10-17 显示了如何显示仅限视频的选择器。

选择视频时，它使用与图像选择器相同的回调：FinishedPickingMedia。NSDictionary 被填充了两个键：UIImagePickerControllerMediaURL 和 UIImagePickerControllerMediaType。媒体 URL 包含一个指向所选视频临时位置的 NSUrl 对象。这就是你可以处理视频的地方——要么将其移动到 Documents 目录，要么以其他方式使用它。临时视频存储在应用程序的 tmp 目录中，并由操作系统在其认为合适的时间清理。

![](img/8f0825854326e68f873b72966000c7ec_248_0.png)

### 图 10-17

## 录制视频

使用 iPhone 录制视频与使用 iPhone 拍照非常相似。从前面的示例中，你只需将源类型设置为相机，而不是默认的照片库，即可开始录制视频而不是拍照。当然，这假设你已经使用 AvailableMediaTypes 方法检查过设备可以录制视频。请注意，相机控件会发生变化，以反映你正在录制视频而不是拍照。你可以选择通过将 ShowsCameraControls 设置为 false 来隐藏相机控件；但是，在撰写本文时，没有不使用默认相机控件以编程方式录制视频的方法。清单 10-13 是设置 UIImagePickerController 以录制视频的示例。图 10-18 显示了视频录制屏幕。

