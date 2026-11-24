```
var isClicked = Math.Abs(joint.Position.Z - previousDepth) > 0.05f;
MouseInterop.ControlMouse((int)((vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmoothness),
(int)((vector2.Y - lastKnownPosition.Value.Y) * Screen.PrimaryScreen.Bounds.Height * GlobalSmoothness), isClicked);
lastKnownPosition = vector2;
previousDepth = joint.Position.Z;
} }
```

You save the previous depth and compare it to the current value to determine if the difference is greater than a given threshold. But as mentioned previously, this is not the best solution. Chapter 10 provides you with a better way to handle mouse clicks.

If the interface has not been modified, you also can choose to use a gesture by another joint as a click trigger. In that case, you would update your class to this version:

```
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using Microsoft.Windows.Media3D;
using Microsoft.Kinect;
namespace Kinect.Toolbox
{
 public class MouseController
 {
 Vector2? lastKnownPosition;
 Float previousDepth;
 // Filters
 Vector2 savedFilteredJointPosition;
 Vector2 savedTrend;
 Vector2 savedBasePosition;
 int frameCount;
 // Gesture detector for click
 GestureDetector clickGestureDetector;
 bool clickGestureDetected;
 public GestureDetector ClickGestureDetector
 {
 get
 {
 return clickGestureDetector;
 }
 set
 {
 if (value != null)
 {
 value.OnGestureDetected += (obj) =>
```