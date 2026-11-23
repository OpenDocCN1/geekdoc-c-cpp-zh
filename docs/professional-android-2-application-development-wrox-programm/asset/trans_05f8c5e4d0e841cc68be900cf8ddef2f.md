

实现这些方法时，请注意以下几点：

- 所有异常都将保留在实现进程内部；它们不会传播到调用应用程序。

- 所有 IPC 调用都是同步的。如果你知道该过程可能很耗时，你应该考虑将同步调用封装在异步包装器中，或者将接收方的处理移至后台线程。

实现功能后，你需要将此接口公开给客户端应用程序。通过在 Service 实现中重写 onBind 方法来公开支持 IPC 的 Service 接口，以返回接口的实例。

清单 15-10 演示了 EarthquakeService 的 onBind 实现。

**清单 15-10: 向 Service 客户端公开 AIDL 接口实现**

```java
@Override
public IBinder onBind(Intent intent) {
    return myEarthquakeServiceStub;
}
```

要在 Activity 中使用 IPC 服务，必须按清单 15-11 所示将其绑定，该清单摘自 Earthquake Activity。

**清单 15-11: 使用 IPC 服务方法**

```java
IEarthquakeService earthquakeService = null;
private void bindService() {
    bindService(new Intent(IEarthquakeService.class.getName()),
            serviceConnection, Context.BIND_AUTO_CREATE);
}
private ServiceConnection serviceConnection = new ServiceConnection() {
    public void onServiceConnected(ComponentName className,
            IBinder service) {
        earthquakeService = IEarthquakeService.Stub.asInterface(service);
    }
    public void onServiceDisconnected(ComponentName className) {
        earthquakeService = null;
    }
};
```

## 使用互联网服务

软件即服务（SaaS）或云计算正变得越来越流行，因为公司试图降低与已部署软件的安装、升级和维护相关的成本开销。其结果是一系列丰富的互联网服务，你可以利用这些服务构建轻量级移动应用程序，为在线服务增加来自移动设备的个性化体验。

使用中间层来减轻客户端负载的想法并不新鲜，幸运的是，有许多基于互联网的选项可以为你的应用程序提供所需的服务级别。

可用的互联网服务数量庞大，无法在此一一列举（更不用说详细了解它们了），但下面的列表展示了当前可用的一些更成熟、更有趣的互联网服务。

- **Google 的 gData 服务**  除了原生 Google 应用程序外，Google 还提供 Web API，用于访问其日历、电子表格、Blogger 和 Picasaweb 平台。这些 API 共同使用 Google 标准化的 gData 框架，这是一种读/写 XML 数据通信形式。

- **Yahoo! Pipes**  Yahoo! Pipes 提供一种基于 Web 的图形化 XML 源操作方法。使用管道，你可以过滤、聚合、分析并以其他方式操作 XML 源，并以多种格式输出，供你的应用程序使用。

- **Google App Engine**  使用 Google App Engine，你可以创建云托管的 Web 服务，将复杂的处理从移动客户端转移出去。这样做可以减轻系统资源的负载，但代价是依赖互联网连接。

- **Amazon Web Services**  Amazon 提供一系列基于云的服务，包括用于访问其图书、CD 和 DVD 媒体数据库的丰富 API。Amazon 还提供分布式存储解决方案（S3）和弹性计算云（EC2）。

## 构建丰富的用户界面

近年来，移动电话用户界面有了巨大的改善，这在很大程度上要归功于 iPhone 对移动 UI 的创新方法。

在本节中，你将学习如何使用更高级的 UI 视觉效果，例如着色器、半透明、动画、多点触控触摸屏和 OpenGL，为你的 Activity 和 View 增添一层精致感。

### 使用动画

在第 3 章中，你学习了如何将动画定义为外部资源。现在，你有机会将它们应用起来。

Android 提供两种动画：

- **逐帧动画**  传统的基于单元格的动画，每帧显示不同的 Drawable。逐帧动画在 View 中显示，使用其 Canvas 作为投影屏幕。

- **补间动画**  补间动画应用于 View，让你定义一系列位置、大小、旋转和不透明度的变化，从而对 View 内容进行动画处理。

> 两种动画类型都仅限于应用它们的 View 的原始边界。超出 View 原始边界的旋转、平移和缩放转换会导致内容被裁剪。

#### 补间动画简介

补间动画以极低的资源成本，为用户提供深度、运动或反馈的简单方式。

使用动画应用一组方向、缩放、位置和不透明度的变化，比手动重绘 Canvas 以实现类似效果要少得多的资源消耗，更不用说实现起来也简单得多。

补间动画通常用于：

- 在 Activity 之间过渡。
- 在 Activity 内部的布局之间过渡。
- 在同一 View 中显示的不同内容之间过渡。
- 提供用户反馈，例如：
  - 指示进度。
  - "摇晃"输入框以指示数据输入不正确或无效。

#### 创建补间动画

补间动画使用 Animation 类创建。下面的列表说明了可用的动画类型。

- AlphaAnimation 让你对 View 的透明度（不透明度或 Alpha 混合）的变化进行动画处理。
- RotateAnimation 让你在 XY 平面上旋转所选 View 画布。
- ScaleAnimation 允许你放大或缩小所选 View。
- TranslateAnimation 让你在屏幕上移动所选 View（尽管它只会在其原始边界内绘制）。

Android 提供 AnimationSet 类来分组和配置要作为一组运行的动画。你可以定义集合中每个动画的开始时间和持续时间，以控制动画序列的时序和顺序。

> 为每个子动画设置起始偏移量和持续时间非常重要，否则它们将同时开始和完成。

清单 15-12 和 15-13 演示了如何在代码中或作为外部资源创建相同的动画序列。

### 清单 15-12: 在代码中创建补间动画

```java
// Create the AnimationSet
AnimationSet myAnimation = new AnimationSet(true);

// Create a rotate animation.
RotateAnimation rotate = new RotateAnimation(0, 360,
        RotateAnimation.RELATIVE_TO_SELF, 0.5f,
        RotateAnimation.RELATIVE_TO_SELF, 0.5f);
rotate.setFillAfter(true);
rotate.setDuration(1000);
rotate.setDuration(1000);

// Create a scale animation
ScaleAnimation scale = new ScaleAnimation(1, 0,
        1, 0,
        ScaleAnimation.RELATIVE_TO_SELF,
        0.5f,
        ScaleAnimation.RELATIVE_TO_SELF,
        0.5f);

scale.setFillAfter(true);
scale.setDuration(500);
scale.setStartOffset(500);

// Create an alpha animation
AlphaAnimation alpha = new AlphaAnimation(1, 0);
scale.setFillAfter(true);
scale.setDuration(500);
scale.setStartOffset(500);

// Add each animation to the set
myAnimation.addAnimation(rotate);
myAnimation.addAnimation(scale);
myAnimation.addAnimation(alpha);
```

上面清单 15-12 中的代码片段实现了与下面清单 15-13 中的 XML 片段所示相同的动画序列。

### 清单 15-13: 在 XML 中定义补间动画

```xml
<?xml version="1.0" encoding="utf-8"?>
<set
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:shareInterpolator="true">
    <rotate
        android:fromDegrees="0"
        android:toDegrees="360"
        android:pivotX="50%"
        android:pivotY="50%"
        android:startOffset="0"
        android:duration="1000" />
    <scale
        android:fromXScale="1.0"
        android:toXScale="0.0"
        android:fromYScale="1.0"
        android:toYScale="1.0"
        android:pivotX="50%"
```

