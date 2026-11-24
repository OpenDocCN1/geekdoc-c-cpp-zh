

```
Z = z;
}

public float Length
{
    get
    {
        return (float)Math.Sqrt(X * X + Y * Y + Z * Z);
    }
}

public static Vector3 operator -(Vector3 left, Vector3 right)
{
    return new Vector3(left.X - right.X, left.Y - right.Y, left.Z - right.Z);
}

public static Vector3 operator +(Vector3 left, Vector3 right)
{
    return new Vector3(left.X + right.X, left.Y + right.Y, left.Z + right.Z);
}

public static Vector3 operator *(Vector3 left, float value)
{
    return new Vector3(left.X * value, left.Y * value, left.Z * value);
}

public static Vector3 operator *(float value, Vector3 left)
{
    return left * value;
}

public static Vector3 operator /(Vector3 left, float value)
{
    return new Vector3(left.X / value, left.Y / value, left.Z / value);
}

public static Vector3 ToVector3(SkeletonPoint vector)
{
    return new Vector3(vector.X, vector.Y, vector.Z);
}
}
}
```

你现在需要提供一个带有记录位置列表的类和一个用于添加新位置的公共方法：

```
using System.Collections.Generic;
using System.Diagnostics;

namespace Kinect.Toolbox
{
    public class ContextTracker
    {
        readonly Dictionary<int, List<Vector3>> positions =
            new Dictionary<int, List<Vector3>>();
        readonly int windowSize;

        public float Threshold { get; set; }

        public ContextTracker(int windowSize = 40, float threshold = 0.05F)
        {
            this.windowSize = windowSize;
            Threshold = threshold;
        }

        public void Add(Vector3 position, int trackingID)
        {
            if (!positions.ContainsKey(trackingID))
                positions.Add(trackingID, new List<Vector3>());

            positions[trackingID].Add(position);

            if (positions[trackingID].Count > windowSize)
                positions[trackingID].RemoveAt(0);
        }
    }
}
```

值得注意的是，Add 方法需要一个位置和一个 trackingID。trackingID 由骨骼提供（通过 Skeleton.TrackingId 属性），可用于为它们提供唯一标识。

然后你需要添加一个方法来检查稳定性：

```
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;

namespace Kinect.Toolbox
{
    public class ContextTracker
    {
        readonly Dictionary<int, List<Vector3>> positions =
            new Dictionary<int, List<Vector3>>();
        readonly int windowSize;

        public float Threshold { get; set; }

        public ContextTracker(int windowSize = 40, float threshold = 0.05F)
        {
            this.windowSize = windowSize;
            Threshold = threshold;
        }

        public void Add(Vector3 position, int trackingID)
        {
            if (!positions.ContainsKey(trackingID))
                positions.Add(trackingID, new List<Vector3>());

            positions[trackingID].Add(position);

            if (positions[trackingID].Count > windowSize)
                positions[trackingID].RemoveAt(0);
        }

        public bool IsStable(int trackingID)
        {
            List<Vector3> currentPositions = positions[trackingID];
            if (currentPositions.Count != windowSize)
                return false;

            Vector3 current = currentPositions[currentPositions.Count - 1];
            Vector3 average = Vector3.Zero;
            for (int index = 0; index < currentPositions.Count - 2; index++)
                average += currentPositions[index];

            average /= currentPositions.Count - 1;

            if ((average - current).Length > Threshold)
                return false;

            return true;
        }
    }
}
```

如果重心对你来说不理想（因为你有兴趣追踪身体的特定部位），你应该添加另一个方法来记录特定关节的位置：

```
public void Add(Skeleton skeleton, JointType jointType)
{
    var trackingID = skeleton.TrackingId;
    var position = Vector3.ToVector3
    (skeleton.Joints.Where(j => j.JointType == jointType).First().Position);

    Add(position, trackingID);
}
```

目前，你只需在尝试检测手势之前检查当前骨骼是否“稳定”。

## 骨骼的位移速度

判断 Kinect 传感器前的人是否在做对系统有用的手势的另一种方法是检查骨骼的位移速度。对人体来说，完全静止可能不自然，而完美的静止很难实现。保持*相对*静止更容易，因此你可以检查骨骼的速度而不是其位置。

要计算速度，你需要一个位置和一个时间，因此必须添加以下类（*ContextPoint*）来存储这些值：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Kinect.Toolbox
{
    public class ContextPoint
    {
        public DateTime Time
        {
            get;
            set;
        }

        public Vector3 Position
        {
            get;
            set;
        }
    }
}
```

你还需要更新 Add 方法，以记录当前时间以及当前位置：

```
public void Add(Vector3 position, int trackingID)
{
    if (!points.ContainsKey(trackingID))
    {
        points.Add(trackingID, new List<ContextPoint>());
    }

    points[trackingID].Add(new ContextPoint() { Position = position, Time = DateTime.Now });

    if (points[trackingID].Count > windowSize)
    {
        points[trackingID].RemoveAt(0);
    }
}
```

你还必须更新 IsStable 方法以支持 ContextPoint 类：

```
public bool IsStable(int trackingID)
{
    List<ContextPoint> currentPoints = points[trackingID];
    if (currentPoints.Count != windowSize)
        return false;

    Vector3 current = currentPoints[currentPoints.Count - 1].Position;
    Vector3 average = Vector3.Zero;

    for (int index = 0; index < currentPoints.Count - 2; index++)
    {
        average += currentPoints[index].Position;
    }
    average /= currentPoints.Count - 1;
    if ((average - current).Length > Threshold)
        return false;
    return true;
}
```

现在你拥有了使用速度确定骨骼稳定性所需的一切，你可以检查当前（或平均）速度是否低于给定阈值，如图 5-2 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_94_0.png)

图 5-2 基于运动重心速度检测骨骼的稳定性。

这里的代码相当简单：

```
public bool IsStableRelativeToCurrentSpeed(int trackingID)
{
    List<ContextPoint> currentPoints = points[trackingID];
    if (currentPoints.Count < 2)
        return false;

    Vector3 previousPosition = currentPoints[currentPoints.Count - 2].Position;
    Vector3 currentPosition = currentPoints[currentPoints.Count - 1].Position;
    DateTime previousTime = currentPoints[currentPoints.Count - 2].Time;
    DateTime currentTime = currentPoints[currentPoints.Count - 1].Time;
    var currentSpeed = (currentPosition - previousPosition).Length /
        ((currentTime - previousTime).TotalMilliseconds);
    if (currentSpeed > Threshold)
        return false;
    return true;
}

public bool IsStableRelativeToAverageSpeed(int trackingID)
{
    List<ContextPoint> currentPoints = points[trackingID];
    if (currentPoints.Count <= windowSize)
        return false;
    Vector3 startPosition = currentPoints[0].Position;
    Vector3 currentPosition = currentPoints[currentPoints.Count - 1].Position;
    DateTime startTime = currentPoints[0].Time;
    DateTime currentTime = currentPoints[currentPoints.Count - 1].Time;
    var currentSpeed = (currentPosition - startPosition).Length /
        ((currentTime - startTime).TotalMilliseconds);
    if (currentSpeed > Threshold)
        return false;
    return true;
}
```

如果你想根据当前速度检查骨骼的稳定性，可以使用 IsStableRelativeToCurrentSpeed，如果你想根据平均速度检查，可以使用 IsStableRelativeToAverageSpeed。

## 骨骼的全局方向

在开始捕捉有用手势之前，你还需要一个最终工具。你必须确定用户的方向——骨骼的朝向很重要，因为只有当用户位于传感器前方、专注于传感器并面向传感器时，才应检测手势。

要检测该方向，你可以确定骨骼的两个肩膀是否在相同距离（给定阈值）处离开传感器，如图 5-3 所示。

