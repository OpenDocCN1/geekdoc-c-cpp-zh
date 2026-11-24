```
// Swipe to left
if (ScanPositions(p1, p2) >> Math.Abs(p2.Y - p1.Y) < SwipeMaximalHeight, // Height
    (p1, p2) => p2.X - p1.X < 0.01f, // Progression to right
    (p1, p2) >> Math.Abs(p2.X - p1.X) > SwipeMinimalLength, // Length
    SwipeMinimalDuration, SwipeMaximalDuration)// Duration
{
    RaiseGestureDetected("SwipeToLeft");
    return;
}
} } }
```

# Defining a posture with an algorithm

To detect simple postures, it is possible to track distances, relative positions, or angles between given joints. For example, to detect a "hello" posture, you have to check to determine if one hand is higher than the head and at the same time check to make sure the x and z coordinates are not too far from each other. For the "hands joined" posture, you must check to find out if the positions of the two hands are almost the same.

# Creating a base class for posture detection

Using the same concepts that you used to define gestures, you can write an abstract base class for detecting postures. This class provides a set of services for children classes:

+   - An event to signal detected postures
+   - A solution to handle the stability of the posture

Unlike gestures, however, postures cannot be detected immediately, because to guarantee that the posture is a wanted posture, the system must check that the posture is held for a defined number of times.

The PostureDetector class is then defined as follows:

```
using System;
using Microsoft.Kinect;
namespace Kinect.Toolbox
{
    public abstract class PostureDetector
    {
        public event Action<string> PostureDetected;
        readonly int accumulatorTarget;
        string previousPosture = "";
        int accumulator;
        string accumulatedPosture = "";
        public string CurrentPosture
        {
            get
            {
                return currentPosture;
            }
        }
```