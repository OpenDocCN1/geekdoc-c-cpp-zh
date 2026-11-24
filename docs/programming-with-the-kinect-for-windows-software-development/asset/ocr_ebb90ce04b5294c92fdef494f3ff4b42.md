To extract them, you need a method that you will reuse many times. To do this, you can create a new helper class called Tools where you can define all of your helpers:

```
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public static class Tools
    {
        public static Skeleton[] GetSkeletons(this SkeletonFrame frame)
        {
            if (frame == null)
                return null;

            var skeletons = new Skeleton[frame.SkeletonArrayLength];
            frame.CopySkeletonDataTo(skeletons);
            return skeletons;
        }
    }
}
```

And then you can use the following code to access the skeletons and browse each of their joints:

```
void kinectSensor_SkeletonFrameReady(object sender, SkeletonFrameReadyEventArgs e)
{
    SkeletonFrame frame = e.OpenSkeletonFrame();
    if (frame == null)
        return;

    Skeleton[] skeletons = frame.GetSkeletons();

    if (skeletons.All(s => s.TrackingState == SkeletonTrackingState.NotTracked))
        return;
    -
}
```

Each skeleton is defined by a TrackingState that indicates if the skeleton is being actively or passively tracked (that is, if it contains joints or is known only by a position).

The TrackingState can be one of the following values:

+   - NotTracked The skeleton is generated but not found in the field of view of the sensor.
+   - PositionOnly The skeleton is passively tracked.
+   - Tracked The skeleton is actively tracked.

Each tracked skeleton will have a collection Joints, which is the set of control points.

Furthermore, each skeleton contains a TrackingID property. The tracking ID is guaranteed to remain consistently applied to the same person in front of the scanner for as long as he or she remains