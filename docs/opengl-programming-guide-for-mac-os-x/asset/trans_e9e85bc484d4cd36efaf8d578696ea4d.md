

最后，当您的应用程序准备关闭时，它会删除静态资源和动态资源，以便为其他应用程序腾出更多硬件资源。如果您的应用程序被移至后台，将资源释放给其他应用程序也是良好的做法。

要总结这种设计的重要特征：

- 尽可能创建静态资源。
- 内部渲染循环在修改动态资源和提交渲染命令之间交替进行。此循环中应包含足够的工作量，以便当应用程序需要读取或写入任何OpenGL对象时，图形处理器已完成处理任何使用过该对象的命令。
- 避免将中间渲染结果读取到应用程序中。

本章其余部分提供了实现此渲染循环功能的有用OpenGL编程技术。后续章节演示了如何将这些通用技术应用于OpenGL编程的特定领域。

- “仅在数据更改时更新OpenGL内容”（第83页）
- “避免同步和刷新操作”（第85页）
- “允许OpenGL管理您的资源”（第88页）
- “使用最佳数据类型和格式”（第90页）
- “使用双缓冲避免资源冲突”（第88页）
- “注意OpenGL状态变量”（第90页）
- “使用OpenGL宏”（第91页）
- “使用OpenGL对象替代状态更改”（第90页）

## 仅在数据更改时更新OpenGL内容

当数据未更改时，OpenGL应用程序应避免重新计算场景。这在便携设备上至关重要，因为节电对于最大化电池寿命至关重要。您可以遵循几条简单的准则，确保应用程序仅在必要时进行绘制：

- 如果您的应用程序正在渲染动画，请使用Core Video显示链接来驱动动画循环。清单8-1（第84页）提供了代码，可在需要显示新帧时通知您的应用程序。此代码还将图像更新与显示器的刷新率同步。有关更多信息，请参阅“与屏幕刷新率同步”（第85页）。
- 如果您的应用程序不为其OpenGL内容制作动画，则应允许系统调节绘制。例如，在Cocoa中，当数据更改时调用setNeedsDisplay:方法。

如果您的应用程序不使用Core Video显示链接，您仍应仅在必要时推进动画。要确定何时绘制动画的下一帧，请计算当前时间与上一帧开始时间之间的差值。使用该差值来确定推进动画的幅度。您可以使用Core Foundation函数CFAbsoluteTimeGetCurrent来获取当前时间。

## 清单8-1 设置Core Video显示链接

```
@interface MyView : NSOpenGLView
{
    CVDisplayLinkRef displayLink; //display link for managing rendering thread
}
@end

- (void)prepareOpenGL
{
    // Synchronize buffer swaps with vertical refresh rate
    GLint swapInt = 1;
    [[self openGLContext] setValues:&swapInt forParameter:NSOpenGLCPSwapInterval];

    // Create a display link capable of being used with all active displays
    CVDisplayLinkCreateWithActiveCGDisplays(&displayLink);

    // Set the renderer output callback function
    CVDisplayLinkSetOutputCallback(displayLink, &MyDisplayLinkCallback, self);

    // Set the display link for the current renderer
    CGContextObj cglContext = [(self openGLContext) CGLContextObj];
    CGLPixelFormatObj cglPixelFormat = [[self pixelFormat] CGLPixelFormatObj];
    CVDisplayLinkSetCurrentCGDisplayFromOpenGLContext(displayLink, cglContext,
    cglPixelFormat);

    // Activate the display link
    CVDisplayLinkStart(displayLink);
}

// This is the renderer output callback function
static CVReturn MyDisplayLinkCallback(CVDisplayLinkRef displayLink, const
CVTimeStamp* now, const CVTimeStamp* outputTime,
CVOptionFlags flagsIn, CVOptionFlags* flagsOut, void* displayLinkContext)
{
    CVReturn result = [(MyView*)displayLinkContext getFrameForTime:outputTime];
    return result;
}

- (CVReturn)getFrameForTime:(const CVTimeStamp*)outputTime
{
    // Add your drawing codes here

    return kCVReturnSuccess;
}

- (void)dealloc
{
    // Release the display link
    CVDisplayLinkRelease(displayLink);
    [super dealloc];
}
```

## 与屏幕刷新率同步

撕裂是一种视觉异常，当当前帧的一部分在当前帧在屏幕上完全渲染之前覆盖了帧缓冲区中的上一帧数据时就会发生。为避免撕裂，应用程序使用双缓冲上下文，并将缓冲区交换与屏幕刷新率（有时称为VBL、垂直消隐或vsynch）同步，以消除帧撕裂。

> **注意：** 开发期间，最好禁用同步，以便您可以更准确地对应用程序进行基准测试。准备部署应用程序时启用同步。

显示器的刷新率限制了屏幕刷新的频率。屏幕可以以整数倍数的速率刷新。例如，刷新率为60 Hz的CRT显示器可以支持60 Hz、30 Hz、20 Hz和15 Hz的屏幕刷新率。LCD显示器在CRT意义上没有垂直回扫，通常被认为具有固定的60 Hz刷新率。

在您告诉上下文交换缓冲区后，OpenGL必须推迟该交换之后的任何渲染命令，直到缓冲区成功交换为止。在等待期间尝试绘制到屏幕的应用程序会浪费时间，这些时间本可用于执行其他绘制操作或节省电池寿命并尽量减少风扇运行。

清单8-2展示了NSOpenGLView对象如何与屏幕刷新率同步；如果您的应用程序使用CGL上下文，可以采用类似的方法。它假设您已将上下文设置为双缓冲。交换间隔只能设置为0或1。如果交换间隔设置为1，则仅在垂直回扫期间交换缓冲区。

## 清单8-2 设置同步

```
GLint swapInterval = 1;
[[self openGLContext] setValues:&swapInterval forParameter:NSOpenGLCPSwapInterval];
```

## 避免同步和刷新操作

OpenGL不需要立即执行大多数命令。通常，它们会被排队到命令缓冲区中，并在稍后由硬件读取和执行。通常，OpenGL会等到应用程序排队了大量命令后才将缓冲区发送到硬件——允许图形硬件批量执行命令通常更高效。但是，某些OpenGL函数必须立即刷新缓冲区。其他函数不仅刷新缓冲区，而且还会阻塞，直到先前提交的命令完成后才将控制权返回给应用程序。您的应用程序应仅在必要时才使用刷新和同步命令。过度使用刷新或同步命令会增加等待硬件完成渲染的额外停顿。在单缓冲上下文中，刷新还可能导致视觉异常，例如闪烁或撕裂。

以下情况需要OpenGL将命令缓冲区提交给硬件执行。

- 函数glFlush等待命令提交，但不等待命令执行完成。
- 函数glFinish等待所有先前提交的命令执行完成。
- 检索OpenGL状态的函数（例如glGetError），也会等待提交的命令完成。
- 缓冲区交换例程（NSOpenGLContext类的flushBuffer方法或CGLFlushDrawable函数）会隐式调用glFlush。请注意，使用NSOpenGLContext类或CGL API时，术语flush实际上是指缓冲区交换操作。对于单缓冲上下文，glFlush和glFinish等同于交换操作，因为所有渲染都直接在前缓冲区中进行。
- 命令缓冲区已满。

## 有效使用glFlush

大多数情况下，您不需要调用glFlush将图像数据移动到屏幕上。只有少数几种情况需要您调用glFlush函数：

- 如果您的应用程序提交使用特定OpenGL对象的渲染命令，并且打算在不久的将来修改该对象。如果您尝试修改具有未完成绘制命令的OpenGL对象，您的应用程序可能被迫等待这些命令完成。在这种情况下，调用glFlush可确保硬件立即开始处理命令。刷新命令缓冲区后，您的应用程序应执行不需要该资源的工作。它可以执行其他工作（甚至修改其他OpenGL对象）。
- 您的应用程序需要更改与渲染上下文关联的可绘制对象。在切换到另一个可绘制对象之前，必须调用glFlush以确保先前可绘制对象的命令队列中写入的所有命令都已提交。
- 当两个上下文共享一个OpenGL对象时。提交任何OpenGL命令后，在切换到另一个上下文之前调用glFlush。
- 为在多个线程之间保持绘制同步并防止命令缓冲区损坏，每个线程应提交其渲染命令，然后调用glFlush。

## 避免查询OpenGL状态

调用glGet*()（包括glGetError()）可能要求OpenGL在检索任何状态变量之前先执行先前的命令。这种同步迫使图形硬件与CPU同步运行，减少了并行化的机会。

您的应用程序应保留需要查询的任何OpenGL状态的副本，并在更改状态时维护这些副本。

发生错误时，OpenGL会设置一个错误标志，您可以使用函数glGetError来检索它。在开发期间，您的代码包含错误检查例程至关重要，不仅适用于标准OpenGL调用，也适用于CGL API提供的Apple特定函数。如果您正在开发性能关键型应用程序，仅在调试阶段检索错误信息。在发布版本中过度调用glGetError会降低性能。

