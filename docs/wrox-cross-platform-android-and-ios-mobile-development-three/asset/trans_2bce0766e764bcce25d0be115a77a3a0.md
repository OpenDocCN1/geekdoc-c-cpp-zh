

```
LISTING 10-6 (continued)
null, "Ok!", null))
{
    alert.Show();
}
}
```

图 10-3 显示此代码在模拟器上运行的情况，其中未找到相机。
图 10-4 显示相同的代码在实际设备上运行，其中将显示带有相机的图像选择器。

## 编辑图像

图像选择器提供简单功能，允许用户在选取图像后对其进行裁剪和编辑。图像可以是预先存在的图像，也可以是从相机拍摄的图像。一个矩形形状会放置在图像选择器中选定的图像上方，并提供裁剪图像的裁切点。尽管用户可以裁剪其选定的图像，但原始图像也会被保留，以便你按需进行操作。

要允许用户裁剪和编辑他们的照片，你需要将 AllowsEditing 属性设置为 true。还有一个 AllowsImageEditing 属性；但是，自添加编辑和裁剪视频的功能以来，该属性已被 AllowsEditing 属性取代。编辑和裁剪视频将在本章后面的“视频”部分进一步讨论。

与清单 10-5 类似，你使用 info 字典和键来从新编辑图像的 info 字典中获取图像引用以及编辑矩形形状的大小。添加到字典中的两个额外键是 UIImagePickerControllerEditedImage 和 UIImagePickerControllerCropRect。尽管提供了编辑后的图像，原始图像对象也可用。这允许你在需要时手动更新或存储原始图像。API 提供的实际编辑功能相当有限，但为裁剪和编辑提供了简单功能。图 10-5 显示允许编辑时的矩形。

![](img/8f0825854326e68f873b72966000c7ec_239_0.png)

![](img/8f0825854326e68f873b72966000c7ec_239_1.png)

![](img/8f0825854326e68f873b72966000c7ec_239_2.png)

## 自定义相机

在设备上使用相机时，在自定义相机外观和工作方式方面，你有几种不同的选择。本节解释了使用相机时可以进行哪些自定义。

你可以使用相机自定义的内容之一是默认在屏幕上显示的相机“控件”。这些控件与 iPhone 相机应用程序中使用的相同默认控件。大多数时候，默认控件就足够了，但你也可以覆盖这些控件并构建自己的界面。属性 ShowsCameraControls 可以选择性地设置为 false，以便控件不可见。

一旦控件不在屏幕上，请注意你无法拍照。要拍照，你需要在相机视图上覆盖一个或两个控件，以便引发可在其中以编程方式拍照的事件。CameraOverlayView 允许你提供一个视图以覆盖在相机视图之上。对于此示例，你使用清单 10-7 中显示的自定义视图。

```
LISTING 10-7: Overlaying a view in while using the camera

var cameraType = UIImagePickerControllerSourceType.Camera;
picker = new UIImagePickerController();
picker.SourceType = cameraType;
picker.ShowsCameraControls = false;
picker.CameraOverlayView = new MyOverlayView(this);
picker.Delegate = new MyImagePickerDelegate(this);
this.PresentModalViewController(picker, true);

...

public class MyOverlayView : UIView
{
    public MyOverlayView (MainViewController mvc)
    {
        this.Frame = new RectangleF(0f, 0f, 320f, 480f);
        UIButton button = UIButton.FromType(UIButtonType.RoundedRect);
        button.SetTitle("Take a Photo", UIControlState.Normal);
        button.Frame = new RectangleF(0f, 420f, 320f, 40f);
        button.TouchUpInside += delegate(object sender, EventArgs e) {
            mvc.picker.TakePicture();
            Console.WriteLine ("Took a picture!");
        });
        this.AddSubview(button);
    }
}
```

清单 10-7 使用从 UIView 基类继承的简单自定义视图。要将自定义视图设置为相机覆盖层，你创建覆盖视图的新实例并将其传递给 CameraOverlayView 属性。在构造函数中，你传入正在使用选择器控件的视图。这允许你调用当前控制器并使用 TakePicture 方法以编程方式拍照。这在清单 10-7 的粗体行中显示。图 10-6 显示覆盖的按钮图像。

UIImagePickerController 还提供 CameraViewTransform 属性。这允许你使用 CGAffineTransform 方法（例如 MakeScale 和 MakeRotate）传入变换。你可能已经注意到，移除相机控件会在屏幕底部留下一个黑条。这是因为相机与屏幕的宽高比不同。你可以选择使用 CameraViewTransform 属性缩放相机视图，以便相机适应整个屏幕，使用以下代码片段中的代码。但是，这可能会轻微歪曲图像。MakeScale 方法的第一个参数是缩放 x 坐标的比例，第二个参数是缩放 y 坐标的比例。要使相机填满屏幕，你只需按 1.13 的比例缩放 y 坐标。

```
picker.CameraViewTransform = CGAffineTransform.MakeScale(1f, 1.13f);
```

使用此变换的结果如图 10-7 所示。

![](img/8f0825854326e68f873b72966000c7ec_241_0.png)

![](img/8f0825854326e68f873b72966000c7ec_241_1.png)

## 将图像保存到照片相册

要将图像保存到你的图片库中，你首先需要实例化一个新的 UIImage 对象。在 UIImage 类中有一个名为 SaveToPhotosAlbum 的方法。照片相册有一个特殊文件夹，专门用于保存从外部来源（例如 Safari 或通过应用程序）保存的图像，而不是从内置相机拍摄的图像。

SaveToPhotosAlbum 方法接受一个委托，以便在保存图像时出错时返回保存的图像或 NSError 对象。你可以检查 NSError 是否为 null；如果是，则表示图像已成功保存。清单 10-8 演示了如何将项目中的静态文件保存到照片相册。

> 请确保图像已包含在项目中，并且其生成操作设置为 Content。

图 10-8 显示没有任何照片的图像选择器。使用清单 10-8 中的代码保存照片后，你可以看到图 10-9 显示了带有新添加照片的相同图像选择器。

![](img/8f0825854326e68f873b72966000c7ec_242_0.png)

![](img/8f0825854326e68f873b72966000c7ec_242_1.png)

```
LISTING 10-8: Saving an image to the photo album

UIImage imageFile = UIImage.FromFile("image.png");
imageFile.SaveToPhotosAlbum(delegate (UIImage image, NSError error) {
    Console.WriteLine ("Saved to photo album");
});
```

## 视频

### 播放视频

iPhone SDK 提供了一个简单的控制器，用于在应用程序中播放视频。MPMoviePlayerController 类隐藏在 MonoTouch.MediaPlayer 命名空间中，提供播放电影、准备播放电影和停止电影的功能。清单 10-9 演示了如何开始播放视频。第一行显示实例化一个新的电影播放器对象，并在构造函数中传递视频内容文件路径，第二行只需调用 Play 方法，该方法显示电影播放器并开始播放视频。

### 清单 10-9：从文件播放视频

```
var player = new MPMoviePlayerController(NSURL.FromFilename("video.mp4"));
player.Play();
```

如果你更愿意使用外部视频并逐步下载视频，而不是直接从设备播放，则使用 NSUrl 方法 FromString 而不是 FromFilename，并传入视频的 URL 位置。当然，你需要将 URL 字符串替换为你自己的外部视频。

```
var videoUrl = NSUrl.FromString("http://example.com/video.mp4");
var player = new MPMoviePlayerController(videoUrl);
player.Play();
```

你可能已经注意到，在视频开始播放之前有一段短暂的缓冲期。这称为预加载。你可以在视频播放器上设置通知，当视频预加载完成时会发送一条消息，以便你先显示加载屏幕，然后在预加载完成时显示视频。你还可以使用通知，在视频播放完毕以及用户更改了视频缩放时获取发送的消息。

你使用 NSNotificationCenter 类的 DefaultCenter 属性来添加观察者，以便在发生通知时触发你的消息。你可以将观察者视为一种通过字符串创建这些事件来为某些操作添加事件的方式，而不是使用你可能在 C# 中习惯的强类型事件。对于此示例，你只需使用通知 MPMoviePlayerContentPreloadDidFinishNotification 和 MPMoviePlayerPlaybackDidFinishNotification。另一个通知名为 MPMoviePlayerScalingModeDidChangeNotification。你可以添加两个 NSObject 类型的类变量，它们可以是你的预加载和播放完成观察者。使用 AddObserver 方法，你为每个观察者传入一个操作方法，该方法在调用通知时运行。你可以使用 Lambda 表达式将此代码内联。当预加载通知触发时，你只需开始播放视频，因此在 MPMoviePlayerController 上调用 Play；当播放通知触发时，你希望移除观察者并清理电影播放器实例。你可以使用活动指示器，确保用户在应用程序启动时知道你正在预加载视频。清单 10-10 显示了实现此功能的示例代码。同样，你需要确保将第八行中的 URL 更改为指向你选择的外部视频。

### 清单 10-10：使用电影播放器观察者

```
MPMoviePlayerController moviePlayer;
NSObject didFinishPreload, didFinishPlayback;

public override void ViewDidLoad()
{
```

