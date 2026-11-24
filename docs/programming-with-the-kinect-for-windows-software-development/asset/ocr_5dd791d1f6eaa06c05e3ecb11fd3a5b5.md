```
{
    if (current == null)
    {
        current = new MouseController();
    }
    return current;
}

Vector2? lastKnownPosition;
float previousDepth;

// Filters
Vector2 savedFilteredJointPosition;
Vector2 savedTrend;
Vector2 savedBasePosition;
int frameCount;

// Impostors
Canvas impostorCanvas;
Visual rootVisual;
MouseImpostor impostor;

bool isMagnetized;
DateTime magnetizationStartDate;
FrameworkElement previousMagnetizedElement;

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
            {
                clickGestureDetected = true;
            };
        }

        clickGestureDetector = value;
    }
}

public Canvas ImpostorCanvas
{
    set
    {
        if (value == null)
        {
            {
```