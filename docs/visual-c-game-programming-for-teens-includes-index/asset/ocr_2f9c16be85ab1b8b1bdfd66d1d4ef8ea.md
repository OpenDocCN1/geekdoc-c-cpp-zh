The Timer class was never really intended to be used as the engine for a high-speed game loop! Timers are more often used to fire off signals at regular intervals for hardware devices, to monitor a database for changes, that sort of thing. It does not have very good granularity, which means precision at high speed. So, we need to replace the timer with our own real-time loop. I've got just the thing—a while loop. But, Visual C# programs are graphical and forms-based, so we can't just make a loop and do what we want, because that will freeze up the form. Fortunately, there's a function that will do all of the events: Application.DoEvents(). This code can be added to the end of Form1_Load so it's the last thing that runs after everything has been loaded for the game:

```
while (!gameover)
{
    doUpdate();
}
Application.Exit();
```

# Reviewing Game.cs

Somewhere in that doUpdate() function, we have to call Application.DoEvents() so the form can be refreshed. If we call it every frame, that will also be wasteful because Application.DoEvents() processes the event messages for form controls (like the Timer as well as for drawing the controls). If we call it every frame, then our game loop will be even more limited than it was with the timer! No, we need to learn just when and where to use this function and that calls for a knowledge of frame-rate timing. Do you recall the Game class from way back in Chapter 3? We will be using the game class again in this chapter. The Game class contains the FrameRate() method. The Game.FrameRate() method gives us that value.

```
public int FrameRate()
{
    int ticks = Environment.TickCount;
    p_count += 1;
    if (ticks > p_lastTime + 1000)
    {
        p_lastTime = ticks;
        p_frames = p_count;
        p_count = 0;
    }
}
```