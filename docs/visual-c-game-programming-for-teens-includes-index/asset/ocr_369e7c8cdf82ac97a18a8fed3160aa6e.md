```
public void Draw(int x, int y)
{
    int startFrame, endFrame;
    switch (p_state)
    {
        case AnimationStates.Standing:
            p_walkSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_walkColumns;
                endFrame = startFrame + p_walkColumns - 1;
                p_walkSprite.CurrentFrame = endFrame;
            }
            p_walkSprite.Draw(x,y);
            break;

        case AnimationStates.Walking:
            p_walkSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_walkColumns;
                endFrame = startFrame + p_walkColumns - 1;
                p_walkSprite.AnimationRate = 30;
                p_walkSprite.Animate(startFrame, endFrame);
            }
            p_walkSprite.Draw(x,y);
            break;

        case AnimationStates.Attacking:
            p_attackSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_attackColumns;
                endFrame = startFrame + p_attackColumns - 1;
                p_attackSprite.AnimationRate = 30;
                p_attackSprite.Animate(startFrame, endFrame);
            }
            p_attackSprite.Draw(x,y);
            break;
    }
}
```