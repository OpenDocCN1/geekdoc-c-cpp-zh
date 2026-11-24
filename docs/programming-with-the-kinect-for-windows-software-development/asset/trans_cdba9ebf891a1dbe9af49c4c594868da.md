

你保存特定信息（例如宽度、高度、格式等），并使用帧的 CopyPixelDataTo 方法获取一个可以写入流的字节数组。

## 记录深度流

与颜色流一样，记录深度流只需记录一个字节数组：

```
using System;
using System.IO;
using Microsoft.Kinect;

class DepthRecorder
{
    DateTime referenceTime;
    readonly BinaryWriter writer;

    internal DepthRecorder(BinaryWriter writer)
    {
        this.writer = writer;
        referenceTime = DateTime.Now;
    }

    public void Record(DepthImageFrame frame)
    {
        // Header
        writer.Write((int)KinectRecordOptions.Depth);

        // Data
        TimeSpan timeSpan = DateTime.Now.Subtract(referenceTime);
        referenceTime = DateTime.Now;
        writer.Write((long)timeSpan.TotalMilliseconds);
        writer.Write(frame.BytesPerPixel);
        writer.Write((int)frame.Format);
        writer.Write(frame.Width);
        writer.Write(frame.Height);

        writer.Write(frame.FrameNumber);

        // Bytes
        short[] shorts = new short[frame.PixelDataLength];
        frame.CopyPixelDataTo(shorts);
        writer.Write(shorts.Length);
        foreach (short s in shorts)
        {
            writer.Write(s);
        }
    }
}
```

记录颜色流与记录深度流的主要区别在于，深度帧的 CopyPixelDataTo 使用 short 数组，因此你必须遍历数组的所有索引以分别保存它们。

## 记录骨架帧

记录骨架帧稍微复杂一些，因为必须序列化结构化数据。确实，以特定速率（如果一切正常，则为每秒 30 次），Kinect 传感器会生成一个由以下内容组成的 SkeletonFrame：

- 帧编号
- 地板裁剪平面（由 4 个浮点数的元组组成），用于定义矢量的 x、y、z 和 w 坐标，该矢量在内部用于裁剪地板以下区域
- Skeleton 对象数组

幸运的是，Skeleton 类标记为 [Serializable]，因此你只需在调用骨架数组序列化之前写入一些附加信息即可。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_66_0.png)

注意 以下代码继续使用前几章中开发的 Tools 类。

```
using System;
using System.IO;
using Microsoft.Kinect;
using System.Runtime.Serialization.Formatters.Binary;

class SkeletonRecorder
{
    DateTime referenceTime;
    readonly BinaryWriter writer;

    internal SkeletonRecorder(BinaryWriter writer)
    {
        this.writer = writer;
        referenceTime = DateTime.Now;
    }

    public void Record(SkeletonFrame frame)
    {
        // Header
        writer.Write((int)KinectRecordOptions.Skeletons);

        // Data
        TimeSpan timeSpan = DateTime.Now.Subtract(referenceTime);
        referenceTime = DateTime.Now;
        writer.Write((long)timeSpan.TotalMilliseconds);
        writer.Write(frame.FloorClipPlane.Item1);
        writer.Write(frame.FloorClipPlane.Item2);
        writer.Write(frame.FloorClipPlane.Item3);
        writer.Write(frame.FloorClipPlane.Item4);
        writer.Write(frame.FrameNumber);

        // Skeletons
        Skeleton[] skeletons = frame.GetSkeletons();

        BinaryFormatter formatter = new BinaryFormatter();
        formatter.Serialize(writer.BaseStream, skeletons);
    }
}
```

你使用以下过程保存每个帧：

- 写入标头 (KinectRecordOptions.Skeletons)。
- 计算当前时间与参考时间之间的增量并写入。
- 写入地板裁剪平面。
- 写入帧编号。
- 序列化骨架数组。

## 综合起来

KinectRecorder 类汇总了所有记录类，为开发者提供一个统一的入口点。它包含每个记录类的引用，以及一个流和一个 BinaryWriter。

```
Stream recordStream;
readonly BinaryWriter writer;

// Recorders
readonly ColorRecorder colorRecorder;
readonly DepthRecorder depthRecorder;
readonly SkeletonRecorder skeletonRecorder;

public KinectRecordOptions Options { get; set; }
```

根据指定的选项，构造函数实例化子类并创建流：

```
// Constructor
public KinectRecorder(KinectRecordOptions options, Stream stream)
{
    Options = options;

    recordStream = stream;
    writer = new BinaryWriter(recordStream);

    writer.Write((int)Options);

    if ((Options & KinectRecordOptions.Color) != 0)
    {
        colorRecorder = new ColorRecorder(writer);
    }
    if ((Options & KinectRecordOptions.Depth) != 0)
    {
        depthRecorder = new DepthRecorder(writer);
    }
    if ((Options & KinectRecordOptions.Skeletons) != 0)
    {
        skeletonRecorder = new SkeletonRecorder(writer);
    }
}
```

最后，它提供三个方法来记录特定帧（颜色、深度和骨架）：

```
public void Record(SkeletonFrame frame)
{
    if (writer == null)
        throw new Exception("This recorder is stopped");

    if (skeletonRecorder == null)
        throw new Exception("Skeleton recording is not activated on this KinectRecorder");

    skeletonRecorder.Record(frame);
}
```

```
public void Record(ColorImageFrame frame)
{
    if (writer == null)
        throw new Exception("This recorder is stopped");

    if (colorRecorder == null)
        throw new Exception("Color recording is not activated on this KinectRecorder");

    colorRecorder.Record(frame);
}
```

```
public void Record(DepthImageFrame frame)
{
    if (writer == null)
        throw new Exception("This recorder is stopped");

    if (depthRecorder == null)
        throw new Exception("Depth recording is not activated on this KinectRecorder");

    depthRecorder.Record(frame);
}
```

最终类代码如下：

```
using System;
using System.IO;
using Microsoft.Kinect;

public class KinectRecorder
{
    Stream recordStream;
    readonly BinaryWriter writer;

    // Recorders
    readonly ColorRecorder colorRecorder;
    readonly DepthRecorder depthRecorder;
    readonly SkeletonRecorder skeletonRecorder;

    public KinectRecordOptions Options { get; set; }

    // Ctr
    public KinectRecorder(KinectRecordOptions options, Stream stream)
    {
        Options = options;
        recordStream = stream;
        writer = new BinaryWriter(recordStream);
        writer.Write((int)Options);
        if ((Options & KinectRecordOptions.Color) != 0)
        {
            colorRecorder = new ColorRecorder(writer);
        }
        if ((Options & KinectRecordOptions.Depth) != 0)
        {
            depthRecorder = new DepthRecorder(writer);
        }
        if ((Options & KinectRecordOptions.Skeletons) != 0)
        {
            skeletonRecorder = new SkeletonRecorder(writer);
        }
    }

    public void Record(SkeletonFrame frame)
    {
        if (writer == null)
            throw new Exception("This recorder is stopped");
        if (skeletonRecorder == null)
            throw new Exception("Skeleton recording is not activated on this KinectRecorder");
        skeletonRecorder.Record(frame);
    }

    public void Record(ColorImageFrame frame)
    {
        if (writer == null)
            throw new Exception("This recorder is stopped");
        if (colorRecorder == null)
            throw new Exception("Color recording is not activated on this KinectRecorder");
        colorRecorder.Record(frame);
    }

    public void Record(DepthImageFrame frame)
    {
        if (writer == null)
            throw new Exception("This recorder is stopped");
        if (depthRecorder == null)
            throw new Exception("Depth recording is not activated on this KinectRecorder");
        depthRecorder.Record(frame);
    }

    public void Stop()
    {
        if (writer == null)
            throw new Exception("This recorder is already stopped");
        writer.Close();
        writer.Dispose();

        recordStream.Dispose();
        recordStream = null;
    }
}
```

## 重播 Kinect 数据

要重播之前保存的数据，你必须编写一个名为 KinectReplay 的类。它负责集中重播系统，以向你的应用程序提供记录的事件。重播颜色、深度或骨架帧本质上是同一件事。

帧至少必须由 FrameNumber 和 TimeStamp 定义。它还必须提供 CreateFromReader 方法以允许从流加载：

```
using System.IO;

public abstract class ReplayFrame
{
    public int FrameNumber { get; protected set; }
    public long TimeStamp { get; protected set; }

    internal abstract void CreateFromReader(BinaryReader reader);
}
```

重播系统基于一个任务（来自任务并行库 [TPL]）来处理后续帧之间的时间。该任务会导致系统休眠给定时间，之后任务会引发一个事件，供 KinectReplayer 用于指示有新帧可用。它提供一个 AddFrame 内部方法，以允许 KinectReplay 类使用保存的帧填充它。

Stop 方法会取消任务内部使用的令牌，以便正常退出：

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading;
using System.Threading.Tasks;

class ReplaySystem<T> where T:ReplayFrame, new()
{
    internal event Action<T> FrameReady;
    readonly List<T> frames = new List<T>();

    CancellationTokenSource cancellationTokenSource;
    public bool IsFinished
    {
        get;
```

