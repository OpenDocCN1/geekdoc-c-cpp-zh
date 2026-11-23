
用于加载到默认页面的参数，或应用因轻触而加载时要加载的页面的相对链接。

```csharp
void PushChannel_ShellToastNotificationReceived(object sender, NotificationEventArgs e)
{
    StringBuilder message = new StringBuilder();
    string relativeUri = string.Empty;

    message.AppendFormat("Received Toast {0}\n", DateTime.Now.ToShortTimeString());

    // Parse out the information that was part of the message.
    foreach (string key in e.Collection.Keys)
    {
        message.AppendFormat("{0}: {1}\n", key, e.Collection[key]);

        if (string.Compare(
            key,
            "wp:Param",
            System.Globalization.CultureInfo.InvariantCulture,
            System.Globalization.CompareOptions.IgnoreCase) == 0)
        {
            relativeUri = e.Collection[key];
        }
    }

    Dispatcher.BeginInvoke(() => MessageBox.Show(message.ToString()));
}
```

第二种也是更复杂的通知是磁贴通知。使用磁贴通知，你可以更新应用磁贴内容。你发布的XML数据包含用于磁贴正面标题、磁贴正面背景图片、徽章计数、磁贴背面标题、磁贴背面背景图片以及磁贴背面内容字符串的字段。

> 磁贴背景图片必须是本地资源URI。徽章计数不能超过99。

第三种也是最面向开发者的通知类型是原始通知。使用原始通知类型，你可以将数据直接传递给应用。如果应用未运行，则不会传送。

```csharp
void PushChannel_HttpNotificationReceived(object sender, HttpNotificationEventArgs e)
{
    string message;

    using (System.IO.StreamReader reader =
        new System.IO.StreamReader(e.Notification.Body))
    {
        message = reader.ReadToEnd();
    }

    Dispatcher.BeginInvoke(() =>
    {
        MessageBox.Show(String.Format("Received Notification {0}:\n{1}",
            DateTime.Now.ToShortTimeString(), message));
    });
}
```

## GPS

Windows Phone 7内置了利用设备地理位置传感器的功能。使用System.Device.Location命名空间并跟踪GeoCoordinateWatcher的PositionChanged事件，会在应用栏中添加一个按钮，用于告知设备与我们当地滚球队（Lansing Derby Vixens）的距离。

Windows Phone模拟器提供了一个出色的界面，用于在开发和调试应用时模拟GPS位置变化，如图8-20所示。

```csharp
GeoCoordinate DerbyVixensLocation = new GeoCoordinate(42.7337, -84.5469);
GeoCoordinateWatcher _GeoCoordinateWatcher;

private void DistanceToVixens()
{
    try
    {
        _GeoCoordinateWatcher =
            new GeoCoordinateWatcher(GeoPositionAccuracy.High)
            {
                MovementThreshold = 10 /* 10 meters. */
            };
        _GeoCoordinateWatcher.PositionChanged +=
            GeoCoordinateWatcherPositionChanged;
        _GeoCoordinateWatcher.Start();
    }
    catch
    {
    }
}

private void GeoCoordinateWatcherPositionChanged(object sender,
    GeoPositionChangedEventArgs<GeoCoordinate> e)
{
    _GeoCoordinateWatcher.PositionChanged -=
        GeoCoordinateWatcherPositionChanged;

    GeoCoordinate current =
        new GeoCoordinate(e.Position.Location.Latitude, e.Position.Location.Longitude);
    var metersFromVixens = current.GetDistanceTo(DerbyVixensLocation);
    MessageBox.Show(String.Format("{0:0.00} meters from the Lansing Derby Vixens",
        metersFromVixens));
    _GeoCoordinateWatcher.Stop();
    _GeoCoordinateWatcher.Dispose();
    _GeoCoordinateWatcher = null;
}
```

![](img/a2ee65fa12dec630c30eee1873b57f84_279_0.png)

图8-20：位置窗格

## 加速度计

除了GPS，Windows Phone 7设备还配备了加速度计。模拟器提供了一个3D界面，用于模拟加速度计变化事件，如图8-21所示。

你可以通过捕获加速度计上的ReadingChanged事件来跟踪设备的移动。但是，如果你想根据事件显示任何特殊内容，则需要有一个委托来回调到UI线程。如果应用可以访问UI线程，ReadingChanged事件处理程序将调用委托函数；否则，它将在UI线程上分发事件。你还必须确保在捕获完这些数据后停止加速度计，以保持电池寿命。

```csharp
private void LoadAccelerometer()
{
    acc = new Accelerometer();
    acc.ReadingChanged += OnAccelerometerReadingChanged;
    acc.Start();
}

delegate void AccelerometerUITextUpdateDelegate(TextBlock accText, string text);
void AccelerometerUITextUpdate(TextBlock accText, string text)
{
    accText.Text = text;
}

void OnAccelerometerReadingChanged(object sender,
    AccelerometerReadingEventArgs e)
{
    string accelOutput = String.Format("X:{0} \n Y:{1} \n Z:{2}",
        e.X, e.Y, e.Z);
    if (accText.CheckAccess())
    {
        AccelerometerUITextUpdate(accText, accelOutput);
    }
    else
    {
        accText.Dispatcher.BeginInvoke(
            new AccelerometerUITextUpdateDelegate(AccelerometerUITextUpdate),
            accText, accelOutput);
    }
}

private void AccelerometerDataComplete()
{
    acc.Stop();
}
```

![](img/a2ee65fa12dec630c30eee1873b57f84_280_0.png)

图8-21：加速度计窗格

## Web服务

Derby应用程序是利用Web数据为应用增加价值的示例。如果你不想成为向用户公开的所有数据的中央存储库，则可以利用其他供应商提供的现有Web服务。

截至2011年春季，Windows Azure Marketplace拥有超过16类免费和高级数据集，你可以使用这些数据集，内容涵盖从房地产和抵押贷款信息、联合国人口统计数据到世界银行指标等。该数据市场可在 https://datamarket.azure.com/ 使用。

## 摘要

尽管作为该领域的新进入者，Windows Phone 7平台一直在努力实现智能手机用户期望的所有功能，同时不放弃Metro设计理念。希望你现在对Windows Phone 7工具感到自如，并且在进行UI和后端开发时，能看出iOS、Android和Windows Phone 7之间的相似之处。本章介绍了使用传感器、实施Metro特定设计模式（例如磁贴）、调用Web服务，以及将应用提交到Marketplace审批的过程。

本章还介绍了开发Windows Phone 7应用所需的工具。它介绍了这些应用中常见的UI设计模式，并讨论了如何使用.NET Framework和现有Web服务构建演示应用。你学习了如何利用设备上的传感器，以及框架特定的脱机存储实现。最后，你学习了如何获取开发者帐户以及如何准备分发应用。

## BlackBerry入门

### 本章内容？

- BlackBerry的历史
- 搭建BlackBerry开发环境
- 使用BlackBerry for Java创建移动应用
- 使用Web Works创建移动应用
- 实现Derby应用

与本书中的其他章节一样，我们并不打算让你在读完这一章后成为BlackBerry开发专家；我们只是希望为你提供开发BlackBerry应用所需的工具知识。在本书讨论的其他平台中，BlackBerry是最古老的，但不一定是最成熟的。在过去几年中，BlackBerry一直在努力保持其在移动设备领域的主导地位，在此过程中改变了可用于创建应用的硬件和开发平台。这导致了BlackBerry平台的碎片化，并给新移动开发者在研究创建原生BlackBerry应用时应使用哪些语言和工具方面带来了诸多困难。

由于平台的这种碎片化（以及你在阅读本章过程中将发现的其他一些问题），我们认为BlackBerry是开发移动应用最困难的平台。因此，本章的目标是帮助你了解如果必须创建BlackBerry应用，自己究竟在做什么。本章探讨了Research In Motion推荐的两种开发路径（Java和WebWorks），用于创建BlackBerry应用。
