![](bbox=[0.15, 0.05, 0.6, 0.46])

# FIGURE 2-6 Skeleton space axes.

The x axis extends to the right (from the point of view of the user), the y axis extends upward, and the z axis is oriented from the sensor to the user.

Starting with SDK 1.5, Kinect for Windows SDK is now able to track sitting users. In this case only the 10 joints of the upper body (head, shoulders, elbows, arms, and wrists) are tracked. The lower body joints are reported as NotTracked.

Be aware that in seated mode, you should move your body slightly at startup to allow the system to recognize you. In default mode (standing up), the system uses the distance from the subject to the background to detect users. In seated mode, it uses movement to distinguish the user from the background furniture.

To activate the seated mode, you must execute this code:

```
var kinectSensor = KinectSensor.KinectSensors[0];
kinectSensor.SkeletonStream.TrackingMode = SkeletonTrackingMode.Seated;
```

Please also consider that in seated mode, the Kinect for Windows SDK will consume more resources as the challenge to detect users is more complicated.