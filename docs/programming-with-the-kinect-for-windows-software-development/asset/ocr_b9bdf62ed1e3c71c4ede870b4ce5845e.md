# Tracking skeletons

One of the major strengths of the Kinect for Windows SDK is its ability to find the skeleton using a very fast and accurate recognition system that requires no setup, because a learning machine has already been instructed to recognize the skeleton. To be configured, users simply need to be in front of the sensor, making sure that at least their head and upper body are visible to the Kinect sensor; no specific pose or calibration action needs to be taken for a user to be tracked. When you pass in front of the sensor (at the correct distance, of course), the NUI library will discover your skeleton and will raise an event with useful data about it. In seated mode, you may have to move slightly, as mentioned previously, so that the sensor can distinguish you from the background furniture.

As was also mentioned previously, one or two people can be actively tracked by the sensor at the same time. Kinect will produce passive tracking for up to four additional people in the sensor field of view if there are more than two individuals standing in front of the sensor. When passive tracking is activated, only the skeleton position is computed. Passively tracked skeletons don't have a list of joints.

To activate skeleton tracking in your application, call the following code:

```
var kinectSensor = KinectSensor.KinectSensors[0];
kinectSensor.SkeletonStream.Enable();
```

> Note In near mode, you must activate the skeleton tracking system using the following code:
> var kinectSensor = KinectSensor.KinectSensors[0];
> kinectSensor.SkeletonStream.EnableTrackingInNearRange = true;

# Getting skeleton data

As with depth and color streams, you can retrieve skeleton data using an event or by polling. An application must choose one model or the other; it cannot use both models simultaneously.

```
var skeletonData = kinectSensor.SkeletonStream.OpenNextFrame(500);
```

Following is the code for the event approach:

```
kinectSensor.SkeletonFrameReady += kinectSensor_SkeletonFrameReady;
void kinectSensor_SkeletonFrameReady(object sender, SkeletonFrameReadyEventArgs e)
{
}
```

This code will be called every time a depth frame is ready (at 30 FPS).

# Browsing skeletons

Using the SkeletonFrameReadyEventArgs or the OpenNextFrame method, you can get a Skeleton-Frame object that contains all the available skeletons.