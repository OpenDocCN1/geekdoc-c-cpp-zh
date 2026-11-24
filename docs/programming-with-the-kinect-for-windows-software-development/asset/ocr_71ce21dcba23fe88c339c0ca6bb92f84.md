in the field of view. A specific tracking ID is guaranteed to remain at the same index in the skeleton data array for as long as the tracking ID is in use. Note that if a user leaves the scene and comes back, that user will receive a new tracking ID chosen randomly—it will not be related to the tracking ID that the same user had when he or she left the scene.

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