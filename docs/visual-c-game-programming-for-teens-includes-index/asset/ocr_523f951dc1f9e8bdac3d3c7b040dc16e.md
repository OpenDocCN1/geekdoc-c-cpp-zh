```
```csharp
public float Y
{
    get { return p_position.Y; }
    set { p_position.Y = value; }
}
```
```

```
```csharp
public int Direction
{
    get { return p_direction; }
    set { p_direction = value; }
}
```
```

```
```csharp
public AnimationStates AnimationState
{
    get { return p_state; }
    set { p_state = value; }
}
```
```

```
```csharp
public void Draw()
{
    int startFrame, endFrame;
    switch (p_state)
    {
        case AnimationStates.Walking:
            p_walkSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_walkColumns;
                endFrame = startFrame + p_walkColumns - 1;
                p_walkSprite.AnimationRate = 30;
                p_walkSprite.Animate(startFrame, endFrame);
            }
            p_walkSprite.Draw();
            break;
        case AnimationStates.Attacking:
            p_attackSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_attackColumns;
```
```