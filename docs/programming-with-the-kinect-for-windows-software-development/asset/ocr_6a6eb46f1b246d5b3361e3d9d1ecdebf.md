```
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
```

```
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

If you want to check the stability of a skeleton against its current speed, you can use IsStableRelativeToCurrentSpeed, and if you want to check against its average speed, you can use IsStableRelativeToAverageSpeed.

# The skeleton's global orientation

You need one final tool before you can start capturing useful gestures. You must determine the direction of the user—the orientation of the skeleton is important because a gesture should only be detected when the user is in front of the sensor, focused on the sensor and facing toward it.

To detect that orientation, you can determine if the two shoulders of the skeleton are at the same distance (given a threshold) from the sensor, as shown in Figure 5-3.