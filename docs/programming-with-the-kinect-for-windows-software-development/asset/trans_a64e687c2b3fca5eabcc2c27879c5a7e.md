

```csharp
set
{
    if (impostorCanvas != null)
        impostorCanvas.Children.Remove(impostor);

    impostor.OnProgressionCompleted -= impostor_OnProgressionCompleted;

    impostor = null;
    rootVisual = null;

    impostorCanvas = value;
    rootVisual = impostorCanvas.Parent as Visual;
    impostor = new MouseImpostor();

    impostor.OnProgressionCompleted += impostor_OnProgressionCompleted;

    value.Children.Add(impostor);
}
```

```csharp
void impostor_OnProgressionCompleted()
{
    if (previousMagnetizedElement != null)
    {
        var peer =
            UIElementAutomationPeer.CreatePeerForElement(previousMagnetizedElement);

        IInvokeProvider invokeProv =
            peer.GetPattern(PatternInterface.Invoke) as IInvokeProvider;

        if (invokeProv == null)
        {
            var toggleProv =
                peer.GetPattern(PatternInterface.Toggle) as IToggleProvider;

            toggleProv.Toggle();
        }
        else
        {
            invokeProv.Invoke();
        }

        previousMagnetizedElement = null;
        isMagnetized = false;
    }
}
```

```csharp
public float MagneticRange
{
    get;
    set;
}
```

```csharp
public List<FrameworkElement> MagneticsControl
{
    get;
    private set;
}
```

```csharp
// Filter parameters
public float TrendSmoothingFactor
{
    get;
    set;
}

public float JitterRadius
{
    get;
    set;
}

public float DataSmoothingFactor
{
    get;
    set;
}

public float PredictionFactor
{
    get;
    set;
}

public float GlobalSmooth
{
    get;
    set;
}

MouseController()
{
    TrendSmoothingFactor = 0.25f;
    JitterRadius = 0.05f;
    DataSmoothingFactor = 0.5f;
    PredictionFactor = 0.5f;
    GlobalSmooth = 0.9f;

    MagneticsControl = new List<FrameworkElement>();
    MagneticRange = 25.0f;
}

Vector2 FilterJointPosition(KinectSensor sensor, Joint joint)
{
    Vector2 filteredJointPosition;
    Vector2 differenceVector;
    Vector2 currentTrend;
    float distance;

    Vector2 baseJointPosition = Tools.Convert(sensor, joint.Position);
    Vector2 prevFilteredJointPosition = savedFilteredJointPosition;
    Vector2 previousTrend = savedTrend;
    Vector2 previousBaseJointPosition = savedBasePosition;

    // Checking frames count
    switch (frameCount)
    {
        case 0:
            filteredJointPosition = baseJointPosition;
            currentTrend = Vector2.Zero;
            break;
        case 1:
            filteredJointPosition =
                (baseJointPosition + previousBaseJointPosition) * 0.5f;
            differenceVector = filteredJointPosition - prevFilteredJointPosition;
            currentTrend = differenceVector * TrendSmoothingFactor + previousTrend *
                (1.0f - TrendSmoothingFactor);
            break;
        default:
            // Jitter filter
            differenceVector = baseJointPosition - prevFilteredJointPosition;
            distance = Math.Abs(differenceVector.Length());
            if (distance < JitterRadius)
            {
                filteredJointPosition = baseJointPosition * (distance / JitterRadius) +
                    prevFilteredJointPosition * (1.0f - (distance / JitterRadius));
            }
            else
            {
                filteredJointPosition = baseJointPosition;
            }
            // Double exponential smoothing filter
            filteredJointPosition = filteredJointPosition * (1.0f - DataSmoothingFactor)
                + (prevFilteredJointPosition + previousTrend) * DataSmoothingFactor;
            differenceVector = filteredJointPosition - prevFilteredJointPosition;
            currentTrend = differenceVector * TrendSmoothingFactor + previousTrend *
                (1.0f - TrendSmoothingFactor);
            break;
    }
    // Compute potential new position
    Vector2 potentialNewPosition = filteredJointPosition + currentTrend * PredictionFactor;
    // Cache current value
    savedBasePosition = baseJointPosition;
    savedFilteredJointPosition = filteredJointPosition;
    savedTrend = currentTrend;
    frameCount++;
    return potentialNewPosition;
}
public void SetHandPosition(KinectSensor sensor, Joint joint, Skeleton skeleton)
{
    Vector2 vector2 = FilterJointPosition(sensor, joint);
    if (!lastKnownPosition.HasValue)
    {
        lastKnownPosition = vector2;
        previousDepth = joint.Position.Z;
        return;
    }

    bool isClicked = false;

    if (ClickGestureDetector == null)
        isClicked = Math.Abs(joint.Position.Z - previousDepth) > 0.05f;
    else
        isClicked = clickGestureDetected;

    if (impostor != null)
    {
        // Still magnetized ?
        if ((vector2 - lastKnownPosition.Value).Length > 0.1f)
        {
            impostor.Progress = 0;
            isMagnetized = false;
            previousMagnetizedElement = null;
        }

        // Looking for nearest magnetic control
        float minDistance = float.MaxValue;
        FrameworkElement nearestElement = null;
        var impostorPosition = new Vector2(
            (float)(vector2.X * impostorCanvas.ActualWidth),
            (float)(vector2.Y * impostorCanvas.ActualHeight));

        foreach (FrameworkElement element in MagneticsControl)
        {
            // Getting the four corners
            var position =
                element.TransformToAncestor(rootVisual).Transform(new Point(0, 0));
            var p1 = new Vector2((float)position.X, (float)position.Y);
            var p2 = new Vector2((float)(position.X + element.ActualWidth),
                (float)position.Y);
            var p3 = new Vector2((float)(position.X + element.ActualWidth),
                element.ActualHeight);
            var p4 = new Vector2((float)position.X,
                (float)position.Y + element.ActualHeight);

            // Minimal distance
            float previousMinDistance = minDistance;
            minDistance = Math.Min(minDistance, (impostorPosition - p1).Length);
            minDistance = Math.Min(minDistance, (impostorPosition - p2).Length);
            minDistance = Math.Min(minDistance, (impostorPosition - p3).Length);
            minDistance = Math.Min(minDistance, (impostorPosition - p4).Length);

            if (minDistance != previousMinDistance)
            {
                nearestElement = element;
            }
        }

        // If a control is at a sufficient distance
        if (minDistance < MagneticRange || isMagnetized)
        {
            // Magnetic control found
            var position =
                nearestElement.TransformToAncestor(rootVisual).Transform(new Point(0, 0));

            Canvas.SetLeft(impostor, position.X +
                nearestElement.ActualWidth / 2 - impostor.ActualWidth / 2);
            Canvas.SetTop(impostor, position.Y + nearestElement.ActualHeight / 2);
            lastKnownPosition = vector2;

            if (isMagnetized || previousMagnetizedElement != nearestElement)
            {
                isMagnetized = true;
                magnetizationStartDate = DateTime.Now;
            }
            else
            {
                impostor.Progress =
                    (int)((DateTime.Now - magnetizationStartDate).TotalMilliseconds * 100) / 2000.0;
            }

            if (!isMagnetized)
            {
                Canvas.SetLeft(impostor, impostorPosition.X - impostor.ActualWidth / 2);
                Canvas.SetTop(impostor, impostorPosition.Y);
            }

            if (isMagnetized)
            {
                lastKnownPosition = vector2;
                previousMagnetizedElement = nearestElement;
            }
            else
            {
                MouseInterop.ControlMouse((int)
                    ((vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmooth),
                    (int)((vector2.Y - lastKnownPosition.Value.Y)
                    * Screen.PrimaryScreen.Bounds.Height * GlobalSmooth), isClicked);
                lastKnownPosition = vector2;
            }

            previousDepth = joint.Position.Z;
            clickGestureDetected = false;
        }
    }
}
```

你现在拥有创建 Kinect 就绪应用程序所需的一切。使用这些新控件和工具，你可以引入一个更适应的用户界面，该界面会考虑使用 Kinect 传感器时可用的精度。

## 使用 Kinect 创建增强现实

如果没有关于增强现实的章节，这本书就不完整。_增强现实_ 这一术语定义了一种基于实时视频并在视频之上添加附加信息的过程（例如视频中人物的姓名、建筑物或地标的位置、3D 对象等等）。

要能够创建利用增强现实的应用程序，你必须找到一种方法，将每个像素投影到三维（3D）坐标系统中，以在地理上定位像素并添加相关信息。正如你在之前的章节中所学，使用 Kinect 进行此转换既简单又直接！

在本章中，你将使用 Kinect 传感器创建一个有趣的增强现实应用程序，它将光剑作为你手的延伸添加进去，如图 11-1 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_198_0.png)

图 11-1 在视频图像上添加光剑。

