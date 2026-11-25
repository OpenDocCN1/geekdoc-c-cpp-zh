

## 图形上下文

图形上下文表示绘制目标。它包含绘制参数以及绘制系统执行后续任何绘制命令所需的所有设备特定信息。图形上下文定义基本绘制属性，例如绘制时使用的颜色、裁剪区域、线宽和样式信息、字体信息、合成选项以及其他几项。

可以使用Quartz上下文创建函数，或使用Mac OS X框架或iOS中UIKit框架提供的高级函数来获取图形上下文。Quartz为各种Quartz图形上下文（包括位图和PDF）提供函数，可用于创建自定义内容。

本章将向你展示如何为各种绘制目标创建图形上下文。图形上下文在代码中由数据类型`CGContextRef`表示，这是一个不透明数据类型。获取图形上下文后，可以使用Quartz 2D函数向上下文绘制、对上下文执行操作（例如平移），并更改图形状态参数，如线宽和填充颜色。

### 在iOS中向视图图形上下文绘制

在iOS应用中向屏幕绘制时，需设置一个`UIView`对象并实现其`drawRect:`方法来执行绘制。当视图在屏幕上可见且其内容需要更新时，会调用视图的`drawRect:`方法。在调用自定义`drawRect:`方法之前，视图对象会自动配置其绘制环境，以便代码立即开始绘制。作为此配置的一部分，`UIView`对象会为当前绘制环境创建一个图形上下文（一个`CGContextRef`不透明类型）。你可以在`drawRect:`方法中通过调用UIKit函数`UIGraphicsGetCurrentContext`来获取此图形上下文。

UIKit中使用的默认坐标系与Quartz使用的坐标系不同。在UIKit中，原点位于左上角，正y值向下指向。`UIView`对象通过将原点平移到视图左上角并将y轴乘以-1进行反转，来修改Quartz图形上下文的CTM以匹配UIKit约定。有关修改后的坐标系及其对自有绘制代码影响的更多信息，请参阅“Quartz 2D 坐标”（第24页）。

`UIView`对象在 _iOS 视图编程指南_ 中有详细描述。

### 在Mac OS X中创建窗口图形上下文

在Mac OS X中绘制时，需要创建适合所使用框架的窗口图形上下文。Quartz 2D API本身不提供获取窗口图形上下文的函数。相反，你使用Cocoa框架来获取在Cocoa中创建的窗口的上下文。你可以使用以下代码行在Cocoa应用程序的drawRect:例程中获取Quartz图形上下文：

```
CGContextRef myContext = [[NSGraphicsContext currentContext] graphicsPort];
```

currentContext方法返回当前线程的NSGraphicsContext实例。graphicsPort方法返回接收器所表示的低级平台特定图形上下文，即Quartz图形上下文。（不要被方法名称混淆；它们是历史遗留名称。）有关更多信息，请参阅NSGraphics 类参考。

获取图形上下文后，可以在Cocoa应用程序中调用任何Quartz 2D绘制函数。还可以将Quartz 2D调用与Cocoa绘制调用混合使用。可以通过查看图2-1来了解Quartz 2D向Cocoa视图绘制的示例。该绘制包含两个重叠的矩形，一个是不透明的红色矩形，另一个是半透明的蓝色矩形。你将在“颜色和颜色空间”（第67页）中了解更多关于透明度的内容。控制能“看透”颜色的程度是Quartz 2D的标志性功能之一。

### 图2-1 包含Quartz绘制的Cocoa框架中的视图

![](img/27813df55b86de1947bd9777af9951a0_29_0.png)

要创建图2-1中的绘制，首先创建一个Cocoa应用程序Xcode项目。在Interface Builder中，将自定义视图拖到窗口并对其进行子类化。然后为子类化的视图编写实现，类似于清单2-1所示。在此示例中，子类化的视图名为MyQuartzView。视图的drawRect:方法包含所有Quartz绘制代码。每个带编号代码行的详细说明出现在清单之后。

> 注意：NSView 类的 drawRect: 方法会在每次需要绘制视图时自动调用。有关重写 drawRect: 方法的更多信息，请参阅 NSView 类参考。

### 清单2-1 向窗口图形上下文绘制

```
@implementation MyQuartzView

- (id)initWithFrame:(NSRect)frameRect
{
    self = [super initWithFrame:frameRect];
    return self;
}

- (void)drawRect:(NSRect)rect
{
    CGContextRef myContext = [[NSGraphicsContext
        currentContext] graphicsPort];    // 1

    // ************** Your drawing code here **************    // 2
    CGContextSetRGBFillColor (myContext, 1, 0, 0, 1);    // 3
    CGContextFillRect (myContext, CGRectMake (0, 0, 200, 100 ));    // 4
    CGContextSetRGBFillColor (myContext, 0, 0, 1, .5);    // 5
    CGContextFillRect (myContext, CGRectMake (0, 0, 100, 200));    // 6
}
@end
```

代码的作用如下：

- 1. 为视图获取图形上下文。
- 
- 2. 此处插入绘制代码。以下四行代码是使用Quartz 2D函数的示例。
- 
- 3. 设置完全不透明的红色填充颜色。有关颜色和alpha（用于设置不透明度）的信息，请参阅“颜色和颜色空间”（第67页）。
- 
- 4. 填充原点为(0,0)、宽度为200、高度为100的矩形。有关绘制矩形的信息，请参阅“路径”（第43页）。
- 
- 5. 设置半透明的蓝色填充颜色。
- 
- 6. 填充原点为(0,0)、宽度为100、高度为200的矩形。

### 创建PDF图形上下文

创建PDF图形上下文并向其绘制时，Quartz会将绘制记录为写入文件的一系列PDF绘制命令。你需要提供PDF输出位置和默认媒体框（指定页面边界的矩形）。图2-2显示了向PDF图形上下文绘制然后在预览中打开生成的PDF的结果。

### 图2-2 使用CGPDFContextCreateWithURL创建的PDF

![](img/27813df55b86de1947bd9777af9951a0_31_0.png)

Quartz 2D API提供两个用于创建PDF图形上下文的函数：

- CGPDFContextCreateWithURL，当你想要以Core Foundation URL指定PDF输出位置时使用此函数。清单2-2（第32页）展示了如何使用此函数创建PDF图形上下文。
- CGPDFContextCreate，当你想要将PDF输出发送到数据消费者时使用此函数。（有关更多信息，请参阅“Quartz 2D 中的数据管理”（第129页）。）清单2-3（第33页）展示了如何使用此函数创建PDF图形上下文。

每个清单之后都会跟随每个带编号代码行的详细说明。

> iOS 注意：iOS 中的 PDF 图形上下文使用 Quartz 提供的默认坐标系，不应用变换来匹配 UIKit 坐标系。如果应用程序计划在 PDF 图形上下文与 UIView 对象提供的图形上下文之间共享绘制代码，则应用程序应修改 PDF 图形上下文的 CTM 以修改坐标系。请参阅“Quartz 2D 坐标”（第24页）。

### 清单2-2 调用CGPDFContextCreateWithURL创建PDF图形上下文

```
CGContextRef MyPDFContextCreate (const CGRect *inMediaBox,
                                     CFStringRef path)
{
    CGContextRef myOutContext = NULL;
    CFURLRef url;
```

