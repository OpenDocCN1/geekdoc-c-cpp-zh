
## 其他常见的 Info.plist 键

这里列出了一些你可能会在属性列表中指定的其他常见键，以及关于它们功能的描述：

-   `UIFileSharingEnabled` (Boolean，默认关闭)——允许用户从 iTunes 访问你的应用的 Documents 文件夹内容。该文件夹出现在你的应用沙盒的顶级目录中。
-   `UIAppFonts` (数组，包含扩展名的字体名称字符串)——指定你在 bundle 中提供的自定义 TTF 字体。添加后，你可以使用标准的 `UIFont` 调用访问它们。
-   `UIApplicationExitsOnSuspend` (Boolean，默认关闭)——允许当用户点击 Home 按钮时，你的应用终止而不是转入后台。启用此属性后，iOS 将终止应用并将其从内存中清除。
-   `UIRequiresPersistentWiFi` (Boolean，默认关闭)——指示 iOS 在应用活动期间保持 Wi-Fi 连接。
-   `UIStatusBarHidden` (Boolean，默认关闭)——如果启用，应用启动时会隐藏状态栏。
-   `UIStatusBarStyle` (字符串，默认为 `UIStatusBarStyleDefault`)——指定应用启动时状态栏的样式。

## 食谱：检查设备接近度和电池状态

`UIDevice` 类提供了一系列 API，使你可以跟踪设备特性，包括电池和接近传感器的状态。食谱 14-1 展示了如何启用和查询对这两种技术的监控。两者都通过通知的形式提供更新，你可以订阅这些通知，以便你的应用程序能获知重要的状态变化。

## 启用和禁用接近传感器

目前，接近功能是 iPhone 特有的特性。iPod touch 和 iPad 不提供接近传感器。除非你有迫切的原因将 iPhone 贴在身体部位上（或反之），否则使用接近传感器几乎没有什么实际用途。

当接近功能启用时，它有一个主要任务：检测其正前方是否有大物体。如果有，它会关闭屏幕并发送一个通用通知。移开遮挡的物体后，屏幕会重新打开。这可以防止你在通话时误触按钮或用耳朵拨号。一些设计不佳的保护壳可能会使 iPhone 的接近传感器无法正常工作。

Siri 使用了接近功能。当你将手机举到耳边时，它会记录你的查询并发送以进行解释。Siri 的语音界面操作不依赖于可视化 GUI。

食谱 14-1 展示了如何在 iPhone 上使用接近感知。其代码使用 UIDevice 类来切换接近监控，并订阅 UIDeviceProximityStateDidChangeNotification 以捕获状态变化。这两种状态分别是开启和关闭。当 UIDevice 的 proximityState 属性返回 YES 时，表示接近传感器已被激活。

## 监控电池状态

你可以通过编程方式跟踪电池和充电状态。API 使你可以知道电池的充电程度，以及设备是否连接到充电源。电池等级是一个浮点值，范围在 1.0（充满电）和 0.0（完全没电）之间。它提供一个大致的放电水平，你可以用它来在执行给设备带来异常负担的操作之前进行查询。

例如，你可能想提醒用户避免执行大量的数学运算，并建议用户将设备连接到电源。你通过此 UIDevice 调用获取电池等级，返回的值以 5% 的增量递增：

```
NSLog(@"Battery level: %0.2f%@",
      [UIDevice currentDevice].batteryLevel * 100);
```

充电状态有四种可能的值。设备可能正在充电（即连接到电源源）、已充满、未插电源，或者是一个通用的“未知”。使用 UIDevice 的 batteryState 属性来恢复状态：

```
NSArray *stateArray = @[
    @"Battery state is unknown",
    @"Battery is not plugged into a charging source",
    @"Battery is charging",
    @"Battery state is full"];
```

```
NSLog(@"Battery state: %@",
      stateArray[[UIDevice currentDevice].batteryState]);
```

不要将这些选项视为持久状态。相反，将其视为对设备当前实际发生情况的一瞬反映。它们不是标志。它们不会通过 OR 操作组合成一个通用的电池描述。相反，这些值反映的是最近的状态变化。

你可以通过响应电池状态发生变化的通知轻松监控状态变化。这样，你可以捕获瞬时事件，例如电池最终完全充满、用户插入电源进行充电，以及用户断开该电源的时刻。

要开始监控，将 batteryMonitorEnabled 属性设置为 YES。在监控期间，UIDevice 类会在电池状态或等级变化时生成通知。食谱 14-1 订阅了这两个通知。请注意，你也可以直接检查这些值，而无需等待通知。Apple 没有保证等级变化更新的频率，但正如你通过测试此食谱所发现的那样，它们以相当规律的频率到达。

## 食谱 14-1 监控接近度和电池

```
// View the current battery level and state
// (void)peekAtBatteryState
{
    NSArray *stateArray = @[@"Battery state is unknown",
                            @"Battery is not plugged into a charging source",
                            @"Battery is charging",
                            @"Battery state is full"];    
    
    NSString *status = [NSString stringWithFormat:
                        @"Battery state: %@, Battery level: %0.2f%%.",
                        stateArray[[UIDevice currentDevice].batteryState],
                        [UIDevice currentDevice].batteryLevel * 100];
    
    NSLog(@"%@", status);
}
```

```
// Show whether proximity is being monitored
// (void)updateTitle
{
    self.title = [NSString stringWithFormat:@"Proximity %@",
                  [UIDevice currentDevice].proximityMonitoringEnabled ? @"On" : @"Off"];
}
```

```
// Toggle proximity monitoring off and on
// (void)toggle:(id)sender
{
    // Determine the current proximity monitoring and toggle it
    BOOL isEnabled = [UIDevice currentDevice].proximityMonitoringEnabled;
    [UIDevice currentDevice].proximityMonitoringEnabled = !isEnabled;
    [self updateTitle];
}
```

```
-(void)loadView
{
    self.view = [[UIView alloc] init];
    
    // Enable toggling and initialize title
    self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Toggle", selector(toggle:));
    [self updateTitle];
}
```

```
// Add proximity state checker
[NSNotificationCenter defaultCenter]
    addObserverForName:UIDeviceProximityStateDidChangeNotification
    object:nil queue:[NSOperationQueue mainQueue])
    usingBlock: ^(NSNotification *notification) {
    // Sensor has triggered either on or off
    NSLog(@"The proximity sensor %@", 
        [UIDevice currentDevice].proximityState ?
        @"will now blank the screen" : @"will now restore the screen"]);
};

// Enable battery monitoring
[[UIDevice currentDevice] setBatteryMonitoringEnabled:YES];

// Add observers for battery state and level changes
[[NSNotificationCenter defaultCenter]
    addObserverForName:UIDeviceBatteryStateDidChangeNotification
    object:nil queue:[NSOperationQueue mainQueue]
    usingBlock: ^(NSNotification *notification) {
        // State has changed
        NSLog(@"Battery State changed");
        [self peekAtBatteryState];
    }];

[[NSNotificationCenter defaultCenter]
    addObserverForName:UIDeviceBatteryLevelDidChangeNotification
    object:nil queue:[NSOperationQueue mainQueue]
    usingBlock: ^(NSNotification *notification) {
        // Level has changed
        NSLog(@"Battery Level changed");
        [self peekAtBatteryState];
    }];
```

## 获取此食谱的代码

要找到此食谱的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并前往第 14 章的文件夹。

## 检测 Retina 支持

近年来，除了少数低端设备外，Apple 已将所有设备转换为 Retina 显示屏。根据 Apple 的说法，Retina 显示屏的像素密度足够高，以至于人眼无法分辨单个像素。搭载高分辨率艺术资源的应用利用了这种改进的显示质量。

UIScreen 类提供了一种简单的方法，用于检查当前设备是否提供内置的 Retina 显示屏。检查 screen.scale 属性，它提供了将逻辑坐标空间中的点（每点大约 1/160 英寸）转换到设备坐标的系数

