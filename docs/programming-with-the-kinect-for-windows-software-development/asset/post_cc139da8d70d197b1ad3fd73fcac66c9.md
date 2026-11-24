
![](img/d36cd0f5d8cda00458dcd32b68eceec3_33_0.png)

### FIGURE 2-5 The 20 control points of a skeleton.

Each control point is defined by a position (x, y, z) expressed in skeleton space. The “skeleton space” is defined around the sensor, which is located at (0, 0, 0) — the point where the x, y, and z axes meet in Figure 2-6. Coordinates are expressed using meters (instead of millimeters, which are used for depth values).

![](img/d36cd0f5d8cda00458dcd32b68eceec3_34_0.png)

### FIGURE 2-6 Skeleton space axes.

The x axis extends to the right (from the point of view of the user), the y axis extends upward, and the z axis is oriented from the sensor to the user.

Starting with SDK 1.5, Kinect for Windows SDK is now able to track sitting users. In this case only the 10 joints of the upper body (head, shoulders, elbows, arms, and wrists) are tracked. The lower body joints are reported as NotTracked.

Be aware that in seated mode, you should move your body slightly at startup to allow the system to recognize you. In default mode (standing up), the system uses the distance from the subject to the background to detect users. In seated mode, it uses movement to distinguish the user from the background furniture.

To activate the seated mode, you must execute this code:

```
var kinectSensor = KinectSensor.KinectSensors[0];
kinectSensor.SkeletonStream.TrackingMode = SkeletonTrackingMode.Seated;
```

Please also consider that in seated mode, the Kinect for Windows SDK will consume more resources as the challenge to detect users is more complicated.

## Tracking skeletons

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

## Getting skeleton data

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

## Browsing skeletons

Using the SkeletonFrameReadyEventArgs or the OpenNextFrame method, you can get a SkeletonFrame object that contains all the available skeletons.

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
}
```

Each skeleton is defined by a TrackingState that indicates if the skeleton is being actively or passively tracked (that is, if it contains joints or is known only by a position).

The TrackingState can be one of the following values:

- NotTracked The skeleton is generated but not found in the field of view of the sensor.
- PositionOnly The skeleton is passively tracked.
- Tracked The skeleton is actively tracked.

Each tracked skeleton will have a collection Joints, which is the set of control points.

Furthermore, each skeleton contains a TrackingID property. The tracking ID is guaranteed to remain consistently applied to the same person in front of the scanner for as long as he or she remains in the field of view. A specific tracking ID is guaranteed to remain at the same index in the skeleton data array for as long as the tracking ID is in use. Note that if a user leaves the scene and comes back, that user will receive a new tracking ID chosen randomly—it will not be related to the tracking ID that the same user had when he or she left the scene.

Applications can also use the tracking ID to maintain the coherence of the identification of the people who are seen by the scanner.

By default, skeletal tracking will select the first two recognized users in the field of view. If you prefer, you can program the application to override the default behavior by defining custom logic for selecting which users to track, such as choosing the user closest to the camera or a user who is raising his or her hand.

To do so, applications can cycle through the proposed skeletons, selecting those that fit the criteria of the custom logic and then pass their tracking IDs to the skeletal tracking APIs for full tracking:

```
kinectSensor.SkeletonStream.AppChoosesSkeletons = true;
kinectSensor.SkeletonStream.ChooseSkeletons(1, 5);
```

When the application has control over which users to track, the skeletal tracking system will not take it back—if the user goes out of the screen, it is up to the application to select a new user to track.

Applications can also select to track only one skeleton or no skeletons at all by passing a null tracking ID to the skeletal tracking APIs.

Finally, each tracked skeleton, whether passive or active, has a position value that is the center of mass of the associated person. The position is composed of a 3D coordinate (x, y, z) and a confidence level (W).

You'll see in the coming chapters that the skeleton is the main tool for handling gestures and postures with Kinect.

## PART II

## Integrate Kinect in your application

- CHAPTER 3 Displaying Kinect data .................... 27
- CHAPTER 4 Recording and playing a Kinect session ......... 49

## Displaying Kinect data

Because there is no physical interaction between the user and the Kinect sensor, you must be sure that the sensor is set up correctly. The most efficient way to accomplish this is to provide a visual feedback of what the sensor receives. Do not forget to add an option in your applications that lets users see this feedback because many will not yet be familiar with the Kinect interface. Even to allow users to monitor the audio, you must provide a visual control of the audio source and the audio level.

In this chapter you will learn how to display the different Kinect streams. You will also write a tool to display skeletons and to locate audio sources.

All the code you produce will target Windows Presentation Foundation (WPF) 4.0 as the default developing environment. The tools will then use all the drawing features of the framework to concentrate only on Kinect-related code.

### The color display manager

As you saw in Chapter 2, “Who’s there?,” Kinect is able to produce a 32-bit RGB color stream. You will now develop a small class (_ColorStreamManager_) that will be in charge of returning a _WriteableBitmap_ filled with each frame data.

This _WriteableBitmap_ will be displayed by a standard WPF image control called _kinectDisplay_:

```
`<Image x:Name="kinectDisplay" Source="{Binding Bitmap}"/></Image>`
```

This control is bound to a property called _Bitmap_ that will be exposed by your class.

> **Note** Before you begin to add code, you must start the Kinect sensor. The rest of the code in this book assumes that you have initialized the sensor as explained in Chapter 1, “A bit of background.”

Before writing this class, you must introduce the _Notifier_ class that helps handle the _INotifyPropertyChanged_ interface (used to signal updates to the user interface (UI)):
