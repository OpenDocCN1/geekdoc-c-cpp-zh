

delegate(object sender, UIAccelerometerEventArgs e) {
    double Threshold = 1.5;
    double magnitude;
    UIAcceleration acc = e.Acceleration;
    magnitude = Math.Sqrt(Math.Pow(acc.X, 2) + Math.Pow(acc.Y, 2) +
        Math.Pow(acc.Z, 2));
    if (magnitude > Threshold) {
        if (PreviousRun == false)
        {
        // Show the imageViewPicker & Start the Animation
        imageViewPicker.Hidden = false;
        imageViewPicker.StartAnimating ();
        PreviousRun = true;
        }
    }
    else{
        if (PreviousRun == true ){
        System.Threading.Thread.Sleep(150);
        // Hide the imageViewPicker & Stop the Animation
        imageViewPicker.Hidden = true;
        imageViewPicker.StopAnimating ();
        // Get a random number
        int r = new Random(pickerChoices.RowsInComponent(0));
        // Lets select our random index and set the animation
        // to true so that it looks "cool" :
        pickerChoices.Select(n,0,true);
        PreviousRun = false;
        }
    }
};

在下载的 UrbanSpoon.Main.cs 文件中找到

代码中需要注意的几点包括：

- 使用阈值来衡量加速度的幅度。通过设置该值，可以忽略 iPhone 的小幅度移动。

- 有一个名为 PreviousRun 的布尔值。它用于确定加速度调用的最后状态。如果没有它，iPhone 的最轻微移动都会触发加速度事件，这会导致显示不同的值。

- 当前运行的线程会休眠几毫秒。通过让 UI 线程短暂休眠，在用户停止摇晃 iPhone 后，UIAccelerometer 看起来会旋转一小段时间。

![](img/8b5a616556444d23bb432b7d662a9d57_224_0.png)

图 9-2

图 9-2 显示了旋转的 UIPicker。

> UIPicker 旋转示例最初由 Martin Bowling 开始。随后对代码进行了修改，以提供加速度计支持。

## 确定设备方向

在编写桌面应用程序时，很少有屏幕以任何可感知方式旋转或移动的情况。移动设备并非如此，它具有多种方向。iPhone 的七个方向（六个加 Unknown）如下：

- Unknown：设备方向未知。

- Portrait：设备方向为竖屏模式。设备垂直握持，主页按钮在底部。

- PortraitUpsideDown：设备方向为竖屏模式。设备倒置握持，主页按钮在设备顶部。

- LandscapeLeft：设备处于横屏模式。设备垂直握持，主页按钮在设备右侧。

- LandscapeRight：设备处于横屏模式。设备垂直握持，主页按钮在设备左侧。

- FaceUp：设备屏幕朝上，并与地面平行。

- FaceDown：设备屏幕朝下，并与地面平行。

## 开始通知

获取设备方向信息的第一步是打开设备通知。您可以通过调用以下方法实现：

```
UIDevice.CurrentDevice.BeginGeneratingDeviceOrientationNotifications();
```

调用此方法后，方向通知信息将可供调用应用使用。除了打开此信息外，在不需要时关闭通知也很重要。您可以通过调用以下方法实现：

```
UIDevice.CurrentDevice.EndGeneratingDeviceOrientationNotifications();
```

> 设备方向通知在通知启动后不是立即可用，而是在很短的延迟后可用。
> BeginGeneratingDeviceOrientationNotifications() 与启动通知不同步。

## 确定静态设备方向

虽然这不是最常见的场景，但开发者有时需要获取设备方向。先学习静态情况，再学习动态情况，会更简单。获取设备方向有两个步骤。第一步是确定方向通知是否已打开。如果方向未打开，则返回 Unknown 值。请参见清单 9-3。

## 清单 9-3：确定设备方向

```
void HandleOrientationTouchUpInside (object sender, EventArgs e)
{
    if ( UIDevice.CurrentDevice.GeneratesDeviceOrientationNotifications == true )
    {
        OrientationLabel.Text = UIDevice.CurrentDevice.
            GeneratesDeviceOrientationNotifications.ToString() +
            ": " + UIDevice.CurrentDevice.Orientation.ToString();
    }
}
```

在下载的 DeviceSupportMain.cs 文件中找到

一旦确定设备方向通知已打开，就会获取当前设备方向。在此示例中，它会显示给用户。

## 确定基于事件的方向

更有趣的情况是设备方向变更通知已打开。一旦方向变更通知打开，应用程序就可以通过 UIDeviceOrientationDidChangeNotification 监控事件。请参见清单 9-4。

## 清单 9-4：处理方向变更通知

```
NSNotificationCenter.DefaultCenter.
    AddObserver ( "UIDeviceOrientationDidChangeNotification",
    delegate (
        OrientationLabel.Text =
        UIDevice.CurrentDevice.Orientation.ToString(); ));
```

在下载的 DeviceSupportMain.cs 文件中找到

在这个简短的代码示例中，每当发生设备方向变化时，都会在标签上显示一条消息，以便将变化传达给用户。图 9-3 显示了基于事件的方向的输出。

此过程的下一步是在应用程序中实际对这种变化采取一些操作。当 iPhone 的方向发生变化时，应用程序可能需要进行相应调整。这是通过重写 ShouldAutorotateToInterfaceOrientation 方法并返回 true 来实现的。此方法在显示当前数据的视图控制器上被重写。

```
public override bool ShouldAutorotateToInterfaceOrientation
    (UIInterfaceOrientation toInterfaceOrientation)
{
    return(true);
}
```

![](img/8b5a616556444d23bb432b7d662a9d57_226_0.png)

此代码需要放置在视图控制器中。此代码指示视图控制器是否支持指定的方向。默认情况下，此方法对 Portrait 方向返回 true。如果应用程序需要支持其他方向，则应重写该方法。

## 读取近距离传感器

用户将 iPhone 视为 iPod、网页浏览器、应用设备，有时也是一部电话。对于软件开发人员来说，电话功能可能是 iPhone 中最不被重视的功能。iPhone 具有一个近距离传感器，iPhone OS 在用户将 iPhone 举到用户的汽车以打电话时使用它来关闭屏幕和显示。

当应用程序运行时，可能会出现需要执行相同类型操作的情况。iPhone 的近距离传感器通过 UIDevice 类向开发人员公开。可以在近距离传感器上设置通知，如清单 9-5 所示。

## 清单 9-5：读取近距离传感器

```
UIDevice.CurrentDevice.ProximityMonitoringEnabled = true;
NSNotificationCenter.DefaultCenter.AddObserver(
    "UIDeviceProximityStateDidChangeNotification",
    delegate (
    ProximityLabel.Text = UIDevice.CurrentDevice.ProximityState.ToString();
    ));
```

在下载的 DeviceSupport/Main.cs 文件中找到

并非所有 iPhone 都具备近距离传感器。要对其进行测试，以下代码将启用近距离传感器。

```
UIDevice.CurrentDevice.ProximityMonitoringEnabled = true;
if ( UIDevice.CurrentDevice.ProximityMonitoringEnabled == true ) {
    // Place code here.
    // This code will test for the proximity sensor.
    // If the code detects the proximity sensor, the
    // code within the if statement is executed.
}
```

启用近距离传感器后，如果 ProximityState 的值仍为 false，则设备上不具备近距离传感器。图 9-4 显示了近距离传感器在远离用户面部后的裁剪输出。

![](img/8b5a616556444d23bb432b7d662a9d57_227_0.png)

> ProximityState 返回一个布尔值。如果值为 true，则设备靠近用户的面部。如果 ProximityState 的值为 false，则设备不靠近用户的面部。

