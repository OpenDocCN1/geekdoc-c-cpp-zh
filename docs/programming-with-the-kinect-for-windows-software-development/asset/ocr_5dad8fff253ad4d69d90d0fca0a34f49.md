```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Kinect.Textbox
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

You also need to update the Add method to record the current time along with the current position:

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

You also must update the IsStable method to support the ContextPoint class:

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
```