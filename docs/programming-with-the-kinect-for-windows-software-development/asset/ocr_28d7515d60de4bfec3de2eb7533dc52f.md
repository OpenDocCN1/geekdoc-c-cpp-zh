All resolutions use a frame rate of 30 FPS. Using the Enable method of the DepthStream, you can select the resolution you prefer with the following enumeration:

+   - Resolution640x480Fps30
+   - Resolution320x240Fps30
+   - Resolution80x60Fps30

![](bbox=[0.16, 0.2, 0.76, 0.58])

FIGURE 2-3 Depth value samples with player identification.

# Getting frames

Again, as with the video stream, you can use an event model or a polling model. The polling model is available through the OpenNextFrame method:

```
var frame = kinectSensor.DepthStream.OpenNextFrame(500);
```

The event model will use the following signature:

```
kinectSensor.DepthFrameReady += kinectSensor_DepthFrameReady;
void kinectSensor_DepthFrameReady(object sender, DepthImageFrameReadyEventArgs e)
{
}
```

An application must choose one model or the other; it cannot use both models simultaneously.