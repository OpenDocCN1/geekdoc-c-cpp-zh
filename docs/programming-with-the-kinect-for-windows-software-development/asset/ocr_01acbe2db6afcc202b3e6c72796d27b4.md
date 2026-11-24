```
IsLookingToSensor = null);
    return;
}

colorFrame.CopyPixelDataTo(colors);

// Depths
if ((depths == null)
{
    depths = new short[sensor.DepthStream.FramePixelDataLength];
}

var depthFrame = sensor.DepthStream.OpenNextFrame(0);
if (depthFrame == null)
{
    IsLookingToSensor = null;
    return;
}
depthFrame.CopyPixelDataTo(depths);

// Track
var frame = faceTracker.Track(sensor.ColorStream.Format, colors, sensor.DepthStream.
Format, depths, skeleton);

if (frame == null)
{
    IsLookingToSensor = null;
    return;
}
var shape = frame.Get3DShape();

var leftEyeZ = shape[FeaturePoint.AboveMidupperLeftEyelid].Z;
var rightEyeZ = shape[FeaturePoint.AboveMidupperRightEyelid].Z;

IsLookingToSensor = Math.Abs(leftEyeZ - rightEyeZ) < epsilon;
}

public void Dispose()
{
    faceTracker.Dispose();
}
}
}
```

As you can see, the face tracker needs the color and the depth stream values in order to create the shape of the face. After the shape is built, you can get the position of specific feature points (such as the eyelids, for instance).

This solution is quite accurate (you always look directly at the center of your interest), but it is also a highly CPU-intensive process, and this can lead to your user interface freezing up, so use it with caution.